# ATHAR Architecture Decision Records

These records capture decisions approved for the planning baseline. They are intentionally concise; new evidence may justify a superseding decision, but implementation should not silently change a recorded constraint.

## ADR-001: Use JavaScript ES Modules on Node.js

- **Status:** Accepted
- **Decision:** Use JavaScript only, with Node.js and ES Modules. Do not use TypeScript.
- **Reason:** This matches the owner's experience and explicit project constraint, keeping the initial system understandable and avoiding a compilation step.
- **Consequence:** Validate runtime inputs and provider responses explicitly; do not rely on static TypeScript checks.

## ADR-002: Keep inference local-first through Ollama

- **Status:** Accepted for the initial implementation
- **Decision:** Use Ollama as the initial local model runtime and do not require a paid or cloud AI service.
- **Reason:** Local operation and privacy are primary requirements, and internet access is limited.
- **Consequence:** The initial application depends on a local Ollama service being available. Keep model integration behind a provider contract so a later provider decision does not reshape the conversation core.

## ADR-003: Treat `qwen3:4b` as the initial model candidate

- **Status:** Accepted for evaluation; quality not yet validated
- **Decision:** Use the installed `qwen3:4b` identifier for the initial local evaluation; do not silently substitute another model.
- **Reason:** The owner specified this candidate, and `ollama list` confirmed it is installed in the current environment.
- **Consequence:** Measure answer quality, latency, context behavior, and resource use before treating it as the release model. Revisit only with reported evidence and owner approval.

## ADR-004: Start with a CLI

- **Status:** Accepted
- **Decision:** Build the first interface as a command-line application.
- **Reason:** A CLI keeps the first product small, avoids frontend complexity, and exercises the same conversation core a future interface can reuse.
- **Consequence:** Keep user interaction separate from provider and conversation logic; defer React/Next.js until there is a demonstrated need.

## ADR-005: Use SQLite as the initial persistent-storage direction

- **Status:** Accepted direction; integration undecided
- **Decision:** Use SQLite for future local persistent data; do not use MongoDB or a remote database for the initial system.
- **Reason:** A local relational database suits a single-owner application and avoids operating a separate database service.
- **Consequence:** Select a Node.js binding only when the memory/storage stage starts. Re-evaluate the built-in `node:sqlite` stability and compare Windows/Node 24 support of maintained native packages before adding a dependency.

## ADR-006: Isolate model access behind a small provider contract

- **Status:** Accepted architectural constraint
- **Decision:** The conversation core calls a provider interface; the initial Ollama adapter and a deterministic mock implement that contract.
- **Reason:** Provider-specific HTTP details should not spread across the CLI, session handling, or tests. A mock permits reliable tests without a live model.
- **Consequence:** Keep the contract minimal and based on actual conversation needs. Do not introduce a plugin framework or generic multi-provider routing system in advance.

## ADR-007: Keep the first assistant advisory and session-only

- **Status:** Accepted for the first useful version
- **Decision:** The initial assistant does not persist conversations, invoke tools, access files, or execute actions.
- **Reason:** This delivers useful conversational workflows while deferring data retention and action-permission risks until they have an explicit design.
- **Consequence:** Persistent memory, tool registration, orchestration, and external services require separate approved stages and acceptance criteria.

## Decisions intentionally deferred

- Node.js SQLite integration package.
- Final model choice after local quality and performance testing.
- Memory schema, write/approval policy, retention, encryption, export, and deletion details.
- Tool permission levels and approval UX.
- GUI technology and local API boundary.
- Document ingestion formats and whether embeddings are needed.
- Any cloud provider, synchronization, productivity integration, or hardware protocol.
