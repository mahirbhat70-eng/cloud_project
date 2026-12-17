# API Throttling and Rate Limiting with AWS API Gateway and Lambda

Serverless AWS project implementing tiered API throttling, burst limits, and monthly quotas using Amazon API Gateway Usage Plans, API Keys, AWS Lambda, and CloudWatch monitoring.

> **Source Attribution:** Cloned and adapted from [`mzazon/cloud-projects`](https://github.com/mzazon/cloud-projects/tree/main/aws/api-throttling-rate-limiting).

## Architecture & Usage Plans

| Plan     | Requests/sec | Burst limit | Monthly quota |
| -------- | ------------ | ----------- | ------------- |
| Basic    | 100          | 200         | 10,000        |
| Standard | 500          | 1,000       | 100,000       |
| Premium  | 2,000        | 5,000       | 1,000,000     |

## Repository Contents

- [`api-throttling-rate-limiting.md`](./api-throttling-rate-limiting.md) — Step-by-step architecture and deployment walkthrough
- [`code/README.md`](./code/README.md) — Infrastructure-as-Code overview
- [`code/cloudformation.yaml`](./code/cloudformation.yaml) — AWS CloudFormation template
- [`code/terraform/`](./code/terraform/) — Terraform configuration
- [`code/cdk-python/`](./code/cdk-python/) — AWS CDK (Python)
- [`code/cdk-typescript/`](./code/cdk-typescript/) — AWS CDK (TypeScript)
- [`code/scripts/`](./code/scripts/) — Deployment and cleanup shell scripts

## Important Notes Before Deploying

1. **Lambda Invocation Permission:** Ensure `--source-arn` uses `"arn:aws:execute-api:${AWS_REGION}:${AWS_ACCOUNT_ID}:${API_ID}/*/GET/data"`.
2. **Associate Usage Plans with API Stages:** Use `aws apigateway update-usage-plan --usage-plan-id "$PLAN_ID" --patch-operations op=add,path=/apiStages,value="${API_ID}:${STAGE_NAME}"` instead of `create-usage-plan-key`.
3. **Stage-Level Throttling:** Configure stage-level method settings with limits high enough not to cap the Premium tier.
4. **CloudWatch Monitoring:** Use `4XXError` or a log-based metric filter for HTTP `429` responses instead of `ThrottleCount` on REST APIs.
