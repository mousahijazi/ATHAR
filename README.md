# ATHAR

ATHAR is a personal intelligent agent built around an existing local language model. It is not intended to remain a simple chatbot. The long-term goal is a modular, owner-controlled agent that can support software development and personal workflows with persistent memory, bounded tools, task planning, and controlled execution.

ATHAR will be developed incrementally. The language model is one replaceable component, not the whole system. Later stages may add interfaces, local knowledge, productivity workflows, and hardware/sensor support, but no capability will be treated as unrestricted authority.

## Project constraints

- JavaScript ES Modules on Node.js; no TypeScript.
- Ollama with `qwen3:4b` as the initial model candidate; do not silently substitute another model.
- SQLite is the chosen direction for future local persistence; the Node.js integration is not yet selected.
- No required paid AI API, cloud model, or remote database.
- Start with a CLI and keep application logic independent of the interface.
- Stage 2 introduces limited tools and application permission checks; it does not grant unrestricted shell or filesystem access.
- Writes, deletes, command or script execution, external transmission, and physical actuation require explicit owner approval before execution. Reading is permitted only through explicitly allowlisted tools and boundaries.
- Persistent memory is deferred to Stage 3, with SQLite integration and owner controls.

## Planning documents

- [Initial use cases](./docs/use-cases.md)
- [System boundaries](./docs/system-boundaries.md)
- [Privacy and permissions](./docs/privacy-and-permissions.md)
- [Technical baseline](./docs/technical-baseline.md)
- [Architecture decisions](./docs/architecture-decisions.md)
- [Risks and open decisions](./docs/risks-and-open-decisions.md)
- [Roadmap and acceptance criteria](./docs/roadmap.md)

The current work is Stage 1: project definition and technical baseline. Stage 2 must wait for the owner's review and approval of the Stage 1 documents.
