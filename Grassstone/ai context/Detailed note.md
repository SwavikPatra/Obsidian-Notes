---

## title: AI Context Service - Document to Vector (gRPC + Qdrant) tags: [interview, project, rag, embeddings, grpc, qdrant] status: verified-against-code updated: 2026-12-22

# AI Context Service (Python gRPC + Qdrant)

> [!info] How to use this note **Part A** is the detailed explanation: read it to actually understand the design and the reasons behind it. **Part B** is the quick revision sheet: read it the night before an interview.

---

# PART A - DETAILED EXPLANATION

## A1. What problem does this service solve?

The Go backend lets users upload files (PDF, DOCX, Excel). The product wants **semantic search** over them: find files by _meaning_, not by exact keywords. A search for "refund policy" should find a document that says "money-back terms".

To do that, each file must be turned into an **embedding**: a long list of numbers (here 1024 of them) that captures the meaning of the text. Texts with similar meaning get vectors that sit close together, and a **vector database** (Qdrant) is built to find the nearest ones fast.

This service is the bridge: file in, vector stored, ID out.

## A2. The big picture (who talks to whom)

```
User -> Go backend -> (gRPC stream) -> Python AI service -> Qdrant
                 ^                          |
                 |---- vector_id -----------|
Go saves vector_id in Postgres
```

- **Go** owns users, uploads and business logic.
- **Python service** owns the ML part: text extraction and embedding.
- **Qdrant** owns vector storage and similarity search.
- **Postgres** (on the Go side) remembers which `vector_id` belongs to which file.

**Why split Go and Python?** Go is great for web backends (fast, simple deployment, good concurrency). The embedding libraries (SentenceTransformers, PyTorch) live in Python. Instead of fighting that, each language does what it is best at, and they talk over a typed contract.

## A3. The stack

- **Language/server:** Python gRPC server on port 50051 (`app/main.py` calls `serve_grpc()`).
- **Embedding model:** `BAAI/bge-large-en-v1.5`, loaded with SentenceTransformer, runs on CPU, outputs **1024 dimensions**, cached in `./models`.
- **Vector store:** Qdrant over HTTP (cloud Qdrant), collection `ai_context_documents`.
- **Caller:** the Go backend.
- The README is outdated (it describes an older design). Trust the code, not the README.

## A4. The four RPCs

|RPC|What it does|
|---|---|
|`VectorizeText`|Embed one piece of text, return the vector|
|`VectorizeTextBatch`|Embed many texts in one call|
|`Health`|Health check|
|`ProcessDocument`|Bidirectional stream: file in, `vector_id` out|

There is **no delete RPC** (the proto defines only these four).

## A5. Walking through ProcessDocument step by step

Main code: `app/grpc/ai_context_server.py`.

1. **Go streams the file.** It sends raw byte pieces plus `record_id`, `tenant_id` and a metadata map. (:175)
2. **Service reassembles the file** from the pieces into one file. (:328)
3. **Text extraction** from PDF, DOCX or Excel. (:345)
4. **Embedding:** `embed_text()` calls `model.encode(text)` **once** on the full text. (:370, `app/core/embeddings.py:66`)
5. **Insert into Qdrant:** one point (vector + payload) is sent with a PUT. (`app/core/qdrant_client.py:130-148`)
6. **Response to Go:** `DocumentResponse` with `vector_id`, `vector`, `status="completed"`, a 500-char preview and the text length.

> [!tip] Analogy Imagine mailing a long book to a librarian in several boxes (step 1). The librarian tapes it back together (2), reads it (3), writes one short summary card (4), files the card in a cabinet (5), and sends you the card number (6). You write that number in your own notebook (Postgres).

## A6. Key design decisions and the "why" behind them

### Why gRPC streaming instead of REST?

Files can be big. A single huge request is memory-hungry and fragile. Streaming sends the file in pieces, and the **proto file** gives a strict typed contract between Go and Python, so both sides agree on field names and types. gRPC is also compact (binary) and fast.

### Why does the word "chunk" appear if there is no chunking?

Two different meanings, which is a classic source of confusion:

