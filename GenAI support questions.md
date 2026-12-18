
## API Basics

### HTTP and REST

#### 1. What is a REST API?

A REST API exposes resources (users, orders, files) as URLs and lets you act on them with standard HTTP methods like GET, POST, PUT and DELETE. It is stateless: every request carries everything the server needs (auth, parameters), so the server keeps no memory of earlier calls. That is why it scales easily, since any server instance can handle any request.

#### 2. GET vs POST?

GET reads data. It has no body, should never change anything on the server, and can be cached. POST sends a body and usually creates something or triggers an action. Because GET parameters sit in the URL (and end up in logs and browser history), never put secrets or personal data in them.

#### 3. PUT vs PATCH?

PUT replaces the whole resource with what you send, so any field you leave out gets wiped or reset. PATCH updates only the fields you send. Example: to change just a user's email, PATCH with `{"email": "..."}` is safe, while PUT with only the email could erase their name.

#### 4. What does idempotent mean, and which methods are?

An operation is idempotent if doing it once or ten times leaves the system in the same final state. GET, PUT and DELETE are idempotent. POST is not, so a retried POST (after a timeout, say) can create duplicate orders or charges. The usual fix is an idempotency key.

#### 5. What is an idempotency key?

A unique ID the client sends along with a POST request. If the server sees the same key again, for example because the client retried after a network error, it returns the original result instead of repeating the action. Payment APIs rely on this heavily so a customer is never charged twice.

#### 6. What are the status code families?

2xx means success, 3xx means redirect, 4xx means the client made a mistake, and 5xx means the server failed. In support, the first triage question is "whose side is the problem on?", and the status family usually answers it. 4xx means check the request; 5xx means check the service.

#### 7. 200 vs 201 vs 204?

200 OK means success and the response has a body. 201 Created means a new resource was made, and the response often includes a `Location` header pointing to it. 204 No Content means success with nothing to return, common after a DELETE or an update where the client doesn't need data back.

#### 8. 400 vs 422?

400 Bad Request means the request itself is malformed, like broken JSON or a missing required header. 422 Unprocessable Entity means the request is well-formed but fails validation, like an email field that isn't a valid email. Not every API uses 422; some return 400 for both, so always read the error body.

#### 9. 401 vs 403?

401 means "I don't know who you are": credentials are missing, invalid or expired. 403 means "I know who you are, but you're not allowed to do this". A handy mnemonic is 401 = unauthenticated, 403 = unauthorized. This distinction tells you whether to check the key itself or the permissions attached to it.

#### 10. What do 404 and 410 mean?

404 Not Found means the server has no resource at that URL, which could be a typo, a wrong ID, or something that never existed. 410 Gone means it existed before and has been deliberately and permanently removed. In practice most APIs only use 404.

#### 11. What is a 429 and how do you handle it?

429 Too Many Requests means you exceeded a rate limit. Look for a `Retry-After` header, wait that long, then retry with exponential backoff and jitter. For a lasting fix, reduce request volume by batching or caching, spread calls over time, or ask the provider for a higher limit.

#### 12. 500 vs 502 vs 503 vs 504?

500 means the server hit an unexpected error, usually a bug in the app. 502 Bad Gateway means a proxy or gateway got an invalid response from the server behind it. 503 Service Unavailable means the server is overloaded or down for maintenance. 504 Gateway Timeout means the gateway waited too long for the upstream service. 502 and 504 tell you to look at what sits behind the proxy.

#### 13. What are HTTP headers used for? Name useful ones.

Headers carry metadata about the request or response, separate from the body. Common ones: `Authorization` (credentials), `Content-Type` (body format), `Accept` (format the client wants back), `User-Agent` (who is calling), `Retry-After` (when to retry), and `X-Request-ID` (a tracing ID). When debugging, headers often reveal the real problem before the body does.

#### 14. What is Content-Type and why does a wrong one break things?

It tells the receiver how to parse the body, for example `application/json` or `multipart/form-data`. If you send JSON but the header says something else, or it is missing, many servers reject the request or parse the body as empty. "My JSON arrives empty on the server" is a classic Content-Type symptom.

#### 15. Query params vs path params vs body?

A path parameter identifies a specific resource, like `/users/42`. Query parameters filter, sort or paginate, like `?status=active&page=2`. The body carries the main payload when creating or updating something. A simple rule: path says which thing, query says how to view the list, body says what data to send.

