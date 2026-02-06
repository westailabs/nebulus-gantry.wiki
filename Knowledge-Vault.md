# Knowledge Vault

The Knowledge Vault is Gantry's built-in RAG (Retrieval-Augmented Generation) system. Upload documents and the AI will use them to provide grounded, citation-backed answers.

## Supported Formats

| Format | Extension | Parser |
|--------|-----------|--------|
| PDF | `.pdf` | PyPDF2 / pdfplumber |
| Word | `.docx` | python-docx |
| Text | `.txt` | Plain text |
| CSV | `.csv` | Pandas |

## How It Works

```
Document Upload
    |
    v
Text Extraction (format-specific parser)
    |
    v
Smart Chunking (2000 chars with overlap)
    |
    v
Embedding Generation (ChromaDB)
    |
    v
Vector Storage (searchable)
    |
    v
Ready for RAG queries
```

### Chunking Strategy

Documents are split into chunks of approximately 2000 characters with overlap to preserve context at chunk boundaries. This ensures:
- Chunks are large enough to contain meaningful context
- Overlap prevents information loss at split points
- Each chunk gets its own vector embedding

### Query Flow

When you ask a question:

1. Your question is embedded into a vector
2. ChromaDB finds the most similar document chunks
3. Relevant chunks are injected into the LLM prompt as context
4. The LLM generates an answer grounded in your documents
5. Source citations reference specific chunks

## Using the Knowledge Vault

### Upload Documents

1. Click the **Knowledge Vault** icon in the sidebar
2. Drag and drop files or click to browse
3. Documents are processed automatically
4. Processing status shown in real-time

### Query Documents

Simply ask questions in the chat. When relevant documents exist, the AI will:
- Reference specific passages from your uploads
- Provide source citations
- Distinguish between document-grounded and general knowledge answers

### Manage Collections

- View all uploaded documents and their chunk counts
- Delete documents when no longer needed
- Documents persist across container rebuilds (stored in `./data/` volume)

## API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `POST` | `/documents/upload` | Upload a new document |
| `GET` | `/documents/` | List all documents |
| `DELETE` | `/documents/{id}` | Delete a document |
| `POST` | `/documents/search` | Search document chunks |

### Upload Example

```bash
curl -X POST http://localhost:8000/documents/upload \
  -H "Cookie: session=your-session-cookie" \
  -F "file=@report.pdf"
```

### Search Example

```bash
curl -X POST http://localhost:8000/documents/search \
  -H "Content-Type: application/json" \
  -H "Cookie: session=your-session-cookie" \
  -d '{"query": "quarterly revenue figures", "n_results": 5}'
```

## Persistence

All uploaded documents and their embeddings are stored in:
- **Metadata**: SQLite database (`./data/gantry.db`)
- **Vectors**: ChromaDB (external service)
- **Original files**: `./data/uploads/` (optional)

The `./data/` directory is mounted as a Docker volume, so documents survive container rebuilds.

## Related Documentation

- [Long-Term Memory](Long-Term-Memory)
- [Architecture](Architecture)
- [API Reference](API-Reference)

---

**Last Updated**: February 6, 2026
**Version**: 2.0
