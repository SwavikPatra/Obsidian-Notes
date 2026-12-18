# Upload Notes Part 2: Go Gin (Revision)

Part of [[00 Index]] · Previous: [[Upload Fundamentals]]

## 1. Go Gin: basic upload

- `c.FormFile()` + `c.SaveUploadedFile()` for simple uploads.
- `MaxMultipartMemory` = how much stays in RAM before spilling to temp files on disk. It is **not** a max upload size.
- Max size: `http.MaxBytesReader(c.Writer, c.Request.Body, 100<<20)`.

```go
c.Request.Body = http.MaxBytesReader(c.Writer, c.Request.Body, 100<<20)
```

## 2. Streaming without RAM (Gin)

- `c.FormFile()` parses the whole form first. `c.Request.MultipartReader()` reads part by part.
- `io.Copy` moves ~32 KB at a time from network to file, so RAM stays constant for any file size.
- Text fields must come **before** the file in FormData.
- Raw body (no FormData): `io.Copy(out, c.Request.Body)`.

```go
reader, _ := c.Request.MultipartReader()
part, _ := reader.NextPart(); io.Copy(out, part)
```

## 3. Streaming vs chunked encoding

- **Streaming** = how the server consumes data (saves RAM).
- **Chunked encoding** = how the sender delivers data (protocol level).
- Independent: low memory comes from streaming code, not from chunked encoding.
- Go's `net/http` handles chunked encoding automatically.

## 4. Disk vs RAM

- Server = CPU + RAM + disk (permanent storage, like your laptop's SSD).
- RAM is fast but temporary. Disk is slower but persistent and large.
- Files go to disk; never store file bytes in the DB, store only path/key + metadata.
- Disk is finite (monitor and clean temp files).
- In Docker/K8s, container files vanish on restart unless a volume is mounted. Multiple instances = separate disks.

## 5. Safe disk write

- Write to a temp name, then rename / insert DB row only after `io.Copy` succeeds.
- Delete the partial file on failure.
- Use a UUID filename, never the client's (path traversal risk).
- Detect real type with `http.DetectContentType`, don't trust the `Content-Type` header.

## 6. Disk → S3 pattern

```
Client → server (stream to disk) → upload to S3 → delete local → save S3 key in DB
```

- Disk is a temporary landing spot.
- Go SDK `manager.Uploader` uses multipart automatically and streams from file.
- Validate (size, type, scan) before moving to S3.
- For big files, do the S3 upload in a background worker; return "processing" quickly.
- Alternatives: stream request straight to S3, or skip the server with presigned URLs.

## 7. Three ways frontend can send (via your server)

| Option | How | Retry/resume |
|---|---|---|
| Whole file at once | One request (FormData/raw) | Restart from 0 |
| Own chunking | Chunk endpoint + merge + status check | Per chunk |
| tus | Library splits, retries, resumes | Automatic |

## 8. tus in Go

- Server: `tusd` (Go), mountable in Gin with `gin.WrapH`.
- Client sends PATCH per chunk; on resume sends HEAD to get the offset.
- On finish, a hook (`PostFinish`/`CompleteUploads`) runs: validate → upload to S3 → delete local → save key in DB.
- `tusd` also has `s3store`, which writes chunks straight to S3 and skips local disk.

## 9. Quick decision guide

```
Small file, stable network      → FormData to Gin
Large file, own server, resume  → tus (tusd)
Large file, skip server         → presigned S3 multipart (Uppy)
Always                          → auth, size limit, UUID name, validate, cleanup
```

See also: [[Upload Fundamentals]]