#### 16. What is CORS?

CORS (Cross-Origin Resource Sharing) is a browser rule that stops a web page from calling a different domain unless that server explicitly allows it through response headers. It only affects browsers. So if a call works in curl or Postman but fails in the browser with a CORS error, the fix is on the server's allowed-origins configuration, not in the request itself.

### Auth and security

#### 17. API key vs OAuth vs JWT?

An API key is a simple static secret that identifies the calling application. OAuth 2.0 is a flow for delegated access, where a user lets an app act on their behalf without sharing their password, and it hands out tokens. A JWT is a signed token format that carries claims like user ID and expiry, so a server can verify it without a database lookup. OAuth often uses JWTs as its tokens, so they are not opposites.

#### 18. How is a JWT structured?

Three base64-encoded parts joined by dots: header (algorithm), payload (claims like user ID and expiry), and signature. Anyone can decode and read the payload, so never put secrets in it. The signature only proves the token wasn't tampered with. Expired tokens are a very common cause of sudden 401 errors.

#### 19. A customer says "my API key stopped working". What do you check?

First the status code: 401 suggests the key is invalid, 403 suggests it lacks permission. Then check whether the key was rotated, revoked or expired, whether it is a test key used in production (or the reverse), whether extra spaces or truncation crept in when pasting, and whether it is sent in the correct header. Also check whether anything changed on their side recently.

#### 20. Where should API keys live?

In environment variables or a secrets manager, never hardcoded in source code, committed to git, written to logs, or shipped in front-end code. If a key leaks, revoke and rotate it immediately, then check usage logs for abuse. Mention that you would also add secret scanning in CI to catch leaks early.

#### 21. HTTP vs HTTPS?

HTTPS is HTTP over TLS, which encrypts traffic so credentials and data can't be read or modified in transit. Support-wise, expired, self-signed or mismatched certificates produce SSL errors that look to a customer like "the API is down" even though the server is fine. Checking the certificate expiry date is a quick first step.

### Reliability

#### 22. What is a timeout and which kinds exist?

A timeout is the maximum time you wait before giving up. A connect timeout limits how long you wait to establish the connection, and a read timeout limits how long you wait for the response once connected. LLM calls need longer read timeouts than normal APIs, but never infinite ones, or a stuck call can hang your whole service.

#### 23. How do retries with exponential backoff work?

After a failure you wait, then retry, doubling the wait each time (1s, 2s, 4s, 8s), so you don't hammer a struggling server. Add random jitter so thousands of clients don't all retry at the same instant. Retry only transient failures such as 429, 5xx and timeouts, and set a maximum number of attempts.

#### 24. Which errors should you NOT retry?

Client errors like 400, 401, 403, 404 and 422. The same request will fail the same way every time, so retrying only wastes quota and adds load. Fix the request (data, credentials, URL) instead. The exception is 429, which is client-side but temporary.

#### 25. What is a circuit breaker?

A pattern where, after repeated failures from a dependency, you stop calling it for a short time and fail fast (or return a fallback), then occasionally test whether it has recovered. It prevents a slow or dead dependency from tying up all your threads and dragging the whole service down. This is a common interview topic, so a one-minute explanation is enough.

#### 26. What is rate limiting and why do APIs have it?

Rate limiting caps how many requests a client can make in a time window. It protects the service from overload and abuse and keeps usage fair between customers. Common algorithms are fixed window, sliding window and token bucket. LLM providers often limit both requests per minute and tokens per minute.

#### 27. What is pagination and its common styles?

Pagination returns large result sets in chunks. Offset/limit is simplest but gets slow on big tables and can skip or repeat items if data changes during paging. Page-number is similar. Cursor-based pagination uses a pointer to the last item seen, which is stable and scales better. A support tip: "missing records" complaints often mean the customer only read the first page.

#### 28. Sync vs async APIs?

A synchronous API makes you wait for the result in the same call. An asynchronous one accepts your job, returns a job ID immediately, and you either poll for the status or get a webhook when it finishes. Use async for long-running work, such as batch LLM processing or big report generation, so you don't hit timeouts.

#### 29. What is a webhook?

A webhook is the reverse of polling: the provider sends an HTTP request to your URL when an event happens. When webhooks "don't arrive", check that your endpoint is publicly reachable, returns 2xx quickly, verifies the signature correctly, and handles duplicate deliveries (providers retry, so you must be idempotent). Their delivery logs usually show the response your server gave.

