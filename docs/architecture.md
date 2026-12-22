# Architecture

## The big picture

```mermaid
flowchart LR
  subgraph Clients
    APP["iPhone / Android app<br/>Expo SDK 58 · apps/mobile"]
    BROWSER["Browser"]
  end

  subgraph Website["Website · apps/web · :3001"]
    PAGES["Next.js pages<br/>Tailwind 4"]
    SESSION["/session/* login<br/>(httpOnly cookie)"]
    PROXY["proxy.ts<br/>blocks cross-site changes"]
  end

  subgraph API["API · apps/api · :3000"]
    ROUTES["/api/* routes"]
    SERVICES["services<br/>(all business rules)"]
    DRIVERS["drivers<br/>email · push · photos"]
  end

  DB[("PostgreSQL 17<br/>28 tables")]
  SHARED["packages/shared<br/>types + rules"]

  APP -- "HTTPS + Bearer token" --> ROUTES
  BROWSER --> PAGES
  BROWSER --> SESSION
  PAGES -- "/api/* forwarded<br/>with login cookie" --> ROUTES
  SESSION --> ROUTES
  ROUTES --> SERVICES --> DB
  SERVICES --> DRIVERS
  SHARED -.-> APP
  SHARED -.-> PAGES
  SHARED -.-> ROUTES
```

**Key ideas**

1. **One API, one set of rules.** All data and every permission check live in `apps/api`. The app and the
   website are screens only; they call the same `/api/...` routes. A rule changed in the API applies everywhere.
2. **Shared code.** `packages/shared` holds the API reply types and the rules the screens also need
   (input limits, under-18 age check, YouTube links, practice hours), so app, website and server can't disagree.
3. **Swappable drivers.** Email, push alerts and photo storage are behind one file each. Today they run in
   test mode (email printed in the terminal, push recorded, photos on disk); Phase D switches them to
   real services by changing env variables (see [phase-d-checklist.md](phase-d-checklist.md)).

## Repository layout

```
BaskyClub-server/
├── apps/
│   ├── api/                 backend
│   │   ├── prisma/          schema.prisma (28 tables), migrations, phase1_extras.sql, seed + test accounts
│   │   ├── src/app/api/     route files: one folder per area (posts, clubs, auth, admin…)
│   │   ├── src/server/      auth/, permissions.ts, services/, lib/ (drivers, rate limit, csv, paging)
│   │   └── tests/           176 tests that log in as every role
│   ├── web/                 website
│   │   └── src/             app/ (pages), components/, lib/ (api, store, session), proxy.ts
│   └── mobile/              Expo app
│       └── src/             app/ (screens, Expo Router), components/, data/ (API calls), lib/, theme/
├── packages/shared/         wire.ts (types), rules.ts, dates.ts, youtube.ts, practice.ts
├── docs/                    these docs
├── turbo.json, pnpm-workspace.yaml
└── .github/workflows/ci.yml
```

## Inside the API

```mermaid
flowchart TD
  R["route.ts<br/>read + check input (Zod)"] --> V["auth/viewer.ts<br/>who is calling?<br/>(Bearer token or basky_token cookie)"]
  V --> P["permissions.ts<br/>what may they do?<br/>platform · club · association role"]
  P --> S["services/*.service.ts<br/>the rules for one area"]
  S --> D["db.ts → Prisma → PostgreSQL"]
  S --> L["lib/: mailer · push · storage<br/>rate-limit · csv · cursor"]
  S --> H["logChange()<br/>change history"]
  D --> J["JSON reply<br/>(types from packages/shared)"]
```

- Powers are read fresh on every request from dated rows (a role is current while its end date is empty), so
  ending a role takes effect immediately and old roles stay as history.
- Some rules live in the database itself (`prisma/phase1_extras.sql`): one open membership per person per club,
  one owner per club, like and comment counters.
- Services: auth, profiles, posts, engagement (likes, comments, shares), moderation, clubs, memberships,
  club-roles, courts, places, organizations (associations), affiliations, announcements, follows, badges,
  devices (push), uploads, imports (CSV), admin.

## Login

### App

```mermaid
sequenceDiagram
  participant A as App
  participant API
  A->>API: POST /api/auth/login (email or phone, password)
  API-->>A: token + user
  A->>A: keep token on the phone
  A->>API: GET /api/... with Authorization: Bearer token
  API-->>A: data
  A->>API: POST /api/devices (push token, after login)
```

### Website

```mermaid
sequenceDiagram
  participant B as Browser
  participant W as Website
  participant API
  B->>W: POST /session/login
  W->>API: POST /api/auth/login
  API-->>W: token + user
  W-->>B: Set-Cookie basky_token (httpOnly) + basky_in marker, user (no token)
  B->>W: GET /api/feed (cookie sent automatically)
  W->>API: forwarded with the cookie
  API-->>B: data
```

