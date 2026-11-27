# WearWise Project Audit

**Audit date:** 2026-11-27
**Scope:** Repository inspection, dependency/build checks, Docker startup, web-page/API smoke checks, backend integration tests, and one authenticated AI inference request.

## Project overview

WearWise is a second-hand clothing marketplace. The repository documentation calls it a mobile application in some older places, but the current configuration explicitly builds a **web-only Expo application**. There are no supported native Android or iOS targets.

Users can register and sign in, browse and filter listings, add items to a cart, list and relist clothing, follow other users, and rate sellers after checkout. The checkout currently changes listing ownership/status and creates notifications; it does not charge money or arrange delivery.

## Technology stack

| Area | Technologies found in the repository |
|---|---|
| Frontend | React 19, React Native 0.81, React Native Web, Expo SDK 54, Expo Router 6, TypeScript, Zustand |
| Backend | Node.js 24, Express 4, JavaScript, Drizzle ORM, Zod, PostgreSQL client `postgres` |
| Database | PostgreSQL 16 with pgvector; SQL migrations under `backend/drizzle/migrations` |
| Authentication | Backend-issued HS256 JWTs, `bcryptjs` password hashes, browser token storage through AsyncStorage's web/localStorage implementation |
| AI service | Python 3.12, FastAPI, PyTorch, torchvision, Hugging Face Transformers |
| Delivery | Docker Compose; nginx serves the static web export and proxies `/api`; Caddy is in the production overlay |
| External runtime services | OpenStreetMap/Leaflet map tiles and the public Nominatim geocoding service |

The root and module manifests use npm lockfiles; the AI runtime uses pinned Python requirements. There is no root npm workspace or native mobile build configuration.

## Repository structure

```text
.
├── .github/workflows/       CI and image-publishing workflows
├── ai_engine/               FastAPI service, classifiers, checkpoint and training docs
├── backend/
│   ├── config/              Auth, CORS, rate limits and upload configuration
│   ├── controllers/         HTTP handlers
│   ├── database/seeds/      Optional demo-account/listing seed
│   ├── drizzle/             Schema, migrations and database connection
│   ├── middlewares/         Auth, validation, logging and error handling
│   ├── routes/              Express endpoints
│   ├── services/            Business logic and database access
│   ├── tests/integration/   node:test suites against PostgreSQL
│   └── validators/          Zod request schemas
├── deploy/                  Caddy and server setup, update and backup scripts
├── docs/                    Project documentation and task notes
└── frontend/
    ├── app/                 Expo Router routes and tabs
    ├── components/          Marketplace, profile, map, cart and auth UI
    ├── config/               API client and token storage
    ├── hooks/                Auth, listings, user and follow API hooks
    └── store/                Persisted Zustand app state
```

## Application architecture

The browser loads the static Expo web export from nginx. It calls same-origin `/api/*`; nginx removes the `/api` prefix and forwards requests to Express. The backend validates requests, verifies JWTs for protected operations, and calls services that use Drizzle to access PostgreSQL. Uploaded images are stored on a Docker volume and served by the backend.

The backend sends authenticated listing-image analysis requests to the private FastAPI AI container. The AI container is not published by the base Compose file. PostgreSQL, the API, and AI engine are also internal-only; the frontend/nginx port is bound to loopback by default.

Authentication endpoints are `POST /auth/register`, `POST /auth/login`, and `GET /auth/me`. Password hashes are in a separate `user_credentials` table. The backend derives the acting user from the verified token. The frontend persists the JWT in browser storage and sends it as a bearer token.

## Implemented features

The following are present in code; runtime verification is stated separately below.

- Email/phone registration and login, JWT session restoration, and profile access controls.
- Public listing feed, item details, local cart state, listing creation, image upload, checkout, and relisting.
- Follows, suggested/searchable users, following feed, public profiles, notifications, and ratings.
- Image upload type checks based on file signatures, a 5 MB limit, generated storage names, and protected upload/AI routes.
- Dockerized PostgreSQL migrations, seed script, health checks, and production deployment configuration.
- AI clothing classification and listing-field suggestions (details below).

## Partially implemented features

