# API Reference

Gantry's backend exposes a RESTful API with SSE streaming. Interactive documentation is available at http://localhost:8000/docs (Swagger UI).

## Authentication

All endpoints (except login) require an authenticated session cookie.

### Login

```bash
curl -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@example.com", "password": "your-password"}' \
  -c cookies.txt
```

### Logout

```bash
curl -X POST http://localhost:8000/auth/logout \
  -b cookies.txt
```

## Chat Endpoints

### List Conversations

```bash
GET /chat/conversations
```

Returns all conversations for the authenticated user.

### Create Conversation

```bash
POST /chat/conversations
Content-Type: application/json

{"title": "New Chat"}
```

### Send Message (Streaming)

```bash
POST /chat/conversations/{id}/messages
Content-Type: application/json

{"content": "Hello, what can you help me with?"}
```

Returns an SSE stream with the AI response. Events:

| Event | Data | Description |
|-------|------|-------------|
| `message` | `{"token": "Hello"}` | Streamed token |
| `done` | `{"message_id": "..."}` | Stream complete |
| `error` | `{"detail": "..."}` | Error occurred |

### Get Conversation History

```bash
GET /chat/conversations/{id}/messages
```

### Delete Conversation

```bash
DELETE /chat/conversations/{id}
```

### Export Conversation

```bash
GET /chat/conversations/{id}/export?format=json
GET /chat/conversations/{id}/export?format=pdf
```

## Document Endpoints

### Upload Document

```bash
POST /documents/upload
Content-Type: multipart/form-data

file: <binary>
```

Supported formats: PDF, DOCX, TXT, CSV

### List Documents

```bash
GET /documents/
```

### Delete Document

```bash
DELETE /documents/{id}
```

### Search Documents

```bash
POST /documents/search
Content-Type: application/json

{"query": "search terms", "n_results": 5}
```

## Model Endpoints

### List Available Models

```bash
GET /models/
```

Returns models from the configured LLM API.

### Switch Model

```bash
POST /models/switch
Content-Type: application/json

{"model_id": "model-name"}
```

## Admin Endpoints

All admin endpoints require `role=admin`.

### List Users

```bash
GET /admin/users
```

### Create User

```bash
POST /admin/users
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "secure-password",
  "role": "user",
  "display_name": "New User"
}
```

### Update User

```bash
PUT /admin/users/{id}
Content-Type: application/json

{"role": "admin", "display_name": "Updated Name"}
```

### Delete User

```bash
DELETE /admin/users/{id}
```

### Service Status

```bash
GET /admin/services
```

Returns Docker container status for all services.

### Stream Logs

```bash
GET /admin/logs/{service}
```

Returns SSE stream of service logs.

## Persona Endpoints

### List Personas

```bash
GET /personas/
```

### Create Persona

```bash
POST /personas/
Content-Type: application/json

{
  "name": "Code Assistant",
  "system_prompt": "You are an expert programmer...",
  "description": "Helps with coding tasks"
}
```

### Update Persona

```bash
PUT /personas/{id}
Content-Type: application/json

{"name": "Updated Name", "system_prompt": "..."}
```

### Delete Persona

```bash
DELETE /personas/{id}
```

## Error Responses

All errors follow a consistent format:

```json
{
  "detail": "Error description"
}
```

Common HTTP status codes:

| Code | Meaning |
|------|---------|
| 400 | Bad request (invalid input) |
| 401 | Not authenticated |
| 403 | Forbidden (insufficient role) |
| 404 | Resource not found |
| 500 | Internal server error |

## Related Documentation

- [Architecture](Architecture)
- [Admin Dashboard](Admin-Dashboard)
- [Developer Guide](Developer-Guide)

---

**Last Updated**: February 6, 2026
**Version**: 2.0