#### 30. What is API versioning?

Versioning lets an API change without breaking existing clients, through a path (`/v1/`, `/v2/`) or a header. A very common support scenario is "it broke after we upgraded": a newer version renamed a field or changed behavior. Comparing the changelog between the old and new version usually finds the cause.

### Data and debugging

#### 31. Why JSON, and what typically goes wrong with it?

JSON is lightweight, human-readable and supported in every language. Typical bugs: trailing commas or comments (not allowed), wrong types (number vs string), missing required fields, `null` versus a missing key, unescaped quotes or special characters, and wrong character encoding. A JSON validator or `python -m json.tool` finds syntax issues fast.

#### 32. How do you debug a failing API call step by step?

Reproduce it with curl or Postman to remove the client code from the equation. Then check, in order: URL and method, headers and auth, body shape, and the response status and error body. Check the provider's status page, then look in logs using the request ID. Change one thing at a time so you know what fixed it.

#### 33. What is a request ID / correlation ID?

A unique identifier attached to each request and logged by every service the request passes through. It lets you find one customer's failing call across gateways, services and queues in seconds. In support, always ask the customer for the request ID (or response headers) from a failed call.

#### 34. What do you do with a vague report like "API is not working"?

Turn it into facts by asking: which endpoint, what exact error or status code, the timestamp with timezone, the request ID, what changed recently, whether it fails always or intermittently, and for a sample request with secrets removed. Good questions early save a lot of back-and-forth later.

#### 35. How do streaming APIs work (SSE)?

With Server-Sent Events the server keeps the HTTP connection open and pushes chunks as they are generated, which is how LLM APIs show text token by token. Typical problems: proxies or load balancers buffering the stream so nothing appears until the end, idle connections being cut after a timeout, and client code not handling partial chunks or a dropped connection.

---

## Production and Debugging

### Incident response basics

#### 1. Production issue reported. What is your first move?

Confirm and scope it before touching anything: who is affected, since when, and how bad (full outage or degraded). Check dashboards and alerts, then communicate early so people know someone is on it. Changing things before you understand the blast radius is how a small incident becomes a big one.

#### 2. What is the difference between mitigation and a root cause fix?

Mitigation stops the damage quickly, for example a rollback, restart, scaling up, or turning off a feature flag. A root cause fix removes the real reason the problem happened, and it can wait until things are stable. The order is always mitigate first, investigate second, since users care about service coming back before they care about why.

#### 3. When do you roll back?

When the issue started right after a deploy or config change and rolling back is safe, meaning no irreversible database migration is involved. It is usually the fastest, lowest-risk mitigation. If rollback isn't possible, fall back to a feature flag or a targeted hotfix.

#### 4. Issue happens every day at 3-4 AM. What do you think?

A fixed daily time points to something scheduled: cron jobs, backups, batch reports, DB maintenance, log rotation, cache expiry, or a partner system's nightly batch. Rollback only helps if a recent deploy caused it, so first check what runs at that hour and how DB and CPU load look then. This was your own interview question, so make this answer sharp.

#### 5. What are severity levels (SEV1/2/3)?

A way to rank urgency. SEV1 is a full outage or data loss, with all hands responding immediately. SEV2 is a major feature broken or many users affected. SEV3 is minor, or a workaround exists. Severity decides response time, who gets paged, and how often updates go out.

#### 6. What is escalation and when do you do it?

Escalation means handing the issue to a more senior person or a specialist team. Do it when impact is high, when you are stuck past an agreed time limit, or when the fix needs access or knowledge you don't have. Escalating early is a good sign, not a weakness, as long as you pass on what you already checked.

#### 7. What do you include in an escalation message?

Impact and affected customers, a timeline, what you already checked, your current hypothesis, relevant logs and request IDs, and exactly what you need from them. One clear message beats a long chat thread, and it saves the next person from repeating your work.

#### 8. What is an SLA vs SLO vs SLI?

SLA is the promise made to the customer, often with penalties if missed. SLO is the internal target, like 99.9% availability. SLI is the actual measured number, like the real success rate this month. SLI is what you measure, SLO is what you aim for, SLA is what you are contractually bound to.

#### 9. What is a postmortem (RCA)?

A written review after an incident covering the timeline, root cause, impact, what worked, what didn't, and action items to prevent a repeat. It is blameless: the goal is to fix the system and process, not to blame a person. Good postmortems turn one outage into lasting improvements.

