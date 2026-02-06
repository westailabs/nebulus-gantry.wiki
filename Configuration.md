# Configuration

All configuration is done through environment variables, either in a `.env` file or passed directly to Docker Compose.

## Environment Variables

### Required

| Variable | Example | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `sqlite:///./data/gantry.db` | SQLAlchemy connection string |
| `SECRET_KEY` | `a-random-32-char-string` | Session signing secret |
| `TABBY_HOST` | `http://tabby:5000` | LLM API endpoint |

### Optional

| Variable | Default | Description |
|----------|---------|-------------|
| `CHROMA_HOST` | `http://localhost:8000` | ChromaDB endpoint for memory features |
| `SESSION_EXPIRE_HOURS` | `24` | Session cookie lifetime |
| `VITE_API_URL` | `http://localhost:8000` | Backend URL (build-time for frontend) |

## LLM Backend Configuration

Gantry works with any OpenAI-compatible API. Set `TABBY_HOST` to your inference server:

### TabbyAPI (Recommended)

```bash
TABBY_HOST=http://tabby:5000
```

TabbyAPI provides model loading/unloading, which enables Gantry's model switching feature.

### Ollama

```bash
TABBY_HOST=http://ollama:11434
```

### vLLM

```bash
TABBY_HOST=http://vllm:8000
```

### LocalAI / LM Studio

```bash
TABBY_HOST=http://host.docker.internal:1234
```

Use `host.docker.internal` to reach services running on the Docker host.

## Database Configuration

### SQLite (Default)

```bash
DATABASE_URL=sqlite:///./data/gantry.db
```

Zero configuration. Database file stored in the `./data/` volume.

### PostgreSQL

```bash
DATABASE_URL=postgresql://user:password@postgres:5432/gantry
```

### MySQL

```bash
DATABASE_URL=mysql+pymysql://user:password@mysql:3306/gantry
```

SQLAlchemy handles the abstraction — switch databases by changing the connection string.

## ChromaDB Configuration

### Docker Network (with Nebulus Prime)

```bash
CHROMA_HOST=http://chromadb:8000
```

When running on the same Docker network as Nebulus Prime, ChromaDB is accessible by service name.

### External Instance

```bash
CHROMA_HOST=http://192.168.1.100:8000
```

### No ChromaDB

If ChromaDB is unavailable, chat still works but without:
- Long-term memory (vector search)
- Knowledge vault (RAG document search)

## Security Configuration

### SECRET_KEY

**Critical for production.** Generate a strong random key:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### Session Expiry

```bash
SESSION_EXPIRE_HOURS=24    # Default: 24 hours
SESSION_EXPIRE_HOURS=168   # 1 week
SESSION_EXPIRE_HOURS=720   # 30 days
```

### CORS

CORS origins are configured in `backend/main.py`. For production, restrict to your domain:

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://your-domain.com"],
)
```

## Docker Compose Overrides

For production customization, create a `docker-compose.override.yml`:

```yaml
services:
  backend:
    environment:
      - SECRET_KEY=your-production-secret
      - SESSION_EXPIRE_HOURS=8
    restart: always

  frontend:
    restart: always
```

## Related Documentation

- [Installation](Installation)
- [Deployment](Deployment)
- [Architecture](Architecture)

---

**Last Updated**: February 6, 2026
**Version**: 2.0
