# customer-graphql-infra

AWS CDK infrastructure for deploying the [customer-graphql-api](../customer-graphql-api) to AWS ECS Fargate. Pulls a pre-built image from a cross-account ECR repository — no Docker build happens in this project.

## Tech Stack

- Java 17
- AWS CDK v2 (aws-cdk-lib 2.188.0)
- Maven

## Prerequisites

- Java 17 (`export JAVA_HOME=$(/usr/libexec/java_home -v 17)`)
- AWS CDK CLI (`npm install -g aws-cdk`)
- AWS credentials configured for the **target** account (where ECS will run)
- A pre-built image in an ECR repository in another AWS account, with a repository resource policy that allows cross-account pull from your target account

## What Gets Deployed

| Resource | Details |
|---|---|
| VPC | 2 AZs, public + private subnets, NAT gateways |
| ECS Fargate Cluster | Serverless — no EC2 to manage |
| Application Load Balancer | Internet-facing; terminates HTTP on port 80 |
| ECS Fargate Service | 256 CPU / 512 MB RAM, 1 task (adjustable) |
| Secrets Manager Secret | `customer-graphql/jwt-config` — holds JWT issuer + JWKS URIs |

The ALB DNS name is printed as a CloudFormation output after deploy.

**Endpoint behaviour:**

| Endpoint | Auth |
|---|---|
| `POST /graphql` | Bearer JWT required |
| `GET /graphiql` | Public |
| `GET /actuator/health` | Public (used by ALB health check) |

## Setup

### 1. Bootstrap CDK (once per account/region)

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
cdk bootstrap
```

### 2. Configure the image URI

Either edit `cdk.json` and replace the placeholder:

```json
"context": {
  "imageUri": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-repo:latest"
}
```

Or pass it at deploy time with `--context imageUri=...` (see below).

### 3. Populate the JWT secret

The CDK creates the Secrets Manager secret on first deploy but with placeholder values. Update it before the ECS task starts:

```bash
aws secretsmanager put-secret-value \
  --secret-id customer-graphql/jwt-config \
  --secret-string '{
    "jwtIssuerUri": "https://your-auth-server.com/issuer",
    "jwtJwkSetUri": "https://your-auth-server.com/.well-known/jwks.json"
  }'
```

### 4. Deploy

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 17)

# If imageUri is set in cdk.json:
cdk deploy

# Or pass it inline:
cdk deploy --context imageUri=123456789012.dkr.ecr.us-east-1.amazonaws.com/my-repo:latest
```

## Cross-Account ECR Access

This stack grants the ECS **execution role** (the role used by ECS to pull the image) the following permissions:

| Action | Resource |
|---|---|
| `ecr:GetAuthorizationToken` | `*` (AWS requirement — cannot be scoped) |
| `ecr:BatchCheckLayerAvailability` | Specific repo ARN derived from `imageUri` |
| `ecr:GetDownloadUrlForLayer` | Specific repo ARN derived from `imageUri` |
| `ecr:BatchGetImage` | Specific repo ARN derived from `imageUri` |

The **source account** must also have a repository resource policy allowing pull from your target account. Example policy to apply on the source ECR repo:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::TARGET_ACCOUNT_ID:root"
      },
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage"
      ]
    }
  ]
}
```

## Tear Down

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
cdk destroy
```

> **Note:** The Secrets Manager secret is retained by default after `cdk destroy`. Delete it manually if needed:
> ```bash
> aws secretsmanager delete-secret --secret-id customer-graphql/jwt-config --force-delete-without-recovery
> ```