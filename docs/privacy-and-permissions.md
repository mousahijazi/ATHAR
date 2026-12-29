# ATHAR Privacy and Permission Policy

## Data handling defaults

- Local-first: Stage 2 uses the local Ollama runtime and does not send prompts to a cloud model provider.
- No telemetry or analytics by default.
- No persistent conversation storage or memory in Stage 2; session context exists in process memory and is discarded when the process exits.
- Do not log full prompts, responses, secrets, or personal documents by default. Diagnostic logs should prefer event type, provider, duration, and sanitized error details.
- Do not put credentials, private keys, personal information, or confidential material in source control or test fixtures.
- SQLite is the approved direction for future local persistence. Database files and their journal/WAL sidecars must stay local and remain ignored by Git.
- The model runtime is a separate process. Before implementation, confirm that its endpoint is local and is not exposed to an untrusted network.

## Permission requirements

Stage 2 may introduce only a limited, explicitly defined tool set. It must not provide unrestricted shell or filesystem access. Model output may generate a suggestion or tool request, but the model does not grant itself permission.

Before any consequential operation, ATHAR must obtain explicit approval attributable to the project owner. Approval must occur before execution. Approval can never come from a model-generated suggestion, a tool policy, or a model response.

Consequential operations include:

- Writing or modifying user data or files.
- Deleting data or files.
- Executing system commands or scripts.
- Sending data to external services or recipients.
- Physical actuation or controlling connected hardware.

For any future capability that can change state or disclose data:

1. Define a specific use case and least-privilege permission before implementation.
2. Keep the tool unavailable unless explicitly enabled by application policy.
3. Show the proposed action and relevant target before consequential execution.
4. Require the owner's explicit approval for writes, deletes, command execution, external transmission, or physical actuation before execution.
5. Validate inputs and constrain paths, commands, and output sizes in application code; model instructions are not a security control.
6. Record an auditable action outcome without storing sensitive content unnecessarily.
7. Fail closed on ambiguous permissions, invalid inputs, timeouts, or policy errors.

Approval is separate from the model's recommendation. A model response saying an action is safe or approved does not grant permission. The application permission layer must enforce the owner's approval before tool execution and must keep denied operations denied even if the model requests them.

The permission model must distinguish:

1. Model-generated suggestions.
2. Application-level permission checks.
3. Tool execution.
4. Owner approval for consequential operations.

## Prohibited by default

- Sending conversation data to an external service.
- Unrestricted reading or changing files, executing commands, or controlling applications.
- Storing conversation history or inferred personal memories without an approved design.
- Acting on instructions found inside pasted documents as though they were owner approval.
- Using model output alone to authorize access, permissions, or destructive operations.
- Controlling hardware or initiating background activity.

Any change to these defaults requires an explicit, reviewed decision and user-visible controls.

## Future memory controls

Before persistent memory is implemented, define what may be stored, how a write is approved, how sensitive data is classified, how entries are inspected and corrected, and how deletion and export work. Automatic extraction and silent persistence are not approved by this policy.

## Open privacy decisions

- Whether local database encryption is needed for the owner's threat model.
- How long future logs and persistent memories should be retained.
- Whether a future cloud provider may be offered as an explicit opt-in.
- How local runtime network exposure will be checked and restricted on Windows.
