<h1 align="center">WearWise</h1>

<p align="center"><strong>Swipe into your next wardrobe find.</strong></p>

<p align="center">
  A student-built second-hand clothing marketplace combining swipe discovery,<br>
  social wardrobes, and image classification to help clothes find their next owner.
</p>

<p align="center">
  <strong>🏆 3rd Place — AI Hackathon Cluj 2026</strong><br>
  <strong>🚀 Selected for the Innovation Labs 2026 Accelerator Phase</strong>
</p>

<p align="center">
  Created collaboratively at AI Hackathon Cluj 2026, WearWise grew from a hackathon concept<br>
  into an accelerator-selected project. This repository is a personal portfolio copy of that team project.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Expo-54-000020?logo=expo&amp;logoColor=white" alt="Expo SDK 54">
  <img src="https://img.shields.io/badge/React_Native-0.81-61DAFB?logo=react&amp;logoColor=black" alt="React Native 0.81">
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&amp;logoColor=white" alt="TypeScript 5.9">
  <img src="https://img.shields.io/badge/Node.js-24-5FA04E?logo=nodedotjs&amp;logoColor=white" alt="Node.js 24">
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&amp;logoColor=white" alt="PostgreSQL 16">
  <img src="https://img.shields.io/badge/FastAPI-Python_3.12-009688?logo=fastapi&amp;logoColor=white" alt="FastAPI with Python 3.12">
  <img src="https://img.shields.io/badge/PyTorch-2.10-EE4C2C?logo=pytorch&amp;logoColor=white" alt="PyTorch 2.10">
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&amp;logoColor=white" alt="Docker Compose">
</p>

> **Current scope:** an evolving team prototype with a mobile-style interface. The checked-in Expo configuration targets **web only**; there are no supported native Android/iOS builds. Checkout records a purchase in the database but does not process payments or arrange delivery.

<p align="center">
  <a href="#application-showcase">Showcase</a> ·
  <a href="#about-wearwise">About</a> ·
  <a href="#features">Features</a> ·
  <a href="#technology-stack">Stack</a> ·
  <a href="#application-architecture">Architecture</a> ·
  <a href="#repository-structure">Structure</a> ·
  <a href="#installation--running-locally">Local setup</a> ·
  <a href="#current-project-status">Status</a> ·
  <a href="#team--attribution">Team</a>
</p>

## Application Showcase

### Discover, swipe, and collect

<table>
  <tr>
    <th align="center" width="33%">Discover</th>
    <th align="center" width="33%">Swipe</th>
    <th align="center" width="33%">Cart</th>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/WhatsApp%20Image%202026-11-28%20at%2014.33.32%20%281%29.jpeg" width="250" alt="Discover screen with a floral dress listing, price in RON, and search and filter controls"></td>
    <td align="center" valign="top"><img src="docs/screenshots/WhatsApp%20Image%202026-11-28%20at%2014.33.32.jpeg" width="250" alt="Clothing card being swiped right with a heart overlay"></td>
    <td align="center" valign="top"><img src="docs/screenshots/WhatsApp%20Image%202026-11-28%20at%2014.33.32%20%282%29.jpeg" width="250" alt="Shopping cart with two items, an order summary, and a place-order button"></td>
  </tr>
  <tr>
    <td align="center">Browse clothing cards and open item details.</td>
    <td align="center">Swipe right to add an item to the local cart.</td>
    <td align="center">Review selections and submit a prototype checkout.</td>
  </tr>
</table>

### Join the community and explore wardrobes

<table>
  <tr>
    <th align="center" width="50%">Create an account</th>
    <th align="center" width="50%">Seller profile</th>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/WhatsApp%20Image%202026-11-28%20at%2014.33.32%20%283%29.jpeg" width="250" alt="Registration form with name, email, password, phone number, and a map location selector"></td>
    <td align="center" valign="top"><img src="docs/screenshots/WhatsApp%20Image%202026-11-28%20at%2014.33.33.jpeg" width="250" alt="Demo Seller profile with follow controls, follower counts, and wardrobe item cards"></td>
  </tr>
  <tr>
    <td align="center">Register and choose a location on the map.</td>
    <td align="center">Explore a wardrobe, check reputation, and follow its owner.</td>
  </tr>
</table>

These five images are the existing repository screenshots. Their demo listings and counts may differ from a fresh installation. The cart's delivery text and the profile's Message button are presentation placeholders; payment, delivery, and messaging services are not implemented. The registration screenshot also shows older password guidance: the backend requires at least eight characters.

## About WearWise

WearWise explores a more visual way to buy and resell pre-owned clothing. People clearing out a wardrobe can photograph and list items; buyers can browse a swipe deck, inspect garments, and discover sellers through their wardrobes and social connections. The intended audience includes students and other people looking for affordable second-hand fashion or a way to keep clothing in circulation.

The project began as a collaborative student-team entry at **AI Hackathon Cluj 2026**, where it won **3rd Place**, and was subsequently **selected to advance into the Innovation Labs 2026 Accelerator Phase**. Those milestones describe the project's development journey; the repository remains a prototype with implemented marketplace flows and visible unfinished work.

