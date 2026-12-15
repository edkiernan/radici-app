# services/api

AWS Lambda functions, written in TypeScript and bundled with esbuild. They run on Node.js 22 on arm64.

- **API Lambda:** a single function that serves every `/v1` route behind the API Gateway HTTP API (reached through CloudFront). It checks that the caller is a member of the family by looking them up in DynamoDB. It also handles the public invite-start and share routes.
- **Share-page route:** returns a small HTML page with Open Graph tags for `/s/{token}`, so shared recipe links show a preview in messaging apps.
- **Scan processor:** runs when a new image is uploaded to S3 under `scans/`. It calls Bedrock (Claude Haiku) and saves the draft recipe to the ScanJob.
- **Purge job:** runs daily and permanently removes expired trash and its images.

May import from `packages/shared`.

See `AGENTS/PLAN_V1.md` §3 and §6.