#### 10. What is the "5 Whys" technique?

Keep asking "why" until you reach a process or system cause instead of a surface symptom. Example: the service crashed (why?) out of memory (why?) an unbounded cache (why?) no size limit was set (why?) our review checklist doesn't cover memory. The last answer is the real fix.

### Logs, metrics and monitoring

#### 11. What are logs, metrics and traces?

Logs are detailed records of individual events. Metrics are numeric time series such as latency or error rate. Traces follow one request across multiple services. A handy way to remember it: metrics tell you something is wrong, traces show where, and logs show why.

#### 12. Which log levels exist and how are they used?

DEBUG, INFO, WARN, ERROR and FATAL, from most detailed to most severe. Production normally runs at INFO or above to limit noise and cost. During an investigation you can temporarily raise one component to DEBUG, then lower it again.

#### 13. How do you search logs efficiently?

Narrow the time window first, then filter by request ID, user, service or error level. Look for the first error in the chain, not the loudest one, since later errors are often side effects. Compare with a healthy time window to see what is actually different.

#### 14. What are the golden signals?

Latency, traffic, errors and saturation. They form a quick health checklist for any service: how fast is it, how much load is it getting, how often is it failing, and how close is it to its limits.

#### 15. What alerts would you set for an API service?

Error rate above a threshold, p95/p99 latency, traffic dropping to near zero (often a sign of an upstream problem), CPU, memory and disk saturation, queue backlog, and dependency failures. Alert on symptoms users feel rather than on every internal blip, or people will start ignoring alerts.

#### 16. Average latency vs p95/p99?

Average hides slow outliers. p95 means 95% of requests were faster than that value, and p99 shows the slowest 1%. Tail latency matters because those slow requests are what unhappy users actually experience, even when the average looks healthy.

#### 17. What is alert fatigue and how do you avoid it?

When too many noisy or unactionable alerts fire, people begin to ignore all of them, including the real ones. Avoid it by alerting only on actionable conditions, tuning thresholds, grouping duplicates, and reviewing alerts regularly to remove or fix noisy ones.

#### 18. Tools you've used or would use for monitoring?

Name what you have genuinely used, for example Grafana, Prometheus, Datadog, CloudWatch, ELK or Loki, Sentry. Be honest about depth. It is better to describe the workflow ("check the dashboard, find the time window, search logs by request ID") than to list tools you only know by name.

### Diagnosing common problems

#### 19. API is slow. What do you check?

First whether it is slow everywhere or only for one endpoint, user or region. Then recent deploys, DB query time, external dependency latency, CPU and memory, queue length and network. Use traces to find which hop is slow rather than guessing.

#### 20. Service returns 500s after a deploy. Steps?

Read the error and stack trace in logs, compare the deploy diff and configuration, and check environment variables, secrets and dependency versions. If impact is high, roll back first and debug afterwards. A new deploy plus new errors is the strongest clue you will get.

#### 21. Intermittent failures, hard to reproduce. How do you approach it?

Look for patterns: time of day, user, region, specific server, payload size. In a load-balanced fleet, one bad instance can cause "random" failures. Also consider timeouts, race conditions and rate limits. Add targeted logging and keep samples of failing requests.

#### 22. Works on my machine, fails in production. Why?

Environment differences: configuration, environment variables, secrets, library versions, data volume, network rules, permissions, or timezone. Compare the two environments side by side before blaming the code.

#### 23. High CPU on a server. Approach?

Identify which process is using it, then check for a runaway loop, a traffic spike, an expensive query or a recent change. Look at the trend: sudden jumps suggest a change or spike, gradual growth suggests a leak or load growth. Mitigate by scaling or restarting, then profile to find the cause.

#### 24. Memory keeps growing until the service dies. What is it?

Most likely a memory leak, such as an unbounded cache, lists that keep growing, or unclosed connections. The telltale sign is memory climbing steadily and dropping back after a restart. Short term, restart on a schedule and set limits. Long term, profile and fix the leak.

#### 25. Disk full. What do you check?

Large log files without rotation, temp files, old backups, core dumps and database growth. Find the biggest directories first, free space safely, then fix the cause with log rotation or a retention policy so it doesn't come back.

#### 26. Database is the bottleneck. What are the usual causes?