- **Transfer chunks** (what this code does): pieces of _bytes_ so the file can travel over gRPC. They are glued back into one file.
- **RAG chunks** (what this code does _not_ do): pieces of _text_ that each get their own embedding.

If an interviewer says "so you chunk the documents?", answer carefully: "I stream the file in byte chunks, but I embed the document as a whole."

### Why one vector per file?

It is the simplest first version: one file, one vector, one ID. Easy to store and easy to map back to a record. It works well for **short documents**. The cost is on long ones (see A7).

### Why does the service generate the ID itself?

`point_id = str(uuid.uuid4())` in `qdrant_client.py:130`. The service creates the UUID, inserts with it, and returns it. Some comments in the code claim Qdrant auto-generates it, but that is inaccurate. Practical effect: the ID is known immediately, so Go can store it in Postgres in the same flow.

### Why store `tenant_id` and `record_id` in the payload?

The payload is metadata attached to the vector. With `tenant_id` you can restrict a search to one tenant's data (important for multi-tenant products, so customers never see each other's files). With `record_id` you can trace a vector back to the source record in Go's database. Payload = `tenant_id`, `record_id`, `file_name`, `source`, plus every key from Go's metadata map. There is no text snippet and no explicit `user_id`.

### Why BGE-large?

It is a strong open embedding model, runs locally, and has no per-call API cost. No code comment explains the choice, so do not invent a reason in an interview. Say: "a strong open model that we could run ourselves."

## A7. The weak spots (know these before they ask)

### 1) No chunking or truncation logic

The full text goes straight into `encode()`. Embedding models have a maximum input length. BGE models read about **512 tokens** (roughly a page or two of text). Anything past that is cut off by the model's own config, **silently**. The repo never sets a max length, so this is inherited behavior.

Result: for a 40-page PDF, only the beginning is represented. A search for something on page 30 will not find it.

Second problem: even without truncation, one vector for a whole document **blurs** many topics into one average meaning. Chunking gives finer search ("which passage answers this?").

### 2) No delete path

The service can insert but not remove. If a user deletes a file, its vector stays in Qdrant as an **orphan** and can still show up in search. Unless Go deletes directly in Qdrant, this is a data-hygiene bug (and a privacy one).

### 3) Loose ends

- `upsert_vector_with_id()` exists but is never called (dead code).
- Nothing is running now: no listener on 50051 and no local Qdrant. `server.log` shows the last run on 2026-07-31 with one successful `sample_docs.docx`.
- Recent commits are staging CI/CD and Helm deployment work.

## A8. How I would improve it (the interview follow-up)

**Chunking:** split the extracted text into overlapping passages, embed each, and store them all with the same `record_id` (and a chunk index). Search then returns the best _passages_, and you can show the source file.

```python
# Sketch only (NOT in the repo): simple overlapping chunker by words
def chunk_text(text, size=300, overlap=50):
    words = text.split()
    step = size - overlap  # overlap keeps context across boundaries
    return [" ".join(words[i:i + size]) for i in range(0, len(words), step)]
```

**Delete:** add a `DeleteDocument` RPC. With chunking, you would not store many IDs; you delete by **payload filter** on `record_id`:

```python
# Sketch of the Qdrant REST body for POST /collections/ai_context_documents/points/delete
{"filter": {"must": [{"key": "record_id", "match": {"value": "<record_id>"}}]}}
```

One call removes every vector of that file.

**Also worth adding:** a payload index on `record_id` and `tenant_id` so filters stay fast, and a token-length check so truncation is never silent.

(Interview-relevant: chunk size and overlap tradeoffs, and why overlap exists.)

## A9. Honest framing for interviews

- Say what the code supports. Do not claim production use; nothing evidences it.
- Verify in git which parts you personally wrote before saying "I built" for a specific part.
- Strong honest line: "It's one embedding per document, which is simple but loses detail on long files. I know the next step is chunking plus a delete path."

---

# PART B - QUICK REVISION

> [!summary] One-liner A Python gRPC service that receives uploaded files from a Go backend, extracts the text, embeds the **whole document as one vector** with BAAI/bge-large-en-v1.5, stores it in Qdrant, and returns a `vector_id` that Go keeps in Postgres.

