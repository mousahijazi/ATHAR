# ATHAR Risks and Open Decisions

This register records material risks and questions that need evidence or an explicit owner decision. It does not silently resolve deferred choices.

## Risks

| Risk | Why it matters | Mitigation or evidence needed | Revisit |
|---|---|---|---|
| Local inference may be slow on the available CPU and integrated graphics. | Preliminary owner observations showed approximately one minute in a direct terminal interaction and more than five minutes through the Ollama interface. These results are not controlled benchmarks and do not establish a cause or acceptance result. | Record the exact model identifier, prompt and response sizes, loaded state, time to first token, total response time, memory/resource usage, and invocation-method differences in Stage 2. | Stage 2 |
| A 4B model can produce incorrect or poorly structured answers. | It may misdiagnose code or fail to follow instructions reliably. | Keep responses advisory, state uncertainty, use deterministic tests for application logic, and evaluate representative owner tasks. | Stage 2 |
| A model can be prompt-injected or manipulated by pasted content. | Text can ask the model to ignore policy or disclose information. | Keep authorization in application code, use only allowlisted Stage 2 tools, and treat model output and supplied documents as untrusted. | Stages 2–5 |
| Persistent memory can retain incorrect or sensitive information. | Stale or over-collected data may be exposed in unrelated conversations. | Defer persistence; design explicit approval, inspection, correction, export, and deletion before storage is added. | Stage 3 |
| Tool access can cause destructive changes or disclose data. | Model-generated choices are not a safe permission mechanism. | Introduce tools in Stage 2 only as a limited foundation with least privilege, explicit policies, validation, approval, and tests. Expand only under later stages. | Stages 2 and 5 |
| The built-in SQLite API is experimental in the verified runtime. | Its behavior or stability may change across Node releases. | Compare it with maintained native bindings when the storage stage begins; test Windows support and backup behavior before selecting. | Stage 3 |
| Local services may be exposed beyond the machine. | A loopback assumption that is not verified could permit unintended access. | Verify Ollama endpoint binding and local firewall/network behavior before application integration; do not expose an ATHAR server by default. | Stage 2 |
| GitHub is public and its repository description may describe outdated technology. | An incorrect description can mislead contributors and conflict with the approved JavaScript-only project constraint. | Correct the public description to JavaScript/Node.js, local-first, and personal intelligent agent; verify the final metadata. | Before public onboarding |
| The existing npm test script is a placeholder that exits with an error. | It can be mistaken for an actual test suite. | Replace it with a real built-in test command when implementation starts; do not count the placeholder as passing validation. | Stage 2 |

## Open decisions

| Decision | Options or question | Decision point |
|---|---|---|
| Final model | Keep `qwen3:4b` or reconsider after measuring representative tasks, latency, and resource use. | After Stage 2 evaluation |
| Performance acceptance | Define response-time and resource thresholds from controlled evidence rather than preliminary observations. | Stage 2 performance evaluation |
| SQLite integration | Built-in experimental `node:sqlite`, `better-sqlite3`, or `sqlite3`; compare Node 24/Windows support and maintenance. | Before Stage 3 implementation |
| Persistent memory policy | Which categories may be stored, who approves writes, how corrections, deletion, and export work. | Before Stage 3 design |
| Local data protection | Whether database encryption is needed and what backup/retention guarantees are required. | Before persistent personal data |
| Logs | Which operational events are useful, how long they are kept, and how to ensure they exclude sensitive content. | Before Stage 2 implementation |
| Provider behavior | Timeouts, retry limits, context limits, and error presentation for a local service. | Before Stage 2 implementation |
| GUI | Whether a GUI is needed, and if so whether a local web interface is sufficient. | After CLI workflows are proven |
| Document search | Supported formats and whether local text search is adequate before adding embeddings. | Before Stage 6 |
| Productivity integrations | Whether specific task, calendar, or reminder workflows justify integration. | Before Stage 7 |
| Hardware | Concrete use case, protocol, safe states, and emergency-stop requirements. | Only if a Stage 9 use case is approved |

## Stage 1 implementation hold

The Stage 1 documents are ready for owner review. Stage 2 is not approved to start until the owner accepts the scope, privacy defaults, technical constraints, and remaining decisions.
