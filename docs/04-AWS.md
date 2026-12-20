# 04 · AWS Deployment Guide (SageMaker AI + GitHub Actions)

**Student edition — from zero to a trained model on a managed GPU, on your own AWS and GitHub accounts.** Every step ends with a *Verify* block you run locally with the AWS/GitHub CLIs, so you always know whether the step worked before spending money or moving on.

> **💰 Cost honesty:** the smoke run in this guide (2,000 training samples, one `ml.g5.xlarge`) costs about **$0.12–0.15** in instance time plus pennies of ECR/S3 storage. Cleanup instructions are at the end — run them.

## What you will build

```mermaid
sequenceDiagram
    autonumber
    participant You as You (AWS CLI / gh)
    participant GH as GitHub Actions
    participant AWS as AWS IAM / CloudFormation
    participant ECR as Amazon ECR
    participant S3 as Amazon S3
    participant SM as Secrets Manager
    participant Sage as SageMaker (ml.g5.xlarge)

    You->>AWS: Deploy infra/aws-training.yaml (OIDC, GitHubRole, TrainingRole, ECR)
    You->>GH: Set repo variables + encrypted secrets
    You->>SM: Create your training-credentials secret
    You->>GH: 1. Run "Publish training image"
    GH->>AWS: Assume GitHubRole via OIDC (short-lived token — no stored AWS keys)
    GH->>ECR: Push immutable training image (git-<sha> tag)
    You->>GH: 2. Run "Prepare training data"
    GH->>S3: Upload prepared DatasetDict (2k / 100 / 100)
    You->>GH: 3. Run "Run bounded SageMaker training"
    GH->>Sage: create-training-job (image digest + S3 URI + secret ARN + runtime cap)
    Sage->>ECR: Pull training image
    Sage->>S3: Download dataset channel
    Sage->>SM: secret_bootstrap.py fetches HF/W&B/Logfire tokens
    Sage->>Sage: Fine-tune on GPU (BF16 + NaN guard) & write checkpoints
    Sage->>S3: Upload model.tar.gz
    You->>GH: 4. Run "Evaluate SageMaker model"
    GH->>S3: Download model + test split → run ROUGE & quality → upload reports
```

---

## Step 0 — Prerequisites checklist

You need **four accounts** and **four tools**. Verify each row before continuing.

| # | Requirement | How to get it | Verify locally |
|---|---|---|---|
| 1 | GitHub account | github.com | `gh auth status` |
| 2 | AWS account | aws.amazon.com (use a personal sandbox if possible) | (after Step 2) |
| 3 | Hugging Face token | huggingface.co → Settings → Access Tokens | optional for public models, used by workflows |
| 4 | W&B API key (optional) | wandb.ai → Settings → API keys | optional |
| 5 | Logfire token (optional) | logfire.pydantic.dev | optional |
| 6 | `git`, `gh`, `awscli`, `uv` | `brew install git gh awscli uv` | `git --version && gh --version && aws --version && uv --version` |

> Only **HF_TOKEN** is referenced by the data workflow; W&B and Logfire degrade gracefully when their tokens are absent. For a first pass you can set the GitHub secrets to your real values later and leave them empty now.

---

## Step 1 — Put the code in YOUR GitHub account

The deployment automation assumes the workflows run from **your** repository, not the original one.

**1.1 Get your own copy** (pick one):

```sh
# Option A — fork on github.com first, then:
gh repo clone <your-username>/uds-dl-project
cd uds-dl-project

# Option B — push a mirror to a new repo you created on github.com:
git clone https://github.com/sourangshupal/uds-dl-project.git
cd uds-dl-project
git remote set-url origin git@github.com:<your-username>/uds-dl-project.git
git push origin --all
```

**1.2 Set your personal values** (used by every later step):

```sh
export GH_OWNER=<your-github-username>
export GH_REPO=uds-dl-project
export GH_FULL=$GH_OWNER/$GH_REPO
export AWS_REGION=us-east-1
export AWS_BRANCH=deployment/aws
```

**1.3 One-time setup so manual workflow dispatch works.** GitHub only enables the "Run workflow" button for workflows that also exist on the **default branch** (`main`). Push the deployment content to `main` once:

```sh
git push origin deployment/aws:main
```

