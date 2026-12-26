# Lumina

Public photography gallery connecting Google Drive with a public photo feed through a Cloud Integration Gateway.

## Tech Stack

- **Backend**: Python FastAPI + async SQLAlchemy + Alembic
- **Database**: PostgreSQL (Neon/Supabase)
- **Auth**: Google OAuth 2.0 + JWT
- **Cloud**: Google Drive API v3
- **Frontend**: Next.js, TypeScript, Tailwind CSS, Framer Motion, Lenis, Three.js
- **Deploy**: Docker Compose, Google Cloud Run + Vercel

## Quick Start (Full Stack)

Using the helper scripts:

```bash
./start.sh
```

Stop running services with:

```bash
./stop.sh
```

Or run with Docker Compose:

```bash
docker compose up --build
```

Local URLs:

- Frontend: `http://localhost:3000`
- Backend: `http://localhost:8000`
- Swagger UI: `http://localhost:8000/docs`
- Health Check: `http://localhost:8000/api/v1/health`

## Quick Start (Backend)

```bash
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# Copy .env template and configure Google Cloud, database, and JWT secrets
cp .env.example .env

# Run database migrations
alembic upgrade head

# Start dev server
uvicorn app.main:app --reload
```

## Quick Start (Frontend)

```bash
cd frontend
npm install
```

Configure the frontend environment variables:

- `NEXT_PUBLIC_API_URL` (e.g. `http://localhost:8000/api/v1`)
- `NEXT_PUBLIC_APP_URL` (e.g. `http://localhost:3000`)
- `NEXT_PUBLIC_GOOGLE_CLIENT_ID`

Then run the development server:

```bash
npm run dev
```

## API Endpoints (11 total)

| Method | Endpoint | Deskripsi |
|--------|----------|-----------|
| `POST` | `/api/v1/auth/google` | Exchange Google auth code -> JWT |
| `GET` | `/api/v1/auth/me` | Profil user yang login |
| `PATCH` | `/api/v1/users/profile` | Update bio, username, dll |
| `GET` | `/api/v1/users/{username}` | Profil publik fotografer |
| `GET` | `/api/v1/explore/feed` | Feed foto acak (Diverse Shuffle) |
| `GET` | `/api/v1/photos/{id}` | Detail foto + EXIF |
| `GET` | `/api/v1/me/photos` | Semua foto milik sendiri |
| `POST` | `/api/v1/me/sync-drive` | Sinkron dari folder Google Drive |
| `PATCH` | `/api/v1/me/photos/{id}` | Update caption/visibilitas |
| `DELETE` | `/api/v1/me/photos/{id}` | Hapus foto (Drive aman) |
| `GET` | `/api/v1/health` | Health check DB + Google API |

## Folder Structure

```text
backend/
  alembic/           # Database migrations
  app/
    config.py        # Pydantic Settings (env vars)
    database.py      # Async SQLAlchemy engine + session
    main.py          # FastAPI app + CORS + router mounts
    models/          # ORM models (User, Photo)
    schemas/         # Pydantic DTOs (request/response)
    repositories/    # Database access layer
    services/        # Business logic
    routers/         # HTTP endpoints
    dependencies/    # FastAPI Depends (auth, db)
frontend/
  app/               # Next.js App Router pages (auth, dashboard, explore, profile, settings)
  components/        # Gallery and WebGL canvas components
  context/           # React context providers
  lib/               # API clients and utilities
docs/
  README.md
  01-architecture.md
  02-api-spec.md
  03-database-schema.md
  04-sprint-breakdown.md
  05-deployment-guide.md
  06-frontend-design-reference.md
```
