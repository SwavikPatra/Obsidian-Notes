---
tags: [golang, index, interview]
---
# Go Interview Prep: Index

Target: backend developer, 1.5-2 years of experience (basic to mid level, only hints for advanced topics). Docker, Redis, JWT and system design have their own notes outside this folder.

## 1. Language fundamentals (asked in almost every interview)
- [[01-types-slices-maps]]: zero values, `iota`, slices and the `append` gotchas, maps, strings/runes, structs, named types
- [[02-functions-defer-errors]]: closures and the loop-variable fix, `defer`, `panic`/`recover`, error wrapping with `Is`/`As`, packages and `init`
- [[03-pointers-interfaces-memory]]: value vs pointer, method sets, interfaces and the nil gotcha, embedding, escape analysis, GC
- [[04-generics-modules-tooling]]: generics and constraints, `go.mod`/`go.sum`/MVS, project layout, everyday tooling

## 2. Concurrency (the topic they dig into)
- [[05-concurrency-runtime-channels]]: goroutines, the GMP scheduler, channels and `select`
- [[06-concurrency-sync-context-race]]: mutex, atomic, `sync.Pool`, `context`, data races and `-race`
- [[07-concurrency-patterns]]: worker pools, `errgroup`, pipelines, semaphores, goroutine leaks

## 3. Backend practice
- [[08-http-and-resilience]]: `http.Client`/`Server`, timeouts, graceful shutdown, middleware, retries, circuit breaker
- [[09-database-sql]]: connection pool, queries, transactions, NULLs, N+1
- [[10-testing-json-logging]]: table-driven tests, `httptest`, JSON, `slog`, config, `pprof`

## 4. Revision
- [[11-interview-qa-and-star]]: rapid-fire Q&A, coding exercises, production checklist, and the OAuth STAR story

## Suggested study order
1. Notes 01 to 03 first. They are the first 20 minutes of most interviews.
2. Notes 05 to 07, which is where follow-up questions go deep.
3. Notes 08 to 10 for the practical, "have you built real services" questions.
4. Note 04 in between, as it is lighter.
5. Finish with 11 the night before, and write the coding exercises by hand.

## Know these cold
- Slice header and the `append` gotcha, nil map write panic
- `defer` order, `errors.Is`/`As`, `%w`
- Method sets and the nil-interface gotcha
- Channel operation matrix, who closes, `select` randomness
- Data race definition, `-race`, mutex vs atomic vs channel
- `ctx` cancellation, `defer cancel()`, bounded worker pool shutdown
- `http.Client` reuse and timeouts, graceful shutdown
- `database/sql` pool settings, `rows.Close()`, transactions
