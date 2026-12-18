---
tags: [system-design, architecture, interview, ddd]
status: learning
last-reviewed: 2026-11-05
---
# Monolith vs Microservices and Bounded Contexts

## Quick theory

### Bounded Context (Domain-Driven Design)
- A bounded context is an explicit boundary inside which one domain model and one vocabulary are consistent.
- The same word can mean different things in different contexts. Example: **Customer** is a lead with a pipeline stage in Sales, an account with invoices and payment methods in Billing, and a person with tickets in Support.
- **Ubiquitous language:** inside a context, each term has exactly one meaning, shared by devs and domain experts.
- **Context map:** shows how contexts relate (shared kernel, customer/supplier, conformist, anti-corruption layer).
- Bounded context is a logical/semantic boundary. Microservice is a deployment boundary. They are not the same thing.
- Subdomains (core, supporting, generic) belong to the problem space. Bounded contexts belong to the solution space.

### Monolith
One codebase, one deployable unit, usually one database.
- **Pros:** simple to build, test, deploy and debug. ACID transactions and joins. Fast early development.
- **Cons:** scaling is all-or-nothing, long builds, tight coupling over time, one bug can bring down everything, team coordination gets hard as it grows.

### Microservices
Many small, independently deployable services, each owning its own data, usually mapped to one bounded context.
- **Pros:** independent deployment and scaling, team autonomy, fault isolation, flexible tech choices.
- **Cons:** network failures, eventual consistency, no cross-service joins, heavy operational overhead (tracing, logging, CI/CD, orchestration), harder testing.

### Modular Monolith (middle path)
- One deployable, but split into modules that match bounded contexts, with strict public interfaces and no cross-module database access.
- Gives most of the design discipline of microservices without the distributed-systems cost. A good module can later be extracted into a service.

### Rule of thumb
A service should own its data and map to one bounded context. If two services must always change and deploy together, they probably belong in one.

## Interview Q&A

**Q1. What is a bounded context?**
A boundary within which a domain model and its terms have one consistent meaning. For example, "Customer" means a lead in Sales, an account holder in Billing and a ticket raiser in Support. Instead of one giant shared Customer class, each context has its own model, and they translate between each other where needed.

**Q2. Is a bounded context the same as a microservice?**
No. A bounded context is a logical boundary about meaning and language. A microservice is a physical deployment boundary. One context can live as a module inside a monolith, or be implemented by more than one service. Ideally a service maps to one context, which is why contexts are the best guide for where to split.

**Q3. What is ubiquitous language?**
A shared vocabulary used by developers and domain experts inside one bounded context, reflected directly in code, class names and conversations. Inside the context, each term means exactly one thing, which reduces misunderstandings.

**Q4. What are the main advantages of a monolith?**
Simple development, deployment and debugging. In-process calls are fast and reliable. You get ACID transactions and joins. It is easy to refactor and test end to end. It's the fastest way to ship when the team is small and the domain isn't well understood yet.

**Q5. What are the main disadvantages of a monolith as it grows?**
Long build and deploy times, tight coupling between parts, merge conflicts and coordination overhead across many developers, inability to scale one hot component independently, and a larger blast radius when something fails.

**Q6. What are the real costs of microservices?**
- Network calls can fail or be slow, so you need timeouts, retries and circuit breakers.
- Data is split across services, so you get eventual consistency and no joins.
- Operational overhead: CI/CD per service, monitoring, distributed tracing, centralized logging, versioning of APIs.
- Harder testing: contract tests and integration environments.
- Needs a team with DevOps maturity.

**Q7. When would you choose a monolith over microservices?**
For an early-stage product, a small team, or when domain boundaries are still unclear. Wrong service boundaries are expensive to fix in microservices but cheap to fix in a monolith. Start simple and split later when there is a real need (team size, scaling, deployment independence).

**Q8. What is a modular monolith and why is it popular?**
A single deployable app organized into modules aligned with bounded contexts, with strict public interfaces and each module owning its own data. It enforces good boundaries without the distributed-systems overhead, and a well-bounded module can later be extracted into a service with little rework.

**Q9. What is a distributed monolith?**
A system split into services that are still tightly coupled: they must be deployed together, share a database, or call each other synchronously in long chains. It has all the costs of microservices (network, operations) with none of the independence benefits. It usually happens when you split by technical layer or arbitrary size instead of by bounded context.

**Q10. How do you handle data consistency across microservices?**
Each service owns its data, so you can't use one ACID transaction across them. Common approaches:
- **Saga pattern:** a sequence of local transactions, each with a compensating action if a later step fails.
- **Eventual consistency** through events published to a message broker.
- **Outbox pattern** to publish events reliably along with a local DB commit.

You also design to avoid cross-service transactions where possible.

**Q11. Synchronous vs asynchronous communication between services: when to use which?**
- **Synchronous (REST/gRPC):** when the caller needs an immediate response. Simple, but creates runtime coupling and cascading failures if a downstream service is slow or down.
- **Asynchronous (Kafka/RabbitMQ events):** when the work can happen later or multiple services need to react. Loosely coupled and more resilient, but harder to debug and reason about, and you must handle duplicates and ordering.

**Q12. How would you migrate a monolith to microservices?**
Use the strangler fig pattern: put a facade (API gateway or proxy) in front of the monolith, then extract one bounded context at a time into a new service and route its traffic to it, leaving the rest in the monolith. Start with a well-bounded module, ideally one with clear data ownership. Avoid a big-bang rewrite. Over time the monolith shrinks or disappears.

## One-line revision
- Bounded context = meaning boundary. Microservice = deployment boundary.
- Start with a monolith or modular monolith. Split when there's real pain.
- Microservices trade simplicity for independence. You pay in network, data consistency and ops.
- Split by bounded context, not by technical layer, or you get a distributed monolith.
- Know these by name: saga, outbox, API gateway, strangler fig, circuit breaker.

## Tips for answering
- Lead with the trade-off, not the definition ("it depends on team size and domain clarity").
- Use one concrete example (Customer in Sales vs Billing).
- Mention a pain point from your own project if you have one.
- If asked about something you haven't used (CQRS, event sourcing, service mesh), say "I understand the idea but haven't used it in production" rather than bluffing.

## Related
[[notification-system]], [[messaging-queues-and-streams]], [[cap-pacelc-consistency]]