## B1. Stack

- Python gRPC server, port 50051 (`app/main.py`, `serve_grpc()`).
- Model: `BAAI/bge-large-en-v1.5`, SentenceTransformer, CPU, **1024 dims**.
- Store: **Qdrant** (cloud, HTTP), collection `ai_context_documents`.
- Caller: Go backend. README is outdated; trust the code.

## B2. RPCs

- `VectorizeText`, `VectorizeTextBatch`, `Health`, `ProcessDocument` (bidirectional stream).
- No delete RPC.

## B3. Flow (5 lines)

1. Go streams **byte chunks** + `record_id`, `tenant_id`, metadata to `ProcessDocument`.
2. Chunks are reassembled; text extracted (PDF / DOCX / Excel).
3. Full text embedded **once** into 1024 floats (no truncation or chunking in code).
4. One point with a locally generated UUID + payload PUT to Qdrant.
5. Go gets `vector_id` + vector + 500-char preview + text length, and stores the ID in Postgres.

Key code: `ai_context_server.py` (:175, :328, :345, :370, :388), `embeddings.py:66`, `qdrant_client.py:130-148`.

## B4. Must-remember facts

- Chunks = **bytes**, not RAG text chunks.
- **One vector per file.** ID is ours: `uuid4()`.
- Payload: `tenant_id`, `record_id`, `file_name`, `source` + Go metadata. No snippet, no `user_id`.
- Preview (first 500 chars) is only in the response, not stored or embedded.

## B5. Why these choices

- **Go + Python:** web logic in Go, ML ecosystem in Python.
- **gRPC streaming:** big files in pieces, typed proto contract.
- **ID in Postgres:** maps file to vector for lookup and cleanup.
- **tenant_id / record_id:** tenant filtering and tracing back to the record.
- **BGE-large:** strong open model, local, no API cost (no code comment states a reason).

## B6. Honest limits (say these first)

- **No chunking:** BGE reads about 512 tokens, the rest is silently cut; long files only partly searchable.
- **No delete path:** orphan vectors after file deletion, unless Go deletes in Qdrant directly.
- `upsert_vector_with_id()` is never called.
- Not running now; last log run 2026-07-31 (one `sample_docs.docx`).
- Verify git authorship before saying "I built" for a specific part.

## B7. The 60-second story

> "Our Go backend needed semantic search over user-uploaded files. I worked on a Python gRPC service for it: Go streams the file in byte chunks, the service reassembles it, extracts text from PDF, DOCX or Excel, embeds it with BGE-large into a 1024-dim vector, and stores it in Qdrant with tenant and record metadata. It returns a UUID that Go saves in Postgres. It is one vector per document, which is simple but loses detail on long files, so the next steps would be chunking the text into passages, one vector per chunk with a shared record_id, and a delete RPC."

## B8. Likely questions

- **Why one vector per file?** Simple first version; fine for short docs, weak for long ones.
- **What breaks on long files?** Truncation at about 512 tokens; later content is invisible to search.
- **How would you add chunking?** Overlapping passages, one embedding each, `record_id` + chunk index in every payload.
- **How would you delete a file?** New RPC; delete by `record_id` payload filter in Qdrant.
- **Why gRPC over REST?** Streaming, typed contract, efficient binary transport.
- **Why store the ID in Postgres?** Link a file record to its vector for cleanup and lookup.
- **Is it in production?** Not evidenced. Say what the logs support.

## B9. Glossary

- **Embedding:** numbers capturing text meaning; similar text, nearby vectors.
- **Chunking:** splitting a document into passages so each gets its own vector.
- **Payload (Qdrant):** metadata attached to a vector, filterable at search time.
- **Bidirectional stream (gRPC):** both sides send messages over one open call.
- **Orphan vector:** a vector whose source file no longer exists.

## B10. Look up later

- Chunking strategies and overlap (interview-relevant)
- One vector per doc vs chunking tradeoff in RAG (interview-relevant)
- Qdrant payload filters and delete by filter
- Hybrid search and rerankers

Related: [[Interview Prep]] [[Trip Planner Project]]