The current implementation contains an Expo web client, an Express API, a PostgreSQL database, and a local Python inference service. It does not require Firebase, Supabase, a hosted LLM, or a commercial AI API key.

## Features

**Status key:** **Implemented** means the behavior is present in source, not that every path has been independently tested. **Partial** identifies integration gaps or restricted functionality. **Placeholder** identifies visible controls or demo presentation without a completed workflow. **Infrastructure only** identifies foundations that are not connected to an application feature.

### Accounts, profiles, and preferences

| Functionality | Status | Behavior and limits |
|---|---|---|
| Account registration | Implemented | Creates a profile and bcrypt password hash transactionally. Collects first/last name, email, phone, and a map selection; the registration request persists the city, but drops the selected coordinates and full address. Email and phone reuse are checked. |
| Email or phone sign-in | Implemented | Both identifiers are accepted by the backend; successful registration/sign-in returns an HS256 JWT. The backend accepts passwords of 8–72 characters at registration, while the UI still advertises a six-character minimum and requires a ten-digit phone number. |
| Session restoration and guarded navigation | Implemented | Stores the bearer token through AsyncStorage, verifies it with `/auth/me`, and redirects between authentication screens and the app. On a network failure, the layout keeps the cached profile; this is not full offline operation. |
| Logout | Implemented | Removes the local token and session. Tokens expire after seven days by default; there is no refresh-token or server-side revocation flow. |
| Own profile and wardrobe | Implemented | Shows account identity, city, sales/review/item counts, and a grid of listed, sold, and purchased items. Bought items expose a resale action. The profile endpoint includes contact fields only for its owner; see the separate listing-response privacy limitation below. |
| Avatar upload | Implemented | Selects/crops an image, uploads it to the API, and saves its URL through the owner-only profile update endpoint. |
| General profile editing | Partial | A backend PATCH endpoint and frontend hook update name, phone, city, and avatar. The visible Edit controls display “coming soon.” Address/country/coordinate fields accepted by validation are not persisted by the service. |
| Theme preference | Partial | Persists a dark-theme toggle and applies it to several marketplace/profile screens. Styling is not consistently applied across all screens. |
| Circular Rank | Implemented | A simple UI label based on sales count: Eco Explorer, or Eco Hero after more than ten sales. It is not an environmental-impact calculation. |
| Password recovery | Placeholder | The login screen has a Forgot your password control with no handler. No reset or email-verification service exists. |
| Purchase and sales history | Placeholder | Settings display a “coming soon” message. The wardrobe shows item state, but there is no dedicated order-history workflow. |

### Discovery and location

| Functionality | Status | Behavior and limits |
|---|---|---|
| Swipe discovery | Implemented | Displays active listings as stacked cards with photo, name, price in RON, and an optional distance. Right swipes add to the cart; left swipes record locally skipped items. A reload action refetches the deck. |
| Local persistence | Implemented | Zustand persists the cart, cached user/session state, radius, skipped item IDs, and theme through AsyncStorage's browser storage. Skips are local rather than a server-side preference model. |
| Listing search | Partial | Matches names and categories on the listings already fetched into the swipe deck. It is not a full-catalog server search. |
| Filters | Partial | Supports category, size, condition, and a Buy listing-mode selection. Choices include seven category groups and sizes XS–XXL; only `sell` mode is supported. Matching is exact, while listing forms and seed data use inconsistent category/condition values. |
| Sorting | Partial | Price ascending/descending is implemented locally. Closest requires usable coordinates. Newest uses a legacy `createdAt.seconds` shape rather than the API's serialized timestamp. The API itself returns listings newest first. |
| Explore pagination | Partial | The API returns cursor-based pages, defaulting to ten items. The swipe client reads only the first page and discards its cursor. Own-item exclusion happens after the database fetch, which can shorten a page. |
| Map location picker | Implemented | A web iframe loads Leaflet, displays OpenStreetMap tiles, supports panning and address search, reverse-geocodes the selection with Nominatim, and returns an address and coordinates to the form. |
| Nearby discovery and radius | Partial | A persisted 1–20 km slider and distance-calculation code exist. User coordinates are not stored, and the swipe filter does not apply a radius predicate; nearby filtering is not complete. Missing distances may appear as `0.0 km` in the cart. |
| Item details | Implemented | Provides a multi-image carousel, image count/dots, description, category, size, condition, price, seller navigation, review summary, and Add to Cart. Distance is shown only if supplied. |
| Favourites | Placeholder | The heart button on item details has no handler or saved-favourites backend. The swipe heart is feedback for adding an item to the cart. |

### Listing, purchase, and resale flows