Missing indexes, slow or N+1 queries, lock contention, too many connections, large table scans, or a heavy batch job running during peak hours. Start with the slow query log and the connection count.

#### 27. What is a connection pool and what goes wrong without it?

A pool keeps a set of database connections open and reuses them. Without one, every request opens a new connection and the DB hits its connection limit under load. Too small a pool makes requests wait; too large a pool can overload the database.

#### 28. What is a deadlock?

Two transactions each hold a lock the other one needs, so neither can proceed. The database usually detects this and kills one transaction. You reduce deadlocks by keeping transactions short and always locking resources in the same order.

#### 29. A queue is backing up. What do you check?

Whether consumers are running and healthy, whether processing is slower than the arrival rate, and whether a poison message keeps failing and retrying. Check the dead-letter queue, then either scale consumers or fix the failing message.

#### 30. What is a cache and what problems does it cause?

A cache is fast storage for data that is read often. Problems include stale data, a cache stampede when many keys expire at once, and bugs hidden behind cached values. When someone asks "why do I still see old data", check the TTL and the invalidation logic.

#### 31. Third-party API is down and our service breaks. What now?

Check their status page and confirm from your own logs that the failures are upstream (timeouts or 5xx). Use a fallback or cached data if you have it, and tell customers clearly what is happening. Afterwards add timeouts, retries and a circuit breaker so one dependency can't take you down.

#### 32. What are feature flags and why are they useful in incidents?

Feature flags are switches that turn a feature on or off without deploying code. During an incident, disabling the new feature is often faster and safer than a full rollback, and it keeps the rest of the release in place.

### Communication and process

#### 33. How do you talk to an angry customer during an outage?

Acknowledge the impact, then give facts: what you know, what you are doing, and when the next update will come. Don't blame anyone and don't guess at causes. Keep updating on schedule, even when the update is "still investigating", because silence makes people angrier.

#### 34. How do you handle a bug you can't reproduce?

Ask for exact steps, environment, request ID, and screenshots or logs. Compare their setup with one where it works. If you are still stuck, add temporary logging or escalate with everything you collected. Never close it as "cannot reproduce" without that effort.

#### 35. You are on call and get paged at 3 AM. Walk me through it.

Acknowledge the page, check the alert and dashboards to see scope, then look for recent changes. Mitigate first (rollback, restart, feature flag), update stakeholders, and keep a running timeline as you go. The next morning, write the RCA and follow-up actions. If you have a real experience like this, use it as your example.

---

## GenAI Support

Mostly "something broke, what do you check?" scenarios plus the concepts behind them.

### Wrong or bad answers

#### 1. Chatbot started giving wrong answers since yesterday. What do you check?

Start with what changed: a model or provider update, a prompt or system prompt edit, new or updated data in the retrieval index, a config change like temperature, or a new deploy. Pull several bad examples with their full inputs and outputs, compare them with older good ones, and narrow down the change that lines up with the start time.

#### 2. What is a hallucination and how do you reduce it?

A hallucination is when the model confidently produces false or invented content. You reduce it by grounding answers in retrieved documents (RAG), instructing the model to say "I don't know" when the context lacks the answer, lowering temperature, asking for citations, and validating outputs. It can be reduced but not fully eliminated.

#### 3. Same question, different answers each time. Why?

LLMs sample their output, so there is built-in randomness controlled by temperature and top_p. For more consistent results, use a low temperature (or 0) and a fixed seed if the API supports one. Even then, identical output is not guaranteed, so don't build logic that depends on it.

#### 4. Model ignores part of the instructions. What do you try?

Make the instruction clearer and shorter, place the key rule at the start or end of the prompt, add an example, and separate instructions from data using clear delimiters. Also check whether the context is so long that the instructions are buried, which is common with big retrieved documents.

#### 5. What is prompt injection and how is it handled?

Prompt injection is malicious text, in user input or in retrieved documents, that tries to override the system instructions, like "ignore all previous rules". Mitigations include input and output filtering, treating retrieved content as untrusted data, giving tools the least privilege needed, and requiring human approval for risky actions. There is no perfect fix, so defense is layered.

#### 6. Output was supposed to be JSON but is broken. Fix?

Use structured output or JSON mode if the provider offers it, provide a schema and an example, validate the result in code, and retry with the validation error included in the prompt if it fails. Don't rely on the model to "just behave" for anything a program has to parse.

#### 7. The answer is cut off mid-sentence. Why?