> The pipelines still *execute* on the `deployment/aws` branch (`--ref deployment/aws` in every command below); this push only makes GitHub aware the workflow files exist. Alternative: skip this and use the `[aws:publish]` / `[aws:data]` / `[aws:train]` / `[aws:evaluate]` commit-message markers on `deployment/aws` — both paths work.

**Verify:**

```sh
gh repo view "$GH_FULL" --json nameWithOwner,defaultBranchRef --jq '.nameWithOwner, .defaultBranchRef.name'
gh api "repos/$GH_FULL" --jq '.id'   # you need this number in Step 3
```

---

## Step 2 — AWS account, IAM user, and CLI

**2.1 Create an IAM user for this project** (AWS Console → IAM → Users → Create user):

- Username: anything you like, e.g. `uds-student`.
- On a **personal sandbox account**, attaching `AdministratorAccess` is acceptable for a class — but delete the user (and follow Step 11 cleanup) when done.
- On a **shared/organizational account**, ask your admin for a scoped policy: CloudFormation + IAM (this stack only), S3 on your bucket prefix, ECR on this repository, Secrets Manager on `uds-summarizer/training-*`, SageMaker `training-job/uds-*`, CloudWatch Logs, and `iam:PassRole` on the stack's `TrainingRole`.
- Create an **access key** (Console → user → Security credentials → Access keys).

**2.2 Configure the CLI:**

```sh
aws configure
# AWS Access Key ID:     <from step 2.1>
# AWS Secret Access Key: <from step 2.1>
# Default region name:   us-east-1        ← required by the workflows
# Default output format: json
```

**Verify:**

```sh
aws sts get-caller-identity
# { "UserId": "...", "Account": "123456789012", "Arn": "arn:aws:iam::123456789012:user/uds-student" }

aws configure get region        # must print: us-east-1

export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
echo "$AWS_ACCOUNT_ID"
```

**2.3 Check GPU quota and price** (before anything can surprise you):

```sh
# Is one ml.g5.xlarge training instance available in your account?
aws service-quotas list-service-quotas --service-code sagemaker --region us-east-1 \
  --query 'Quotas[?contains(QuotaName, `g5.xlarge`) && contains(QuotaName, `training`)].{Name:QuotaName, Value:Value, Adjustable:Adjustable}' --output table
# Value must be >= 1. If 0: AWS Console → Service Quotas → request an increase (can take days — do this early).

# Current on-demand price in us-east-1 (was $1.408/hour at verification time):
aws pricing get-products --region us-east-1 --service-code AmazonSageMaker \
  --filters Type=TERM_MATCH,Field=instanceType,Value=ml.g5.xlarge \
  --max-results 5 --output json | head -n 40
```

---

## Step 3 — Discover YOUR GitHub OIDC subject (important since July 2026)

AWS will only let GitHub Actions assume a role when the identity in the OIDC token **exactly** matches your trust policy. GitHub now issues **two different subject formats**:

| Your repo | Token subject (`sub` claim) looks like |
|---|---|
| Created **before 2026-07-15** and never renamed/transferred | `repo:yourname/uds-dl-project:ref:refs/heads/deployment/aws` (name-only) |
| Created **after 2026-07-15** (or renamed/transferred since) | `repo:yourname@12345678/uds-dl-project@87654321:ref:refs/heads/deployment/aws` (immutable IDs) |

