# infra

AWS CDK v2 app, written in TypeScript. It defines one stack, `RadiciStack`, which contains:

- Cognito user pool, with Sign in with Apple
- API Gateway HTTP API
- Lambda functions
- DynamoDB single table
- S3 bucket for media
- S3 + CloudFront web hosting
- AWS Budgets alarms

The stack bundles the Lambda code from `services/api`.

See `AGENTS/PLAN_V1.md` §3, §5.2, §5.4 and §7.
