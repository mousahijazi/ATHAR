# ATHAR Roadmap

Security, privacy, validation, and testing are cross-cutting responsibilities in every stage, not a final-stage add-on. Each stage has an exit gate; do not start a later stage until its dependencies are satisfied and the owner approves any newly introduced capability.

## Stage 1 — Project definition and technical baseline

**Purpose:** Agree what ATHAR is, what it may access, and which constraints govern development.

**Sub-stages:** 1.1 use cases; 1.2 system boundaries; 1.3 privacy and permissions; 1.4 verified technical baseline; 1.5 architecture decisions; 1.6 acceptance criteria, roadmap, and risk register.

**Dependencies:** None.

**Deliverables:** Project overview, use cases, boundaries, privacy policy, baseline, ADRs, risk register, and roadmap.

**Exit criteria:** The documents cover all six sub-stages; contain three to five initial use cases; state explicit inclusions, exclusions, permissions, and technical constraints; record open decisions; and have been reviewed and approved by the owner.

**Out of scope:** Runtime code, dependencies, database integration, model calls, tools, GUI, and Stage 2 work.

## Stage 2 — Local model foundation and limited agent capabilities

**Purpose:** Build the initial working agent foundation around the replaceable local model.

**Sub-stages:** minimal Node.js ES Module layout and configuration; provider contract and deterministic mock; Ollama adapter for `qwen3:4b`; bounded in-process session context and CLI; validation, errors, logging, automated tests, limited tool registration, and application permission checks.

**Dependencies:** Owner approval of Stage 1; Node.js and Ollama availability; confirm the selected model identifier and local endpoint.

**Deliverables:** CLI, application core independent of interface code, provider boundary, mock provider, Ollama integration, bounded session context, configuration, test suite, a limited allowlisted tool foundation, permission enforcement, and controlled performance evaluation.

**Exit criteria:** Mock conversation and tool tests pass without network access; a live local smoke test uses exactly `qwen3:4b`; provider failures are reported without success-shaped responses; context has a tested limit; no messages or memory persist after process exit; allowed and disallowed operations are proven; model output cannot grant itself permission; writes, deletes, command or script execution, external transmission, and physical actuation require explicit owner approval before execution; denied operations remain denied when requested by the model; controlled latency and resource observations are documented.

**Out of scope:** Persistent memory, SQLite integration, unrestricted shell or filesystem access, arbitrary tools/APIs, autonomous planning loops, GUI, cloud services, and hardware.

## Stage 3 — Explicit local memory

**Purpose:** Persist only owner-approved information with clear lifecycle controls.

**Sub-stages:** define data categories and retention; select and test SQLite integration; define schema and migrations; implement approved create/read/update/delete and retrieval; add export, backup, deletion, and privacy tests.

**Dependencies:** Stage 2; owner approval of memory policy; selection of a maintained Node.js SQLite library with Node.js 24 and Windows support.

**Deliverables:** Local SQLite store, migration strategy, memory operations, and management interface.

**Exit criteria:** Tests prove persistence across restarts, correction and deletion, export/restore, rejection of unapproved writes, and no leakage of local database files into Git.

**Out of scope:** Automatic silent memory, vector databases, cloud synchronization, and inferred sensitive profiles.

## Stage 4 — Bounded task orchestration

**Purpose:** Execute a small set of explicit, testable workflows rather than an unrestricted agent loop.

**Sub-stages:** choose concrete workflows; define typed task states and transitions; implement deterministic steps; add approval checkpoints, cancellation, retries, and outcome validation; test failure recovery.

**Dependencies:** Stage 2; Stage 3 if a workflow needs persistence; explicit owner-approved workflow definitions.

**Deliverables:** Task state model, bounded workflow runner, approval flow, and audit events.

**Exit criteria:** Each supported workflow has a passing success and failure test; cancellation halts remaining work; retries are bounded; consequential steps cannot run without application-verified approval.

**Out of scope:** Open-ended autonomous loops, background agents, and unrestricted planning.

## Stage 5 — Expanded permissioned digital tools

**Purpose:** Expand beyond the limited Stage 2 tool foundation by adding only the tool actions needed by approved use cases.