| Functionality | Status | Behavior and limits |
|---|---|---|
| Create a listing | Implemented | Selects multiple existing images, validates them through the AI service, lets the seller review/edit name, description, category, size, and price, then uploads images and creates the listing. Condition is stored but currently has no visible editing control. |
| Image storage and progress | Implemented | Uploads each image separately, reports per-image progress, treats the first image as the cover, and stores URLs in `clothing_images`. Authenticated upload and analysis endpoints allow JPEG/PNG/WebP with byte-signature checks and a 5 MB per-file limit. |
| Photo limits | Partial | The listing UI displays a five-photo counter without enforcing that count; the backend accepts at most ten image URLs. The listing API does not require an AI validation result or even a nonempty image list. |
| Cart | Implemented | Retains selections across reloads, opens item details, removes entries, and displays item totals in RON. Totals use cached client prices. There is no server-side cart or item reservation. |
| Prototype checkout | Implemented | A transaction conditionally marks each active item sold, records its buyer, increments seller sales counts, and creates sale/rating-request notifications. It rejects buying your own item and rolls back the whole checkout if an item is unavailable. Duplicate IDs are deduplicated; requests accept up to 50 IDs. |
| Payment and delivery presentation | Placeholder | The summary shows “Home Delivery FREE” and a Place Order total, but checkout creates no charge, shipping label, delivery booking, or separate order/payment record. |
| Relist a purchase | Implemented | Only the recorded buyer can reactivate the item and become its seller. The resale screen reuses the photos and edits name, description, and price. Its submitted category/size/condition/coordinate values are stripped by the current relist validator. |
| Mark sold manually | Implemented — API only | An owner-protected endpoint marks an item sold and increments sales count. It is separate from buyer checkout and has no corresponding visible UI control. |
| Hide/delete/general listing edit | Infrastructure only | Status values include hidden/deleted and deleted items are excluded from relevant reads, but there are no complete UI/API management flows for these operations. General editing is limited to the resale flow above. |

### Community, notifications, and reputation

| Functionality | Status | Behavior and limits |
|---|---|---|
| Network search and suggestions | Implemented | Debounced user search matches names. Suggestions exclude the current user and followed users, order by follower count, and include wardrobe previews. Despite the search placeholder, email is not searched. Suggestions are database-driven, not AI recommendations. |
| Trending Local Wardrobes | Partial | Groups the fetched explore items by seller, orders them by available distance, and previews up to five wardrobes. It is a UI grouping of fetched listings, not an engagement-based trending algorithm. |
| Public seller profiles | Implemented | Displays city, wardrobe, follower/following counts, ratings, and up to five review cards, with navigation to items. No online-presence or biography backend is implemented despite conditional UI fields for them. |
| Follow/unfollow | Implemented | Stores unique follower/followed pairs, maintains counters, checks follow status, prevents self-follow, and creates a new-follower notification. Followers and following lists are available through API endpoints, without dedicated list screens. |
| Community feed | Implemented | Shows active listings from followed accounts, links to item details, and loads further cursor pages as the list reaches its end. |
| Activity notifications | Partial | Retrieves the signed-in user's follow, sale, rating-request, and rating-received events; supports manual/pull-to-refresh and opening the rating modal. There is no push/WebSocket delivery or general mark-as-read endpoint. The service paginates, but the controller drops the next cursor and the UI reads only the first page. |
| Notification navigation and timestamps | Partial | Follow navigation looks for actor fields that the stored notification does not supply. Timestamps display a fixed “Just now” label rather than elapsed time. |
| Purchase-linked ratings | Implemented | A buyer answers their own pending rating request with 1–5 stars and an optional comment of up to 500 characters. The transaction prevents reuse of the request, records the review, recalculates the seller's average/count, and notifies the seller. Public review endpoints supply profile/detail summaries. |
| Messaging | Placeholder | The public profile has a Message button with no handler, messaging endpoints, or conversation storage. |
| Trades, donations, and likes | Infrastructure only | Legacy counters and notification-rendering branches remain, but current validators support selling only; no trade, donation, or server-side like workflow is implemented. |

### AI/ML: what is actually implemented

The image-analysis path is implemented in source and connected to the listing screen:

1. **Clothing gate:** a fine-tuned **MobileNetV3-Small** checkpoint classifies clothing versus non-clothing. The checkpoint is stored with Git LFS at [`best_binary_clothing.pt`](./ai_engine/artifacts/binary_clothing/best_binary_clothing.pt).
2. **Garment classification:** Hugging Face Transformers loads **CLIP `openai/clip-vit-base-patch32`** and compares image features with a handwritten prompt catalog for garment, footwear, and accessory labels. The response includes ranked predictions and confidence scores.
3. **Heuristic safety classification:** CLIP compares the same image features against safe/unsafe prompts. This is a model score, not a reliable moderation guarantee.
4. **Listing suggestions:** the service maps a predicted label to a category, builds a title, and inserts the class into a fixed description template. These are editable suggestions; the model does not verify brand, quality, condition, or value, and the description is not LLM-generated prose.
5. **Frontend validation:** selected photos are analyzed through authenticated `POST /ai/analyze`. The UI supports per-image loading/error/retry states and enables saving only after all selected images pass its clothing/safety checks. It fills blank name/description fields and sets a suggested category from a passing result; service failure blocks this UI flow. The listing API does not enforce the same gate.

The backend forwards images to FastAPI's `/classify/file`; both models are loaded before readiness is reported. The Docker image downloads CLIP during its build, then sets `HF_HUB_OFFLINE=1` for local inference at runtime. No hosted OpenAI inference API or AI service token is needed.

