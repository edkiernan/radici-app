# apps/web

The Radici web app: a mobile-first, installable single-page app built with Vite, React, and TypeScript, with TanStack Router, TanStack Query, and Tailwind CSS v4. It is built into static files and hosted on S3 behind CloudFront.

## Planned responsibilities

- Screens for phones first, widened for tablets and desktops
- The cookbook design system: Tailwind theme tokens, CC0 textures, and paper, scrap, and cover components
- Email one-time code sign-in, with an in-page form (`aws-amplify` auth module)
- Photo input, crop and rotate, and canvas resizing before upload
- The Leaflet map and place search
- A web app manifest and icons, so the site can be added to the iPhone Home Screen (no service worker, no offline mode)

## Dependency rules

This app may import from `packages/shared`. It must never import from `services/` or `infra/`.

See `AGENTS/PLAN_V1.md` §4 and §7.
