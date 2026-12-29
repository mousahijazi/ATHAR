# ATHAR System Boundaries

## First useful version

The first useful version is a local command-line conversation application for the five use cases in [use-cases.md](./use-cases.md). It sends the owner's messages and bounded in-session context to a configured local model provider and displays the response.

The application is responsible for:

- Starting and ending a conversation session.
- Applying explicit configuration for the provider, model identifier, and context limits.
- Sending requests through a provider boundary rather than coupling the application to a model vendor.
- Reporting provider errors clearly.
- Keeping session context in process memory only.
- Separating model output from verified application facts and user-approved actions.

## Explicitly outside the first useful version

- Reading, writing, searching, or deleting workspace files.
- Running shell commands or executing generated code.
- Calling tools, APIs, websites, or cloud model services.
- Persistent conversation history or user memory.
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
- **Owner:** supplies context, reviews advice, and decides whether to act on it.
- **Operating system:** owns process and filesystem permissions. ATHAR should not request broader access than a use case needs.

## Evolution rule

Add a capability only when a concrete use case cannot be served adequately by the current boundary. Document the capability, data it can access, permission model, failure behavior, and tests before enabling it.