- Page JavaScript can never read the token (httpOnly). Cookie is SameSite=Lax, Secure on https, 30 days.
- `proxy.ts` refuses POST / PATCH / PUT / DELETE that do not come from the site itself.
- If the login expires, the `basky_in` marker tells the page to clear it instead of failing every request.

## Main flows

### Sign up (with under-18)

```mermaid
flowchart TD
  S["Sign up: name, email, phone, date of birth, password"] --> AGE{"18 or older?"}
  AGE -- yes --> ACTIVE["Account active"]
  AGE -- no --> PARENT["Parent name + email required"]
  PARENT --> LIMITED["Account limited (browse only)"]
  LIMITED --> MAIL["Email to parent with a link"]
  MAIL --> CONFIRM["Parent opens /parent-consent and confirms"]
  CONFIRM --> ACTIVE
```

### Forgot password

User enters their email → the API always gives the same answer (so nobody can check which emails exist) and,
if the account exists, emails a one-time link → `/reset-password?token=…` → new password.
Limited to 3 emails an hour per address and 20 requests an hour per network.

### Posting

```mermaid
flowchart TD
  N["New post: text, photos, YouTube link, visibility"] --> CAN{"Allowed to post?<br/>current/past club member,<br/>staff, association team"}
  CAN -- no --> ERR["Refused"]
  CAN -- yes --> PH["Photos uploaded first → links"]
  PH --> LIVE["Post saved and published"]
  LIVE --> FEED["Shows in feeds by visibility:<br/>public · members only · club page only"]
```

Photos: the app or website sends each photo to `/api/uploads` first (the file's first bytes are checked, so a
renamed file can't pretend to be a photo), gets a link back, and puts the link in the post.

### Moderation

```mermaid
flowchart LR
  REP["Someone reports a post or comment"] --> Q["Review queue (moderators)"]
  Q -- approve --> PUB["Published / kept"]
  Q -- hide --> HID["Hidden: only the author sees it<br/>(can be approved later)"]
  Q -- remove --> REM["Removed for everyone (final)"]
  HID -- approve --> PUB
  HID -- remove --> REM
```

Every decision is logged. Several reports about the same item are decided together.

### Clubs

```mermaid
flowchart TD
  REG["Member registers a club"] --> PEND["Club pending"]
  PEND -- "Basky team approves" --> APPR["Club approved and visible"]
  PEND -- "Basky team suspends" --> SUSP["Suspended"]
  APPR --> JOIN["Someone asks to join → pending"]
  JOIN -- "owner/admin accepts" --> MEM["Active member (can post)"]
  JOIN -- rejects --> REJ["Rejected"]
  MEM --> LEFT["Leaves or is removed → history kept,<br/>past member can still post personally"]
```

### Announcements and alerts

```mermaid
flowchart TD
  SEND["Association team / club staff / Basky team sends an announcement"] --> AUD["Chooses audience<br/>(allowed audiences depend on the sender)"]
  AUD --> INBOX["Alerts inbox (bell) of everyone in the audience"]
  AUD --> PUSH["Push alert on phones (Phase D: real push)"]
  AUD -- "also show in feed" --> CARD["Pinned Official card in the feed"]
  REPLY["Someone replies to your comment"] --> INBOX
```

The inbox is worked out when it is opened (no copy per person), so someone who joins a club later still
sees that club's recent announcements.

### CSV upload (office bearers, Media / Legacy)

Basky team downloads the template → fills it → uploads with **Check** (dry run: a report per row) → fixes
mistakes → **Import**. Nothing is saved unless every row is fine, and rows already on the page are refused, so
uploading the same file twice can't make copies.

## Tooling

| Tool | Used for |
|---|---|
| pnpm 11 workspaces | One install for all apps; `@baskyclub/shared` linked into each |
| Turborepo | `pnpm dev`, `build`, `typecheck`, `test` across apps, with caching |
| Prisma 5.22 | Database schema, migrations, queries |
| Zod 4 | Checking every input in the API |
| Next.js 16 | API routes (apps/api) and website pages (apps/web) |
| Expo SDK 58 + Expo Router | The app |
| GitHub Actions | CI on every push: typecheck, API tests on a throwaway Postgres 17, shared tests, builds, Android bundle |

## Known limits (today)

- Rate limiting and upload counts are kept in server memory: fine for one server, needs Redis for several.
- Website map shows one place at a time (OpenStreetMap embed, no map library).
- Hidden comments still count in the comment total; reply-to-reply alerts reach only the thread starter.
- The app keeps its login token in normal storage; secure storage is a Phase D task.
