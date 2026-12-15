# infra

AWS CDK v2 app, written in TypeScript. It defines one stack, `RadiciStack`, in `us-east-2`, which contains:

- Cognito user pool (email one-time code, self-sign-up off) and the SES sender
- API Gateway HTTP API
- Lambda functions
- DynamoDB single table
- S3 buckets for media and for the static site
- CloudFront (your domain: the site from S3, `/v1/*` and `/s/*` to the API)
- Route 53 hosted zone and records (if Route 53 is used for DNS), and the SES domain identity records
- A small second stack in `us-east-1` that holds only the ACM certificate CloudFront needs
- EventBridge Scheduler for the daily purge
- AWS Budgets alarms

The stack bundles the Lambda code from `services/api` and uploads the built static files from `apps/web`.

See `AGENTS/PLAN_V1.md` §3, §5.2, §5.4 and §7.
