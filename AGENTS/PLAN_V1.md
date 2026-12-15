# Radici — Plan V1

> Keeping family food alive: recipes, traditions, stories.

- **Status:** Draft v2.0. **Platform pivot: a mobile-first browser web app replaces the iOS app for v1.** Earlier decisions are carried over where they still apply. No code has been written yet.
- **Date:** 2026-12-15
- **System class:** A private family tool with fewer than 25 users, used mostly on iPhones through Safari (and optionally installed to the Home Screen), and also on computers. Downtime is annoying, not catastrophic. The goals, in order, are low cost, simplicity, and learning AWS serverless.

### Decisions locked

| Topic | Decision |
|---|---|
| Platform | A mobile-first web app that works well on phones and also on desktop. Installable to the Home Screen as a web app, but not a native app. The iOS app (Expo / React Native) is dropped for v1. |
| AWS region | `us-east-2` (Ohio). Bedrock models are called through the US inference profile. |
| Sign-in | Email one-time code (a 6-digit code sent to the user's email), through Cognito. No passwords. Sign in with Apple is dropped, which also removes the $99/yr Apple Developer Program and the bundle ID. |
| Domain | A custom domain will be bought (about $13–15/yr; the name is still to be chosen). It is used for the web app and share links, and for sending sign-in emails from SES with proper signing (see 4.8 and Phase 0). |
| Founding accounts | Only you (the app owner) for now. Everyone else joins through invite links from a manager. |
| Recipe fidelity | The scanner only transcribes and formats. It never corrects, improves, or fills in anything (see 4.3). |
| Textures | Hybrid: start with CC0 (public domain) textures behind theme tokens, then swap in photographed family paper later (see 4.9). |
| Share links | No special hiding of living people's details. A shared recipe page shows only the recipe and its linked people, places, and traditions. |
| When a member leaves | They choose: transfer everything they added to another app user, or take it with them. Anything other members still use is always kept and handed to a manager, even when the leaver chooses to take their additions. The rest goes to the trash for 30 days, then is purged. See 4.1. |
| When a manager removes a user | Transfer only, for now. The manager picks who receives the user's additions (default: the manager). Removal never deletes content. |
| Joining a family | A joining user can link to an existing person profile in the family (for example, a relative someone already added), or create a new one. See 4.1. |
| Who can delete | The person who added an item, or any manager. Deleted items go to a trash and can be restored for 30 days, then are permanently removed (see 4.10). |
| Roles | App users are either `member` or `manager`. Managers run the family (invites, removing users, settings). Family members who are not on the app (for example deceased relatives) are people profiles, not users. |

## 1. Vision

Radici (Italian for "roots") is a mobile-first web app that preserves a family's recipes and the people, places, and traditions behind them. Family members open it in a browser on their phone or computer, and can add it to their iPhone Home Screen so it opens like an app.

- **Scanning:** Family members photograph handwritten recipe cards with their phone camera. The app turns each card into editable text and keeps the original image.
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
- Native iOS or Android apps (the web app is the v1 product)
- Offline mode
- Audio or video
- Language translation or unit conversion
- Monetization or paid tiers
- Copying recipes between families

## 2. Review of the original draft — what changed and why

| # | Change | Reason |
|---|---|---|
| 1 | **Each family keeps its own copy of shared people.** If Nana belongs to both the Kiernan and Ryan families, each family has its own Nana profile (resolves old open question #1). | Sharing one profile across families would need permissions across families and merge logic. That is far more than the MVP needs. Escape hatch: a future `canonicalPersonId` field can link the copies. |
| 2 | **Sign-in is an email one-time code with an in-page form, with no redirects.** Cognito (Essentials plan) sends the code through Amazon SES, and the app signs in through the Cognito API. | Redirect-based sign-in (Apple, Google, the Cognito hosted page) has been reported to misbehave inside iPhone Home Screen web apps (the reports are older and not confirmed for current iOS, so this is a risk to avoid rather than a proven problem), and Sign in with Apple needs the paid $99/yr developer program. A code by email has no passwords and no third-party accounts. Needs SES set up (see 4.1). |
| 3 | **The map is part of the MVP and runs in the browser** (Leaflet with free map tiles, with place search through OpenStreetMap's Nominatim). | The earlier iOS-only Apple Maps plan no longer applies. See 4.5. |
| 4 | **A custom domain is bought, and SES sends sign-in codes from it.** The domain is verified in SES with Easy DKIM (signed mail), a custom "bounce" sending subdomain, and a DMARC record that starts in monitor-only mode. | Email one-time codes only work if the emails arrive. Mail sent from a free-mail address through SES may be marked as spam. A domain also gives clean share links and a clean web address. |
| 5 | **Cost guardrails for scanning:** a daily scan limit per family, API Gateway throttling, and AWS Budgets alarms. | Bedrock (the AI scanning service) is the only cost that grows with usage. Guardrails prevent a runaway bill from bugs or misuse. |
| 6 | **Upload rules:** S3 keys are prefixed by family ID; content type is limited to `image/jpeg` or `image/heic`; uploads are capped at 10 MB. | Uploads go straight to S3 through presigned URLs (time-limited upload links), so the API that creates those links has to enforce these rules. |
| 7 | **One web app (`apps/web`) serves phones and desktops**, built with Vite, React and Tailwind CSS. It is a plain static site on S3 and CloudFront. | Simplest hosting, cheapest, and the same TypeScript types are shared with the Lambdas. |
| 8 | **Scanning stays asynchronous** (upload → S3 event → Lambda → app polls for the result). | API Gateway HTTP API calls time out at 30 seconds, and AI calls on large images can come close to that. Asynchronous processing avoids flaky timeouts. |
| 9 | **The scanner flags unreadable words as `[?]` and the user must review every scan.** | AI models can "fill in" illegible handwriting with a plausible guess. Family recipes need to be faithful to the original. |
| 10 | **Added a "Deferred" section with a trigger for each item** (Section 9). | Makes clear what is deliberately left out of the MVP, and when to revisit it. |
| 11 | **The model stores a verbatim `rawTranscription` that is never edited**, and the structured fields are derived from it. | Keeps an exact record of what the model read, so any drift in the editable recipe can be checked. Supports the "transcribe only" rule. |
| 12 | **Delete by the creator or a manager, with a 30-day trash and a daily purge job.** A scheduled Lambda permanently removes expired items and their images. | Matches the "you can delete what you added, managers can delete anything" rule while still protecting against accidents. See 4.10. |
| 13 | **Region is `us-east-2`, and Bedrock is called through the US inference profile.** | Verified: Haiku 5.5, Sonnet 5.5, Haiku 4.5 and Nova are usable from Ohio through the US profile. The Lambda role needs permission on both the profile and the underlying models. |
| 14 | **People and app users are separate things.** A *person* is a profile in the family's book (Nana, a deceased uncle). An *app user* has a sign-in and a role. An app user is linked to a person profile; many people are never users. | Lets the family include relatives who cannot use the app, while keeping permissions simple. See 4.1 and 4.4. |
| 15 | **Joining links to an existing profile, and leaving never breaks other people's links.** A joiner claims an existing profile or creates one. A leaver who takes their additions still leaves behind anything others use, handed to a manager. | Avoids duplicate people when a relative was already added, and means nobody's recipe loses its "from" person or place because someone left. See 4.1. |
| 16 | **Platform pivot (v2.0): a mobile-first web app instead of an iOS app.** The backend, data model, permissions, scanning pipeline, and design direction are unchanged. The client, sign-in, photo capture, map, hosting, and distribution change. | Lower cost (no $99/yr developer program), no app store review, one codebase and one deployment, and every relative can open a link. The trade-off is that iPhone web apps have rough edges (separate Home Screen storage, no automatic install prompt, no live-camera permission persistence). See 4.8 and the risks. |

## 3. Core architecture

```mermaid
graph LR
    subgraph External
        Guest[Share-link viewer<br/>any browser]
        Geo[OpenStreetMap Nominatim<br/>place search]
        Tiles[Map tile provider<br/>free tier]
    end
    subgraph Clients
        Phone[Phone browser or<br/>Home Screen web app]
        Desktop[Desktop browser]
    end
    subgraph Edge[AWS edge]
        CF[CloudFront<br/>your domain: one address for site and API]
        Cognito[Cognito User Pool<br/>email one-time code]
        SES[Amazon SES<br/>sends the codes]
        APIGW[API Gateway HTTP API<br/>JWT authorizer + public routes]
    end
    subgraph Compute
        API[Lambda: API handlers<br/>TypeScript]
        Scan[Lambda: scan processor]
        Purge[Lambda: daily purge]
    end
    subgraph Data
        Site[(S3 site bucket<br/>static web app)]
        DDB[(DynamoDB<br/>single table, on-demand)]
        S3[(S3 private media bucket<br/>scans + photos)]
        Bedrock[Bedrock<br/>Claude Haiku vision<br/>US inference profile]
    end
    Sched[EventBridge Scheduler<br/>daily] --> Purge
    Purge -- remove expired trash --> DDB
    Purge -- delete all versions --> S3
    Phone --> CF
    Desktop --> CF
    Guest --> CF
    CF -- "/* static files" --> Site
    CF -- "/v1/* and /s/*" --> APIGW
    Phone -- sign-in API calls --> Cognito
    Desktop -- sign-in API calls --> Cognito
    Cognito -- email codes --> SES
    APIGW --> API
    API --> DDB
    API -- presigned PUT/GET --> S3
    Phone -- direct upload via presigned URL --> S3
    S3 -- ObjectCreated scans/ --> Scan
    Scan --> Bedrock
    Scan --> DDB
    Phone -- user-triggered search --> Geo
    Phone -- map tiles --> Tiles
```

### Principles

- **The phone does the free work.** The browser resizes and compresses the photo before upload, and the user can crop and rotate it. The cloud does only one AI call per scan.
- **One domain for the site and the API.** CloudFront serves the static site from S3 and forwards `/v1/*` and `/s/*` to API Gateway, so the browser makes same-origin API calls and there is no CORS to manage for the API. (S3 uploads still need a CORS rule on the media bucket.)
- **Files never pass through Lambda.** The browser uploads and downloads images directly with presigned URLs.
- **The JWT proves who the user is; DynamoDB decides what they can access.** Every family-scoped request checks the user's membership record (`FAMILY#id / MEMBER#userId`) inside the Lambda.
- **Start with one API Lambda (a "monolambda").** One function with an in-process router serves all API routes. Split it only if a real reason appears (see Section 9).
- **Everything is in a single DynamoDB table.** One query per family loads that family's entire book.
- **No server-side rendering.** The web app is static files. The one exception is the share page, which needs a small server-rendered HTML response so link previews work (see 4.7).

### Scan flow

```mermaid
sequenceDiagram
    participant U as Phone browser
    participant API as API Lambda
    participant S3
    participant SP as Scan Lambda
    participant B as Bedrock
    participant D as DynamoDB
    U->>U: pick or take photo (file input) → crop/rotate → resize (~2000px long edge, JPEG)
    U->>API: POST /families/{fid}/scans {pageCount}
    API->>D: check membership + daily scan limit
    API->>D: put ScanJob(status=pending)
    API-->>U: scanId + presigned PUT URL per page
    U->>S3: PUT each page (scans/{fid}/{scanId}/{n}.jpg)
    S3->>SP: ObjectCreated (last page)
    SP->>D: ScanJob status=processing
    SP->>B: images + prompt (transcribe-only, JSON schema)
    B-->>SP: {rawTranscription, title, ingredients[], steps[], notes, uncertain[]}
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
    participant U as Browser
    participant API as API Lambda
    participant C as Cognito
    participant M as SES (email)
    participant D as DynamoDB
    Note over U: Existing user: starts at "Sign in".<br/>New user: opens an invite link.
    U->>API: POST /v1/invites/{code}/start {email} (public, rate limited)
    API->>D: check invite valid and unused
    API->>C: AdminCreateUser (if new; email verified, no email sent)
    API-->>U: ok
    U->>C: signIn(email, USER_AUTH, EMAIL_OTP)
    C->>M: send 6-digit code
    M-->>U: email with code
    U->>C: confirmSignIn(code)
    C-->>U: tokens (stored by the Amplify auth library)
    U->>API: GET /v1/me (JWT)
    API->>D: upsert USER#sub
    U->>API: POST /v1/invites/{code}/accept
    API->>D: check invite valid → put Membership (transaction) → mark invite used
    U->>API: GET /v1/families/{fid}/book (profiles with no app user)
    U->>API: PUT /v1/families/{fid}/members/me/profile {personId} or {create}
    API->>D: link profile (conditional: not already linked) → set Membership.personId
```

Notes:
- **Self-sign-up is turned off in Cognito.** Accounts are created only through a valid invite code, or by you for the first family founders (see 4.1). This stops strangers from triggering code emails to arbitrary addresses.
- Existing users sign in with just their email and a code, with no invite involved.
- A code email is only sent when the email belongs to an existing account.

### Deployment topology

```mermaid
graph TB
    subgraph Dev Machine
        Repo[radici-app monorepo]
        Build[pnpm build<br/>static web app]
        CDK[cdk deploy]
    end
    subgraph AWS us-east-2
        Stack[RadiciStack<br/>Cognito, SES domain identity, HTTP API, Lambdas,<br/>DynamoDB, S3 buckets, CloudFront, Route 53, Scheduler, Budgets]
    end
    subgraph AWS us-east-1
        Cert[Certificate stack<br/>ACM certificate for CloudFront]
    end
    Repo --> Build --> CDK
    Repo --> CDK --> Stack
    CDK --> Cert
```

There is one AWS account and one stage (`prod`) to start with. A `dev` stage can be added if needed: same CDK app, different stage name. The web app is built into static files, and the CDK deployment uploads them to the site bucket and refreshes the CloudFront cache. There is no app store, build service, or review step.

**Domain and certificate:** CloudFront only accepts TLS certificates from AWS Certificate Manager in `us-east-1`, whatever region the rest of the app uses. The app itself stays in `us-east-2`; a small second CDK stack in `us-east-1` holds just the certificate.

## 4. Feature requirements (MVP)

### 4.1 Accounts and families

- Sign in with an **email one-time code**, through Cognito (Essentials plan, which includes 10,000 free monthly active users). The user enters their email, receives a 6-digit code, and types it in. There are no passwords. Codes are sent by Amazon SES (a one-time setup, see Phase 0).
- **No open sign-up.** Accounts are created in two ways: (1) from a valid invite code (see below), and (2) by you, the app owner, using the AWS console or CLI. For now you are the only founding account: you create the first family, and everyone else joins through invite links. Adding another founder later is a one-line console or CLI step.
- Sessions stay signed in on a device for a long time (the refresh token lasts about 180 days, to be confirmed in the Phase 0 sign-in test), so relatives are not asked for a code every week.
- A `User` record is created on first sign-in from the Cognito user ID (`sub`).
- Any user can create a family, and the creator becomes its **manager**.
- Managers create invite codes for joining:
  - single-use, expiring after 7 days by default
  - shared as a web link (`https://<site>/join/{code}`) that can be sent by text message or email
- Users can belong to many families. The home screen is a "bookshelf" of leather-bound family books, and tapping one switches families. Managers also see a "Recently deleted" section there, listing families they deleted in the last 30 days, which they can restore.

**Terms used in this plan**

| Term | Meaning |
|---|---|
| **Family member** | Anyone in the family's book: a living relative on the app, or someone who cannot be on the app, such as a deceased grandparent. Each one is a *person profile* (4.4). |
| **App user** | A family member who has signed in and joined through an invite. Every app user is linked to one person profile, either an existing one they claim or a new one. |
| **Member** | The default role for an app user. |
| **Manager** | An app user who runs the family. A family can have several managers. |

**Roles and permissions**

| Action | Member | Manager |
|---|---|---|
| View everything in the family's book | Yes | Yes |
| Add and edit any recipe, person, tradition, or place | Yes | Yes |
| Delete an item they added | Yes | Yes |
| Delete an item someone else added | No | Yes |
| Restore items from the trash and delete them permanently | Their own items | All items |
| Create or revoke a share link | Create; revoke their own | Create; revoke any |
| Invite app users | No | Yes |
| Remove app users (their additions are always transferred, never deleted) | No (they can leave on their own) | Yes |
| Unlink a person profile from an app user (for example a wrongly claimed profile) | No | Yes |
| Promote a member to manager, or demote a manager | No | Yes |
| Rename the family or change its cover | No | Yes |
| Delete or restore the family | No | Yes |

- At least one manager must always remain. A manager who wants to leave must first make another app user a manager. If they are the only app user, they delete the family instead.
- When someone joins, they either claim an existing person profile or create a new one (name typed by the user, editable). Either way the profile is linked to their account. They can fill in their own bio, photo, and places like any other profile. This is how living family members appear in the book alongside relatives who are not on the app.
- A person profile linked to an active app user cannot be deleted. Remove the user first (see below).

**Joining a family**

```mermaid
flowchart TD
    A[User opens an invite link] --> B[Enters email and the<br/>6-digit code sent to it]
    B --> C[Accept invite:<br/>user becomes a member]
    C --> D[Screen: Is one of these you?<br/>lists profiles with no app user,<br/>with search]
    D -->|Picks a profile| E[Profile is linked to the user]
    D -->|None of these| F[New profile created<br/>name typed by the user]
    E --> G[Family book opens]
    F --> G
```

- After accepting, the user must either claim an existing profile or create a new one before using the book. The list shows only profiles that have no app user and are not in the trash. Living people are listed first.
- Linking is a single conditional write, so two people cannot claim the same profile. The second gets a conflict and picks again.
- If someone claims the wrong profile (for example "Nana"), a manager can unlink it, and the user can pick again.
- A leaver's old profile stays in the family unlinked (see below).
- If a leaver rejoins later, they can claim their old profile again.

**When an app user leaves, or a manager removes them**

```mermaid
flowchart TD
    A[User taps Leave family] --> B[App shows a summary:<br/>what they added, what will be kept<br/>because others use it, what will be deleted]
    B --> C{What happens to<br/>their additions?}
    C -->|Transfer| D[Pick another app user<br/>in the family]
    C -->|Take with them| E[Pick a manager to receive<br/>anything others still use]
    D --> F[All their additions are re-attributed<br/>to the chosen user and stay]
    E --> G[Confirm]
    G --> H[Items others use are kept<br/>and handed to the manager.<br/>Everything else goes to the trash<br/>for 30 days, then is purged.]
    F --> I[Membership ends.<br/>Their person profile stays, unlinked.]
    H --> I
    M[Manager taps Remove user] --> N[Pick who receives<br/>the user's additions<br/>default: the manager]
    N --> F
```

- **Transfer (leaving or removal):** every item the user added (recipes, people, traditions, places, photos, share links) is re-attributed to the chosen app user, who then counts as its creator for permission purposes. All of it stays in the family. The leaver's own person profile stays too, no longer linked to an account.
- **Take with them (leaving only):** the leaver chooses this only for themselves. A manager can never delete someone's content by removing them.
- **What counts as "still used by others":** an item the leaver added is kept if an item added by someone else links to it. That covers a recipe's linked people, places, and traditions, a tradition's people and recipe order, a person's places, and photos that others attached to the leaver's recipe. This is applied repeatedly: if a kept item links to another item the leaver added, that one is kept too, so nothing that is kept loses a link. The leaver's own person profile is kept if others' recipes say a recipe is "from" them.
- **Who receives kept items:** the leaver picks one of the family's managers on the confirmation screen, with the longest-serving manager as the default. A leaving manager must therefore have promoted another manager first (see above).
- **Everything else the leaver added** (items nobody else uses) moves to the trash. Managers can restore it for 30 days, after which the purge job removes it (4.10).
- **The confirmation screen shows the split:** how many items will be kept and handed over, and how many will be deleted, grouped by type.
- **Safe to retry.** The membership is marked as `leaving` while the work runs, and the operation can be re-run if it is interrupted. The membership is deleted last.
- Because "take with them" keeps everything in use, leaving never breaks a link in someone else's recipe.

### 4.2 Recipes

- **Fields:**
  - title
  - ingredients (ordered list of text lines)
  - steps (ordered list)
  - notes or marginalia
  - yield (free text)
  - tags
  - linked people ("from"), traditions, and places
- Recipes stay as close to the original card as possible. Ingredients and steps are kept as free text lines, exactly as written, without parsing quantities or units. There are no structured servings, times, or categories in the MVP beyond free-text yield and tags.
- Each recipe keeps a read-only `rawTranscription` (the model's verbatim output) next to the editable fields. Users edit the fields, never the raw transcription.
- **Media:** original scan pages (shown next to the text) and dish photos.
- Each recipe records who created it and who last edited it.
- The list view supports search and filters by person, tradition, and tag. These run on the device over the loaded family data.
- The person who added a recipe, or any manager, can delete it. It goes to the trash and can be restored for 30 days (see 4.10).

### 4.3 Scanning (handwriting to text)

- **Capture in the browser:** a "Scan a card" button opens a standard photo file input (`<input type="file" accept="image/*">`). On a phone this offers "Take Photo" or "Photo Library", so the user can photograph a card or choose an existing photo. On a computer it opens a file picker. The app does not use the live camera API (`getUserMedia`), because iPhone Home Screen web apps ask for camera permission again on every launch.
- **Crop and rotate:** after choosing a photo, the user can rotate it and drag the corners to crop to the card. Automatic edge detection (OpenCV-based) is not part of the MVP. The AI model copes with a card that is slightly skewed, so cropping is mainly for removing background. Add automatic detection only if testing shows the manual crop is a real annoyance (see Deferred).
- A card can have multiple pages (front and back), up to 4.
- **Resize in the browser:** each page is drawn to a canvas, orientation is corrected from the photo's metadata, and it is exported as JPEG at about 2000 px on the long edge. This also strips location data from the photo. iPhone Safari converts HEIC photos to JPEG on its own when a file is chosen, so no HEIC library is needed. The server still validates that uploads are JPEG.
- **Bedrock Claude Haiku 5.5 is the default model.** Sonnet 5.5 is available as a "try harder" retry. Calls go through the US inference profile from `us-east-2`.
- **The model's job is transcription and formatting only.** Prompt rules:
  - Copy the text exactly as written: spelling, abbreviations, capitalization, odd measures ("oleo", "butter the size of an egg"), and fractions.
  - Never add, correct, normalize, convert, reorder, or fill in anything. No quantities, temperatures, times, or steps that are not on the card.
  - Mark unreadable text as `[?]`. Never guess.
  - Text that does not fit a field (side notes, margin notes, stray lines) goes into `notes` as written.
  - First write the complete verbatim `rawTranscription`, then derive the fields from it.
  - Return JSON that matches a Zod schema, using a forced tool schema, with temperature 0 if the model allows it (to be confirmed in the spike).
- The review screen shows the original image and the editable draft side by side. Nothing is saved without the user confirming.
- Each family can make 50 scans per day. This is a configurable cost guardrail.
- The same flow works on a computer (choose a photo file from disk).

### 4.4 People (legacy profiles)

- **Fields:**
  - name and nickname ("Nana")
  - living or deceased
  - birth and death years (optional)
  - bio or story (long text)
  - portrait photo
  - linked places
  - optional link to an app user account. Every app user is linked to exactly one profile: one they claimed when joining, or one created for them. Profiles for people who are not on the app (for example deceased relatives) have no link. When a user leaves, the link is cleared and the profile stays (see 4.1).
- The profile page lists the person's recipes and traditions. These are computed from the links stored on recipes and traditions.
- No relationships between people in the MVP. The family tree is deferred.
- People are **scoped to one family** (see review item 1).

### 4.5 Places and map

- **A place has:**
  - a label ("Youngstown, Ohio")
  - latitude and longitude
  - an optional note ("where Nana grew up")
- Coordinates come from a place search (the user types "Youngstown, Ohio" and taps Search) using OpenStreetMap's free Nominatim service, or the user drops a pin on the map. Search runs only when the user taps the button, not as they type, and the result is stored on the place so it is never looked up again. This keeps well within Nominatim's usage rules (one request per second, no autocomplete, identify the app, show attribution). The exact rules are re-checked in Phase 0.
- People and recipes can be linked to places.
- **The map** is drawn in the browser with Leaflet and a free map tile provider, and shows the family's places as pins. Tapping a pin shows the people and recipes linked to that place. The tile provider is chosen in Phase 0 (candidates: OpenStreetMap's public tiles for a tiny private app, or a free tier from MapTiler or Stadia Maps). Attribution is shown on the map.
- The map works on phones and desktops. A text list of places is also available.

### 4.6 Traditions

- **Fields:**
  - name ("Seven Fishes")
  - occasion or date ("Christmas Eve")
  - description and story
  - photos
  - linked recipes and people (who keeps the tradition)
- The page is presented as a cookbook chapter, with the tradition's story followed by its recipes in order.

### 4.7 Sharing outside the family

- Any member can create a read-only share link for one recipe. The token is random: 128 bits, encoded with base64url. The link looks like `https://<site>/s/{token}`.
- **How the link works:**
  - `GET /s/{token}` is handled by a small Lambda (through CloudFront and API Gateway). It returns a tiny HTML page with Open Graph tags (the recipe title and a short description, with no image in the MVP), so the link shows a proper preview in iMessage, WhatsApp, and similar apps. The page then immediately forwards the visitor to the web app's share page.
  - The web app's share page (`/share/{token}`) calls the public route `GET /v1/share/{token}`, which returns the recipe plus short-lived presigned image URLs.
  - The static web app alone cannot provide link previews, because link-preview crawlers do not run JavaScript. That is why this one route returns HTML.
- Share pages tell search engines not to index them (`noindex`) and set a strict referrer policy.
- Links can be revoked. Expiry is optional and off by default.
- Shared pages show the recipe and its linked people, places, and traditions. They do not show the family's other recipes or its member list. No special hiding of living people's details.

### 4.8 Web app delivery and installing

- **A static single-page web app**, built once and hosted on S3 behind CloudFront. It is served at one domain, and CloudFront forwards `/v1/*` and `/s/*` to the API.
- **Mobile-first design.** Screens are designed for a phone first (single column, large tap targets, bottom navigation), then widened for tablets and desktops. Everything works on both.
- **Installable (manifest only).** The site has a web app manifest and icons, so on iPhone the user can choose Share → Add to Home Screen, and it opens full-screen like an app. There is no service worker and no offline mode in the MVP. Because iPhone has no automatic "install" prompt, the app shows a short, dismissible hint explaining the steps on iPhone Safari.
- **Home Screen app vs Safari tab.** On iPhone, a Home Screen web app has its own storage and sign-in, separate from Safari. A family member who uses both must sign in on each. The app tells the user this in its install hint.
- **Browser support:** current Safari on iOS 16.4 and later, current Chrome, Edge, and Firefox. (The styling system, Tailwind CSS v4, needs Safari 16.4 or newer.)
- **Phone details to handle:** safe areas around the notch and Home bar (`viewport-fit=cover` and `env(safe-area-inset-*)`), no hover-only interactions, inputs at 16px or larger so Safari does not zoom, and no reliance on the live camera API.
- **Security headers:** CloudFront adds HSTS, a content security policy, `X-Content-Type-Options`, and a referrer policy. The content security policy must allow the map tile provider, OpenStreetMap Nominatim, the Cognito endpoint, and the S3 media bucket for images and uploads.
- **Routing:** CloudFront serves `index.html` for web app routes (for example `/families/123`) so that pages open directly and survive a refresh.

### 4.9 Look and feel

- **Visual references:** the 1986 handwritten recipe book from the Museum of Material Memory (black leather cover, yellow-brown pages, blue ink that bleeds through), plus paper scraps and tape.
- **Theme tokens:**
  - paper colors (cream, aged yellow, foxed edges)
  - ink colors (blue-black, faded blue)
  - leather colors (black, oxblood, brown) for the family "book covers"
  - defined once as Tailwind CSS v4 theme variables (`@theme`), so every screen uses the same tokens
- **Typography:**
  - a readable serif for body text
  - a handwriting font for titles and notes, used sparingly and never for long text
  - fonts are loaded from the site itself (not a third-party font server), with a fallback so text shows immediately
  - specific fonts to be chosen in Phase 3
- **Textures (hybrid approach):**
  - Phase 0 and 3 start with 3–5 CC0 (public domain) textures: aged paper, leather, tape. Sources to check: ambientCG and Poly Haven. Record each license in `docs/design/`.
  - Textures are used only through theme tokens (for example `paper.page`, `leather.cover`), never referenced directly by screens. Swapping in photographed family paper later is then a change to one theme file.
  - Use small, tileable images of about 100–300 KB each, not full-screen images, applied as CSS backgrounds. Prefer modern formats (WebP) where they compress better.
  - Tint the textures with color tokens rather than baking colors in, so aged and clean pages and different leather colors are cheap.
  - Later, photograph real paper from the family's own old cookbooks and replace the CC0 files.
- **Components:**
  - a paper page container
  - a taped scrap of paper (for notes)
  - a leather cover card (for families)
  - a ruled-line text input
- **Accessibility** matters because older relatives will use the app:
  - sizes in `rem` so the app follows the user's browser and iOS text-size settings, and works at 200% zoom
  - keep text contrast at WCAG AA, even over textures
  - keep textures subtle
  - large tap targets (at least 44 px)

### 4.10 Deleting and the trash

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> InTrash: creator or manager deletes
    InTrash --> Active: creator or manager restores (within 30 days)
    InTrash --> Purged: daily purge job after 30 days<br/>or "delete permanently"
    Purged --> [*]
```

- **Who can delete:** the person who added an item can delete it, and any manager can delete anything. This applies to recipes, people, traditions, places, and the photos on them. Only managers can delete the whole family. A person profile linked to an active app user cannot be deleted until that user is removed.
- **Trash:** deleting sets `deletedAt` and `purgeAfter` (30 days later). Trashed items disappear from the normal book. A member sees the items they added in a trash screen, where they can restore them. Managers see everything in the family's trash.
- **Permanent delete now:** whoever may restore an item can also choose "delete permanently" for it, which skips the wait.
- **Purge job:** an EventBridge Scheduler rule runs a Lambda daily. It finds expired items through a trash index (see 5.2), then:
  - removes the item from DynamoDB
  - deletes the item's images from S3, including all stored versions, so the files are really gone
  - removes the item's ID from other items' link lists (for example a deleted person is removed from a recipe's "from" list). The recipe itself stays.
- **Deleting a family:** goes to the trash for 30 days. During that time other members can no longer see it, and managers see it under "Recently deleted" and can restore it. After 30 days, the purge job removes all of the family's data (items, memberships, invites, share links, and every image under its S3 prefix).
- **Items from a departed user:** when someone leaves and chooses to take their additions with them, the items nobody else uses are trashed in the same way, with the same 30-day window. Items others still use are kept and handed to a manager (4.1).
- **Links to a deleted item:** before an ordinary delete, the app shows how many other items link to it. When the item is later purged, those links are removed. Nothing else in the linked items changes.
- **Share links:** trashing a recipe disables its share links immediately. Purging deletes them.
- **Backups:** DynamoDB point-in-time recovery keeps up to 35 days of history, so a purged item can still be recovered from backup for a while. This is a safety net, not a feature. To make a deletion final sooner, turn off point-in-time recovery, which would also remove the protection against corruption or bugs. We keep it on.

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
        datetime deletedAt
        datetime purgeAfter
    }
    MEMBERSHIP {
        uuid familyId PK
        uuid userId PK
        string role "manager|member"
        string status "active|leaving"
        uuid personId "linked person profile; empty until chosen"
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
        string rawTranscription "read-only, from scan"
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
        datetime purgeAfter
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
        uuid userId "linked app user; empty for non-app people"
        uuid createdBy
        datetime deletedAt
        datetime purgeAfter
    }
    TRADITION {
        uuid id PK
        uuid familyId
        string name
        string occasion
        string story
        list personIds
        list recipeOrder
        uuid createdBy
        datetime deletedAt
        datetime purgeAfter
    }
    PLACE {
        uuid id PK
        uuid familyId
        string label
        float lat
        float lng
        string note
        uuid createdBy
        datetime deletedAt
        datetime purgeAfter
    }
    MEDIA {
        uuid id PK
        uuid familyId
        string ownerType "recipe|person|tradition"
        uuid ownerId
        string kind "scan|photo|portrait"
        string s3Key
        int page
        uuid createdBy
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
| Trash marker (added to any trashed Family, Recipe, Person, Tradition, or Place) | same as the item | same as the item | `TRASH` | `<purgeAfter ISO date>#<fid>#<type>#<id>` |

**Trash index:** when an item is deleted, the app sets `deletedAt` and `purgeAfter` on it and fills in the two GSI1 attributes above. When it is restored, those attributes are removed. The purge job queries `GSI1PK = TRASH` for sort keys up to today's date. All trashed items share one index partition, which is fine at this scale (a handful of items at a time).

**Normal reads skip trashed items.** The book query (pattern 3) filters out anything with a `deletedAt`. The trash screen reads only the trashed items, and shows a member only the ones they added (`createdBy`).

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
| 11 | Find expired trash for the purge job | GSI1 `TRASH`, sort key less than or equal to today's date |
| 12 | Show a family's trash | Query `FAMILY#<fid>` and keep items with `deletedAt`; members see only their own (`createdBy`), managers see all |
| 13 | Preview what a leaving user added (kept vs deleted) | Query `FAMILY#<fid>`; split the user's items (`createdBy = <uid>`) into "used by others" (referenced by items someone else added, repeated until nothing changes) and "not used" |
| 14 | Transfer, or keep-and-trash, everything a user added | Same query, then batched updates (`createdBy` rewritten, or trash markers added to the unused items). Idempotent, so it can be re-run if interrupted. |
| 15 | Show a manager their trashed families | Pattern 1 for the families I belong to, then GetItem on each `FAMILY#<fid>` / `META`, keeping those with `deletedAt` where my role is manager |
| 16 | Claim an existing person profile when joining | TransactWrite: set `userId` on the Person with the condition "no `userId` and not trashed", and set `personId` on my Membership. Fails with a conflict if someone else got there first. |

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
  - expire old (non-current) versions after 30 days, which covers images that were replaced by mistake
- Versioning is enabled, so images that are overwritten by mistake can be recovered. The purge job (4.10) deletes every version of an image when its item is permanently removed.

## 6. API surface (v1)

All routes are under `/v1`. All routes need a Cognito JWT except those marked **public**. Every request and response body is validated with Zod schemas from `packages/shared`.

In the Auth column, **member** means any app user in the family (managers included). **manager** means a user with the manager role. **creator or manager** means the user recorded as `createdBy` on the item, or any manager. **self or manager** means the user named in the path, or any manager.

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/me` | Get or create the current user | JWT |
| PATCH | `/me` | Update display name | JWT |
| GET | `/families` | My families. Managers also get families they deleted in the last 30 days, flagged as deleted. | JWT |
| POST | `/families` | Create a family (caller becomes manager) | JWT |
| GET | `/families/{fid}` | Family metadata, app users with roles | member |
| GET | `/families/{fid}/book` | Everything in the family (recipes, people, traditions, places) | member |
| PATCH | `/families/{fid}` | Rename or change the cover | manager |
| PATCH | `/families/{fid}/members/{uid}` | Promote to manager or demote to member (`{ role }`) | manager |
| GET | `/families/{fid}/members/{uid}/additions` | What a user added: counts of items that would be kept (used by others) and items that would be deleted, grouped by type | self or manager |
| DELETE | `/families/{fid}/members/{uid}?additions=transfer&transferTo={uid2}` | Leave (when `uid` is yourself) or remove a user. Everything they added is re-attributed to `uid2`. | self or manager |
| DELETE | `/families/{fid}/members/me?additions=delete&keepWith={managerUid}` | Leave and take your additions with you. Items others use are kept and handed to `keepWith` (must be a manager); the rest is trashed. Only allowed for yourself; any attempt to use `additions=delete` on another user is rejected (403). | self |
| PUT | `/families/{fid}/members/me/profile` | After joining, link to an existing person profile (`{ personId }`) or create a new one (`{ create: { name } }`). Conflict (409) if the profile is already linked. | member |
| DELETE | `/families/{fid}/people/{id}/link` | Unlink a person profile from an app user (for example a wrong claim) | manager |
| DELETE | `/families/{fid}` | Move the family to the trash | manager |
| POST | `/families/{fid}/restore` | Restore a trashed family (within 30 days) | manager |
| POST | `/families/{fid}/invites` | Create an invite code | manager |
| POST | `/invites/{code}/start` | Begin joining: checks the invite, and creates the sign-in account for the given email if it does not exist yet (`{ email }`). Does not send an email itself; the code email comes from the sign-in step. Always returns the same response whether or not the account existed. | **public**, rate limited |
| POST | `/invites/{code}/accept` | Join a family as a member (the next step is `PUT .../members/me/profile`) | JWT |
| POST / PATCH | `/families/{fid}/recipes[/{id}]` | Create or update a recipe | member |
| POST / PATCH | `/families/{fid}/people[/{id}]` | Create or update a person | member |
| POST / PATCH | `/families/{fid}/traditions[/{id}]` | Create or update a tradition | member |
| POST / PATCH | `/families/{fid}/places[/{id}]` | Create or update a place | member |
| DELETE | `/families/{fid}/{recipes\|people\|traditions\|places}/{id}` | Move an item to the trash. A person linked to an active app user is rejected (409). | creator or manager |
| GET | `/families/{fid}/trash` | List trashed items (members see their own, managers see all) | member |
| POST | `/families/{fid}/trash/{type}/{id}/restore` | Restore a trashed item | creator or manager |
| DELETE | `/families/{fid}/trash/{type}/{id}` | Delete a trashed item permanently now | creator or manager |
| POST | `/families/{fid}/media` | Get a presigned PUT URL for a photo | member |
| GET | `/families/{fid}/media/{id}/url` | Get a presigned GET URL | member |
| POST | `/families/{fid}/scans` | Start a scan; returns presigned PUT URLs | member |
| GET | `/families/{fid}/scans/{id}` | Scan status and draft | member |
| POST | `/families/{fid}/scans/{id}/retry` | Retry the scan (optionally with `model: "sonnet"`) | member |
| POST | `/families/{fid}/recipes/{id}/shares` | Create a share link | member |
| DELETE | `/families/{fid}/shares/{token}` | Revoke a share link | creator or manager |
| GET | `/v1/share/{token}` (called by the web app's share page) | Read the shared recipe | **public** |
| GET | `/s/{token}` (not under `/v1`) | HTML page with Open Graph tags that forwards to the web app's share page, so links preview properly in messaging apps | **public** |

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
- The public share routes (`/v1/share/{token}` and `/s/{token}`) are limited to 5 requests/s.
- The public `POST /v1/invites/{code}/start` route is limited to 1 request/s, and returns the same response for valid and unknown emails.

## 7. Technology stack

| Layer | Choice | Notes |
|---|---|---|
| Web app | Vite + React + TypeScript, TanStack Router, TanStack Query | A static single-page app. TanStack Query handles caching and polling scan status. |
| Styling | Tailwind CSS v4 | Theme tokens (`@theme`) for paper, ink, and leather colors, and textures. Needs Safari 16.4 or newer. |
| Installable web app | Web app manifest and icons only (`vite-plugin-pwa` or a hand-written manifest) | No service worker and no offline mode in the MVP. |
| Photo capture | Standard file input (`accept="image/*"`) | No live camera API. |
| Crop and resize | A small crop component (to be chosen in Phase 0) and canvas for resizing | Output: JPEG, about 2000 px long edge. |
| Map | Leaflet (through `react-leaflet`) with a free tile provider | Provider chosen in Phase 0. |
| Place search | OpenStreetMap Nominatim, called from the browser only when the user taps Search; result stored on the place | Re-check usage rules in Phase 0. |
| Shared contracts | Zod schemas and inferred TypeScript types in `packages/shared` | Single source of truth for the app and the Lambdas |
| Auth | Cognito User Pool (Essentials plan), email one-time code (`USER_AUTH` flow with `EMAIL_OTP`), self-sign-up off | 10,000 free monthly active users. Requires Amazon SES for the emails, with the account out of the SES sandbox. |
| Auth in the browser | `aws-amplify` auth module (v6) with an in-page sign-in form | Amplify's auth module supports the email code flow. The alternative is calling Cognito directly with the AWS SDK. Decide in the Phase 0 sign-in test. |
| Email | Amazon SES with a verified **domain identity** (Easy DKIM signing, custom MAIL FROM `bounce.<domain>`, DMARC record starting at `p=none`) | Per-email cost is tiny. The default Cognito email sender is limited to 50 emails a day per account and cannot send sign-in codes, so SES is required. |
| Domain and DNS | Your domain, with DNS hosted in Route 53 (recommended), a CloudFront alias record, and ACM certificate in `us-east-1` | See the DNS options below. |
| API | API Gateway HTTP API with a JWT authorizer | Behind CloudFront on the same domain (`/v1/*`, `/s/*`). |
| Compute | Lambda, Node.js 22, arm64, TypeScript bundled with esbuild | Powertools for AWS Lambda (TypeScript) for logs, metrics, and tracing |
| AI / OCR | Bedrock Claude Haiku 5.5 via the US inference profile (`us.anthropic.claude-haiku-5-5`), Sonnet 5.5 for retries | Costs roughly $0.001–0.02 per scan. The Lambda role needs `bedrock:InvokeModel` on the profile and on the underlying models in each destination region. |
| Database | DynamoDB on-demand, single table, PITR (point-in-time recovery) | |
| File storage | S3 (private, versioned) with presigned URLs; CORS rule on the media bucket for browser uploads (allow the site's origin, `PUT`, and the `Content-Type` header) | |
| Scheduled jobs | EventBridge Scheduler triggering the daily purge Lambda | Free at this volume |
| Web hosting | S3 (private) behind CloudFront, with a function or error rule that serves `index.html` for app routes, and a response-headers policy for security headers | Either CloudFront's free flat-rate plan or the standard always-free allowance covers this app. Confirm in Phase 1. |
| Infrastructure as code | AWS CDK v2 (TypeScript) | |
| Monorepo | pnpm workspaces | |
| Quality | TypeScript strict mode, ESLint, Prettier, Vitest | |
| Cost guardrails | AWS Budgets alerts at $5 and $20 per month, per-family daily scan limit | |

### Web app framework: options considered

| Option | Verdict |
|---|---|
| **Vite + React + TanStack** (chosen) | Plain static output that drops straight onto S3 and CloudFront. Shares Zod types with the Lambdas. Mature tooling. |
| Next.js static export | Works, but brings server-rendering concepts the app does not use. More to learn for no benefit here. |
| SvelteKit (static adapter) | Fine technically. Smaller ecosystem, and one more thing to learn. Zod types still share. |
| Expo web (React Native for Web) | Reuses the earlier plan, but adds a React Native layer and styling friction for a browser-first interface. Only attractive if a native app returns (see Deferred). |

### DNS and registrar: options

| Option | Pros | Cons |
|---|---|---|
| **Register the domain and host DNS in Route 53** (recommended) | One place for everything. CDK can create the certificate validation records, the CloudFront alias, and the SES records for you, which suits the "learn AWS and CDK" goal. SES can publish its records automatically. | The hosted zone costs $0.50 per month (about $6 per year) on top of the registration. |
| Register elsewhere, keep DNS there (for example a registrar with free DNS) | No hosted-zone fee, and some registrars charge less for the domain. | The certificate validation, CloudFront, and SES records must be added by hand, and the CDK setup is less automatic. Changes are easy to get wrong. |
| Register elsewhere, but move DNS to Route 53 | Keeps the registrar's price and still lets CDK manage DNS | Pay the hosted-zone fee; one extra step to point the registrar at Route 53's name servers |

### Expected costs

| Item | Cost |
|---|---|
| Cognito, Lambda, API Gateway, DynamoDB, S3, CloudFront, EventBridge | about $0–2 per month |
| Bedrock (about 100 scans per month in the initial burst) | under $1–2 per month |
| Amazon SES (sign-in code emails) | pennies per month |
| Domain registration | about $13–15 per year (varies by ending, for example `.com`) |
| Route 53 hosted zone (if used) | $0.50 per month |
| ~~Apple Developer Program~~ | **Not needed for the web app** ($99/yr saved) |

AWS accounts created after July 15, 2025 get up to $200 in credits and an "always free" allowance. Confirm which plan your account is on.

## 8. Repository structure

```text
radici-app/
├── AGENTS/
│   └── PLAN_V1.md            # this document
├── apps/
│   └── web/                  # Vite + React web app: mobile-first, installable, hosted on S3 + CloudFront
├── packages/
│   └── shared/               # Zod schemas, types, API contracts, constants
├── services/
│   └── api/                  # Lambda handlers: API monolambda, scan processor, purge job, share-page HTML
├── infra/                    # AWS CDK app (TypeScript)
├── spikes/
│   ├── ocr-eval/             # Phase 0 throwaway: Bedrock vs. real family cards
│   └── web-checks/           # Phase 0 throwaway: iPhone capture/crop, email-code sign-in, SES delivery
├── docs/
│   └── design/               # Visual references, palette, typography decisions
└── README.md
```

### Dependency rules

```mermaid
graph TD
    web[apps/web] --> shared[packages/shared]
    api[services/api] --> shared
    infra --> api
    infra -. "uploads build output" .-> web
```

In plain English:
- `apps/web` and `services/api` both depend on `packages/shared`.
- `infra` depends on `services/api`, because it bundles the Lambda code.
- `infra` also uploads the built (static) files from `apps/web` to the site bucket. It uses the build output only, not the source code.
- `packages/shared` depends on nothing inside the repo.
- `apps/web` must never import from `services/api` or `infra`.

## 9. Deferred, with triggers

| Deferred item | Trigger to add it |
|---|---|
| Family tree and relationships | MVP is used by at least 2 families and people ask for it |
| People shared across families (`canonicalPersonId`) | The same person is duplicated in 3 or more families, or edits drifting apart between copies becomes a real complaint |
| Separate link items or extra indexes in DynamoDB | A family has more than about 2,000 items, or loading the book takes more than 1 second |
| Splitting the API monolambda | Cold starts above about 1.5 s are noticeable, or routes need different IAM permissions or memory |
| Passkeys (sign in with Face ID or a fingerprint) | Relatives find email codes tiresome. A domain now exists, which passkeys need. |
| Native iOS app (the earlier Expo / React Native plan) | The Home Screen web app's limits hurt real use, for example the camera or storage behaving badly, or the family wants an App Store presence. The shared types, API, and backend carry over unchanged. |
| Web push notifications | A real need, for example a reminder before a family tradition. Requires the Home Screen web app on iPhone. |
| Automatic card edge detection in the browser | The manual crop is a real annoyance in testing |
| Offline reading cache (service worker) | Complaints about poor kitchen connectivity |
| Audio stories | MVP is stable and families ask to record elders |
| Translation or unit modernization | Recipes in other languages are scanned |
| Printed cookbook or PDF export | A request, e.g., a holiday gift |
| Paid tiers and visibility rules | A decision to open the app beyond the family |
| Separate `dev` AWS stage | A second contributor joins, or a bad deploy hits the family |
| Error tracking (Sentry) | More than about 25 users, or bugs that can't be reproduced from CloudWatch logs |
| Data export (full family backup as files) | A family asks to take their data out, or before opening the app beyond family |
| Moving leave/transfer processing to a background worker | A family has more than about 1,000 items, or leaving takes more than about 10 seconds |
| Manager removal that deletes a user's content | A real need arises, for example removing a bad actor's content in bulk (managers can already delete items one at a time) |
| Invites tied to a specific person profile ("invite for Aunt Maria") | People claim the wrong profile more than once |
| Own photographed paper textures replacing CC0 | The core app works and the look needs more character |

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
    P4 --> P8[8 Sharing + Link Previews]
    P5 --> P9[9 Family Beta]
    P6 --> P9
    P7 --> P9
    P8 --> P9
```

Arrows point from a phase to the phases that depend on it. Phases 5–8 can be built in parallel once Phase 4 is done.

| Phase | Goal | Deliverables | Done when |
|---|---|---|---|
| **0. Spikes** | Remove the biggest unknowns first | See the Phase 0 checklist below. | See the go/no-go list below |
| **1. Foundations** | A skeleton that deploys end to end | AWS account and budget alerts, domain registered and DNS set up, pnpm monorepo, CDK bootstrap (`us-east-2`, plus the small `us-east-1` certificate stack), a stack with the static site on S3 + CloudFront at your domain (with `/v1/*` forwarded to an API that answers a health check), security headers, SES domain identity verified and out of the sandbox, CI (typecheck, lint, test) | `cdk deploy` creates the stack; the empty web app loads on an iPhone at your domain and a health call works through CloudFront; CI is green |
| **2. Auth and families** | Family members can get in | Cognito (email one-time code, self-sign-up off), the in-page sign-in form, `/invites/{code}/start`, `/me`, create family, invites, join with "is one of these you?" profile claiming, roles (member/manager, promote/demote, unlink a profile), leave with transfer or take-with-me (keeping what others use), manager removal (transfer only), membership checks, family switcher | Two real users join the same family through an invite, one by claiming an existing profile; one leaves with "transfer" and everything stays; another leaves with "take with me" and only unused items land in the trash while items others use stay with a manager |
| **3. Design system** | The cookbook look, built once | Tailwind theme tokens, fonts, CC0 textures behind tokens, paper, scrap, and cover components, accessibility check | Components look right on an iPhone in Safari and as a Home Screen app, and on a desktop browser, and remain readable at larger text sizes |
| **4. Recipes and photos** | The core value without scanning | Create and edit recipes; photo upload through presigned URLs; list and search; delete by creator or manager, trash, restore, and the purge job | A family enters 5 recipes by hand with photos; a deleted recipe can be restored, and an expired one is purged with its images |
| **5. Scanning** | The headline feature | Photo input, crop and rotate, resize, presigned uploads, scan Lambda and Bedrock, polling, review screen, scan limit | 10 real cards scanned from an iPhone and saved with only minor edits |
| **6. People, places, and map** | Legacy profiles | Person profiles, place search and pins, Leaflet map | Nana's profile links her recipes and Youngstown on the map, on a phone and a desktop |
| **7. Traditions** | Food in context | Tradition pages linking recipes and people | "Seven Fishes" chapter exists with its recipes |
| **8. Sharing and link previews** | Reach beyond the family | Share tokens, public share page, the `/s/{token}` HTML route with Open Graph tags | A non-user opens a shared recipe in a browser, and the link shows a title preview when pasted into iMessage |
| **9. Family beta** | Real use | Send the web address to the family, a short "how to add to Home Screen" guide, feedback loop, backup restore drill | The family uses it through one holiday season |

### Phase 0 checklist

**Accounts and lead time (start these on day one)**

- [ ] Personal AWS account (not a work account), with Budgets alerts at $5 and $20 and a CLI profile set to `us-east-2`. Check whether it is on the free plan or the paid plan.
- [ ] Bedrock test call to Haiku 5.5 through the US inference profile from `us-east-2`. The first call subscribes the account to the Anthropic model through the Marketplace, which needs a payment method and can take up to about 15 minutes. If the Haiku 4.5 fallback is used, the Anthropic use-case form is also required.
- [ ] **Domain:** choose a name and register it (about $13–15 a year), and decide the DNS option (Route 53 is recommended, see Section 7). Pick the web address too, for example the root domain or a subdomain such as `recipes.<yourdomain>`. DNS changes can take time to spread, so start early.
- [ ] **Amazon SES:** verify your **domain** in `us-east-2` (three Easy DKIM records, a `bounce.` MAIL FROM subdomain with its MX and SPF records, and a DMARC record starting at `p=none`; with Route 53, SES can publish most of these for you). Then **request production access to leave the SES sandbox**. In the sandbox, SES only sends to addresses you have verified one by one, which would block relatives. The request is a short form and can take about a day.
- [ ] Add `spikes/ocr-eval` image and results folders to `.gitignore` **before** adding any family images.
- [ ] A recent iPhone running iOS 16.4 or later (the minimum for the styling system), plus a second device (another phone or a computer) for testing.

**Scanning evaluation (`spikes/ocr-eval`)**

- [ ] 15–20 real family cards, photographed **through Safari's photo input on an iPhone** (the same capture path the app will use), not with a separate scanning app.
- [ ] A hand-typed answer key for at least 8–10 of them.
- [ ] A variety of cards: printed and handwritten, clean and faded, ink bleed-through, stains, two-sided, Italian terms, fractions, margin notes, index cards and notebook pages.
- [ ] Each photo tested uncropped, and cropped, to see what the manual crop step is worth.
- [ ] The same cards tested at original size, about 2000 px, and about 1500 px, to see what resizing costs in accuracy.
- [ ] Models: Haiku 5.5 and Sonnet 5.5.
- [ ] Metrics: word and character error rate, **invented content** (words or numbers in the output that are not in the answer key), how often `[?]` is used, valid JSON rate, time, tokens, and cost per card.
- [ ] Prompt v1 with the transcribe-only rules from 4.3, checked for whether it ever "improves" a recipe (fixes spelling, adds a missing step, converts a unit).
- [ ] Check whether temperature 0 and forced tool-schema output work with these models.
- [ ] Pass bar, agreed **before** running: no invented ingredients, quantities, or steps in spot checks, and a low word error rate on legible cards. Exact numbers to be set before the first run.

**Sign-in and browser checks (`spikes/web-checks`)**

- [ ] A throwaway page on a Cognito user pool (Essentials plan, self-sign-up off, `ALLOW_USER_AUTH` enabled, email one-time code enabled, SES as the email sender).
- [ ] Sign in with an email code on an iPhone in Safari **and** as a Home Screen web app, using the `aws-amplify` auth module. If it does not work, try calling Cognito directly with the AWS SDK.
- [ ] Check that a new account made with `AdminCreateUser` (email marked verified, no email sent) can sign in with a code.
- [ ] Check that the session survives closing the app and a few days of non-use, in both Safari and the Home Screen app, and set the refresh token lifetime (about 180 days).
- [ ] **Email delivery test:** send codes from your domain to Gmail, iCloud, and Outlook addresses. Note whether they land in the inbox or spam, how long they take, and whether the sender looks trustworthy. Check that the message headers show DKIM and SPF passing. If codes still land in spam, fix it here before building anything on top (for example a tighter From name and subject, or a warm-up period).
- [ ] **Photo input test:** on an iPhone, in Safari and as a Home Screen app, check that the "Take Photo / Photo Library" chooser appears, that a photo can be cropped and rotated, resized to about 2000 px on a canvas, and uploaded to S3 with a presigned URL (including the S3 CORS rule). Note any rotation or memory problems with large photos.
- [ ] **Map and place search test:** a Leaflet map with the chosen tile provider, and a Nominatim search triggered by a button. Re-read the usage rules of both.
- [ ] **Home Screen test:** confirm what happens to storage and sign-in when the web app is installed, and write the short "add to Home Screen" instructions for the family.

**Design**

- [ ] Mockups of 3 screens, designed for a phone first: the bookshelf of families, a recipe page next to its scan, and a person profile.
- [ ] Shortlist of fonts, and 3–5 CC0 textures with licenses recorded in `docs/design/`.
- [ ] A legibility check, ideally with an older relative.

**Go / no-go at the end of Phase 0**

- The scan accuracy bar is met, or a fallback is chosen (a different model, or typed entry with the image alongside).
- Email-code sign-in works on a real iPhone, in Safari and as a Home Screen app, and the codes reliably reach the inbox from your domain.
- Taking, cropping, and uploading a photo works on a real iPhone.
- The visual direction is agreed.
- The domain is registered, DNS is set up, and the SES domain is verified and out of the sandbox.

## 11. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| The AI misreads faded cursive or "invents" words | Medium | High (a family recipe is changed) | Keep the original image, flag unreadable words with `[?]`, require review before saving, offer a Sonnet retry, and validate in the Phase 0 spike |
| Haiku 5.5 not available through the US inference profile | Low | Low | Fall back to Sonnet 5.5, Haiku 4.5 (needs the Anthropic use-case form), or Nova. Check IAM covers all destination regions. |
| Sign-in code emails are slow, blocked, or land in spam | Medium | High (nobody can sign in) | Send from your own domain with Easy DKIM, a custom bounce domain, and a DMARC record, leave the SES sandbox, and test inbox placement in Phase 0. A fallback is to add Sign in with Google later. |
| The Home Screen web app on iPhone behaves badly (separate storage and sign-in from Safari, storage cleared, camera permission quirks) | Medium | Medium | Use a plain photo file input rather than the live camera, store nothing important on the device, make sign-in persistent, test both Safari and Home Screen modes in Phase 0, and tell relatives about the separate sign-in. The deferred option is a native app that reuses the same API. |
| The browser photo workflow is clumsy (crop, large photos, rotation) | Medium | Medium | Resize in a canvas, bake in the rotation, test with real family photos in Phase 0, and let the AI model handle slight skew. Automatic edge detection is a deferred option. |
| Sign-in tokens are stored in the browser, so a script injection could steal them | Low | Medium | A strict content security policy, no third-party scripts, and short access-token lifetimes. Tokens are never put in URLs. |
| The public invite-start route is abused to create accounts or probe emails | Low | Low–Medium | The same response for known and unknown emails, a 1 request per second limit, single-use invite codes that expire in 7 days, and Budgets alerts. |
| Link previews do not work for shared recipes | Low | Low | Dedicated `/s/{token}` HTML route with Open Graph tags, tested in Phase 8 against iMessage and WhatsApp. Previews are nice to have, not essential. |
| Aged textures hurt readability for older relatives | Medium | Medium | Accessibility check in Phase 3, text sized in `rem` so it follows text-size settings, subtle textures |
| Accidental or mistaken deletion of irreplaceable content | Low | High | Delete limited to the item's creator or a manager, 30-day trash with restore, DynamoDB point-in-time recovery (35 days), S3 versioning for replaced images, and a restore drill in Phase 9 |
| Someone leaves and takes shared family content with them | Medium | High (the leaver may have added most of the family's recipes) | Anything other members still use is always kept and handed to a manager. The leave screen shows the kept and deleted counts, deleted items sit in the trash for 30 days, managers can restore them, and managers can never delete content by removing a user. |
| A user claims the wrong person profile when joining | Low–Medium | Medium | Claiming is conditional (one user per profile), only unlinked profiles are listed, and a manager can unlink a profile. Invites tied to a profile are a deferred option. |
| The model quietly "improves" a recipe while transcribing | Medium | High | Transcribe-only prompt, a verbatim `rawTranscription` kept next to the editable fields, mandatory review, and an invented-content metric in the Phase 0 spike |
| The purge job deletes the wrong thing | Low | High | 30-day delay, deleting only items already in the trash, unit tests on the purge logic, and a dry-run mode for the first runs |
| Runaway Bedrock or AWS costs | Low | Medium | Scan limit, API throttling, Budgets alerts |

## 12. Open questions

Resolved questions are listed under "Decisions locked" at the top. These remain:

1. **Fonts.** Kept open. Which serif and handwriting fonts? To be shortlisted in Phase 0 and settled in Phase 3.
2. **Domain name and where it points.** You are buying a domain, but the name is not chosen yet. Two small decisions remain: the name itself, and whether the web app lives at the root (`<domain>`) or a subdomain such as `recipes.<domain>`. Both are needed before the SES and CloudFront setup in Phase 1.
3. **Registrar and DNS.** The plan recommends registering the domain and hosting DNS in Route 53 so CDK can manage the certificate, CloudFront, and SES records, at a cost of $0.50 per month for the hosted zone. If you would rather register it elsewhere to save money, the plan describes the trade-off in Section 7.
