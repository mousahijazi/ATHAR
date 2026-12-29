# ATHAR Architecture Decision Records

These records distinguish owner-approved project constraints from proposed designs and deferred decisions. "Owner-approved" means the owner explicitly established the constraint. It does not mean the Stage 1 document package has been approved as a whole.

## ADR-001: Use JavaScript ES Modules on Node.js

- **Status:** Owner-approved
- **Decision:** Use JavaScript only, with Node.js and ES Modules. Do not use TypeScript.
- **Reason:** This matches the owner's experience and explicit project constraint, keeping the initial system understandable and avoiding a compilation step.
- **Consequence:** Validate runtime inputs and provider responses explicitly; do not rely on static TypeScript checks.

## ADR-002: Keep inference local-first through Ollama

- **Status:** Owner-approved
- **Decision:** Use Ollama as the initial local model runtime and do not require a paid or cloud AI service.
- **Reason:** Local operation and privacy are primary requirements, and internet access is limited.
- **Consequence:** The initial application depends on a local Ollama service being available. Keep model integration behind a provider contract so a later provider decision does not reshape the conversation core.

## ADR-003: Treat `qwen3:4b` as the initial model candidate

- **Status:** Owner-approved candidate; final model approval unresolved
- **Decision:** Use the installed `qwen3:4b` identifier for the initial local evaluation; do not silently substitute another model.
- **Reason:** The owner specified this candidate, and `ollama list` confirmed it is installed in the current environment.
- **Consequence:** Measure answer quality, latency, context behavior, and resource use before treating it as the release model. Revisit only with reported evidence and owner approval.

## ADR-004: Start with a CLI

- **Status:** Owner-approved
- **Decision:** Build the first interface as a command-line application.
- **Reason:** A CLI keeps the first product small, avoids frontend complexity, and exercises the same conversation core a future interface can reuse.
- **Consequence:** Keep user interaction separate from provider and conversation logic; defer React/Next.js until there is a demonstrated need.

## ADR-005: Use SQLite as the initial persistent-storage direction

- **Status:** Owner-approved direction; Node.js library requires technical evaluation
- **Decision:** Use SQLite for future local persistent data; do not use MongoDB or a remote database for the initial system.
- **Reason:** A local relational database suits a single-owner application and avoids operating a separate database service.
- **Consequence:** Select a Node.js binding only when the memory/storage stage starts. Re-evaluate the built-in `node:sqlite` stability and compare Windows/Node 24 support of maintained native packages before adding a dependency.

## ADR-006: Keep the model and provider replaceable

- **Status:** Owner-approved requirement
- **Owner-approved constraint:** ATHAR's application logic must not be tightly coupled to one specific language model or model provider. The model and provider must be replaceable. This is preserved for every implementation stage.
- **Preserved runtime approach:** Ollama remains the initial local model runtime, and `qwen3:4b` remains the initial candidate subject to evaluation.
- **Proposed implementation decision:** The exact provider contract, interface design, adapter structure, dependency boundaries, and implementation details remain subject to technical review. The provider contract will not be treated as owner-approved by this ADR.
- **Reason:** Provider-specific HTTP details should not spread across the CLI or application core, and a replacement model/provider should not require rewriting the whole application.
- **Consequence:** A provider abstraction may be implemented in Stage 2 if it remains minimal and testable. A mock provider may support deterministic tests. Do not introduce a plugin framework or generic multi-provider routing system unless a later approved use case requires it.

## ADR-007: Add limited tools and permissions in Stage 2

- **Status:** Owner-approved Stage 2 scope
- **Decision:** Stage 2 will include a limited, explicitly defined tool system and application-level permission checks. It will not grant unrestricted shell or filesystem access or let model output itself grant permissions.
- **Reason:** ATHAR must begin controlled agent capabilities while keeping the initial scope small and testable.
- **Consequence:** Tool registration, policy checks, input validation, owner approval for consequential operations, and allowed/disallowed tests are required Stage 2 deliverables. Additional capabilities require later scope approval.

## ADR-008: Defer persistent memory to Stage 3

- **Status:** Owner-approved scope decision
- **Decision:** Persistent memory is not implemented in Stage 1 or Stage 2. Stage 3 will use SQLite through a selected Node.js library and provide owner-controlled creation, retrieval, update, deletion, backup, export, and privacy controls.
- **Reason:** Persistent memory is central to ATHAR but should be introduced incrementally with explicit lifecycle and approval policies.
- **Consequence:** Stage 2 conversation context remains bounded and session-only.

## Decisions intentionally deferred

- Node.js SQLite integration package.
- Final model choice after local quality and performance testing.
- Memory schema, write/approval policy, retention, encryption, export, and deletion details.
- Tool permission levels and approval UX.
- GUI technology and local API boundary.
- Document ingestion formats and whether embeddings are needed.
- Any cloud provider, synchronization, productivity integration, or hardware protocol.
