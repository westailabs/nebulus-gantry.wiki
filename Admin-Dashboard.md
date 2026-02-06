# Admin Dashboard

The admin dashboard provides user management, model switching, service monitoring, and real-time log streaming.

## Accessing the Dashboard

1. Log in with an admin account
2. Click the **Admin** link in the sidebar
3. The dashboard has multiple tabs for different functions

## User Management

### Create Users

```bash
# Via CLI
docker compose exec backend python -c "
from backend.services.auth_service import AuthService
from backend.database import get_engine, get_session_maker
engine = get_engine()
Session = get_session_maker(engine)
db = Session()
auth = AuthService(db)
user = auth.create_user(
    email='user@example.com',
    password='secure-password',
    role='user',
    display_name='New User'
)
print(f'Created: {user.email}')
db.close()
"
```

### Roles

| Role | Permissions |
|------|------------|
| **admin** | Full access: user management, model switching, service control, logs |
| **user** | Chat, knowledge vault, conversation management, settings |

### User Operations

- **List all users** with email, role, creation date
- **Update user** role, display name, password
- **Delete user** and their conversation history
- **Reset password** for any user

## Model Switching

Switch between loaded LLM models without restarting services:

1. Go to the **Models** tab
2. View available models from the LLM API
3. Click a model to set it as active
4. All new conversations use the selected model

This integrates with TabbyAPI's model loading/unloading API. Models can be swapped in seconds.

## Service Monitoring

The admin panel shows Docker container status for all services in the Nebulus stack:

| Info Displayed | Description |
|---------------|-------------|
| **Container name** | Service identifier |
| **Status** | Running, stopped, restarting |
| **Uptime** | How long the container has been running |
| **Resource usage** | CPU and memory consumption |

### Docker Socket

The backend connects to the Docker socket (`/var/run/docker.sock`) to query container status. This is mounted read-only in the Docker Compose configuration.

## Real-Time Logs

Stream logs from any service directly in the browser:

1. Go to the **Logs** tab
2. Select a service (backend, frontend, LLM)
3. Logs stream in real-time
4. Search and filter log entries

## API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET` | `/admin/users` | List all users |
| `POST` | `/admin/users` | Create a user |
| `PUT` | `/admin/users/{id}` | Update a user |
| `DELETE` | `/admin/users/{id}` | Delete a user |
| `GET` | `/admin/services` | List Docker containers |
| `GET` | `/admin/logs/{service}` | Stream service logs (SSE) |

All admin endpoints require an authenticated session with `role=admin`.

## Related Documentation

- [Architecture](Architecture)
- [Configuration](Configuration)
- [API Reference](API-Reference)

---

**Last Updated**: February 6, 2026
**Version**: 2.0
