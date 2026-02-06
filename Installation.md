# Installation

## Prerequisites

- **Docker & Docker Compose** (recommended)
- **OpenAI-compatible LLM API** (TabbyAPI, Ollama, vLLM, etc.)
- **ChromaDB instance** (optional but recommended for memory features)

## Docker Installation (Recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/jlwestsr/nebulus-gantry.git
cd nebulus-gantry
```

### 2. Configure Environment

```bash
cat > .env << 'EOF'
DATABASE_URL=sqlite:///./data/gantry.db
CHROMA_HOST=http://chromadb:8000
TABBY_HOST=http://your-llm-api:5000
SECRET_KEY=change-this-to-a-random-secret
SESSION_EXPIRE_HOURS=24
VITE_API_URL=http://localhost:8000
EOF
```

### 3. Start Services

```bash
docker compose up -d
```

### 4. Create Admin User

```bash
docker compose exec backend python -c "
from backend.services.auth_service import AuthService
from backend.database import get_engine, get_session_maker
engine = get_engine()
Session = get_session_maker(engine)
db = Session()
auth = AuthService(db)
user = auth.create_user(
    email='admin@example.com',
    password='your-secure-password',
    role='admin',
    display_name='Admin'
)
print(f'Created admin user: {user.email}')
db.close()
"
```

### 5. Access

| Service | URL |
|---------|-----|
| **Frontend** | http://localhost:3001 |
| **Backend API** | http://localhost:8000 |
| **API Docs** | http://localhost:8000/docs |

## Manual Installation (Without Docker)

### Backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn backend.main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend dev server runs at http://localhost:5173

### External Dependencies

You'll need to provide:

1. **ChromaDB**: Run separately or use embedded mode
   ```bash
   docker run -p 8000:8000 chromadb/chroma
   ```

2. **LLM API**: Any OpenAI-compatible server
   - [TabbyAPI](https://github.com/theroyallab/tabbyAPI) (recommended)
   - [Ollama](https://ollama.ai)
   - [vLLM](https://vllm.readthedocs.io/)

## With Nebulus Prime

If running alongside [Nebulus Prime](https://github.com/jlwestsr/nebulus-prime), Gantry connects to Prime's Docker network automatically:

```yaml
# docker-compose.yml
networks:
  nebulus:
    external: true
    name: nebulus-prime_ai-network
```

This gives Gantry access to Prime's ChromaDB and TabbyAPI without additional configuration.

## Verify Installation

```bash
# Check services
docker compose ps

# Test backend
curl http://localhost:8000/docs

# Check logs
docker compose logs -f backend
docker compose logs -f frontend
```

## Troubleshooting

### Backend won't start

```bash
# Check logs
docker compose logs backend

# Common fix: ensure data directory exists
mkdir -p data

# Rebuild
docker compose up --build backend
```

### Frontend shows blank page

```bash
# Check VITE_API_URL matches your backend
# Rebuild frontend with correct env
docker compose up --build frontend
```

### ChromaDB connection refused

Ensure ChromaDB is running and accessible from the Docker network:

```bash
# Test from backend container
docker compose exec backend curl http://chromadb:8000/api/v1/heartbeat
```

### LLM not responding

```bash
# Test LLM API directly
curl http://localhost:5000/v1/models

# Check the TABBY_HOST env variable
docker compose exec backend env | grep TABBY
```

## Related Documentation

- [Configuration](Configuration)
- [Quick Start](Quick-Start)
- [Deployment](Deployment)

---

**Last Updated**: February 6, 2026
**Version**: 2.0
