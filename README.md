# API Throttling and Rate Limiting with AWS API Gateway and Lambda

[![AWS](https://img.shields.io/badge/AWS-API%20Gateway%20%7C%20Lambda%20%7C%20CloudWatch-FF9900?style=flat-square&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![IaC](https://img.shields.io/badge/IaC-Terraform%20%7C%20CloudFormation%20%7C%20CDK-5C4EE5?style=flat-square)](./code/README.md)
[![Serverless](https://img.shields.io/badge/Architecture-Serverless-3F8624?style=flat-square)](#architecture)

A serverless AWS project that implements multi-tier API throttling, burst control, and monthly request quotas using **Amazon API Gateway Usage Plans**, **API Keys**, **AWS Lambda**, and **Amazon CloudWatch** monitoring.

---

## Overview

### Problem
Uncontrolled API traffic from abusive clients or sudden traffic spikes can degrade performance for legitimate users, inflate backend compute costs, and cause service outages.

### Solution
Enforce fair usage policies at the API Gateway layer using:
- **API Key enforcement** on protected endpoints (`/data`)
- **Three Usage Plan tiers** (`Basic`, `Standard`, `Premium`) with distinct rate limits, burst limits, and monthly quotas
- **Stage- and method-level throttling** to protect backend capacity
- **CloudWatch metrics and alarms** for monitoring `4XX`/`5XX` errors, latency, and throttling behavior

---

## Architecture

```mermaid
graph TB
    subgraph "Client Applications"
        CLIENT1[Premium Client]
        CLIENT2[Standard Client]
        CLIENT3[Basic Client]
    end

    subgraph "API Gateway Layer"
        APIGW[API Gateway REST API]
        USAGE1[Premium Usage Plan<br/>2,000 RPS / 5,000 Burst]
        USAGE2[Standard Usage Plan<br/>500 RPS / 1,000 Burst]
        USAGE3[Basic Usage Plan<br/>100 RPS / 200 Burst]
    end

    subgraph "Backend & Monitoring"
        LAMBDA[AWS Lambda Backend]
        CW[CloudWatch Metrics]
        ALARM[CloudWatch Alarms]
    end

    CLIENT1 -.->|X-API-Key| USAGE1
    CLIENT2 -.->|X-API-Key| USAGE2
    CLIENT3 -.->|X-API-Key| USAGE3

    USAGE1 --> APIGW
    USAGE2 --> APIGW
    USAGE3 --> APIGW

    APIGW --> LAMBDA
    APIGW --> CW
    CW --> ALARM

    style APIGW fill:#FF9900,color:#000
    style USAGE1 fill:#3F8624,color:#fff
    style USAGE2 fill:#3F8624,color:#fff
    style USAGE3 fill:#3F8624,color:#fff
    style CW fill:#FF9900,color:#000
```

---

## Usage Plans & Quotas

| Plan | Rate Limit (RPS) | Burst Limit | Monthly Quota |
| :--- | :---: | :---: | :---: |
| **Basic** | 100 | 200 | 10,000 |
| **Standard** | 500 | 1,000 | 100,000 |
| **Premium** | 2,000 | 5,000 | 1,000,000 |

---

## Repository Structure

```text
.
├── README.md                          # Project overview & quick start
├── api-throttling-rate-limiting.md    # Detailed architecture & manual CLI walkthrough
└── code/
    ├── README.md                      # IaC implementation guide
    ├── cloudformation.yaml            # AWS CloudFormation template
    ├── scripts/
    │   ├── deploy.sh                  # Automated Bash deployment script
    │   └── destroy.sh                 # Automated Bash cleanup script
    ├── terraform/
    │   ├── main.tf                    # Core AWS resources
    │   ├── variables.tf               # Configurable inputs (throttling, Lambda, tags)
    │   ├── outputs.tf                 # API endpoint, plan IDs, and API keys
    │   └── versions.tf                # Provider & Terraform version constraints
    ├── cdk-python/
    │   ├── app.py                     # AWS CDK stack (Python)
    │   ├── cdk.json
    │   ├── requirements.txt
    │   └── setup.py
    └── cdk-typescript/
        ├── app.ts                     # AWS CDK stack (TypeScript)
        ├── cdk.json
        ├── package.json
        └── tsconfig.json
```

---

## Prerequisites

- **AWS Account** with permissions for API Gateway, Lambda, IAM, and CloudWatch
- **AWS CLI v2** configured (`aws sts get-caller-identity`), or **AWS CloudShell**
- Tooling depending on your chosen deployment method:
  - **Terraform** `>= 1.0`
  - **AWS CDK (TypeScript)**: Node.js `18+` & `aws-cdk`
  - **AWS CDK (Python)**: Python `3.9+` & `aws-cdk`
  - **Load testing (optional)**: `curl`, `ab` (Apache Bench), or Postman

> **Cost Note:** Estimated cost is roughly **\$5–\$15/month** depending on request volume (API Gateway charges ~\$3.50 per million calls plus data transfer; Usage Plans and API Keys themselves are free). Set a billing alert and run cleanup after testing.

---

## Quick Start (Deployment)

Choose any of the five supported deployment methods below. See [`code/README.md`](./code/README.md) for full details.

### 1. Terraform
```bash
cd code/terraform
terraform init
terraform plan
terraform apply

# View endpoint and sensitive API key outputs
terraform output api_endpoint_url
terraform output -raw basic_api_key_value
terraform output -raw standard_api_key_value
terraform output -raw premium_api_key_value
```

### 2. AWS CloudFormation
```bash
cd code
aws cloudformation create-stack \
  --stack-name api-throttling-demo \
  --template-body file://cloudformation.yaml \
  --capabilities CAPABILITY_IAM \
  --parameters ParameterKey=ProjectName,ParameterValue=api-throttling-demo

aws cloudformation describe-stacks \
  --stack-name api-throttling-demo \
  --query 'Stacks[0].Outputs'
```

### 3. Bash Scripts (Recommended in AWS CloudShell)
```bash
cd code
chmod +x scripts/deploy.sh scripts/destroy.sh
./scripts/deploy.sh
```

### 4. AWS CDK (TypeScript)
```bash
cd code/cdk-typescript
npm install
cdk bootstrap   # if first time in region
cdk deploy
```

### 5. AWS CDK (Python)
```bash
cd code/cdk-python
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cdk bootstrap               # if first time in region
cdk deploy
```

---

## Important Deployment & AWS CLI Notes

If following the manual CLI walkthrough in [`api-throttling-rate-limiting.md`](./api-throttling-rate-limiting.md), keep these corrections in mind:

1. **Lambda Invocation Permission:** Use the full API Gateway execution ARN format for `--source-arn`:
   ```bash
   --source-arn "arn:aws:execute-api:${AWS_REGION}:${AWS_ACCOUNT_ID}:${API_ID}/*/GET/data"
   ```
2. **Associating Usage Plans with Stages:** Use `update-usage-plan` (not `create-usage-plan-key`) to attach API stages:
   ```bash
   aws apigateway update-usage-plan \
     --usage-plan-id "$PLAN_ID" \
     --patch-operations op=add,path=/apiStages,value="${API_ID}:${STAGE_NAME}"
   ```
3. **Stage-Level Throttling:** Ensure stage-level method settings are configured high enough (e.g., `2000+` RPS) so they do not unintentionally cap the **Premium** plan.
4. **CloudWatch Monitoring:** For API Gateway REST APIs, use `4XXError` or a CloudWatch Logs metric filter for HTTP `429` responses rather than `ThrottleCount`.

---

## Testing & Verification

### Functional Tests (`curl`)
```bash
API_URL="<your-api_endpoint_url>"

# 1. Missing API key -> Expect 403 Forbidden
curl -i -X GET "${API_URL}"

# 2. Valid API key -> Expect 200 OK
curl -i -X GET "${API_URL}" -H "X-API-Key: <basic-or-premium-key>"
```

### Load Testing (`ab`)
```bash
# Test Basic tier (100 RPS / 200 burst)
ab -n 1000 -c 10 -H "X-API-Key: <basic-key>" "${API_URL}"

# Test Premium tier (2,000 RPS / 5,000 burst)
ab -n 1000 -c 50 -H "X-API-Key: <premium-key>" "${API_URL}"
```

| Scenario | Expected Response |
| :--- | :--- |
| Request without `X-API-Key` header | `403 Forbidden` |
| Request with valid `X-API-Key` | `200 OK` |
| Requests exceeding plan rate/burst/quota | `429 Too Many Requests` *(best-effort enforcement)* |

> **Security Note:** API keys are meant for usage tracking and throttling, not as a substitute for authentication/authorization (use IAM, Cognito, or Lambda Authorizers for auth).

---

## Cleanup

Delete deployed resources when finished to avoid ongoing AWS charges:

- **Terraform:** `cd code/terraform && terraform destroy`
- **CloudFormation:** `aws cloudformation delete-stack --stack-name api-throttling-demo`
- **Bash Scripts:** `cd code && ./scripts/destroy.sh`
- **CDK:** `cdk destroy` inside `code/cdk-typescript` or `code/cdk-python`

---

## Attribution

Adapted from [`mzazon/cloud-projects` (`aws/api-throttling-rate-limiting`)](https://github.com/mzazon/cloud-projects/tree/main/aws/api-throttling-rate-limiting).
