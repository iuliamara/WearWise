# WearWise Local Setup on Windows

The current application runs as a **web app**. Android Studio and an emulator are not needed: this repository has no native Android/iOS build target.

## Prerequisites

- Windows 10/11 with VS Code and its integrated PowerShell terminal.
- Docker Desktop running with Linux containers and Docker Compose.
- Git for Windows and Git LFS.
- Internet access for the initial container/image/model downloads and for map/geocoding features.

Node.js 24 is needed only if you want to run the frontend/backend directly on Windows. The recommended full-stack setup builds those dependencies inside Docker. The AI container uses Python 3.12; a local Python installation is not needed for the recommended setup.

## First-time setup (recommended: full stack in Docker)

1. Open the repository folder in VS Code. Open **Terminal → New Terminal** and select PowerShell.
2. From the repository root, fetch the model checkpoint and create local configuration:

   ```powershell
   Set-Location C:\ResumeProjects\wearwise
   git lfs install
   git lfs pull
   Copy-Item .env.example .env
   ```

3. Generate random local values for `POSTGRES_PASSWORD` and `JWT_SECRET` without printing them to the terminal:

   ```powershell
   node -e "const fs=require('fs'),c=require('crypto');let s=fs.readFileSync('.env','utf8');s=s.replace(/^POSTGRES_PASSWORD=$/m,'POSTGRES_PASSWORD='+c.randomBytes(48).toString('hex')).replace(/^JWT_SECRET=$/m,'JWT_SECRET='+c.randomBytes(48).toString('hex'));fs.writeFileSync('.env',s)"
   ```

   `.env` is ignored by Git. Keep it local and do not paste its contents into tickets or documentation. `SEED_PASSWORD` can remain empty unless you choose to seed the optional demo data.

4. Build and start the services:

   ```powershell
   docker compose up -d --build
   docker compose ps
   ```

   The first AI image build downloads the pinned Python dependencies and CLIP model and may take several minutes. Wait until `db`, `ai-engine`, `backend`, and `frontend` report `healthy`.

5. Open **http://localhost:8080**. If port 8080 is already occupied, set an unused port and matching public URL in `.env`. For example, to use 8085:

   ```powershell
   $content = Get-Content .env -Raw
   $content = $content.Replace('PUBLIC_URL=http://localhost:8080', 'PUBLIC_URL=http://localhost:8085').Replace('HTTP_PORT=8080', 'HTTP_PORT=8085')
   [System.IO.File]::WriteAllText('.env', $content)
   ```

   Then browse to **http://localhost:8085**.

6. Register an account in the app to test it. Registration requires choosing a map location; the map and address search use public OpenStreetMap/Nominatim services and need internet access.

### Optional demo listings

The seed creates `demo@wearwise.app` and 14 generic listings with generated placeholder images. To use it, set `SEED_PASSWORD` in the root `.env` to a password of at least 8 characters, then run:

```powershell
docker compose exec backend npm run seed
```

Sign in as `demo@wearwise.app` with the value you set locally for `SEED_PASSWORD`. Do not put that value in source control.

## Everyday commands

Run these from the repository root:

```powershell
docker compose ps
docker compose logs -f backend
docker compose logs -f ai-engine
docker compose up -d --build
docker compose down
```

`docker compose down` stops the services but preserves the named database and uploads volumes. Avoid `docker compose down -v` unless you intentionally want to delete local data.

## Optional frontend hot reload

For frontend-only work outside Docker, use the direct development workflow in [`DEVELOPER_GUIDE.md`](../DEVELOPER_GUIDE.md#option-b-develop-one-module-with-hot-reload). It requires Node.js 24, npm, the development Compose overlay for PostgreSQL and AI, and module-level `.env` configuration. The full-stack Docker setup above is the quickest way to test the current app.

## Troubleshooting

- **AI image build says the checkpoint is missing or is an LFS pointer:** run `git lfs install` and `git lfs pull`, then rebuild.
- **A service is not healthy:** inspect it with `docker compose logs --tail 100 <service>`. The first AI model load can take longer on a CPU-only machine.
- **Port is already allocated:** use an unused `HTTP_PORT` and matching `PUBLIC_URL` in the root `.env`.
- **API calls fail:** check `docker compose ps`; the frontend calls the backend through nginx at `/api`.
- **Maps or address search fail:** they rely on public OpenStreetMap/Nominatim services and are not self-hosted by this project.
