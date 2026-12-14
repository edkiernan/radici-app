# packages/shared

Shared contracts used by both `apps/mobile` and `services/api`. This package is the single source of truth for:

- Zod schemas and the TypeScript types inferred from them
- API request and response shapes
- Error codes
- Constants, such as scan limits

It does not depend on any other package in the repo.

See `AGENTS/PLAN_V1.md` §5 and §6.
