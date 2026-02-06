# Nebulus Gantry Wiki

Welcome to the **Nebulus Gantry** documentation. Gantry is a production-ready, self-hosted AI chat interface with long-term memory, RAG (Retrieval-Augmented Generation), and enterprise admin features.

**Built with:** React 19 + FastAPI + ChromaDB + NetworkX

## Quick Links

### Getting Started
- [Installation](Installation)
- [Configuration](Configuration)
- [Quick Start](Quick-Start)

### Features
- [Knowledge Vault](Knowledge-Vault) - Document upload and RAG search
- [Long-Term Memory](Long-Term-Memory) - Vector search and knowledge graphs
- [Admin Dashboard](Admin-Dashboard) - User management, model switching, logs
- [Conversation Management](Conversation-Management) - Search, pin, export chats

### Technical
- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Developer Guide](Developer-Guide)
- [Deployment](Deployment)

## Features Overview

| Feature | Description |
|---------|-------------|
| **Chat Interface** | Dark-themed, Claude.AI-inspired UI with SSE streaming |
| **Knowledge Vault** | Upload PDF, DOCX, TXT, CSV for RAG-powered answers |
| **Long-Term Memory** | ChromaDB vectors + NetworkX knowledge graphs |
| **Multi-User Auth** | Role-based access (admin/user) with session cookies |
| **Admin Panel** | User management, model switching, Docker monitoring |
| **Model Switching** | Hot-swap LLMs without restart (TabbyAPI integration) |
| **Conversation Export** | JSON and PDF formats |
| **Search** | Ctrl+K command palette across all conversations |
| **276 Tests** | Comprehensive backend test coverage |

## Architecture at a Glance

```
Browser (React 19 SPA)
    |
    | HTTP / SSE Streaming
    v
FastAPI Backend (:8000)
    |
    +---> SQLite (users, messages, documents)
    +---> ChromaDB (vector embeddings, semantic search)
    +---> NetworkX (knowledge graphs, entity relationships)
    +---> LLM API (TabbyAPI, Ollama, vLLM - OpenAI-compatible)
```

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React 19, TypeScript, Vite 7 | Modern SPA with hot reload |
| **Styling** | Tailwind CSS v4 | Utility-first, dark theme |
| **State** | Zustand | Lightweight global state |
| **Backend** | FastAPI 0.109, Python 3.12 | Async API with auto docs |
| **ORM** | SQLAlchemy 2 | Type-safe database queries |
| **Database** | SQLite (default) | Zero-config, file-based |
| **Vectors** | ChromaDB | Semantic search & embeddings |
| **Graphs** | NetworkX | Entity relationship mapping |
| **Auth** | Session cookies, bcrypt | Secure, httponly sessions |
| **Streaming** | SSE (Server-Sent Events) | Real-time chat responses |
| **Containers** | Docker Compose | Orchestrated deployment |

## Access Points

| Service | URL | Purpose |
|---------|-----|---------|
| **Frontend** | http://localhost:3001 | Chat interface |
| **Backend API** | http://localhost:8000 | REST + SSE endpoints |
| **API Docs** | http://localhost:8000/docs | Interactive Swagger UI |

## Related Projects

| Project | Description |
|---------|-------------|
| [Nebulus Prime](https://github.com/jlwestsr/nebulus-prime) | Linux AI infrastructure (Docker, TabbyAPI, NVIDIA GPU) |
| [Nebulus Edge](https://github.com/jlwestsr/nebulus-edge) | macOS AI appliance (MLX, Apple Silicon) |
| [Nebulus Core](https://github.com/jlwestsr/nebulus-core) | Shared Python library and CLI framework |

---

**Last Updated**: February 6, 2026
**Version**: 2.0
