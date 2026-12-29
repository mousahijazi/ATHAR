# ATHAR Initial Use Cases

These use cases cover the intended behavior of ATHAR and separate current planning scope from later implementation stages. Stage 1 does not implement any use case.

The Stage 2 conversation use cases assume a local model and a CLI. Stage 2 also introduces a limited, explicitly allowlisted tool foundation, but not unrestricted file or shell access.

## 1. Understand JavaScript and Node.js code

The owner pastes a short code sample and asks how it works, what a function expects, or why a particular construct behaves as it does.

**Successful outcome:** ATHAR gives a clear explanation grounded in the supplied code, identifies assumptions, and asks for missing context rather than inventing it.

## 2. Diagnose a pasted error

The owner supplies an error message and relevant code, then asks for likely causes and safe ways to investigate.

**Successful outcome:** ATHAR explains plausible causes, distinguishes evidence from guesses, and suggests a small next diagnostic step. ATHAR does not execute commands or claim that a proposed fix was tested. Execution requires explicit, attributable owner approval before the operation.

## 3. Plan a software change

The owner describes a feature or project goal and asks for a manageable sequence of implementation tasks, dependencies, and test ideas.

**Successful outcome:** ATHAR returns ordered, testable steps and calls out unresolved decisions. The owner remains responsible for approving consequential operations and making changes.

## 4. Compare technical options

The owner asks for a comparison of options relevant to their project, such as a local storage or library choice, and provides constraints where known.

**Successful outcome:** ATHAR explains trade-offs and uncertainty, separates established constraints from recommendations, and does not present unverified current facts as confirmed.

## 5. Summarize or organize supplied material

The owner pastes notes, documentation excerpts, or project requirements and asks for a concise summary, checklist, or structured outline.

**Successful outcome:** ATHAR preserves important caveats, does not imply it has read material that was not supplied, and returns a format the owner requested.

## Shared assumptions and limits

- The owner supplies the code, error text, goals, or documents in the conversation.
- Replies are advisory; the owner reviews and applies any recommendation.
- Stage 2 may enable only explicitly defined, bounded tools. It does not provide arbitrary workspace, shell, network, or application access.
- Model-generated suggestions are separate from application permission checks and tool execution.
- Consequential writes, deletes, command execution, external transmission, and physical actuation require explicit owner approval before execution.
- Reading may be permitted only through explicitly allowlisted tools and defined access boundaries; no unrestricted filesystem or network access is allowed.
- The application permission layer must enforce approval and deny the operation if approval is absent or invalid.
- The model can be wrong. For consequential technical decisions, ATHAR should state uncertainty and point out what needs independent verification.
- Persistent memory is not part of Stage 1 or Stage 2. Conversation context is bounded and session-only in Stage 2.
