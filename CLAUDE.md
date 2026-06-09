# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

All commands require Java 17. The system default JVM is Java 11 — always prefix with the export below.

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 17)

# Compile the CDK app
mvn compile

# Synthesise CloudFormation templates (does not deploy)
cdk synth --context imageUri=<account>.dkr.ecr.<region>.amazonaws.com/<repo>:<tag>

# Deploy the stack
cdk deploy --context imageUri=<account>.dkr.ecr.<region>.amazonaws.com/<repo>:<tag>

# Tear down all resources
cdk destroy
```

`imageUri` can also be set permanently in `cdk.json` under `context` instead of passing `--context` every time.

## Architecture

Java CDK app (`aws-cdk-lib` 2.188.0) that deploys the `customer-graphql-api` to AWS ECS Fargate. The image is pulled from an ECR repository in another AWS account — no Docker build happens here.

**Stack resources (`CustomerGraphqlStack`):**
- **VPC** — 2 AZs, public + private subnets, NAT gateways (one per AZ by default — use `natGateways(1)` on `VpcProps` to reduce cost in dev)
- **ECS Cluster** — Fargate, no EC2 instances to manage
- **ApplicationLoadBalancedFargateService** — internet-facing ALB in public subnets, Fargate tasks in private subnets; health check wired to `/actuator/health`
- **Secrets Manager secret** (`customer-graphql/jwt-config`) — holds `jwtIssuerUri` and `jwtJwkSetUri`; injected into the container as `SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_*` env vars so Spring Boot's `prod` profile picks them up
- **Execution role IAM policy** — `ecr:GetAuthorizationToken` on `*` (AWS requirement) plus `BatchCheckLayerAvailability` / `GetDownloadUrlForLayer` / `BatchGetImage` scoped to the specific cross-account repo ARN (derived from `imageUri` at synth time)

**Cross-account ECR pull:** the source account's ECR repository resource policy must already allow pull from this account. The execution role grants on this side handle the caller's permissions; the repo policy on the source side is the access boundary.

**`repoArnFromEcrUri`** in `CustomerGraphqlStack` — parses the ECR URI to construct the repository ARN for the scoped IAM policy. Format assumed: `<account>.dkr.ecr.<region>.amazonaws.com/<repo>:<tag>`.

## Required setup before first deploy

1. Populate the JWT secret (the CDK creates the secret placeholder; you fill the values):
   ```bash
   aws secretsmanager put-secret-value \
     --secret-id customer-graphql/jwt-config \
     --secret-string '{"jwtIssuerUri":"https://YOUR_ISSUER","jwtJwkSetUri":"https://YOUR_ISSUER/.well-known/jwks.json"}'
   ```
2. Bootstrap CDK in the target account/region (one-time):
   ```bash
   cdk bootstrap
   ```