- **Location and nearby browsing:** The web location picker uses Leaflet/OpenStreetMap and Nominatim. Registration collects coordinates in the UI, but the auth hook sends only the city; the `users` table has no coordinate columns. Item coordinates exist, but user-specific distance/radius behavior is therefore incomplete.
- **Checkout:** The backend atomically marks items sold, records the buyer, and creates sale/rating notifications. There is no payment processor, charge, shipping, or order-fulfilment integration.
- **Profile and history UI:** A profile PATCH endpoint exists, but the current profile UI reports that editing is coming soon. The purchase/sales history action is also a placeholder.
- **Password recovery:** The login screen shows a “Forgot your password?” control, but no password-reset endpoint or email verification flow exists.
- **Notifications:** Follow/sale/rating notifications can be retrieved, but there is no endpoint to mark them read.
- **Similar-item search:** The schema has `clothing_images.ai_embedding`, and a SQL similarity function/index exists. The application does not populate embeddings or call that function.
- **Seed content:** The optional seed creates 14 generic listings with generated colored placeholder images, not product photography.

## Missing or planned features

- Native Android/iOS builds; `frontend/app.json` only enables `web`.
- Real payment and shipping integrations.
- Password reset, email verification, refresh tokens, and server-side JWT revocation.
- Persisted user coordinates and complete proximity filtering.
- AI embedding generation and similar-item search.
- The stale `TODO.md` still describes a former mobile/Supabase architecture and planned work that does not match the current code. Treat it as historical, not as the authoritative implementation status.

## AI/ML implementation findings

AI/ML is **genuinely implemented**, not only described:

- `ai_engine/artifacts/binary_clothing/best_binary_clothing.pt` is a hydrated Git LFS checkpoint (about 6.2 MB in this checkout). `binary_clothing_model.py` loads a trained MobileNetV3-Small classifier for clothing vs. non-clothing.
- `classifier.py` loads the public `openai/clip-vit-base-patch32` CLIP model and compares image embeddings against hand-written prompts for garment classes and safe/unsafe categories.
- `hybrid_classifier.py` runs the binary gate and, for clothing, CLIP type classification. `service.py` returns the classification, safety scores, and suggested listing fields.
- The backend exposes this through authenticated `POST /ai/analyze`. The listing UI sends selected images for validation and can prefill the name/category/description.
- CLIP weights are downloaded during image build and loaded locally at runtime; this is not a request to a hosted LLM or commercial AI inference API. A first Docker build therefore needs network access to package/model hosts. OpenStreetMap/Nominatim remain separate runtime dependencies for map/geocoding.
- The suggested description is a fixed template based on the predicted class, not generated prose. The safety result is prompt-based CLIP classification and is not a guarantee of effective content moderation.
- `training_metrics.json` reports a validation accuracy around 98% for the binary model, but the repository does not establish the dataset provenance or provide an independent test-set evaluation. Those metrics should not be treated as a production-quality guarantee.

**Runtime evidence:** The AI container reached `ready: true`. An authenticated backend request with a generated 256×256 test image returned HTTP 200, a clothing result, a T-shirt suggestion, and a safety field. This verifies the end-to-end inference path, not real-world classification accuracy. A separate 1×1 PNG probe caused an internal image-processor error (mapped by the backend to 503); the app does not set a minimum image dimension.

## Environment and configuration findings

- The root `.env.example` requires `POSTGRES_PASSWORD` and a `JWT_SECRET` of at least 32 characters. `SEED_PASSWORD` is only needed if the optional demo seed is used. No root `.env` existed at the start; a local ignored `.env` with random DB/JWT values was created to run the stack. No secret values are included here.
- The `.env` file is ignored by Git. Module `.env.example` files document optional host-based development settings.
- The AI checkpoint is present as a real LFS object; `git lfs` is installed. Fresh clones need Git LFS and a `git lfs pull` before building the AI image.
- Docker Desktop/Compose and Node 24 were available. Host Python is 3.14, while the AI image pins Python 3.12; using Docker avoids this host-version mismatch. No Android emulator is required or applicable.
- Port 8080 already had a listener on this machine, so the local `.env` uses port 8085. The running app is loopback-only at `http://localhost:8085`.
- Maps/geocoding use public OpenStreetMap/Nominatim services without credentials, subject to their availability and usage limits.
- npm advisory checks reported **8 backend findings** (7 moderate, 1 high) and **30 frontend findings** (19 moderate, 11 high). Several suggested fixes require major-version upgrades, so no automatic dependency upgrades were made during this audit.

