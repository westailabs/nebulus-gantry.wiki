# Architecture

Nebulus Gantry is a full-stack web application with a React frontend and FastAPI backend, connected to ChromaDB for vector search and any OpenAI-compatible LLM API for inference.

## System Diagram

```
+-------------------------------------------------------------+
|                    Browser (React SPA)                        |
|  +----------+----------+----------+----------+----------+   |
|  | Chat UI  | Knowledge| Admin    | Settings | Search   |   |
|  |          | Vault    | Panel    |          | (Ctrl+K) |   |
|  +----------+----------+----------+----------+----------+   |
+-----------------------------+--------------------------------+
                              | HTTP / SSE Streaming
+-----------------------------v--------------------------------+
|              FastAPI Backend (:8000)                          |
|  +--------------------------------------------------------+ |
|  | Routers:  /auth  /chat  /admin  /documents  /models    | |
|  +--------------------------------------------------------+ |
|  | Services: Auth | Chat | LLM | Memory | Graph | Docs    | |
|  +--------------------------------------------------------+ |
|                                                               |
|  +-----------+------------+-------------+-------------+      |
|  | SQLite    | ChromaDB   | NetworkX    | LLM API     |      |
|  | (users,   | (vector    | (knowledge  | (streaming  |      |
|  | messages, | embeddings)| graph JSON) | responses)  |      |
|  | docs)     |            |             |             |      |
|  +-----------+------------+-------------+-------------+      |
+---------------------------------------------------------------+
```

## Backend Architecture

### Routers (API Layer)

| Router | File | Endpoints |
|--------|------|-----------|
| **Auth** | `routers/auth.py` | Login, logout, register, session management |
| **Chat** | `routers/chat.py` | Create conversation, send message, stream response |
| **Admin** | `routers/admin.py` | User CRUD, service monitoring, log streaming |
| **Documents** | `routers/documents.py` | Upload, list, delete, search documents |
| **Models** | `routers/models.py` | List models, switch active model |
| **Personas** | `routers/personas.py` | Custom system prompts |

### Services (Business Logic)

| Service | File | Responsibility |
|---------|------|---------------|
| **AuthService** | `services/auth_service.py` | User authentication, session management, bcrypt |
| **ChatService** | `services/chat_service.py` | Conversation CRUD, message persistence |
| **LLMService** | `services/llm_service.py` | OpenAI-compatible API calls, SSE streaming |
| **MemoryService** | `services/memory_service.py` | ChromaDB vector search, context injection |
| **GraphService** | `services/graph_service.py` | NetworkX knowledge graph, entity extraction |
| **DocumentService** | `services/document_service.py` | File processing, chunking, embedding |
| **ModelService** | `services/model_service.py` | LLM model listing and switching |
| **DockerService** | `services/docker_service.py` | Container status, log streaming |
| **ExportService** | `services/export_service.py` | Conversation export (JSON, PDF) |
| **PersonaService** | `services/persona_service.py` | Custom system prompt management |

### Data Layer

| Store | Technology | Data |
|-------|-----------|------|
| **SQLite** | SQLAlchemy 2 | Users, conversations, messages, documents, personas |
| **ChromaDB** | HTTP client | Vector embeddings for semantic search |
| **NetworkX** | JSON persistence | Knowledge graphs with entities and relationships |
| **File system** | `./data/` | SQLite DB, knowledge graph JSON, uploaded files |

## Frontend Architecture

### Pages

| Page | File | Purpose |
|------|------|---------|
| **Chat** | `pages/Chat.tsx` | Main chat interface with message streaming |
| **Admin** | `pages/Admin.tsx` | Admin dashboard with tabs |
| **Login** | `pages/Login.tsx` | Authentication form |
| **Settings** | `pages/Settings.tsx` | User preferences |
| **Personas** | `pages/Personas.tsx` | Persona management |

### Key Components

| Component | Purpose |
|-----------|---------|
| `Layout.tsx` | App shell with sidebar |
| `Sidebar.tsx` | Conversation list, navigation |
| `MessageList.tsx` | Chat message display |
| `MessageInput.tsx` | User input with submit |
| `MessageBubble.tsx` | Individual message rendering (Markdown) |
| `KnowledgeVault.tsx` | Document upload and management |
| `SearchModal.tsx` | Ctrl+K command palette |
| `PersonaSelector.tsx` | System prompt selection |
| `Toast.tsx` | Notification system |

### State Management

Zustand stores in `stores/`:
- **authStore** - User session, login state
- **chatStore** - Conversations, messages, active chat
- **uiStore** - Sidebar state, modals, theme

### API Client

Services in `services/` wrap `fetch()` calls to the backend API with proper auth headers and error handling.

## Data Flow

### Chat Message Flow

```
User types message
    |
    v
MessageInput.tsx --> POST /chat/{id}/messages
    |
    v
ChatRouter --> ChatService.create_message()
    |
    +---> MemoryService.get_relevant_context()  (ChromaDB search)
    +---> GraphService.get_related_entities()    (Knowledge graph)
    +---> LLMService.stream_chat()              (SSE to LLM API)
    |
    v
SSE stream back to browser
    |
    +---> MemoryService.store_embedding()        (Save to vectors)
    +---> GraphService.extract_entities()         (Update graph)
    +---> ChatService.save_response()             (Persist to SQLite)
    |
    v
MessageBubble renders streamed response
```

### Document Upload Flow

```
User uploads file (PDF/DOCX/TXT/CSV)
    |
    v
KnowledgeVault.tsx --> POST /documents/upload
    |
    v
DocumentRouter --> DocumentService.process()
    +---> Extract text (parser per format)
    +---> Chunk text (2000 chars, overlap)
    +---> Generate embeddings
    +---> Store in ChromaDB
    +---> Save metadata to SQLite
    |
    v
Document available for RAG queries
```

## Docker Compose Services

```yaml
services:
  backend:    # FastAPI (:8000)
  frontend:   # React SPA (:3001 -> :3000)
```

The backend connects to external services on the `nebulus` Docker network:
- **ChromaDB** at `http://chromadb:8000`
- **TabbyAPI** at `http://tabby:5000`

These are provided by the [Nebulus Prime](https://github.com/jlwestsr/nebulus-prime) Docker Compose stack.

## Security Architecture

| Layer | Implementation |
|-------|---------------|
| **Authentication** | bcrypt password hashing, session cookies |
| **Session management** | httponly cookies, configurable expiry |
| **CORS** | Configurable origins in `main.py` |
| **SQL injection** | SQLAlchemy parameterized queries |
| **XSS** | React's built-in escaping, Content-Security-Policy |
| **RBAC** | Admin and user roles, route-level checks |
| **Docker** | Socket mounted read-only for service monitoring |

## Related Documentation

- [API Reference](API-Reference)
- [Developer Guide](Developer-Guide)
- [Deployment](Deployment)
- [Configuration](Configuration)

---

**Last Updated**: February 6, 2026
**Version**: 2.0