**Sub-stages:** tool contract and registry; capability-specific permissions; read-only tools first; constrained file or application operations; approval for state changes; audit and adversarial-input tests.

**Dependencies:** Stages 2 and 4; documented permission policy and approval UX.

**Deliverables:** Allowlisted tools with schemas, guards, approvals, and action records.

**Exit criteria:** Every tool has input/output validation and a declared permission; unauthorized requests are denied; destructive actions require explicit approval; tests cover malicious instructions in supplied content and path/argument boundary cases.

**Out of scope:** Arbitrary shell access, unrestricted filesystem access, and tool authority inferred from model output.

## Stage 6 — Private document knowledge

**Purpose:** Answer questions grounded in owner-approved local documents.

**Sub-stages:** choose formats and import rules; extract and index local text; implement source-aware retrieval; evaluate retrieval quality; add embeddings only if simpler local search proves inadequate; test removal and reindexing.

**Dependencies:** Stage 2; Stage 3 storage/lifecycle decisions; document privacy rules.

**Deliverables:** Local document ingestion, retrieval, citations to source files, and removal workflow.

**Exit criteria:** Test documents produce traceable source references; deleting a document removes its indexed content; unsupported formats fail clearly; no external embedding service is required.

**Out of scope:** Web crawling, automatic ingestion, and vector infrastructure without measured need.

## Stage 7 — Personal productivity workflows

**Purpose:** Support specific recurring work rather than a generic productivity platform.

**Sub-stages:** select owner-validated workflows; model tasks/projects; implement bounded workflow state; add reminders or scheduling only if required; test persistence and permissions.

**Dependencies:** Stage 2; Stages 3–5 as the chosen workflow requires.

**Deliverables:** A small set of owner-selected productivity workflows.

**Exit criteria:** Each workflow maps to a documented use case, survives expected restarts if persistent, and has clear approval and cancellation behavior.

**Out of scope:** Full calendar/task-suite replacement and unattended background actions.

## Stage 8 — Graphical interface

**Purpose:** Add an optional local interface without duplicating core behavior.

**Sub-stages:** verify GUI need; choose local web/desktop approach; define a narrow interface to the core; implement conversation and approval views; add memory and task controls where available; test local access boundaries.

**Dependencies:** Stable CLI/core contracts from Stage 2 and stable APIs for any displayed capabilities.

**Deliverables:** Local UI using the same core and policy enforcement as the CLI.

**Exit criteria:** CLI and GUI share application logic; actions have visible approval; local service exposure is constrained; core tests remain interface-independent.

**Out of scope:** Mobile clients, cloud accounts, and separate duplicated agent logic.

## Stage 9 — Optional hardware exploration

**Purpose:** Investigate a concrete, low-risk hardware use case separately from the core assistant.

**Sub-stages:** approve a specific use case and hardware; define a constrained protocol; implement read-only sensor flow; add bounded actuation only with safe states, approvals, and emergency stop; test connection loss.

**Dependencies:** Owner-approved hardware use case; Stage 5 permission controls; physical safety requirements.

**Deliverables:** A constrained hardware adapter and documented safety behavior.

**Exit criteria:** Commands are allowlisted and validated; loss of communication produces the documented safe state; the owner can stop actuation; the model cannot send arbitrary controller instructions.

**Out of scope:** Safety-critical applications, autonomous robotics, and model inference on the microcontroller.

## Stage 10 — Release readiness

**Purpose:** Verify that the accumulated system is maintainable, recoverable, and safe for its intended use.

**Sub-stages:** privacy/security review; dependency and configuration audit; test suite and failure-path review; backup/restore and migration checks; performance/resource evaluation; installation, upgrade, and recovery documentation.

**Dependencies:** Only after the owner-defined release scope is implemented; security and testing work still begins in Stage 1 and continues throughout.

**Deliverables:** Release checklist, tested recovery procedure, documented supported environment, and release notes.

**Exit criteria:** Release-scope tests pass; backup/restore is demonstrated; no known secrets or local databases are tracked; resource limits are documented; install and recovery steps work on a clean environment.

**Out of scope:** Treating a final review as a substitute for secure design and testing in earlier stages.
