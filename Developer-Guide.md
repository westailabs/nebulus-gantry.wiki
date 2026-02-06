# Developer Guide

How to set up a local development environment, run tests, and contribute to Nebulus Gantry.

## Local Setup

### Backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Run with auto-reload
uvicorn backend.main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Dev server: http://localhost:5173 (Vite proxies API calls to :8000)

### With Docker (Recommended)

```bash
docker compose up -d
# Backend: http://localhost:8000
# Frontend: http://localhost:3001
```

Docker Compose mounts source directories as volumes, so changes trigger hot-reload automatically.

## Project Structure

```
nebulus-gantry/
+-- backend/
|   +-- main.py              # FastAPI app entry point
|   +-- config.py            # Configuration from env vars
|   +-- database.py          # SQLAlchemy engine and sessions
|   +-- dependencies.py      # FastAPI dependency injection
|   +-- models/              # SQLAlchemy ORM models
|   +-- schemas/             # Pydantic request/response schemas
|   +-- routers/             # API route handlers
|   |   +-- auth.py
|   |   +-- chat.py
|   |   +-- admin.py
|   |   +-- documents.py
|   |   +-- models.py
|   |   +-- personas.py
|   +-- services/            # Business logic
|   |   +-- auth_service.py
|   |   +-- chat_service.py
|   |   +-- llm_service.py
|   |   +-- memory_service.py
|   |   +-- graph_service.py
|   |   +-- document_service.py
|   |   +-- model_service.py
|   |   +-- docker_service.py
|   |   +-- export_service.py
|   |   +-- persona_service.py
|   +-- tests/               # pytest tests
|   +-- Dockerfile
|   +-- requirements.txt
+-- frontend/
|   +-- src/
|   |   +-- App.tsx           # Root component
|   |   +-- main.tsx          # Entry point
|   |   +-- pages/            # Page components
|   |   +-- components/       # Reusable UI components
|   |   +-- hooks/            # Custom React hooks
|   |   +-- services/         # API client functions
|   |   +-- stores/           # Zustand state stores
|   |   +-- types/            # TypeScript type definitions
|   |   +-- tests/            # Frontend tests
|   +-- Dockerfile
|   +-- package.json
|   +-- vite.config.ts
+-- docker-compose.yml
+-- data/                     # Persistent data (SQLite, graphs, uploads)
+-- docs/                     # Documentation assets
+-- tests/                    # Integration tests
```

## Testing

### Backend Tests

```bash
cd backend
source venv/bin/activate

# Run all tests
pytest tests/ -v

# Run with coverage
pytest tests/ --cov=backend --cov-report=html

# Run specific test file
pytest tests/test_chat_service.py -v
```

**Current status**: 276 tests passing

### Frontend Tests

```bash
cd frontend
npm test
```

## Code Style

### Backend (Python)

- **Formatter**: Black (line-length 88)
- **Linter**: Flake8
- **Type hints**: Mandatory on all function signatures
- **Docstrings**: Google-style on public functions

```bash
# Format
black backend/

# Lint
flake8 backend/
```

### Frontend (TypeScript)

- **Linter**: ESLint with `eslint.config.js`
- **Types**: TypeScript strict mode
- **Components**: Functional components with hooks

```bash
# Lint
npm run lint
```

## Git Workflow

- Branch from `develop` for all work
- Use conventional commits: `feat:`, `fix:`, `docs:`, `chore:`
- Run tests before merging
- Never commit directly to `main` or `develop`

```bash
git checkout develop
git checkout -b feat/new-feature
# work, commit
git checkout develop
git merge --no-ff feat/new-feature
git branch -d feat/new-feature
```

## Adding a New Feature

### Backend Route

1. Create schema in `schemas/`
2. Create service in `services/`
3. Create router in `routers/`
4. Register router in `main.py`
5. Add tests

### Frontend Page

1. Create page component in `pages/`
2. Add route in `App.tsx`
3. Create API service in `services/`
4. Add state to Zustand store if needed
5. Add navigation in `Sidebar.tsx`

## Rebuilding Containers

After dependency changes:

```bash
# Rebuild specific service
docker compose up --build backend

# Rebuild everything
docker compose up --build

# Full rebuild (clear cache)
docker compose build --no-cache
```

## Related Documentation

- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Deployment](Deployment)

---

**Last Updated**: February 6, 2026
**Version**: 2.0