Training and standalone inference tools are included: [`train_binary_clothing.py`](./ai_engine/train_binary_clothing.py), [`predict_binary_clothing.py`](./ai_engine/predict_binary_clothing.py), and the hybrid CLI [`main.py`](./ai_engine/main.py). Training uses transfer learning, augmentation, weighted sampling, and validation metrics to select a checkpoint; dataset folders are not included. See the [training guide](./ai_engine/TRAINING_BINARY.md). Stored training metrics are not an independently established real-world accuracy guarantee.

**Similarity search is not implemented end to end.** PostgreSQL has a 512-dimensional embedding column, an HNSW cosine index, and `get_similar_clothes()`, but application code neither stores those embeddings nor calls the search function. There is no personalized AI recommendation engine.

### Engineering and operations

| Capability | Status | Repository evidence |
|---|---|---|
| Request validation and access controls | Implemented | Zod schemas for core request bodies, bearer-token middleware, owner checks on profile/notifications, and purchase-linked rating authorization. Coverage is not universal; see the privacy limitation below. |
| HTTP protections and errors | Implemented | Helmet, configurable CORS, JSON body limits, general/auth/upload rate limits, request logging, and centralized operational-error responses. |
| Database lifecycle | Implemented | Drizzle schemas, ordered SQL migrations, timestamp triggers, transactional multi-step writes, and automatic migration before API startup. |
| Demo data | Implemented — demo | An optional idempotent seed creates one account and 14 generic listings with generated colored PNG placeholders. It bypasses the listing screen's AI validation and does not reproduce the product photography in the gallery. |
| Containers and health checks | Implemented | Dockerfiles for all three application modules; Compose coordinates database/AI/backend/frontend health and persists database/uploads in named volumes. |
| CI and dependency maintenance | Configured | GitHub Actions defines backend integration tests, frontend typecheck/export, Compose validation, and an AI image/readiness check. Dependabot configuration covers npm, pip, Docker, and Actions. Configuration alone does not establish passing runs on this portfolio copy. |
| Deployment, HTTPS, and backups | Configured | A production Compose overlay adds Caddy, GHCR image references, and server settings. Setup/update scripts and database/uploads backup scripts exist; backups require an off-server copy for protection against server loss. This does not establish an active public deployment. |

## Technology Stack

Versions below reflect checked-in manifests and container configuration, not a claim that they are the newest available releases.

| Area | Technologies | Role |
|---|---|---|
| Languages | TypeScript/TSX, JavaScript, Python, SQL; Bash for deployment | Client, API, inference, database, and server tooling |
| Frontend | React **19.1**, React Native **0.81.5**, React Native Web **0.21**, Expo SDK **54**, Expo Router **6**, React Navigation **7** | Web rendering, file-based routes, stacks, and custom bottom tabs |
| State and UI | Zustand **5**, AsyncStorage **2**, React Native Deck Swiper, Reanimated **4**, Gesture Handler, Worklets, community Slider, React Native SVG | Persisted state, swipe interactions, animation, controls, and vector rendering |
| Assets and Expo modules | Expo Image Picker, Linear Gradient, Font, Splash Screen, Status Bar; Lucide and Expo vector icons | Photo selection, gradients, typography, launch state, and icons |
| Typography | Expo Google Fonts: Quicksand, Mali, Manrope, Outfit, Playfair Display | Bundled font families loaded by the root layout |
| Backend | Node.js **24** container/CI runtime, Express **4**, Drizzle ORM **0.45**, `postgres`/Postgres.js, Zod **3** | REST API, validation, services, and data access |
| Authentication | `jsonwebtoken` **9** (HS256), `bcryptjs` **3** (cost 12) | Backend-issued JWTs and password hashing; no external identity provider |
| API utilities | Axios, `form-data`, Multer **2**, dotenv, Helmet, CORS, `express-rate-limit`, `express-async-errors` | AI proxy, uploads, configuration, HTTP controls, and async errors |
| Database and images | PostgreSQL **16**, pgvector, local filesystem/Docker uploads volume | Relational storage, unused similarity-search foundation, and uploaded images |
| AI service | Python **3.12**, FastAPI, Uvicorn, PyTorch **2.10**, torchvision **0.25**, Transformers **5.3**, Pillow, python-multipart | Local image inference and multipart HTTP API; Docker installs CPU-only torch wheels |
| Models | MobileNetV3-Small checkpoint; CLIP ViT-B/32 | Binary clothing gate, zero-shot type classification, and safety prompt scores |
| Mapping | Leaflet **1.9.4** loaded from unpkg, OpenStreetMap tiles, public Nominatim | Embedded web map, forward/reverse geocoding; no API key configured |
| Delivery | Docker/Compose, nginx **1.27**, Caddy **2**, GitHub Container Registry | Web export/proxy, optional HTTPS deployment, container images |
| Development and checks | npm lockfiles/`npm ci`, TypeScript **5.9** frontend and **6.0** backend tooling, ESLint **9**/Expo config, Metro/Babel, nodemon, Drizzle Kit, ts-node/tsx, Node `node:test`, Git LFS, GitHub Actions, Dependabot | Builds, local development, migrations, integration tests, model distribution, and CI |
| AI development extras | `requirements-dev.txt`: tqdm and httpx | Additional development tooling; training uses the PyTorch stack |