Most likely the max output tokens limit was hit; look for a finish reason like `length` in the response. It can also be a dropped stream or a timeout. Raise the limit, shorten the prompt, or ask for a shorter answer.

### RAG problems

#### 8. What is RAG in one minute?

Retrieval-Augmented Generation. You split your documents into chunks, turn them into embeddings (vectors) and store them in a vector database. At query time you embed the question, retrieve the most similar chunks, and put them into the prompt so the model answers from your data instead of from memory alone.

#### 9. What are embeddings?

Numeric vectors that represent the meaning of text, so texts with similar meaning end up close together. Search then compares vectors (usually with cosine similarity) instead of matching exact keywords, which is why "refund policy" can find a chunk that says "money back guarantee".

#### 10. RAG bot says "I don't know" but the document has the answer. Why?

This is almost always a retrieval failure. Chunks may be too big or too small, the document may not be indexed or may be stale, the embedding model may fit the query style poorly, or top-k may be too low. Check which chunks were actually retrieved for that question before blaming the model.

#### 11. How do you debug retrieval vs generation?

Split the pipeline into two stages. Look at the retrieved chunks first: if the right chunk isn't among them, it's a retrieval problem. If the right chunk is there but the answer is still wrong, it's a generation or prompt problem. This one habit saves hours.

#### 12. What is chunking and why does size matter?

Chunking is splitting documents into pieces for indexing. Chunks that are too big dilute the meaning and waste tokens; chunks that are too small lose context. A bit of overlap between neighboring chunks helps keep sentences and ideas from being cut apart.

#### 13. What is top-k and what happens if it is wrong?

Top-k is the number of chunks retrieved per query. Too low and you may miss the chunk with the answer; too high and you add noise and cost, which can confuse the model. It's a setting you tune using real questions.

#### 14. Documents were updated but the bot still gives old info. Why?

The index may not have been refreshed, embeddings may not have been regenerated, old versions may still sit in the vector store, or answers and retrievals may be cached. Check the ingestion pipeline, document timestamps and any cache TTL.

#### 15. What is a vector database and name a few?

A vector database stores embeddings and is optimized for fast similarity search. Examples: Pinecone, Weaviate, Chroma, pgvector (a Postgres extension) and FAISS (a library). The choice depends on scale, hosting preference and how much operations work you want to take on.

### Performance and limits

#### 16. What are tokens and why do they matter for support?

Tokens are the pieces of text a model processes, roughly three quarters of an English word each. Cost, latency and limits are all measured in tokens, counting both input and output. Many support issues (cost spikes, cut-off answers, slow replies) come down to token counts.

#### 17. What is a context window and what happens when you exceed it?

It is the maximum number of tokens (prompt plus response) the model can handle in one call. If you exceed it, the API returns an error or older content has to be dropped. Fixes include summarizing the chat history, retrieving only relevant chunks, and trimming long inputs.

#### 18. Responses are very slow. What do you check?

Model size, prompt length, output length, provider latency or an ongoing incident, network, retries, rate-limit queueing, and sequential calls that could run in parallel. Streaming doesn't make the total faster, but it improves perceived speed a lot.

#### 19. What does streaming do for the user?

It shows tokens as they are generated, so the user sees text appear immediately instead of staring at a spinner until the full answer is ready. Total time is similar, but perceived latency drops significantly.

#### 20. Costs suddenly spiked. How do you investigate?

Break usage down by API key, endpoint, user and model. Look for longer prompts, chat history growing with every turn, retry loops, a switch to a bigger model, a runaway agent loop, or abuse. Fixes include caching, trimming context, using smaller models for easy tasks, and setting budget alerts.

#### 21. How do you lower LLM cost without hurting quality much?

Shorten prompts, cache repeated requests or prompt prefixes, route simple tasks to a cheaper model, limit max output tokens, summarize long history, and batch non-urgent jobs. Measure quality before and after so savings don't quietly hurt answers.

#### 22. Getting 429 errors from the LLM provider. What now?

You've hit a rate limit on requests or tokens per minute. Back off and retry with jitter, queue requests, reduce parallelism, and spread load across keys or regions if the provider allows it. For a lasting fix, request a higher quota.

#### 23. What is temperature?

A setting that controls randomness. Low values (around 0 to 0.3) give focused, repeatable output, while higher values give more varied and creative output. Support, extraction and Q&A tasks usually want low temperature.

