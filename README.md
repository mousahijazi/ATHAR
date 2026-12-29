# ATHAR

ATHAR is a local-first personal intelligent assistant built around an existing language model. Its purpose is to help its owner with software development, project planning, and organizing information while keeping the application understandable, modular, and under the owner's control.

The model is one replaceable component of ATHAR, not the whole system. The first useful version is a local CLI assistant with no tools or persistent memory.

## Project constraints

- JavaScript ES Modules on Node.js; no TypeScript.
- Ollama with `qwen3:4b` as the initial local model candidate.
- SQLite is the chosen direction for future local persistence; the Node.js integration is not yet selected.
- No required paid AI API, cloud model, or remote database.
- No filesystem, shell, or application actions in the first useful version.

## Planning documents

- [Initial use cases](./docs/use-cases.md)
- [System boundaries](./docs/system-boundaries.md)
- [Privacy and permissions](./docs/privacy-and-permissions.md)
- [Technical baseline](./docs/technical-baseline.md)
- [Architecture decisions](./docs/architecture-decisions.md)
- [Risks and open decisions](./docs/risks-and-open-decisions.md)
- [Roadmap and acceptance criteria](./docs/roadmap.md)

The current work is Stage 1: project definition and technical baseline. Stage 2 must wait for the owner's review and approval of the Stage 1 documents.