Other declared Expo packages include Constants, Image, Linking, System UI, and Web Browser. Installed packages are not evidence of additional user-facing workflows.

**External dependencies:** the application backend, database, uploads, and inference are self-hosted. The browser still fetches map assets from unpkg/OpenStreetMap/Nominatim and fallback images from `placehold.co` or a GitHub identicon URL. Container builds fetch packages and public model weights from their registries. Google Cloud is documented as a deployment option, not a required application service.

## Application Architecture

```mermaid
flowchart LR
    Browser["Browser<br/>Expo / React Native Web"]
    Caddy["Caddy<br/>optional deployment HTTPS"]
    Maps["External map services<br/>unpkg / OSM / Nominatim"]

    subgraph Stack["Docker Compose network"]
        Nginx["nginx :80<br/>static web export + API proxy"]
        API["Express API :3000<br/>auth / validation / services"]
        DB[("PostgreSQL 16<br/>+ pgvector")]
        Uploads[("Uploads volume")]
        AI["FastAPI :7860<br/>MobileNetV3 + CLIP"]
        Nginx -->|"/api/*; strips /api"| API
        API -->|"Drizzle / Postgres.js"| DB
        API -->|"save and serve images"| Uploads
        API -->|"POST /classify/file"| AI
    end

    Browser -->|"local HTTP"| Nginx
    Browser -.->|"deployment HTTPS"| Caddy
    Caddy --> Nginx
    Browser -.->|"maps and geocoding"| Maps
```

In the base Compose setup, only nginx publishes a host port, bound to `127.0.0.1` by default. The backend, database, and AI engine have no published ports. The development overlay selectively exposes the database and AI engine on loopback; the production overlay places Caddy in front of nginx.

### Components and data flow

- **Client:** Expo Router defines login/register, Discover/Network/Profile tabs, cart/activity screens, and item/user/resale routes. Hooks call the shared API client; Zustand holds persistent browser state. Most app routes require a session, even though listing and selected profile API reads are public.
- **API:** `route → middleware → controller → service → Drizzle` separates HTTP handling from business logic. Requests use JSON and bearer tokens; image upload/analysis use multipart forms. The browser calls `/api` through nginx, which removes that prefix before forwarding.
- **Listing flow:** the client analyzes selected images, reviews suggestions, uploads accepted photos to `/uploads`, then creates a listing using the returned absolute URLs. The API stores images on disk and metadata in PostgreSQL. Analysis and durable upload are separate requests.
- **Purchase flow:** checkout atomically claims active items and creates notifications in PostgreSQL. A buyer can later rate a purchase or relist it; relisting changes the item's seller to the buyer and clears the buyer field.
- **Persistence:** `pgdata` stores database state and `uploads` stores photos. Container rebuilds keep named-volume data. Absolute image URLs depend on the configured public origin; changing it does not rewrite existing rows.

The seven application tables are `users`, `user_credentials`, `clothes`, `clothing_images`, `follows`, `notifications`, and `ratings`. Password hashes are kept in the separate credentials table. The TypeScript schema drives migrations; a JavaScript schema mirrors it for the CommonJS runtime.

### API surface

Paths below are relative to the API root: `/api` in Docker, or the backend origin in direct development. Writes generally require a bearer token; selected read endpoints are public. See the [backend API reference](./backend/README.md) and [data-flow notes](./backend/docs/DATA_FLOW.md) for details.

| Area | Routes |
|---|---|
| Authentication | `POST /auth/register`, `POST /auth/login`, `GET /auth/me` |
| Profiles | `GET /user/:uid`, `PATCH /user/:uid`, `GET /user-closet/:userId` |
| Listings | `GET /clothes`, `GET /clothes/:id`, `POST /clothes`, `PATCH /clothes/:id/sold` |
| Purchase and resale | `POST /checkout`, `POST /re-list` |
| Social graph | `POST` / `DELETE /follows/follow`, `GET /follows/follow-status/:targetUserId`, `GET /follows/followers/:userId`, `GET /follows/following/:userId` |
| Community | `GET /follows/following-feed`, `GET /follows/community/suggested`, `GET /follows/community/search`, `GET /follows/public-profile/:userId` |
| Activity and reviews | `GET /notifications/:userId`, `POST /ratings`, `GET /user-ratings/:userId` |
| Images and inference | `POST /uploads`, `GET /uploads/<file>`, `POST /ai/analyze` |
| Health | API `GET /ping`; nginx `/healthz`; internal AI `GET /health` |

The AI service also exposes its own FastAPI root and generated `/docs` while reachable through a local development port; it is not published by base Compose.

## Repository Structure