### Agents, tools and operations

#### 24. What is an AI agent vs a plain LLM call?

A plain call is one prompt in, one answer out. An agent runs in a loop: the model decides to call tools (search, database, APIs), reads the results, and continues until the task is done. It's more powerful but adds failure modes like infinite loops, wrong tool use and runaway cost.

#### 25. Agent is stuck in a loop or keeps calling the same tool. What do you do?

Read the trace of steps and tool outputs. Common causes are tool errors the model can't interpret, a vague goal, or no stop condition. Add a maximum step limit, make tool error messages clearer, and add guardrails.

#### 26. Tool call fails inside an agent flow. How do you debug?

Check the arguments the model generated (often malformed or the wrong type), the tool's own error message, authentication, and timeouts. Log every tool call with its inputs, outputs and latency so you can replay what happened.

#### 27. What should you log for an LLM app?

Request ID, model and version, the prompt (with sensitive data masked), retrieved chunks, parameters, the output, token counts, latency, errors and user feedback. Without this, a "bad answer" report can't be investigated at all.

#### 28. Provider changed or updated the model and behavior shifted. What do you do?

Pin model versions where possible, keep a set of test prompts (an eval set) to compare behavior before and after a change, and roll back to the previous version if the provider allows it. Then adjust prompts for the new behavior.

#### 29. How do you handle sensitive data (PII) in prompts?

Mask or remove personal data before sending it, avoid logging raw PII, follow the provider's data retention terms, and restrict who can read logs. If a customer asks, explain this plainly and point to the provider's data policy.

#### 30. How do you check that a fix actually improved answer quality?

Build a small set of real failing and passing examples, run them before and after the change, and compare the results. Don't judge from one lucky example. Formal eval frameworks are a bigger topic worth looking up later.

---

## Python Scripting

Small support-style scripts: call, parse, retry, summarize. Try writing each yourself before reading the answer.

#### 1. Call an API and handle errors properly.

```python
import requests

resp = requests.get(url, headers=headers, timeout=10)  # always set a timeout
resp.raise_for_status()   # raises an exception on 4xx/5xx
data = resp.json()
```

Wrap it in `try/except requests.RequestException` to catch timeouts and connection errors. Without `timeout`, a hung server can block your script forever.

#### 2. Add retry with exponential backoff.

```python
import time, random, requests

for attempt in range(5):
    try:
        r = requests.get(url, timeout=10)
        if r.status_code in (429, 500, 502, 503, 504):
            raise requests.RequestException(r.status_code)
        r.raise_for_status()
        break
    except requests.RequestException:
        time.sleep(2 ** attempt + random.random())  # backoff + jitter
```

Retry only transient errors, never 400/401/404, and cap the number of attempts.

#### 3. Read a JSON file and print a field safely.

```python
import json

with open("data.json") as f:
    data = json.load(f)
print(data.get("user", {}).get("name", "unknown"))  # .get avoids KeyError
```

Chained `.get()` with defaults avoids crashes when a key is missing, which is common in real API data.

#### 4. Count errors in a log file.

```python
count = 0
with open("app.log") as f:      # iterates line by line, low memory
    for line in f:
        if "ERROR" in line:
            count += 1
print(count)
```

Reading line by line means it works even for multi-GB logs, unlike `f.read()` which loads everything.

#### 5. Count occurrences of each log level.

```python
from collections import Counter

levels = Counter()
with open("app.log") as f:
    for line in f:
        for lvl in ("INFO", "WARN", "ERROR"):
            if lvl in line:
                levels[lvl] += 1
print(levels.most_common())
```

`Counter` is the cleanest tool whenever you need "how many of each".

#### 6. Extract IP addresses or request IDs from logs with regex.

```python
import re

pattern = re.compile(r"\b\d{1,3}(?:\.\d{1,3}){3}\b")
ips = pattern.findall(line)
```

Compile the pattern once outside the loop. Regex is fine for quick extraction; if the logs are structured JSON, parse them as JSON instead.

#### 7. Parse JSON-lines logs and find the slowest requests.

```python
import json

rows = []
with open("app.jsonl") as f:
    for line in f:
        rows.append(json.loads(line))
slowest = sorted(rows, key=lambda r: r["latency_ms"], reverse=True)[:5]
```

JSON-lines means one JSON object per line, so you parse each line separately rather than the whole file at once.

