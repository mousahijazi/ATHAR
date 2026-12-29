# ATHAR System Boundaries

## Stage 1 boundary

Stage 1 defines and documents the project. It does not contain application source code, a CLI, provider integration, tools, permissions, database storage, or persistent memory.

## Stage 2 boundary

Stage 2 establishes the initial working agent foundation. It is a local command-line application that sends the owner's messages and bounded in-session context to a configured local model provider. Application logic remains separate from the CLI so that a later interface can reuse it.

The application is responsible for:

- Starting and ending a conversation session.
- Applying explicit configuration for the provider, model identifier, and context limits.
- Sending requests through a provider boundary rather than coupling the application to a model vendor.
- Reporting provider errors clearly.
- Keeping session context in process memory only.
- Separating model output from verified application facts and user-approved actions.
- Registering only a limited set of explicitly defined tools.
- Checking application-level permission policy before tool execution.
- Requiring explicit, attributable owner approval before every consequential operation.
- Validating tool inputs and constraining their effects.
- Testing allowed and disallowed operations.

## Explicitly outside Stage 1

Stage 1 excludes every application implementation item. They belong to later stages, subject to the stated stage dependencies and owner approval.

## Explicitly outside the limited Stage 2 foundation

- Unrestricted reading, writing, searching, or deleting workspace files.
- Executing shell commands or generated scripts.
- Arbitrary shell access or unrestricted filesystem access.
- Unrestricted tool registries or model-granted permissions.
- Calling arbitrary APIs, websites, or cloud model services.
- Persistent conversation history or owner memory.
- Document ingestion, embeddings, and retrieval-augmented generation.
- Autonomous multi-step plans or background work.
- GUI, desktop automation, mobile applications, and synchronization.
- Hardware, sensors, actuators, and robotics.
- Model training, fine-tuning, or hosting a model service for other users.

These are possible later capabilities, not implied permissions. Each requires a separate use case, design, and acceptance criteria before implementation.

## Responsibility boundaries

- **ATHAR application:** configuration, session handling, provider selection, safe limits, and error presentation.
- **Local model runtime:** inference only; it is not the application authority and does not grant itself permissions.
- **Model response:** untrusted advisory output; it is not proof that an action occurred or a fact was verified.
- **Owner:** supplies context, controls approved permissions and memory, and approves consequential operations.
- **Operating system:** owns process and filesystem permissions. ATHAR should not request broader access than a use case needs.

## Evolution rule

Add a capability only when a concrete use case cannot be served adequately by the current boundary. Document the capability, data it can access, permission model, failure behavior, and tests before enabling it.