```text
wearwise/
├── frontend/                   Expo web application
│   ├── app/                    File-based routes and layouts
│   │   ├── (tabs)/             Discover, Network, Profile, cart, activity
│   │   ├── item/[id].tsx        Garment details
│   │   ├── user/[id].tsx        Public seller profile
│   │   ├── resale/[id].tsx      Relist a purchased item
│   │   └── add-item.tsx         Photo validation and listing form
│   ├── components/             Swipe deck, auth, map, cart, profile, ratings
│   ├── hooks/                  Auth, clothing, user, and follow API logic
│   ├── config/apiClient.ts     API origin, bearer token, upload helpers
│   ├── store/useAppStore.ts    Persisted Zustand state
│   ├── assets/                 App icon and favicon
│   └── deploy/nginx.conf       Static export, SPA fallback, API proxy
├── backend/                    Express REST API
│   ├── routes/                 Endpoint declarations
│   ├── controllers/            HTTP request/response handling
│   ├── services/               Marketplace logic, storage, auth, AI proxy
│   ├── middlewares/            Token verification, validation, logging/errors
│   ├── validators/             Zod request schemas
│   ├── config/                 JWT, CORS, rate-limit, and upload configuration
│   ├── drizzle/                TS/JS schemas, connection, migrator, SQL migrations
│   ├── database/seeds/         Optional demo account and placeholder catalog
│   ├── tests/integration/      HTTP tests against real PostgreSQL
│   └── docs/                   Backend data-flow documentation
├── ai_engine/                  FastAPI service and image classifiers
│   ├── service.py / serve.py   HTTP API and Uvicorn entrypoint
│   ├── classifier.py          CLIP prompt catalog, features, classifications
│   ├── binary_clothing_model.py
│   ├── hybrid_classifier.py   Binary gate + garment-type pipeline
│   ├── artifacts/             Git LFS checkpoint and training metrics
│   └── train_binary_clothing.py / predict_binary_clothing.py / main.py
├── docs/screenshots/           Five original application screenshots
├── docs/tasks/                 Development task notes
├── deploy/                     Caddy config, setup/update/backup scripts, guide
├── .github/                    CI, container publishing, Dependabot
├── docker-compose.yml          Base full-stack setup
├── docker-compose.dev.yml      Local database/AI port overlay
├── docker-compose.prod.yml     Caddy and published-image overlay
├── .env.example                Root Compose configuration template
├── ARCHITECTURE.md             Detailed system contracts and topology
├── DEVELOPER_GUIDE.md          Development, checks, and deployment workflows
├── CODING_STANDARDS.md         Project engineering conventionsassumptions
└── SECURITY.md                 Vulnerability-reporting policy
```

## Installation & Running Locally

### Prerequisites

- **Git and Git LFS.** LFS is required to retrieve the binary classifier checkpoint.
- **Docker with Docker Compose**, running Linux containers; Docker Desktop is suitable on Windows. Use a recent Compose version for the optional production overlay's `!reset` syntax.
- **Internet access** for initial container/package/model downloads and for the browser's maps/geocoding/fallback images.
- **A modern browser.** The supported launch target is web. Android Studio, an emulator, Xcode, and Expo Go are not required. Native Android/iOS startup instructions would not match this checkout.

For development outside Docker, also install **Node.js 24 and npm**. **Python 3.12** is needed only to run the AI engine outside its container; Docker supplies it in the recommended setup.

### 1. Clone and fetch the model

Replace `<repository-url>` with the clone URL of this portfolio repository.

```bash
git lfs install
git clone <repository-url> wearwise
cd wearwise
git lfs pull
```

If already in a checkout, run `git lfs pull` from its root. The AI Docker build deliberately fails if the checkpoint is still an LFS pointer.

### 2. Create local configuration

On macOS/Linux:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Fill in the root `.env` using this configuration reference; keep real values local.

| Variable | Required/default | Purpose |
|---|---|---|
| `POSTGRES_PASSWORD` | Required | Database password; use a random URL-safe value because Compose embeds it in `DATABASE_URL`. |
| `JWT_SECRET` | Required; at least 32 characters | Signs authentication tokens. Use a separate random value. |
| `SEED_PASSWORD` | Optional; at least 8 characters if seeding | Password for the optional demo account. |
| `PUBLIC_URL` | `http://localhost:8080` | Browser origin; used for CORS and absolute uploaded-image URLs. No trailing slash. |
| `HTTP_BIND` | `127.0.0.1` | Local host interface for nginx's published port. |
| `HTTP_PORT` | `8080` | Local web-app port. |
| `TRUST_PROXY` | `1` | nginx proxy hop count; the Caddy deployment uses `2`. |

Generate each of the two main secrets separately with Node:

```bash
node -e "console.log(require('node:crypto').randomBytes(48).toString('hex'))"
```

Without host Node, run the generator in a disposable container:

```bash
docker run --rm node:24-alpine node -e "console.log(require('node:crypto').randomBytes(48).toString('hex'))"
```

The real `.env` files are ignored by Git. The root Compose file derives `DATABASE_URL`, `PUBLIC_API_URL`, `ALLOWED_ORIGINS`, and `AI_ENGINE_URL`; module-level `.env` files are not required for this full-stack path.

### 3. Build and launch

From the repository root:

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