## Security observations

- Positive controls found in code include a required 32-character JWT signing secret, bcrypt password hashes, token-based ownership checks, request validation/rate limits, byte-signature upload checks, and internal-only API/database/AI services in the base Compose deployment.
- The browser stores its bearer token through AsyncStorage's web implementation (localStorage). Any successful script injection in the web origin could read it. Tokens are stateless and last seven days; there is no server-side revocation or refresh-token flow.
- The dependency audit reported the high-severity findings above. Review their affected dependency paths and upgrade plans; the audit alone does not establish exploitability in the deployed configuration.
- AI safety classification is a heuristic model output and must not be used as the sole content-safety control.
- Location search sends the user's query/coordinates to public Nominatim; account creation and map use therefore depend on that third-party service's availability and policies.

## Build, test and runtime results

| Check | Result |
|---|---|
| `docker compose config --quiet` | Pass |
| `docker compose up -d --build` | Pass; database, AI engine, backend, and frontend all reached healthy status |
| Frontend `npm ci` / `backend` `npm ci` | Pass from existing lockfiles |
| `frontend` `npm run typecheck` | Pass |
| `frontend` `npm run build:web` | Pass; Expo web export completed, main JS bundle about 3.9 MB |
| `frontend` `npm run lint` | **Fail:** 5 errors and 42 warnings. Errors are unescaped apostrophes in `user/[id].tsx`, `CartView.tsx`, `LoginScreen.tsx`, `NotificationsView.tsx`, and `SwipeView.tsx`. Warnings include unused imports and React hook dependency warnings. These pre-existing lint issues do not prevent the web export or startup. |
| Backend `npm run test:integration` | Pass after the test-fixture fix below: 35 passed, 0 failed |
| HTTP smoke checks | Frontend returned 200; `/api/ping` returned `ok`; login page rendered in the browser |
| AI health/inference | Ready; authenticated `/ai/analyze` returned 200 for the generated 256×256 sample |

The first backend integration run exposed timestamp-derived test email/phone collisions between `checkout.test.js` and `security.test.js`, which run concurrently. Their fixtures now use unique UUIDs and random test phone suffixes. The suite then passed all 35 tests. This changes test data only, not application behavior.

## Known bugs and technical limitations

- The five frontend lint errors and 42 warnings listed above remain.
- The registration UI says passwords may be 6 characters, while the backend requires at least 8.
- The network search placeholder says it accepts email, while the backend intentionally searches names only.
- User coordinates collected during registration are not sent to or stored by the backend; distance/radius features can consequently lack a user's location.
- An extremely small 1×1 image triggered a CLIP image-processor exception; ordinary-size image handling was verified only with a generated sample.
- Dependency audits contain high-severity findings in the current locked dependency trees; review and upgrade them deliberately.
- There is no frontend automated test script or backend lint/type-check script in the package manifests.
- Runtime verification covered health, the login page, API integration tests, and one synthetic AI inference request. It did not verify every screen or marketplace flow in an interactive browser, or test real-world AI accuracy.

## Recommendations

1. Review the npm advisories and plan compatible upgrades, especially the high-severity findings; rerun builds and integration tests after each upgrade.
2. Resolve the lint errors, then address hook and unused-import warnings in focused changes.
3. Align the registration password guidance with backend validation; implement password recovery only with an explicitly configured email provider.
4. Decide whether user coordinates and radius filtering are product requirements; if so, persist and validate them end to end.
5. Clearly define whether checkout is only a local marketplace state transition or should integrate payment and fulfilment providers.
6. Evaluate the AI models on documented, representative held-out data; harden image-dimension/error handling and do not rely on the CLIP safety score as a moderation guarantee.
7. Update or retire the stale mobile/Supabase TODO so it no longer conflicts with the web-only PostgreSQL implementation.
