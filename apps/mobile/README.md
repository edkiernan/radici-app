# apps/mobile

The Expo app (SDK 58, Expo Router, TypeScript). It builds both the iOS app and the web companion. The web version is a static export hosted on S3 and CloudFront.

## Planned responsibilities

- Screens
- The cookbook design system (the app's shared visual components)
- A `scanDocument()` wrapper around the VisionKit scanner
- An Apple Maps view (iOS only)
- Sign-in through the Cognito sign-in page, using `expo-auth-session`
- Data fetching with TanStack Query

## Dependency rules

This app may import from `packages/shared`. It must never import from `services/` or `infra/`.

See `AGENTS/PLAN_V1.md` §4 and §7.