(See [GitHub's OIDC subject documentation](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) and the [July 2026 change announcement](https://dev.to/aws-builders/github-changed-its-oidc-subject-claims-and-broke-my-aws-deploys-for-new-repos-2cfp).)

**3.1 Get your repo's facts:**

```sh
gh api "repos/$GH_FULL" --jq '{created_at: .created_at, owner: .owner.login, owner_id: .owner.id, repo: .name, repo_id: .id}'
# Example output:
# { "created_at": "2026-10-03T09:14:22Z", "owner": "janedoe", "owner_id": 12345678, "repo": "uds-dl-project", "repo_id": 87654321 }
```

**3.2 Decide your `GitHubRepository` parameter value** (used in Step 5):

- `created_at` **on/after 2026-07-15** → `janedoe@12345678/uds-dl-project@87654321` (owner@owner_id/repo@repo_id)
- `created_at` **before** → `janedoe/uds-dl-project` (names only)

```sh
# Pick the right one and export it:
export GH_SUBJECT="janedoe@12345678/uds-dl-project@87654321"   # ← replace with YOUR value
```

> **Renamed or transferred your repo?** It uses the immutable-ID format even if `created_at` is older. When in doubt, use the canary workflow in Step 7 to print your *actual* subject — that is ground truth.

---

## Step 4 — Create YOUR S3 data bucket

The stack reads/writes datasets, checkpoints, and reports under a prefix in a bucket **you** own.

```sh
export DATA_BUCKET="uds-summarizer-data-$AWS_ACCOUNT_ID"   # globally unique (has your account id)

aws s3 mb "s3://$DATA_BUCKET" --region us-east-1
```

**Verify** (new buckets are private by default — confirm both):

```sh
aws s3 ls "s3://$DATA_BUCKET"          # succeeds, empty output
aws s3api get-public-access-block --bucket "$DATA_BUCKET" --query 'PublicAccessBlockConfiguration'
```

---

## Step 5 — Deploy the CloudFormation stack

`infra/aws-training.yaml` creates exactly four things: a GitHub OIDC identity provider, an immutable ECR repository (`uds-summarizer-training`), a SageMaker execution role (`TrainingRole`, least-privilege), and a GitHub Actions role (`GitHubRole`) trusted only for **your** repository and **your** branch.

**5.1 Validate the template first (catches syntax errors before deploy):**

```sh
aws cloudformation validate-template --template-body file://infra/aws-training.yaml \
  --query 'Description' --output text
# Expected: "Scoped GitHub OIDC and SageMaker training resources for uds-summarizer"
```

**5.2 Deploy with YOUR values:**

```sh
aws cloudformation deploy \
  --template-file infra/aws-training.yaml \
  --stack-name uds-summarizer-training \
  --parameter-overrides \
      DataBucket="$DATA_BUCKET" \
      DataPrefix=uds-summarizer \
      GitHubRepository="$GH_SUBJECT" \
      GitHubBranch="$AWS_BRANCH" \
  --capabilities CAPABILITY_IAM
```

Parameter cheat sheet: `DataBucket` from Step 4 · `GitHubRepository` from Step 3.2 · `GitHubBranch` is `deployment/aws` unless you renamed it · `DataPrefix` can stay `uds-summarizer`.

**Verify:**

```sh
# Stack reached CREATE_COMPLETE?
aws cloudformation describe-stacks --stack-name uds-summarizer-training \
  --query 'Stacks[0].StackStatus' --output text

# The four created resources exist?
aws iam list-open-id-connect-providers     # one entry ending in token.actions.githubusercontent.com
aws cloudformation describe-stack-resources --stack-name uds-summarizer-training \
  --query 'StackResources[].{Type:ResourceType, Status:ResourceStatus}' --output table

# Save the three outputs you need next — print and copy them:
aws cloudformation describe-stacks --stack-name uds-summarizer-training \
  --query 'Stacks[0].Outputs' --output table
```

**Export the outputs** (avoids copy-paste errors later):

```sh
GH_ROLE_ARN=$(aws cloudformation describe-stacks --stack-name uds-summarizer-training \
  --query "Stacks[0].Outputs[?OutputKey=='GitHubRoleArn'].OutputValue" --output text)
TRAINING_ROLE_ARN=$(aws cloudformation describe-stacks --stack-name uds-summarizer-training \
  --query "Stacks[0].Outputs[?OutputKey=='TrainingRoleArn'].OutputValue" --output text)
REPO_URI=$(aws cloudformation describe-stacks --stack-name uds-summarizer-training \
  --query "Stacks[0].Outputs[?OutputKey=='TrainingRepositoryUri'].OutputValue" --output text)
echo "$GH_ROLE_ARN"; echo "$TRAINING_ROLE_ARN"; echo "$REPO_URI"
```

---

## Step 6 — Set YOUR GitHub variables and secrets

**6.1 Variables** (non-secret configuration, visible in workflow logs):

```sh
gh variable set AWS_ROLE_ARN             --repo "$GH_FULL" --body "$GH_ROLE_ARN"
gh variable set SAGEMAKER_ROLE_ARN       --repo "$GH_FULL" --body "$TRAINING_ROLE_ARN"
gh variable set TRAINING_REPOSITORY_URI  --repo "$GH_FULL" --body "$REPO_URI"
gh variable set DATA_BUCKET              --repo "$GH_FULL" --body "$DATA_BUCKET"
```

**6.2 Encrypted secrets** (your own tokens — never echo them into a terminal with history; `gh secret set` reads them interactively):

```sh
gh secret set HF_TOKEN      --repo "$GH_FULL"   # paste at the prompt
gh secret set WANDB_API_KEY --repo "$GH_FULL"   # optional
gh secret set LOGFIRE_TOKEN --repo "$GH_FULL"   # optional
```

**Verify:**

```sh
gh variable list --repo "$GH_FULL"     # shows names + values (variables are non-secret)
gh secret list  --repo "$GH_FULL"      # shows names only — values stay encrypted
```

---

## Step 7 — Prove OIDC works BEFORE spending anything (canary run)

This 30-second check catches subject-format mistakes now instead of inside a 25-minute training workflow later.

**7.1 Add a temporary workflow** — create `.github/workflows/oidc-canary.yml`:

```yaml
name: OIDC canary
on: workflow_dispatch
permissions:
  id-token: write
  contents: read
jobs:
  whoami:
    runs-on: ubuntu-latest
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: us-east-1
      - run: aws sts get-caller-identity        # passes = your trust policy is correct
      - name: Print the real OIDC subject (diagnostic only)
        run: |
          token=$(curl -sSf -H "Authorization: Bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
            "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=sts.amazonaws.com" | jq -r .value)
          jq -R 'split(".")[1] | @base64d | fromjson | .sub' <<< "$token"
```

**7.2 Push it to both branches and run it:**

```sh
git add .github/workflows/oidc-canary.yml
git -c user.name="Your Name" -c user.email="you@example.com" commit -m "Add OIDC canary workflow"
git push origin "$AWS_BRANCH"
git push origin "$AWS_BRANCH":main        # so the dispatch button exists

gh workflow run "OIDC canary" --repo "$GH_FULL" --ref "$AWS_BRANCH"
gh run watch --repo "$GH_FULL"            # Ctrl+C once the canary job finishes
gh run view --repo "$GH_FULL" --log       # inspect output
```

**Verify:** the job prints an assumed-role ARN like `arn:aws:sts::<account>:assumed-role/uds-summarizer-training-GitHubRole-…/GitHubActions` and the `sub` line shows your real subject.

**If it fails with `AccessDenied` on AssumeRoleWithWebIdentity:** your `GH_SUBJECT` from Step 3.2 does not match the printed `sub`. Fix: update the stack — `aws cloudformation deploy … --parameter-overrides GitHubRepository="<correct-subject>" …` (same command as 5.2) and re-run the canary.

---

## Step 8 — Create the training secret in Secrets Manager

The SageMaker container fetches its tokens at startup. The name **must** start with `uds-summarizer/training-` — that prefix is hard-coded in the IAM policy and in `scripts/create_training_request.py`.

```sh
aws secretsmanager create-secret \
  --region us-east-1 \
  --name uds-summarizer/training-credentials \
  --description "Integration tokens for uds-summarizer SageMaker training" \
  --secret-string '{"HF_TOKEN":"paste-your-hf-token","WANDB_API_KEY":"paste-your-key-or-empty","LOGFIRE_TOKEN":"paste-your-token-or-empty"}' \
  --tags Key=Project,Value=uds-summarizer
```

**Verify** (metadata only — never print the value):

```sh
SECRET_ARN=$(aws secretsmanager describe-secret \
  --secret-id uds-summarizer/training-credentials --query ARN --output text)
echo "$SECRET_ARN"     # arn:aws:secretsmanager:us-east-1:<account>:secret:uds-summarizer/training-credentials-XXXXXX

gh variable set TRAINING_SECRET_ARN --repo "$GH_FULL" --body "$SECRET_ARN"
gh variable list --repo "$GH_FULL"   # confirm all 5 variables present
```

---

## Step 9 — Run the pipeline

### Option A — via GitHub Actions (recommended for the class)

**A1. Build & publish the training image** (free — just CPU build minutes + ECR storage):

```sh
gh workflow run "Publish training image" --repo "$GH_FULL" --ref "$AWS_BRANCH"
gh run watch --repo "$GH_FULL"
```

**Verify** (image exists, is immutable, and is tagged with your commit):

```sh
aws ecr describe-images --repository-name uds-summarizer-training --region us-east-1 \
  --query 'imageDetails[].{Tags:imageTags, Digest:imageDigest, PushedAt:imagePushedAt}' --output table

DIGEST=$(aws ecr describe-images --repository-name uds-summarizer-training --region us-east-1 \
  --image-ids imageTag="git-$(git rev-parse --short=7 HEAD)" \
  --query 'imageDetails[0].imageDigest' --output text)
echo "$DIGEST"    # sha256:…  — save this

gh variable set TRAINING_IMAGE_DIGEST --repo "$GH_FULL" --body "$DIGEST"
```

**A2. Prepare and upload the dataset:**

```sh
gh workflow run "Prepare training data" --repo "$GH_FULL" --ref "$AWS_BRANCH"
gh run watch --repo "$GH_FULL"
```

**Verify** (splits uploaded under a unique run prefix):

```sh
aws s3 ls "s3://$DATA_BUCKET/uds-summarizer/datasets/" --recursive | head
# note the newest prefix: s3://$DATA_BUCKET/uds-summarizer/datasets/run-<run_id>-1/
```

**A3. Launch bounded GPU training (~5–6 minutes, ~$0.12):**

```sh
gh workflow run "Run bounded SageMaker training" --repo "$GH_FULL" --ref "$AWS_BRANCH" \
  -f data_s3="s3://$DATA_BUCKET/uds-summarizer/datasets/run-<run_id>-1/" \
  -f image_digest="$DIGEST" \
  -f max_runtime_seconds="3600"
```

`create_training_request.py` enforces the safety rails: single on-demand `ml.g5.xlarge`, 30 GB volume, runtime cap between 60 s and 4 hours, digest provenance check.

**Verify:**

```sh
JOB="uds-<run_id>-1"     # the workflow prints/logs this name; pattern: uds-<run_id>-<attempt>
aws sagemaker describe-training-job --training-job-name "$JOB" --region us-east-1 \
  --query '{Status:TrainingJobStatus, BillableSeconds:BillableTimeInSeconds, Model:ModelArtifacts.S3ModelArtifacts}'
aws logs tail /aws/sagemaker/TrainingJobs --follow --region us-east-1   # live training logs
```

Wait for `TrainingJobStatus = Completed` and note `BillableTimeInSeconds` (~315 s for 2,000 samples). `SecondaryStatusTransitions` shows progress; the log stream ends with eval loss and `model.tar.gz` upload.

**A4. Evaluate the trained model (~25 min on a CPU runner):**

```sh
gh workflow run "Evaluate SageMaker model" --repo "$GH_FULL" --ref "$AWS_BRANCH" -f job_name="$JOB"
```

**Verify** (reports land in S3):

```sh
aws s3 ls "s3://$DATA_BUCKET/uds-summarizer/jobs/$JOB/evaluation/"
aws s3 cp "s3://$DATA_BUCKET/uds-summarizer/jobs/$JOB/evaluation/results.json" - | head -c 600
```

Expect ROUGE-1 ≈ 0.37 and ROUGE-Lsum ≈ 0.31 for the 2k run (see `05-evaluation.md` for interpreting quality flags).

### Option B — direct CLI submission (no CI/CD)

Uses your **IAM user** (not GitHub OIDC). Prerequisites: your IAM user may call `sagemaker:CreateTrainingJob`/`DescribeTrainingJob` and `iam:PassRole` on `$TRAINING_ROLE_ARN` (included in the sandbox-admin path from Step 2.1).

First upload a prepared dataset (run `uv run summarizer-ingest` + `summarizer-prepare` locally as in `02-LOCAL_SETUP.md`, then):

```sh
aws s3 sync data/prepared/cnn_dailymail/ "s3://$DATA_BUCKET/uds-summarizer/datasets/manual-1/" --delete
uv run --locked summarizer-sagemaker \
  --image-uri "$REPO_URI@$DIGEST" \
  --role-arn "$TRAINING_ROLE_ARN" \
  --data-s3 "s3://$DATA_BUCKET/uds-summarizer/datasets/manual-1/" \
  --output-s3 "s3://$DATA_BUCKET/uds-summarizer/manual/output/" \
  --checkpoint-s3 "s3://$DATA_BUCKET/uds-summarizer/manual/checkpoints/" \
  --secret-arn "$SECRET_ARN"
# Review the printed JSON, then append --submit to create the billable job.
```

**Verify** (note: direct-CLI job names start `summarizer-`, so the GitHub *evaluation* workflow won't accept them — evaluate locally instead):

```sh
aws sagemaker describe-training-job --training-job-name <job-name> --region us-east-1 \
  --query '{Status:TrainingJobStatus, BillableSeconds:BillableTimeInSeconds}'
aws s3 cp "s3://$DATA_BUCKET/uds-summarizer/manual/output/<job-name>/output/model.tar.gz" /tmp/model.tar.gz
uv run --locked python scripts/extract_model.py /tmp/model.tar.gz artifacts/models/cloud
uv run --locked summarizer-evaluate --model artifacts/models/cloud --output artifacts/evaluations/cloud.json
```

---

## Step 10 — GPU sizing & cost controls

Measured on `ml.g5.xlarge` (A10G, BF16, `batch_size=4`, `grad_accum=2`):

| Training samples | Pure training time | Total job time (est.) | On-demand cost ($1.408/hr) |
|---|---:|---:|---:|
| **1,000** (batch 1 baseline) | 158 s | ~6 min | $0.14 |
| **2,000** (batch 4 benchmark) | 121 s | ~5.5 min | $0.12 |
| **50,000** | ~51 min | ~1 hour | ~$1.40 |
| **100,000** | ~1h 41m | ~1.8 hours | ~$2.55 |

- **Use BF16:** FLAN-T5 overflows in FP16 on CUDA (`loss: 0.0`, `grad_norm: nan`). The trainer auto-selects BF16 on Ampere+ GPUs.
- **Runtime caps are not budget caps** — they limit instance time only. Set an account budget alert: AWS Console → Billing → Budgets → create a $5 monthly cost budget with email notification.
- **Optional Spot training:** set `spot: true` in `configs/sagemaker.yaml` for ~50–70% savings; checkpoints every 100 steps allow resume after interruption.

---

## Step 11 — Cleanup (do this after class!)

```sh
# 1. Images (ECR storage bills per GB-month):
aws ecr list-images --repository-name uds-summarizer-training --region us-east-1
aws ecr batch-delete-image --repository-name uds-summarizer-training --region us-east-1 \
  --image-ids imageDigest="<digest>"   # repeat for each digest; the repo must be EMPTY before stack deletion

# 2. Job artifacts:
aws s3 rm "s3://$DATA_BUCKET/uds-summarizer/jobs/<old-job>/" --recursive
aws s3 rm "s3://$DATA_BUCKET/uds-summarizer/datasets/run-<run_id>-1/" --recursive

# 3. Secret (7-day recovery window):
aws secretsmanager delete-secret --secret-id uds-summarizer/training-credentials --recovery-window-in-days 7

# 4. Stack (roles, OIDC provider, ECR repo):
aws cloudformation delete-stack --stack-name uds-summarizer-training
aws cloudformation wait stack-delete-complete --stack-name uds-summarizer-training

# 5. Bucket + IAM user (only if you want everything gone):
aws s3 rb "s3://$DATA_BUCKET" --force
```

**Verify nothing is left billing you:**

```sh
aws cloudformation describe-stacks --stack-name uds-summarizer-training 2>&1 | grep -i "does not exist"
aws ecr describe-repositories --repository-names uds-summarizer-training 2>&1 | grep -i "RepositoryNotFoundException"
aws s3 ls "s3://$DATA_BUCKET" 2>&1 | grep -i "NoSuchBucket"
```

---

## Cheat sheet — every value in one place

| Value | Where it comes from |
|---|---|
| `GH_OWNER`, `GH_REPO`, `GH_FULL` | your GitHub repo (Step 1.2) |
| `AWS_ACCOUNT_ID` | `aws sts get-caller-identity` (Step 2.2) |
| `DATA_BUCKET` | you create it (Step 4) |
| `GH_SUBJECT` | `gh api repos/…` + the July-2026 format rule (Step 3) |
| `GH_ROLE_ARN`, `TRAINING_ROLE_ARN`, `REPO_URI` | stack outputs (Step 5) |
| `SECRET_ARN` | Secrets Manager (Step 8) |
| `DIGEST` | ECR after image publish (Step A1) |

For common errors (NaN loss, `AccessDenied` on OIDC, `NoRegionError`, ARN validation), see [08-TROUBLESHOOTING.md](08-TROUBLESHOOTING.md).
