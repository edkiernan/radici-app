# Radici — Plan V1

> Keeping family food alive: recipes, traditions, stories.

- **Status:** Draft v1, revised after architecture review. No code has been written yet.
- **Date:** 2026-12-14
- **System class:** A private family tool with fewer than 25 users, all on iPhone. Downtime is annoying, not catastrophic. The goals, in order, are low cost, simplicity, and learning AWS serverless.

## 1. Vision

Radici (Italian for "roots") is an iPhone-first app, with a lightweight web companion, that preserves a family's recipes and the people, places, and traditions behind them.

- **Scanning:** Family members photograph handwritten recipe cards. The app turns each card into editable text and keeps the original image.
- **Connections:** Each recipe can be tied to:
  - the people it came from, living or deceased ("Nana")
  - the places those people come from ("Youngstown, Ohio")
  - the traditions it belongs to ("Seven Fishes, Christmas Eve")
- **Families and sharing:** A user can belong to several families (for example Kiernan, Story, Ryan, and Calderone). A single recipe can be shared with anyone through a read-only link.
- **Look and feel:** The app should feel like a worn, leather-bound family cookbook, with yellowed pages, blue and black ink, and scraps of paper.
- **Cost:** It runs on serverless AWS so that running costs stay close to zero.

### Goals

- Get handwritten family recipes into the app with very little effort: scan, review, save.
- Make the people, places, and traditions behind the food first-class content, not footnotes.
- Keep AWS costs around $0–2 per month.
- Use the project to learn AWS Lambda, API Gateway (HTTP API), DynamoDB, and CDK.

### Non-goals (MVP)

- Family tree or relationship graph
- Android
- Offline mode
- Audio or video
- Language translation or unit conversion
- Monetization or paid tiers
- Copying recipes between families

## 2. Review of the original draft — what changed and why

