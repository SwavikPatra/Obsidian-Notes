---

## title: AI Context Service - Document to Vector (gRPC + Qdrant) tags: [interview, project, rag, embeddings, grpc, qdrant] status: verified-against-code updated: 2026-12-18

# AI Context Service (Python gRPC + Qdrant)

> [!summary] One-liner A Python gRPC service that receives uploaded files from a Go backend, extracts the text, embeds the **whole document as one vector** with BAAI/bge-large-en-v1.5, stores it in Qdrant, and returns a `vector_id` that Go keeps in Postgres.

## 1. Stack

- Python gRPC server, port 50051 (`app/main.py` starts `serve_grpc()`).
- Embedding model: `BAAI/bge-large-en-v1.5` via SentenceTransformer, CPU, **1024 dims**, cached in `./models`.
- Vector store: **Qdrant** over HTTP (cloud Qdrant), collection `ai_context_documents`.
- Caller: Go backend (main backend).
- README is outdated (describes an older FastAPI/Celery/Pinecone design). Trust the code, not the README.

## 2. RPCs exposed

|RPC|What it does|
|---|---|
|`VectorizeText`|Embed one piece of text|
|`VectorizeTextBatch`|Embed many texts|
|`Health`|Health check|
|`ProcessDocument`|Bidirectional stream: file in, vector_id out|

No delete RPC exists in the proto (only these 4).

## 3. Flow of ProcessDocument

1. Go streams **raw file byte chunks** plus `record_id`, `tenant_id`, and a metadata map.
2. Service reassembles the chunks into one file.
3. Extracts text (PDF / DOCX / Excel).
4. `embed_text()` runs `model.encode(text)` once, on the full text.
5. One point is PUT to Qdrant with a payload.
6. Go gets a `DocumentResponse` back.

Key code: `app/grpc/ai_context_server.py` (:175 stream, :328 reassemble, :345 extract, :370 embed, :388 insert), `app/core/embeddings.py:66`, `app/core/qdrant_client.py:130-148`.

## 4. Important details

- **Chunks = bytes, not text chunks.** The word "chunk" here means gRPC transfer pieces, not RAG chunks.
- **One vector per file.** Exactly one Qdrant point per upload.
- **ID is ours:** `str(uuid.uuid4())` in `qdrant_client.py:130`, not Qdrant-generated (some comments in the code wrongly say otherwise).
- **Payload:** `tenant_id`, `record_id`, `file_name`, `source`, plus every key from Go's metadata map. No text snippet and no explicit `user_id`.
- **Response to Go:** `vector_id`, `vector`, `status="completed"`, `extracted_text_preview` (first 500 chars, preview only, not stored), `extracted_text_length`.

## 5. Why these design choices

- **Go + Python split:** Go handles web and business logic; the embedding ecosystem lives in Python.
- **gRPC streaming:** files can be large, so stream in pieces instead of one huge message; typed contract via proto.
- **Vector ID stored in Postgres by Go:** lets the backend map a file to its vector later (for removal or lookup).
- **tenant_id and record_id in payload:** supports filtering per tenant and finding a vector by its source record.
- **BGE-large:** strong open model, runs locally, no per-call API cost. No code comment explains the choice, so do not invent a reason.

## 6. Honest limits (say these first)

- **No chunking or truncation logic.** Full text goes straight to `encode()`. BGE models read about 512 tokens, so SentenceTransformer silently cuts the rest. For long documents only the beginning is searchable. Max length is not configured anywhere in the repo.
- **No delete path.** Vectors can be inserted but not removed through this service. Check whether Go deletes directly in Qdrant, otherwise deleted files leave orphan vectors.
- **`upsert_vector_with_id()` exists but is never called.**
- **Not running now.** No listener on 50051, no local Qdrant. `server.log` last run: 2026-07-31, one successful `sample_docs.docx` document.
- **Recent commits** are staging CI/CD and Helm deployment work.
- Verify in git who wrote what before saying "I built" for any specific part.

## 7. The 60-second story

> "Our Go backend needed semantic search over user-uploaded files. I worked on a Python gRPC service for it: Go streams the file in byte chunks, the service reassembles it, extracts text from PDF, DOCX or Excel, embeds it with BGE-large into a 1024-dim vector, and stores it in Qdrant with tenant and record metadata. It returns a UUID that Go saves in Postgres. It is one vector per document, which is simple but loses detail on long files, so the next steps would be chunking the text into passages, one vector per chunk with a shared file_id, and a delete RPC."

## 8. Likely questions

- **Why one vector per file?** Simple first version; works for short docs, weak for long ones.
- **What breaks on long files?** Truncation at about 512 tokens, so later content is invisible to search.
- **How would you add chunking?** Split text into overlapping passages, embed each, store `file_id` in every payload, search returns passages.
- **How would you delete a file?** Delete by `file_id` payload filter (or by stored point IDs) in Qdrant, called from a new RPC.
- **Why gRPC over REST?** Streaming for large files, typed proto contract, efficient binary transport.
- **Why store the ID in Postgres?** To link a file record to its vector for cleanup and lookup.
- **Is it in production?** Not evidenced. Say what the logs support.

## 9. Glossary

- **Embedding:** a list of numbers capturing text meaning; similar text gives nearby vectors.
- **Chunking:** splitting a document into passages so each gets its own vector.
- **Payload (Qdrant):** metadata attached to a vector, filterable at search time.
- **Bidirectional stream (gRPC):** both sides send messages over one open call.
- **Orphan vector:** a vector whose source file no longer exists.

## 10. Look up later

- Chunking strategies and overlap (interview-relevant)
- One vector per doc vs chunking tradeoff in RAG (interview-relevant)
- Qdrant payload filters and delete by filter
- Hybrid search and rerankers

Related: [[Interview Prep]] [[Trip Planner Project]]