#### 8. Group errors by status code from a CSV.

```python
import csv
from collections import defaultdict

groups = defaultdict(int)
with open("requests.csv") as f:
    for row in csv.DictReader(f):
        groups[row["status"]] += 1
```

`DictReader` gives each row as a dict keyed by the header, which is easier to read than column indexes.

#### 9. Compute p95 latency from a list of numbers.

```python
import statistics

p95 = statistics.quantiles(latencies, n=100)[94]
```

Be ready to explain why p95 beats the average: the average hides the slow requests that unhappy users actually feel.

#### 10. Send a POST request with a JSON body and an auth header.

```python
import requests

r = requests.post(
    url,
    json={"prompt": "hi"},                          # sets Content-Type for you
    headers={"Authorization": f"Bearer {api_key}"},
    timeout=30,
)
```

Using `json=` instead of `data=` serializes the body and sets the right header automatically. Read `api_key` from an environment variable, never hardcode it.

#### 11. Read an API key from an environment variable.

```python
import os

api_key = os.environ["API_KEY"]   # KeyError if missing, which is good: fail loudly
```

`os.getenv("API_KEY")` returns `None` instead of raising. Failing early with a clear error is usually better than sending a request with no key.

#### 12. Handle pagination until there is no next page.

```python
items, cursor = [], None
while True:
    r = requests.get(url, params={"cursor": cursor}, timeout=10).json()
    items.extend(r["data"])
    cursor = r.get("next_cursor")
    if not cursor:
        break
```

The loop ends when the API stops returning a cursor. Add a maximum page count as a safety net against infinite loops.

#### 13. Run many API calls faster. Which approach?

API calls are I/O-bound, so threads or async work well (processes are overkill).

```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=5) as pool:   # cap workers to respect rate limits
    results = list(pool.map(fetch, urls))
```

Keep the worker count small enough to stay under the provider's rate limit.

#### 14. Write a safe log message that doesn't leak secrets.

```python
import logging

logging.info("calling api for user=%s", user_id)  # log ids, never keys or tokens
```

Log identifiers, not secrets or personal data. Using `%s` arguments instead of f-strings skips the formatting work when that log level is disabled.

#### 15. Find duplicate records in a list.

```python
seen, dupes = set(), set()
for x in ids:
    if x in seen:
        dupes.add(x)
    seen.add(x)
```

Set lookups are O(1), so the whole thing is O(n). A nested loop would be O(n²) and slow on large lists.

#### 16. Write a script that checks if a service is healthy.

```python
import requests

def is_healthy(url):
    try:
        return requests.get(url, timeout=5).status_code == 200
    except requests.RequestException:
        return False
```

A short timeout matters here: a health check that hangs is worse than one that reports "down".

#### 17. Parse a timestamp string and compute the time difference.

```python
from datetime import datetime

t1 = datetime.fromisoformat("2026-12-18T03:10:00")
t2 = datetime.fromisoformat("2026-12-18T03:45:00")
print((t2 - t1).total_seconds() / 60)   # minutes
```

Mention timezones: store and compare timestamps in UTC to avoid surprises, especially when customers and servers are in different regions.

#### 18. Detect ascending, descending or unordered (your L1 question).

```python
def order(a):
    if all(a[i] <= a[i+1] for i in range(len(a)-1)): return "ascending"
    if all(a[i] >= a[i+1] for i in range(len(a)-1)): return "descending"
    return "unordered"
```

Say the edge cases out loud: an empty or single-element array, and equal elements (an all-equal array is both ascending and descending, so decide which label you return and state it). Interviewers like hearing this reasoning.

#### 19. Validate the shape of an LLM's JSON response.

```python
import json

try:
    out = json.loads(text)
    assert {"answer", "sources"} <= out.keys()   # required keys present
except (json.JSONDecodeError, AssertionError):
    ...  # retry with the error message, or fall back
```

Never trust model output blindly. Validate it, and on failure retry with the error included in the prompt or return a safe fallback.

#### 20. Call an LLM API with a timeout, retries and token usage logged.

Narrate it in your own words:

1. Build the request with a low temperature and a cap on max output tokens.
2. Call with a timeout and retry only on 429 and 5xx with backoff.
3. On success, log the model, latency, input and output tokens, and the request ID.
4. On final failure, return a clear fallback message instead of crashing.

Explaining this flow clearly matters more than exact SDK syntax.