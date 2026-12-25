# Assistant Service Design Plan (Draft)

Status: draft for review. No implementation exists yet.

## Goal

Add a separate LLM-backed assistant service that answers natural-language questions about available
events using retrieval-augmented generation (RAG) over a vector store. The purpose is also to learn
the design, so the service is built in thin slices.

## Requirements analysis

Stated requirements:

- R1: LLM integration lives in a separate service, not inside `ticket-order-api`.
- R2: The service has knowledge about available activities (events), using RAG with a vector store.
- R3: The work is also a learning exercise, so the design must be explicit and built in small,
  inspectable slices.

Derived functional requirements:

- F1: Answer natural-language questions about published events, with source event IDs.
- F2: Keep the knowledge base in sync with published, updated, and deleted events.
- F3: Say so when the knowledge base cannot answer, instead of inventing facts.

Derived non-functional requirements:

- N1: Independence: the platform keeps working when the assistant is down or slow.
- N2: Privacy: drafts, users, and orders never enter the knowledge base.
- N3: Observability: metrics and correlation IDs, without logging prompts or secrets.
- N4: Fit the monorepo conventions: scoped `AGENTS.md`, Makefile targets, Compose entry, changelogs.
- N5: Replaceable parts: LLM, embeddings, and vector store sit behind interfaces.

Assumptions to confirm:

- A1: The first audience is customers browsing events, not organizers or admins.
- A2: Answers are read-only. The assistant does not create orders or modify data.
- A3: Event volume is small (thousands, not millions), so pgvector is sufficient.
- A4: English-only content for the first version.

Risks:

- Retrieval quality decides answer quality, so retrieval is validated before the LLM is added.
- Embeddings provider choice is open and affects cost, privacy, and vector dimensions.
- Staleness between sync runs can return outdated prices or dates, so answers should link to the
  live event page.

## 1. Service ownership

- The assistant service is its own bounded context. It owns knowledge documents, embeddings, and LLM
  calls.
- It does not own events, orders, or users. Those stay in `ticket-order-api`.
- It must not read the API's database directly.

## 2. Ingestion options

| Option | How | Trade-off |
|---|---|---|
| Shared DB | Service reads the API tables | Fast, but couples schemas and breaks module independence |
| API pull | Service periodically calls the published-events endpoint | Simple and decoupled, data is stale between syncs |
| Events | API publishes event lifecycle events, service consumes them | Most decoupled, needs a broker |

Recommendation: API pull with a periodic sync first. The service keeps its own copy of the
knowledge, so a later move to events does not change its design.

## 3. RAG pipeline

Write path (offline indexing):

`event data -> text document -> chunk -> embed -> vector store`

Read path (online question):

`question -> embed -> similarity search (top-k) -> build prompt -> LLM -> answer + sources`

Design points:

- One document per event with a consistent text template: title, date, venue, price, description.
- Keep structured fields (price, date) as metadata for filtering. Extract filters from the question,
  then run the vector search inside them (hybrid filtering).
- Ground the prompt: answer only from retrieved context, say so when context is insufficient, and
  return source event IDs.

## 4. Service contract

- Expose a small API such as `POST /ask`.
- Return the answer plus referenced event IDs, not copied event data.
- The web app fetches event details from `ticket-order-api`, which stays the source of truth.

## 5. Failure and security

- Use timeouts and degrade gracefully. The platform must work when the assistant is down.
- Index only published events. Drafts must never reach the knowledge base.
- Do not index user or order data unless per-user access filtering is designed first.
- Protect the endpoint with session auth or a service token. Record metrics but not prompts.

## 6. Open decisions

1. Language: Java with Spring AI (matches the repo) or Python (richer RAG ecosystem).
2. Vector store: pgvector for the first version (recommended), in the service's own database.
3. Ingestion: API pull first (recommended).
4. Embeddings provider: Anthropic has no embeddings API, so a separate provider or local model is
   needed. Verify current options and model IDs against the provider docs before deciding.

## 7. Build slices

1. Service skeleton with health check, scoped `AGENTS.md`, Makefile and Compose entries.
2. Ingestion: sync published events, embed, and store.
3. Retrieval only: inspect search results without an LLM to judge retrieval quality.
4. Add the LLM for grounded answers with sources.
5. Web "ask" panel using a generated client (separate PR).

## Repository rules to honor

- New service needs its own scoped `AGENTS.md` and root Makefile participation.
- Contract changes start in `contracts/openapi/...` before implementation.
- Ask for approval before installing any dependency.
- Commit messages use `MODULE#123 - description`, and changelogs are updated per module and root.