Wait for `db`, `ai-engine`, `backend`, and `frontend` to become healthy, then open **[http://localhost:8080](http://localhost:8080)**. The first AI build downloads Python packages and CLIP weights; the first model load can take time on a small CPU. No GPU is required by the supplied Docker image.

PostgreSQL and pgvector start inside Compose. The backend applies pending Drizzle migrations automatically before listening. Named volumes preserve database contents and uploaded images across ordinary container restarts/rebuilds.

If port 8080 is occupied, change both `HTTP_PORT` and `PUBLIC_URL` to the same unused port in `.env`, then rerun the launch command. For example, port 8085 needs `PUBLIC_URL=http://localhost:8085`.

Register an account to explore the app. Choose a map location, use a password of at least eight characters, and provide a ten-digit phone number to satisfy the current UI. Maps and address lookup need internet access.

### 4. Optional demo data

Set `SEED_PASSWORD` in the root `.env` before starting the backend. If you added it after startup, first rerun `docker compose up -d backend` so the container receives it. Then:

```bash
docker compose exec backend npm run seed
```

Sign in as `demo@wearwise.app` with the password you configured locally. The seed skips creation if that account already exists. It creates **14 generic listings with colored placeholder images**, not the photographed products shown in the screenshots. Register a separate buyer account to try checkout; users cannot buy their own listings.

### 5. Optional development with hot reload

After completing the root `.env` setup, start only the database and AI engine with local development ports:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d db ai-engine
```

The default ports are `127.0.0.1:55432` for PostgreSQL and `127.0.0.1:7860` for AI. `DEV_DB_PORT` and `DEV_AI_PORT` can override them.

**Backend terminal:**

```bash
cd backend
cp .env.example .env
npm ci
```

Use `Copy-Item` instead of `cp` in PowerShell if preferred. Before starting, edit `backend/.env`:

| Variable | Direct-development value |
|---|---|
| `DATABASE_URL` | `postgres://wearwise:<your-root-POSTGRES_PASSWORD>@localhost:55432/wearwise` |
| `JWT_SECRET` | Your local signing secret of at least 32 characters |
| `AI_ENGINE_URL` | `http://localhost:7860` |
| `PUBLIC_API_URL` | `http://localhost:3000` |
| `ALLOWED_ORIGINS` | `http://localhost:8081` |

```bash
npm run dev
```

This applies migrations and starts nodemon on port 3000. Existing shell environment variables take precedence over dotenv files; check them when switching databases.

**Frontend terminal, starting from the repository root:**

```bash
cd frontend
cp .env.example .env
npm ci
npm run web -- --port 8081
```

Keep `EXPO_PUBLIC_API_URL=http://localhost:3000` in `frontend/.env`, then open **[http://localhost:8081](http://localhost:8081)**. Expo public variables are included at build time; changing the API URL requires restarting/rebuilding the client.

For standalone Python service setup, use the [AI engine guide](./ai_engine/README.md) with Python 3.12 and fetch the LFS checkpoint first. The [developer guide](./DEVELOPER_GUIDE.md) covers migrations and isolated database testing; the existing [Windows setup guide](./docs/LOCAL_SETUP.md) provides additional local instructions.

### Operating commands and limitations

| Task | Command / configuration |
|---|---|
| Check services | `docker compose ps` |
| Inspect recent logs | `docker compose logs --tail 100 backend` or `ai-engine` |
| Rebuild after changes | `docker compose up -d --build` |
| Stop while retaining named-volume data | `docker compose down` |
| Open a database shell | `docker compose exec db psql -U wearwise -d wearwise` |
| API health through nginx | Open `/api/ping` on the app origin |

The base setup is reachable only from the host. To try a physical phone's **browser**, deliberately configure a LAN-reachable bind address and set `PUBLIC_URL` to the computer's LAN URL; the phone must reach that machine and port. An Android emulator is optional only as a browser environment, not a supported native build target. The development overlay's API dependencies remain loopback-only by default.

AI readiness is a startup dependency of the backend in base Compose. Missing models or failed AI startup therefore prevent the full stack from becoming ready. Upload URLs also retain their original absolute origin, so changing ports/domains may leave older images pointing at the previous address.

The [deployment guide](./deploy/README.md) describes the optional Linux/Caddy setup. Its scripts, default clone URL, and production GHCR image prefix reference the original project; review them before using a portfolio fork. No public deployment or store release is asserted here.

## Current Project Status

WearWise is an **award-winning student team prototype**, maintained here for portfolio presentation. Core account, listing, image-analysis, social, purchase-state, resale, and review flows are implemented. The feature tables above record their boundaries; an implemented route is not evidence of production readiness.

### Existing verification and checks

The repository defines these checks:

| Check | Command / scope |
|---|---|
| Frontend typecheck | In `frontend/`: `npm run typecheck` |
| Frontend web export | In `frontend/`: `npm run build:web`; set `EXPO_PUBLIC_API_URL` for the intended origin |
| Frontend lint | In `frontend/`: `npm run lint`; existing lint errors/warnings are recorded in the local audit |
| Backend integration tests | In `backend/`: `npm run test:integration`, using a disposable PostgreSQL+pgvector database with migrations applied, `DATABASE_URL`, and a valid `JWT_SECRET` |
| Compose validation | At root with required `.env` values: `docker compose config --quiet` |
| AI container check | CI builds the image and waits for `/health` to report `ready: true` |

The backend contains **35 integration test cases** covering authentication, profile/notification/rating authorization, uploads, AI proxy protection/failure, and checkout concurrency/rollback. They **skip without `DATABASE_URL`**. The AI proxy tests deliberately use an unreachable engine; they do not measure classifier accuracy. CI does not currently run frontend lint, and there is no frontend automated-test script.

An existing [local project audit](./docs/PROJECT_AUDIT.md), dated **2026-11-27**, records successful typecheck, web export, 35 backend tests, container startup, and one synthetic end-to-end inference request. It also records lint failures, dependency advisories, and a tiny-image inference failure. Those are dated observations from that audit, not newly established results or a comprehensive UI/model evaluation.

### Incomplete work and publication considerations

- **Product gaps:** payments, delivery, messaging, saved favourites, general profile editing, history, password recovery/verification, native builds, and vector-based discovery are unfinished or absent. Location/radius filtering, main-feed pagination, notification pagination/navigation/time display, theme coverage, and filter-value consistency need completion.
- **Privacy:** the public listing-detail service returns its joined `user` object along with item data, retaining owner email and phone fields. Public wardrobe reads also include purchased/sold state. Review and restrict public response fields before using real account data; protections on the dedicated profile endpoint do not cover all reads.
- **Authentication and moderation:** browser bearer tokens live in localStorage through AsyncStorage, with no server-side logout revocation. The UI's AI checks are not enforced by listing creation, and prompt-based safety classification is not a complete moderation system.
- **Quality and dependencies:** resolve the existing lint findings and review current dependency advisories before wider use. Harden AI image-dimension/error handling and document representative evaluation data; no independent accuracy or load-testing guarantee is established.
- **Presentation and attribution:** confirm permission to publish the team code and imagery visible in the screenshots. The current seed uses generated placeholders, but that does not establish rights to the photographs shown in the gallery. Preserve original attribution and the existing license notice below.
- **Documentation and assets:** the five supplied screenshots cover only part of the app; there are no screenshots here for AI-assisted listing, item details, Network, notifications/ratings, or resale.

## Team & Attribution

WearWise was originally developed **collaboratively by a student team during AI Hackathon Cluj 2026**. The 3rd-place result and selection for the Innovation Labs 2026 Accelerator Phase belong to that team project.

**This repository is maintained as a personal portfolio copy of the original team project.** Its presentation does not imply sole authorship of the application, and no individual contribution breakdown or team-member identities are asserted here.

**Original repository:** [Oti404/wearwise](https://github.com/Oti404/wearwise).

## Future Improvements

These are realistic follow-up directions based on the current implementation, not delivered features or promised release dates:

1. **Tighten public data boundaries:** use explicit response-field allowlists for listings/wardrobes/reviews and add integration coverage for each public read path.
2. **Complete discovery:** persist validated user coordinates, apply actual radius filtering, standardize category/condition values, fix timestamp sorting, and consume explore cursors.
3. **Finish account and social workflows:** connect profile editing/history, add secure password recovery and verification, and implement favourites or messaging only with corresponding backend models and access controls.
4. **Define commerce beyond the prototype:** add explicit orders and price snapshots, then integrate payment and fulfilment providers if real transactions are in scope.
5. **Improve activity and state consistency:** expose notification cursors/read state, fix actor links and real timestamps, refresh wardrobe/counters after mutations, and review cart/skip behavior across users and sessions.
6. **Evaluate and harden AI:** document dataset provenance and held-out evaluation, handle small/malformed images, make suggestions more conservative, and enforce any required validation server-side. Connect CLIP embedding persistence and pgvector search only after defining the intended similarity feature.
7. **Strengthen engineering checks:** fix lint errors, review dependency upgrades, add meaningful frontend flow tests and real-inference regression checks, and verify backup restoration with copies stored off-server.
8. **Refresh presentation and platform scope:** capture the missing implemented screens, reconcile historical docs, finish theme/accessibility coverage, and assess native Android/iOS support separately if it becomes a project requirement.

## Further Documentation

| Document                                                | Contents                                                |
| ------------------------------------------------------- | ------------------------------------------------------- |
| [Frontend](./frontend/README.md)                        | Web build, routes, authentication, map integration      |
| [Backend](./backend/README.md)                          | Scripts and REST API reference                          |
| [AI engine](./ai_engine/README.md)                      | Classifier service, model loading, local execution      |
| [Binary model training](./ai_engine/TRAINING_BINARY.md) | Dataset layout and training/inference commands          |
| [Architecture](./ARCHITECTURE.md)                       | System topology and module contracts                    |
| [Backend data flow](./backend/docs/DATA_FLOW.md)        | Database, authentication, uploads, checkout/ratings     |
| [Developer guide](./DEVELOPER_GUIDE.md)                 | Hot reload, migrations, isolated tests, troubleshooting |
| [Windows local setup](./docs/LOCAL_SETUP.md)            | Existing Windows/Docker walkthrough                     |
| [Local project audit](./docs/PROJECT_AUDIT.md)          | Dated verification results and known limitations        |
| [Deployment](./deploy/README.md)                        | Optional server, Caddy, image distribution, backups     |
| [Coding standards](./CODING_STANDARDS.md)               | Project conventions                                     |
| [Security policy](./SECURITY.md)                        | Private vulnerability reporting                         |

## License

Copyright © Oti404. All rights reserved. The source is published for reference; no license is granted to copy, modify or redistribute it.
