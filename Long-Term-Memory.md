# Long-Term Memory

Gantry's memory system gives the AI persistent context across conversations. It combines vector search (ChromaDB) with knowledge graphs (NetworkX) for rich, contextual awareness.

## How Memory Works

### Two Memory Systems

| System | Technology | What It Stores | How It's Used |
|--------|-----------|----------------|---------------|
| **Vector Memory** | ChromaDB | Conversation embeddings | Semantic similarity search |
| **Knowledge Graph** | NetworkX | Entities and relationships | Structured relationship lookup |

### Memory Flow

```
User sends message
    |
    v
Memory Retrieval (before LLM call)
    +---> ChromaDB: Find similar past conversations
    +---> NetworkX: Find related entities/facts
    |
    v
Context Injection (added to LLM prompt)
    |
    v
LLM generates response (with memory context)
    |
    v
Memory Storage (after response)
    +---> ChromaDB: Embed conversation turn
    +---> NetworkX: Extract and store entities
```

## Vector Memory (ChromaDB)

### What Gets Stored

Every conversation turn (user message + AI response) is embedded and stored in ChromaDB. This creates a searchable history of all interactions.

### Semantic Search

When a new message arrives, the memory service:
1. Embeds the user's message
2. Searches ChromaDB for the most similar past turns
3. Returns the top N most relevant conversation fragments
4. These are injected as context before the LLM prompt

This means the AI can recall relevant information from weeks or months ago, even across different conversations.

### Cross-Conversation Memory

Unlike simple conversation history, vector memory spans all conversations. If a user discussed project deadlines in January, the AI can recall that context in a February conversation about the same project.

## Knowledge Graph (NetworkX)

### Entity Extraction

After each AI response, the graph service analyzes the conversation for:
- **Entities**: People, organizations, projects, concepts
- **Relationships**: "works at", "manages", "depends on", "is part of"

### Graph Structure

```
[User: John] --works_at--> [Company: Acme Corp]
[Project: Alpha] --managed_by--> [User: John]
[Project: Alpha] --depends_on--> [Project: Beta]
```

### Graph Queries

When processing a new message, the graph service:
1. Identifies entities mentioned in the message
2. Traverses the graph for related entities
3. Returns structured context about relationships
4. This supplements the vector search results

### Persistence

Knowledge graphs are stored as JSON files in `./data/`. They persist across container rebuilds via Docker volume mounts.

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `CHROMA_HOST` | `http://localhost:8000` | ChromaDB server URL |

### Memory Behavior

Memory injection is automatic — no configuration needed. The system:
- Retrieves top 5 most relevant past turns per message
- Injects graph context for recognized entities
- Limits total context to avoid exceeding LLM context windows

## Disabling Memory

Memory features require ChromaDB. If ChromaDB is unavailable:
- Chat still works (without memory context)
- Knowledge graphs still function (local JSON storage)
- A warning is logged about degraded memory

## Related Documentation

- [Knowledge Vault](Knowledge-Vault)
- [Architecture](Architecture)
- [Configuration](Configuration)

---

**Last Updated**: February 6, 2026
**Version**: 2.0
