---
tags: [testing, go, interview, qa]
---
# 6. Quick interview Q&A

**Q: What's a table-driven test and why is it idiomatic in Go?**
A slice of input/expected structs run in a loop as subtests with `t.Run`. Less duplication, named cases, easy to extend, and individual cases can be run with `-run`. See [[02 Table-Driven Tests]].

**Q: Difference between `t.Error` and `t.Fatal`? `assert` vs `require`?**
`Error` marks failure and continues; `Fatal` stops the test. Testify's `assert` maps to the first, `require` to the second. Use `require` for preconditions (e.g. `err == nil`) so later lines don't panic on nil.

**Q: What does `t.Helper()` do?**
Marks the function as a test helper so failure messages report the caller's file and line instead of the helper's.

**Q: How do you run one specific test or subtest?**
`go test -run 'TestName/subtest_name'`. Spaces in names become underscores.

**Q: How do you test code that depends on a database?**
Unit-level: put the DB behind an interface and mock/fake it. Integration-level: run against a real DB (Testcontainers) to test SQL, schema, and constraints.

**Q: Mock vs fake vs stub?**
Stub: canned return values. Fake: simplified working implementation (in-memory). Mock: records and verifies interactions.

**Q: gomock vs testify/mock?**
gomock generates typed mocks (compile-time safety, automatic verification via controller). testify/mock is hand-written or generated with mockery, uses string method names, and needs an explicit `AssertExpectations`. See [[03 Mocking Interfaces]].

**Q: Why not mock everything?**
Over-mocking couples tests to implementation, makes refactors break tests, and gives false confidence because mocks can't reveal real DB or network behavior.

**Q: Why Testcontainers over SQLite or a shared test DB?**
Same engine and version as production, isolated per run, no manual setup, reproducible in CI. See [[05 Testcontainers - Go]].

**Q: How do you keep slow integration tests from slowing developers?**
Build tags or `testing.Short()` to separate them, share one container per suite, reset data with truncate/rollback, and run the full set in CI.

**Q: How do you check for data races in tests?**
`go test -race ./...`.

**Q: How do you measure coverage?**
`go test -cover` or `-coverprofile=c.out` then `go tool cover -html=c.out`. High coverage doesn't guarantee good tests; focus on meaningful assertions.

**Q: What is `TestMain` for?**
Package-level setup/teardown, such as starting a shared container, then `os.Exit(m.Run())`.

---
Previous: [[05 Testcontainers - Go]] | Up: [[00 Go Testing - Index]]
