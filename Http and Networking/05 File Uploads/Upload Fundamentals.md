# Upload Notes: Fundamentals (Revision)

Part of [[00 Index]] · Next: [[Uploads in Go Gin]]

## 1. The "chunk/multipart" naming trap

| Term | Level | HTTP requests | What's split |
|---|---|---|---|
| `multipart/form-data` | Body format | 1 | Body into fields/files |
| `Transfer-Encoding: chunked` | Transport | 1 | Body streamed in pieces |
| Chunked/resumable upload (S3 multipart, tus) | Strategy | Many | The file across requests |

Same words, different layers. Always ask: **format, delivery, or strategy?**

## 2. multipart/form-data (FormData)

- Body made of parts separated by a boundary; carries files + text fields together.
- Name comes from MIME/email: "multiple parts", not "multiple requests".
- Even a 100 MB file is still one request (TCP splits packets automatically).
- Don't set `Content-Type` manually in the browser; it adds the boundary.

```js
const fd = new FormData(); fd.append("file", file);
fetch("/upload", { method: "POST", body: fd });
```

- **Limits in practice:** Nginx `client_max_body_size` (1 MB default), framework limits, timeouts, no resume.
- **Server side (Express):** Multer parses it. Use disk storage for big files, set `limits` and `fileFilter`.

## 3. Chunked transfer encoding

- HTTP/1.1 feature: send body in pieces when total size is unknown (streaming).
- Still one request. No retry/resume benefit.
- Not used in HTTP/2/3. Node does it automatically if you `res.write()` without `Content-Length`.

## 4. Upload body types

| Type | Use when | Catch |
|---|---|---|
| FormData | Your backend, presigned POST | Needs parser (Multer) |
| Raw binary (`body: file`) | Presigned PUT, S3 parts | One file, metadata in headers/URL |
| JSON + base64 | Tiny files only | ~33% bigger, memory heavy |

Never use FormData with a presigned PUT: the stored file gets corrupted with boundary text.

## 5. Presigned URLs

- Temporary signed link; lets the browser talk to private S3 without credentials.
- Valid for one operation, one key, until expiry. Tampering breaks the signature.
- The user can see and copy it, so design for that.
- Presigned POST supports conditions (size range, type prefix). Presigned PUT only locks exact values.

```js
Conditions: [["content-length-range", 1, 5*1024*1024]]
```

**Safety checklist:** auth first, backend picks a UUID key, short expiry, POST conditions, treat file as untrusted, validate (magic bytes/scan) after upload, mark "approved" only then. `Content-Type` is just a label the client sends.

## 6. Large file upload

Problem: one big request means timeouts, limits, no resume. Solution: chunk + retry + resume.

**S3 multipart flow:**

1. Backend: `CreateMultipartUpload` gives `uploadId`
2. Backend gives a presigned URL per part
3. Browser PUTs parts (raw body, parallel), collects each `ETag`
4. Backend: `CompleteMultipartUpload` with the parts list

- Min part size 5 MB (except last), max 10,000 parts.
- CORS must expose `ETag` (common gotcha). See [[SOP and CORS]].
- Add lifecycle rule to abort incomplete uploads (they cost money).
- Server never touches the bytes, so no Multer here.

## 7. Retry and resume

- **Level 1:** retry the failed chunk with backoff (retry network/5xx, not 403/400). Expired URL means fetch a new one.
- **Level 2:** after interruption, ask what's already uploaded and send only the rest.
- S3: `ListParts`. Persist `uploadId` (localStorage/DB).
- Keep chunk size constant. Re-uploading the same part is safe (overwrites).
- User must re-select the same file (match by name + size).

## 8. Not S3-only

Same pattern everywhere: start, send pieces, finalize, plus a way to check progress.

- S3-compatible (R2, MinIO, Spaces): same S3 code
- GCS: resumable session URL + `Content-Range`
- Azure: Put Block, then Put Block List
- Own server: tus

## 9. Libraries (don't hand-roll)

| Tool | Use for |
|---|---|
| Uppy (`@uppy/aws-s3`) | Browser to S3, UI + retry + resume |
| tus (`tus-js-client` + `@tus/server`) | Own server/storage, open resumable protocol |
| `@aws-sdk/lib-storage` Upload | Server to S3 (runs on server, not browser) |

tus resume: client sends HEAD, gets the offset, continues from there.

## 10. Quick decision guide

```
Small file (<~100 MB), own backend  → FormData + Multer
Direct to S3, small                 → Presigned POST (FormData) w/ conditions
Direct to S3, large                 → S3 multipart + presigned PUT (Uppy)
Large file, own server, no S3       → tus
Always                              → auth, short expiry, validate after upload
```

Continues in [[Uploads in Go Gin]].