| # | Change | Reason |
|---|---|---|
| 1 | **Each family keeps its own copy of shared people.** If Nana belongs to both the Kiernan and Ryan families, each family has its own Nana profile (resolves old open question #1). | Sharing one profile across families would need permissions across families and merge logic. That is far more than the MVP needs. Escape hatch: a future `canonicalPersonId` field can link the copies. |
| 2 | **Web sign-in uses the Cognito sign-in page, opened through `expo-auth-session`.** The iOS app uses the same flow in the MVP. | One sign-in flow for iOS and web. Exchanging a native Sign in with Apple token for a Cognito session is not a direct, supported path for user pools. A spike will check whether a native Apple button is worth the extra work. |
| 3 | **No map on the web in the MVP.** Web pages show places as a text list. | The map is iOS-only (Apple Maps through `react-native-maps`). A web map needs a separate library or token. Deferred. |
| 4 | **Use the default CloudFront URL at first, with no custom domain.** | Avoids $13–15/year and DNS setup. Trigger to revisit: sharing links outside the family becomes common. |
| 5 | **Cost guardrails for scanning:** a daily scan limit per family, API Gateway throttling, and AWS Budgets alarms. | Bedrock (the AI scanning service) is the only cost that grows with usage. Guardrails prevent a runaway bill from bugs or misuse. |
| 6 | **Upload rules:** S3 keys are prefixed by family ID; content type is limited to `image/jpeg` or `image/heic`; uploads are capped at 10 MB. | Uploads go straight to S3 through presigned URLs (time-limited upload links), so the API that creates those links has to enforce these rules. |
| 7 | **One Expo app serves both iOS and web** (`apps/mobile`), not two apps. | Expo Router supports web. Native-only features (scanner, map) are swapped per platform. |
| 8 | **Scanning stays asynchronous** (upload → S3 event → Lambda → app polls for the result). | API Gateway HTTP API calls time out at 30 seconds, and AI calls on large images can come close to that. Asynchronous processing avoids flaky timeouts. |
| 9 | **The scanner flags unreadable words as `[?]` and the user must review every scan.** | AI models can "fill in" illegible handwriting with a plausible guess. Family recipes need to be faithful to the original. |
| 10 | **Added a "Deferred" section with a trigger for each item** (Section 9). | Makes clear what is deliberately left out of the MVP, and when to revisit it. |

## 3. Core architecture

```mermaid
graph LR
    subgraph External
        AppleID[Sign in with Apple]
        Guest[Share-link viewer<br/>any browser]
    end
    subgraph Clients
        iOS[iOS app<br/>Expo + Expo Router]
        Web[Web companion<br/>same Expo app, web build]
    end
    subgraph Edge[AWS edge]
        Cognito[Cognito User Pool<br/>Apple as identity provider]
        CF[CloudFront<br/>web hosting]
        APIGW[API Gateway HTTP API<br/>JWT authorizer + public routes]
    end
    subgraph Compute
        API[Lambda: API handlers<br/>TypeScript]
        Scan[Lambda: scan processor]
    end
    subgraph Data
        DDB[(DynamoDB<br/>single table, on-demand)]
        S3[(S3 private bucket<br/>scans + photos)]
        Bedrock[Bedrock<br/>Claude Haiku vision]
    end
    AppleID --> Cognito
    iOS -- sign-in page --> Cognito
    Web -- sign-in page --> Cognito
    iOS -- JWT --> APIGW
    Web -- JWT --> APIGW
    Guest --> CF
    CF -- static site --> Web
    Guest -- GET /share/token --> APIGW
    APIGW --> API
    API --> DDB
    API -- presigned PUT/GET --> S3
    iOS -- direct upload --> S3
    S3 -- ObjectCreated scans/ --> Scan
    Scan --> Bedrock
    Scan --> DDB
```

### Principles

- **The phone does the free work.** The VisionKit document camera handles edge detection, cropping, and flattening. The image is resized on the device. The cloud does only one AI call per scan.
- **Files never pass through Lambda.** Clients upload and download images directly with presigned URLs.
- **The JWT proves who the user is; DynamoDB decides what they can access.** Every family-scoped request checks the user's membership record (`FAMILY#id / MEMBER#userId`) inside the Lambda.
- **Start with one API Lambda (a "monolambda").** One function with an in-process router serves all API routes. Split it only if a real reason appears (see Section 9).
- **Everything is in a single DynamoDB table.** One query per family loads that family's entire book.

### Scan flow

```mermaid
sequenceDiagram
    participant U as iPhone
    participant API as API Lambda
    participant S3
    participant SP as Scan Lambda
    participant B as Bedrock
    participant D as DynamoDB
    U->>U: VisionKit document camera → crop → resize (~2000px long edge)
    U->>API: POST /families/{fid}/scans {pageCount}
    API->>D: check membership + daily scan limit
    API->>D: put ScanJob(status=pending)
    API-->>U: scanId + presigned PUT URL per page
    U->>S3: PUT each page (scans/{fid}/{scanId}/{n}.jpg)
    S3->>SP: ObjectCreated (last page)
    SP->>D: ScanJob status=processing
    SP->>B: images + prompt (JSON schema)
    B-->>SP: {title, ingredients[], steps[], notes, uncertain[]}
    SP->>D: ScanJob status=ready, draft
    loop every 2s, up to ~60s
        U->>API: GET /families/{fid}/scans/{scanId}
    end
    U->>U: side-by-side review/edit (original vs draft)
    U->>API: POST /families/{fid}/recipes {..., scanId}
    API->>D: put Recipe, attach scan Media, ScanJob.recipeId
```

**Failure handling:**
- If the AI call fails or returns invalid JSON, the job is set to `failed` with a reason. The user can retry, optionally with the Sonnet model, or type the recipe by hand next to the image.
- The scan Lambda's timeout is 90 seconds.
- An S3 lifecycle rule deletes unclaimed scan uploads after 30 days.

### Sign-in and joining a family

```mermaid
sequenceDiagram
    participant U as App (iOS/web)
    participant C as Cognito sign-in page
    participant A as Apple
    participant API as API Lambda
    participant D as DynamoDB
    U->>C: expo-auth-session (authorization code + PKCE)
    C->>A: Sign in with Apple
    A-->>C: identity
    C-->>U: tokens (id/access/refresh)
    U->>API: GET /me (JWT)
    API->>D: upsert USER#sub
    U->>API: POST /invites/{code}/accept
    API->>D: check invite valid → put Membership (transaction) → mark invite used
```

### Deployment topology

```mermaid
graph TB
    subgraph Dev Machine
        Repo[radici-app monorepo]
        CDK[cdk deploy]
        EAS[eas build / Xcode]
    end
    subgraph AWS us-east-1
        Stack[RadiciStack<br/>Cognito, HTTP API, Lambdas,<br/>DynamoDB, S3, CloudFront, Budgets]
    end
    subgraph Apple
        TF[TestFlight<br/>external testers]
    end
    Repo --> CDK --> Stack
    Repo --> EAS --> TF
```

There is one AWS account and one stage (`prod`) to start with. A `dev` stage can be added if needed: same CDK app, different stage name.

## 4. Feature requirements (MVP)

### 4.1 Accounts and families

- Sign in with Apple only, through Cognito (Essentials tier, which includes 10,000 free monthly active users).
- A `User` record is created on first sign-in from the Cognito user ID (`sub`).
- Any user can create a family, and the creator becomes its **admin**.
- Admins create invite codes for joining:
  - single-use, expiring after 7 days by default
  - shared as a deep link (`radici://join/{code}`) or a web URL
- Admins can remove members. At least one admin must always remain.
- Users can belong to many families. The home screen is a "bookshelf" of leather-bound family books, and tapping one switches families.
- **Roles:** `admin` and `member`. Every member can create and edit any recipe, person, tradition, or place in the family. Admins can also manage members, invites, and family settings.

### 4.2 Recipes

- **Fields:**
  - title
  - ingredients (ordered list of text lines)
  - steps (ordered list)
  - notes or marginalia
  - yield (free text)
  - tags
  - linked people ("from"), traditions, and places
- Recipes stay close to the original card. Ingredients are kept as free text, without parsing quantities or units.
- **Media:** original scan pages (shown next to the text) and dish photos.
- Each recipe records who created it and who last edited it.
- The list view supports search and filters by person, tradition, and tag. These run on the device over the loaded family data.
- Deleting a recipe is a soft delete (a `deletedAt` timestamp), and admins can restore it. *Guards against accidental loss of irreplaceable content.*

### 4.3 Scanning (handwriting to text)

- Uses the VisionKit document camera through `react-native-document-scanner-plugin`, which requires an Expo development build.
- A card can have multiple pages (front and back), up to 4.
- Each page is resized on the device to about 2000 px on the long edge and compressed as JPEG.
- **Bedrock Claude Haiku is the default model.** Sonnet is available as a "try harder" retry.
- **The prompt:**
  - transcribe the card faithfully
  - keep archaic terms (e.g., "oleo", "butter the size of an egg")
  - mark unreadable text with `[?]`
  - return JSON that matches a Zod schema
- The review screen shows the original image and the editable draft side by side. Nothing is saved without the user confirming.
- Each family can make 50 scans per day. This is a configurable cost guardrail.
- **Web:** upload a photo instead of using the camera. The same server-side pipeline processes it.

### 4.4 People (legacy profiles)

- **Fields:**
  - name and nickname ("Nana")
  - living or deceased
  - birth and death years (optional)
  - bio or story (long text)
  - portrait photo
  - linked places
  - optional link to a user account (for living people who use the app)
- The profile page lists the person's recipes and traditions. These are computed from the links stored on recipes and traditions.
- No relationships between people in the MVP. The family tree is deferred.
- People are **scoped to one family** (see review item 1).

### 4.5 Places and map

- **A place has:**
  - a label ("Youngstown, Ohio")
  - latitude and longitude
  - an optional note ("where Nana grew up")
- Coordinates come from Apple's free geocoder on iOS (through `expo-location`), or are picked on the map.
- People and recipes can be linked to places.
- **The iOS map** (`react-native-maps` on Apple Maps) shows the family's places as pins. Tapping a pin shows the people and recipes linked to that place.
- **The web** shows a text list of places. No map in the MVP.

### 4.6 Traditions

- **Fields:**
  - name ("Seven Fishes")
  - occasion or date ("Christmas Eve")
  - description and story
  - photos
  - linked recipes and people (who keeps the tradition)
- The page is presented as a cookbook chapter, with the tradition's story followed by its recipes in order.

### 4.7 Sharing outside the family

- Any member can create a read-only share link for one recipe. The token is random: 128 bits, encoded with base64url.
- A public route (`GET /share/{token}`) returns the recipe plus short-lived presigned image URLs. The web companion renders the page at `/s/{token}`.
- Links can be revoked. Expiry is optional and off by default.
- Shared pages do not show the family's other recipes, member names, or the bios of living people.

### 4.8 Web companion

- A web build of the same Expo app (static export), hosted on S3 behind CloudFront.
- Supports browsing, editing, and adding recipes, people, and traditions, uploading photos, and viewing share pages.
- The VisionKit scanner is not available on the web; photo upload goes through the same scan pipeline instead.

### 4.9 Look and feel

- **Visual references:** the 1986 handwritten recipe book from the Museum of Material Memory (black leather cover, yellow-brown pages, blue ink that bleeds through), plus paper scraps and tape.
- **Theme tokens:**
  - paper colors (cream, aged yellow, foxed edges)
  - ink colors (blue-black, faded blue)
  - leather colors (black, oxblood, brown) for the family "book covers"
- **Typography:**
  - a readable serif for body text
  - a handwriting font for titles and notes, used sparingly and never for long text
  - specific fonts to be chosen in Phase 3
- **Components:**
  - a paper page container
  - a taped scrap of paper (for notes)
  - a leather cover card (for families)
  - a ruled-line text input
- **Accessibility** matters because older relatives will use the app:
  - support Dynamic Type (iOS text size settings)
  - keep text contrast at WCAG AA, even over textures
  - keep textures subtle

## 5. Data model

### 5.1 Conceptual ER diagram

```mermaid
erDiagram
    USER ||--o{ MEMBERSHIP : has
    FAMILY ||--o{ MEMBERSHIP : has
    FAMILY ||--o{ INVITE : issues
    FAMILY ||--o{ RECIPE : contains
    FAMILY ||--o{ PERSON : contains
    FAMILY ||--o{ TRADITION : contains
    FAMILY ||--o{ PLACE : contains
    FAMILY ||--o{ SCAN_JOB : contains
    FAMILY ||--o{ MEDIA : contains
    RECIPE ||--o{ MEDIA : has
    PERSON ||--o{ MEDIA : has
    TRADITION ||--o{ MEDIA : has
    RECIPE }o--o{ PERSON : "from"
    RECIPE }o--o{ TRADITION : "part of"
    RECIPE }o--o{ PLACE : "rooted in"
    PERSON }o--o{ PLACE : "tied to"
    TRADITION }o--o{ PERSON : "kept by"
    PERSON |o--o| USER : "is (optional)"
    RECIPE ||--o{ SHARE_LINK : "shared via"
    SCAN_JOB |o--o| RECIPE : "becomes"

    USER {
        uuid id PK
        string cognitoSub
        string displayName
        datetime createdAt
    }
    FAMILY {
        uuid id PK
        string name
        string coverStyle
        uuid createdBy
        datetime createdAt
    }
    MEMBERSHIP {
        uuid familyId PK
        uuid userId PK
        string role "admin|member"
        datetime joinedAt
    }
    INVITE {
        string code PK
        uuid familyId
        uuid createdBy
        datetime expiresAt
        uuid usedBy
    }
    RECIPE {
        uuid id PK
        uuid familyId
        string title
        list ingredients
        list steps
        string notes
        string yield
        list tags
        list personIds
        list traditionIds
        list placeIds
        uuid createdBy
        uuid updatedBy
        datetime updatedAt
        datetime deletedAt
    }
    PERSON {
        uuid id PK
        uuid familyId
        string name
        string nickname
        bool living
        int birthYear
        int deathYear
        string bio
        list placeIds
        uuid userId "optional"
    }
    TRADITION {
        uuid id PK
        uuid familyId
        string name
        string occasion
        string story
        list personIds
        list recipeOrder
    }
    PLACE {
        uuid id PK
        uuid familyId
        string label
        float lat
        float lng
        string note
    }
    MEDIA {
        uuid id PK
        uuid familyId
        string ownerType "recipe|person|tradition"
        uuid ownerId
        string kind "scan|photo|portrait"
        string s3Key
        int page
    }
    SCAN_JOB {
        uuid id PK
        uuid familyId
        string status "pending|processing|ready|failed"
        int pageCount
        string model
        json draft
        string error
        uuid recipeId "optional"
        datetime ttl
    }
    SHARE_LINK {
        string token PK
        uuid familyId
        uuid recipeId
        uuid createdBy
        bool revoked
        datetime expiresAt
    }
```

### 5.2 DynamoDB single-table layout

**Table:** `radici`

- **Keys:** a partition key (`PK`) and a sort key (`SK`), both strings.
- **Secondary index:** one global secondary index, `GSI1` (`GSI1PK` / `GSI1SK`).
- **Billing:** on-demand.
- **Backups:** point-in-time recovery (PITR) enabled.
- **Auto-expiry:** TTL on the `ttl` attribute.

| Item | PK | SK | GSI1PK | GSI1SK |
|---|---|---|---|---|
| User | `USER#<userId>` | `PROFILE` | `COGNITO#<sub>` | `USER` |
| Family | `FAMILY#<fid>` | `META` | — | — |
| Membership | `FAMILY#<fid>` | `MEMBER#<userId>` | `USER#<userId>` | `FAMILY#<fid>` |
| Recipe | `FAMILY#<fid>` | `RECIPE#<id>` | — | — |
| Person | `FAMILY#<fid>` | `PERSON#<id>` | — | — |
| Tradition | `FAMILY#<fid>` | `TRADITION#<id>` | — | — |
| Place | `FAMILY#<fid>` | `PLACE#<id>` | — | — |
| Media | `FAMILY#<fid>` | `MEDIA#<ownerType>#<ownerId>#<id>` | — | — |
| ScanJob | `FAMILY#<fid>` | `SCAN#<id>` (TTL 30 days unless claimed) | — | — |
| Scan counter | `FAMILY#<fid>` | `SCANCOUNT#<yyyy-mm-dd>` (TTL 2 days) | — | — |
| Invite | `INVITE#<code>` | `META` (TTL at expiry) | — | — |
| ShareLink | `SHARE#<token>` | `META` | `FAMILY#<fid>` | `SHARE#<recipeId>` |

### 5.3 Access patterns

| # | Pattern | Query |
|---|---|---|
| 1 | Load the families I belong to | GSI1 `USER#<me>` begins_with `FAMILY#` |
| 2 | Check membership (every request) | GetItem `FAMILY#<fid>` / `MEMBER#<me>` |
| 3 | Load a family's whole book | Query `FAMILY#<fid>` (paginated; hundreds of items at most) |
| 4 | Get one recipe, person, or tradition | GetItem |
| 5 | Media for an owner | Query `FAMILY#<fid>` begins_with `MEDIA#recipe#<rid>` |
| 6 | Accept an invite | GetItem `INVITE#<code>`, then a transaction: put Membership and mark the invite used |
| 7 | Resolve a share link | GetItem `SHARE#<token>`, then GetItem the recipe |
| 8 | List a family's share links | GSI1 `FAMILY#<fid>` begins_with `SHARE#` |
| 9 | Map user to Cognito sub | GSI1 `COGNITO#<sub>` |
| 10 | Enforce the daily scan limit | UpdateItem ADD on `SCANCOUNT#<date>` with a condition `< limit` |

**Why links are stored as ID lists:** a family book is small, so the client loads it with one query (pattern 3) and works out reverse links on the device (for example "Nana's recipes"). That means no separate items for each link and no extra indexes.

**Trigger to add link items:** any family grows past about 2,000 items, or loading the book takes more than about 1 second.

### 5.4 S3 key layout

```text
radici-media-<account>/
  scans/{familyId}/{scanId}/{page}.jpg        # triggers scan Lambda
  photos/{familyId}/{ownerType}/{ownerId}/{mediaId}.jpg
```

- Block Public Access is on, and the bucket is private.
- All reads use presigned GET URLs that expire after 15 minutes.
- Server-side encryption with S3-managed keys (SSE-S3).
- **Lifecycle rules:**
  - abort incomplete multipart uploads after 1 day
  - delete unclaimed `scans/` objects after 30 days (marked by tags on unclaimed scans)
- Versioning is enabled, so images that are deleted or overwritten by mistake can be recovered.

## 6. API surface (v1)

All routes are under `/v1`. All routes need a Cognito JWT except those marked **public**. Every request and response body is validated with Zod schemas from `packages/shared`.

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/me` | Get or create the current user | JWT |
| PATCH | `/me` | Update display name | JWT |
| GET | `/families` | My families | JWT |
| POST | `/families` | Create a family (caller becomes admin) | JWT |
| GET | `/families/{fid}` | Family metadata and members | member |
| GET | `/families/{fid}/book` | Everything in the family (recipes, people, traditions, places) | member |
| PATCH | `/families/{fid}` | Rename or change the cover | admin |
| DELETE | `/families/{fid}/members/{uid}` | Remove a member | admin (or self) |
| POST | `/families/{fid}/invites` | Create an invite code | admin |
| POST | `/invites/{code}/accept` | Join a family | JWT |
| POST / PATCH / DELETE | `/families/{fid}/recipes[/{id}]` | Create, update, or delete a recipe | member |
| POST / PATCH / DELETE | `/families/{fid}/people[/{id}]` | Create, update, or delete a person | member |
| POST / PATCH / DELETE | `/families/{fid}/traditions[/{id}]` | Create, update, or delete a tradition | member |
| POST / PATCH / DELETE | `/families/{fid}/places[/{id}]` | Create, update, or delete a place | member |
| POST | `/families/{fid}/media` | Get a presigned PUT URL for a photo | member |
| GET | `/families/{fid}/media/{id}/url` | Get a presigned GET URL | member |
| POST | `/families/{fid}/scans` | Start a scan; returns presigned PUT URLs | member |
| GET | `/families/{fid}/scans/{id}` | Scan status and draft | member |
| POST | `/families/{fid}/scans/{id}/retry` | Retry the scan (optionally with `model: "sonnet"`) | member |
| POST | `/families/{fid}/recipes/{id}/shares` | Create a share link | member |
| DELETE | `/families/{fid}/shares/{token}` | Revoke a share link | member |
| GET | `/share/{token}` | Read the shared recipe | **public** |

### Errors

Error responses use this JSON shape:

```json
{ "error": { "code": "...", "message": "..." } }
```

| Code | HTTP status |
|---|---|
| `UNAUTHENTICATED` | 401 |
| `FORBIDDEN` | 403 |
| `NOT_FOUND` | 404 |
| `VALIDATION_FAILED` | 400 |
| `SCAN_LIMIT_REACHED` | 429 |
| `CONFLICT` | 409 |

### Idempotency and concurrency

- Create requests take a client-generated UUID `id`, so retrying a create is safe.
- Updates use last-write-wins, with an `updatedAt` check to catch edit conflicts (returns 409 on mismatch).

### Throttling

- API Gateway default stage throttle: 20 requests/s, bursts up to 50.
- The public share route is limited to 5 requests/s.

## 7. Technology stack

| Layer | Choice | Notes |
|---|---|---|
| Client (iOS and web) | Expo SDK 58, Expo Router, TypeScript | One codebase. Requires a development build (not Expo Go). |
| Scanner | `react-native-document-scanner-plugin` (VisionKit) | iOS only. On the web, photo upload is used instead. |
| Image preparation | `expo-image-manipulator` | Resize and compress before upload |
| Map and geocoding | `react-native-maps` (Apple Maps), `expo-location` | No map on the web in the MVP |
| Server data | TanStack Query | Caching, polling scan status, optimistic edits |
| Auth client | `expo-auth-session` (authorization code + PKCE) and `expo-secure-store` | Uses the Cognito sign-in page |
| Shared contracts | Zod schemas and inferred TypeScript types in `packages/shared` | Single source of truth for the app and the Lambdas |
| Auth | Cognito User Pool (Essentials) with Sign in with Apple | 10,000 free monthly active users |
| API | API Gateway HTTP API with a JWT authorizer | |
| Compute | Lambda, Node.js 22, arm64, TypeScript bundled with esbuild | Powertools for AWS Lambda (TypeScript) for logs, metrics, and tracing |
| AI / OCR | Bedrock Claude Haiku 5.5 (global inference profile), Sonnet for retries | Costs roughly $0.001–0.02 per scan. Confirm model availability in the spike. |
| Database | DynamoDB on-demand, single table, PITR (point-in-time recovery) | |
| File storage | S3 (private, versioned) with presigned URLs | |
| Web hosting | S3 and CloudFront (free flat-rate plan) | |
| Infrastructure as code | AWS CDK v2 (TypeScript) | |
| Monorepo | pnpm workspaces | |
| Quality | TypeScript strict mode, ESLint, Prettier, Vitest | |
| Build and distribution | Expo cloud builds (15 free iOS builds/month) or local Xcode builds; TestFlight external testers | Apple Developer Program costs $99/yr |
| Cost guardrails | AWS Budgets alerts at $5 and $20 per month, per-family daily scan limit | |

### Expected costs

| Item | Monthly |
|---|---|
| Cognito, Lambda, API Gateway, DynamoDB, S3, CloudFront | about $0–2 |
| Bedrock (about 100 scans per month in the initial burst) | under $1–2 |
| Apple Developer Program | $8.25 ($99/yr) |

AWS accounts created after July 15, 2025 get up to $200 in credits and an "always free" allowance. Confirm which plan your account is on.

## 8. Repository structure

```text
radici-app/
├── AGENTS/
│   └── PLAN_V1.md            # this document
├── apps/
│   └── mobile/               # Expo app: iOS + web companion (Expo Router)
├── packages/
│   └── shared/               # Zod schemas, types, API contracts, constants
├── services/
│   └── api/                  # Lambda handlers: API monolambda + scan processor
├── infra/                    # AWS CDK app (TypeScript)
├── spikes/
│   └── ocr-eval/             # Phase 0 throwaway: Bedrock vs. real family cards
├── docs/
│   └── design/               # Visual references, palette, typography decisions
└── README.md
```

### Dependency rules

```mermaid
graph TD
    mobile[apps/mobile] --> shared[packages/shared]
    api[services/api] --> shared
    infra --> api
```

In plain English:
- `apps/mobile` and `services/api` both depend on `packages/shared`.
- `infra` depends on `services/api`, because it bundles the Lambda code.
- `packages/shared` depends on nothing inside the repo.
- `apps/mobile` must never import from `services/api` or `infra`.

## 9. Deferred, with triggers

| Deferred item | Trigger to add it |
|---|---|
| Family tree and relationships | MVP is used by at least 2 families and people ask for it |
| People shared across families (`canonicalPersonId`) | The same person is duplicated in 3 or more families, or edits drifting apart between copies becomes a real complaint |
| Separate link items or extra indexes in DynamoDB | A family has more than about 2,000 items, or loading the book takes more than 1 second |
| Splitting the API monolambda | Cold starts above about 1.5 s are noticeable, or routes need different IAM permissions or memory |
| Web map (MapLibre or MapKit JS) | Web users regularly ask for a map |
| Custom domain (Route 53) | Share links go out beyond close family |
| Native Apple sign-in button | The sign-in-page flow feels clunky in the TestFlight beta |
| Offline reading cache | Complaints about poor kitchen connectivity |
| Android | A family member on Android wants in (Expo keeps this cheap) |
| Audio stories | MVP is stable and families ask to record elders |
| Translation or unit modernization | Recipes in other languages are scanned |
| Printed cookbook or PDF export | A request, e.g., a holiday gift |
| Paid tiers and visibility rules | A decision to open the app beyond the family |
| Separate `dev` AWS stage | A second contributor joins, or a bad deploy hits the family |
| Error tracking (Sentry) | More than about 25 users, or bugs that can't be reproduced from CloudWatch logs |

## 10. Implementation phases

```mermaid
graph LR
    P0[0 Spikes] --> P1[1 Foundations]
    P1 --> P2[2 Auth + Families]
    P1 --> P3[3 Design System]
    P2 --> P4[4 Recipes + Photos]
    P3 --> P4
    P4 --> P5[5 Scanning]
    P4 --> P6[6 People + Places + Map]
    P4 --> P7[7 Traditions]
    P4 --> P8[8 Sharing + Web]
    P5 --> P9[9 Family Beta]
    P6 --> P9
    P7 --> P9
    P8 --> P9
```

Arrows point from a phase to the phases that depend on it. Phases 5–8 can be built in parallel once Phase 4 is done.

| Phase | Goal | Deliverables | Done when |
|---|---|---|---|
| **0. Spikes** | Remove the biggest unknowns first | (a) `spikes/ocr-eval`: 15–20 real family cards run through Haiku and Sonnet; accuracy notes; prompt v1. (b) Expo development build with Cognito sign-in page and Apple sign-in. (c) Visual mockups of 3 screens. | Haiku accuracy is acceptable (or the fallback is chosen); sign-in works on a real iPhone; style direction is agreed |
| **1. Foundations** | A skeleton that deploys | AWS account and budget alerts, Apple Developer account, pnpm monorepo, CDK bootstrap, empty stack, CI (typecheck, lint, test) | `cdk deploy` creates the stack; CI is green |
| **2. Auth and families** | Family members can get in | Cognito with Apple, `/me`, create family, invites, membership checks, family switcher | Two real users join the same family through an invite |
| **3. Design system** | The cookbook look, built once | Theme tokens, fonts, paper, scrap, and cover components, accessibility check | Components render on iOS and web with Dynamic Type |
| **4. Recipes and photos** | The core value without scanning | Create, edit, and delete recipes; photo upload; list and search; soft delete | A family enters 5 recipes by hand with photos |
| **5. Scanning** | The headline feature | Scanner, presigned uploads, scan Lambda and Bedrock, polling, review screen, scan limit | 10 real cards scanned and saved with only minor edits |
| **6. People, places, and map** | Legacy profiles | Person profiles, geocoding, iOS map | Nana's profile links her recipes and Youngstown on the map |
| **7. Traditions** | Food in context | Tradition pages linking recipes and people | "Seven Fishes" chapter exists with its recipes |
| **8. Sharing and web** | Reach beyond the phone | Share tokens, public page, Expo web build deployed to CloudFront | A non-user opens a shared recipe in a browser |
| **9. Family beta** | Real use | TestFlight external group, feedback loop, backup restore drill | The family uses it through one holiday season |

## 11. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| The AI misreads faded cursive or "invents" words | Medium | High (a family recipe is changed) | Keep the original image, flag unreadable words with `[?]`, require review before saving, offer a Sonnet retry, and validate in the Phase 0 spike |
| Haiku 5.5 not available in the chosen region | Low–Medium | Low | Use a global inference profile; fall back to Haiku 4.5 or Nova |
| The Apple + Cognito + Expo sign-in setup is fiddly | Medium | Medium | Phase 0 spike, before any other feature work |
| Aged textures hurt readability for older relatives | Medium | Medium | Accessibility check in Phase 3, Dynamic Type support, subtle textures |
| Accidental deletion of irreplaceable content | Low | High | Soft delete, DynamoDB point-in-time recovery, S3 versioning, a restore drill in Phase 9 |
| Runaway Bedrock or AWS costs | Low | Medium | Scan limit, API throttling, Budgets alerts |
| Expo cloud build queues are slow on the free tier | Medium | Low | Build locally with Xcode |
| Single maintainer on scanner plugin | Low | Medium | Thin wrapper behind a `scanDocument()` interface in the app so the plugin can be swapped out |

## 12. Open questions

1. **What happens to content when a member leaves or a family is deleted?** Proposed default: content stays with the family; deleting a family requires admin action plus a 30-day soft delete; export comes later.
2. **Privacy for living people:** should bios or birth years of living people be hidden from share pages? Proposed default: share pages never show Person details beyond the name.
3. **Which fonts and visual assets?** Make or photograph real paper textures (personal and authentic) or use licensed stock?
4. **Bundle ID and app name:** `com.<you>.radici`, display name "Radici"?
5. **AWS region:** proposed `us-east-1` for the widest Bedrock model availability.
6. **Recipe fields:** confirm "close to the card" (free-text ingredients, no structured times or servings) for the MVP.
