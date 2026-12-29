# ATHAR Technical Baseline

## Confirmed project constraints

- **Language/runtime:** JavaScript ES Modules on Node.js; TypeScript is not approved.
- **Local model runtime:** Ollama.
- **Initial model identifier:** `qwen3:4b` was present in `ollama list` on 2026-12-29. This verifies installation, not response quality or performance.
- **Storage direction:** SQLite is selected for future local persistence. No database library or database functionality is part of Stage 1 or Stage 2. The exact Node.js library remains undecided.
- **First interface:** CLI.
- **Repository:** `https://github.com/mousahijazi/ATHAR.git`, public, with `main` as the local default branch and `origin` as its remote.
- **Dependencies:** `package.json` currently declares no runtime or development dependencies.

## Verified local runtime

- Node.js: `v24.14.1`
- npm: `11.11.0`
- Ollama: installed and callable from the current Windows environment.
- `ollama list`: contains `qwen3:4b` (2.5 GB reported by Ollama).
- Importing `node:sqlite` succeeds on this Node.js version, but Node emits an experimental-feature warning.

These are environment observations, not a promise that every ATHAR user or future machine has the same versions.

## SQLite integration options to revisit

No library is selected yet. Evaluate the following at the database implementation stage against the project's pinned Node.js version and persistence needs:

1. **Built-in `node:sqlite`:** avoids an npm dependency and is available in the verified runtime. The observed experimental warning is a stability concern; re-check the API's status and compatibility before adoption.
2. **`better-sqlite3`:** a commonly used synchronous SQLite binding with a direct API. Confirm a release with Node.js 24-compatible prebuilt binaries or an available native build toolchain before selecting it.
3. **`sqlite3`:** an asynchronous native binding. Confirm Node.js 24 support, package maintenance, and native binary/build requirements before selecting it.

Do not install or prototype these packages during Stage 1. Compare backup behavior, transaction needs, supported Node versions, Windows installation effort, and maintenance before making an ADR.

## Initial architecture outline

```text
CLI
 |
 v
Conversation/application core
 |
 v
AI provider contract ---- Ollama provider ---- local Ollama service ---- qwen3:4b
 |
 +---- configuration and bounded in-process session context
```

The owner-approved requirement is that the application core must not be tightly coupled to one model or provider. The exact provider contract, adapter structure, and implementation details remain proposed for technical review. Preserve the Ollama-first approach.

The provider contract isolates request/response formatting and provider errors from the conversation flow. A mock implementation should support deterministic tests without Ollama. Configuration and prompt/behavior rules remain explicit and small.

Stage 2 will include local model integration, bounded session context, a CLI, a provider abstraction, error handling, tests, a limited tool foundation, and permission checks. Persistent memory, SQLite access, unrestricted tools, task orchestration, GUI, and hardware are outside Stage 2 scope.

## Testing approach

- Use Node.js built-in `node:test` and `node:assert/strict` initially, avoiding a test dependency until a concrete need appears.
- Unit-test the provider contract, configuration validation, context limits, error handling, and conversation flow using a mock provider.
- Unit-test limited tool registration, policy checks, allowed operations, and denied operations without granting unrestricted access.
- Use live model tests only for explicitly selected behavior and controlled performance evaluation.
- Keep tests deterministic and runnable without internet, credentials, or an Ollama process.
- Make live Ollama checks optional integration tests; they must use the explicitly selected local model and must not silently substitute another model.
- Add integration coverage for SQLite only when the storage stage begins and a library is selected.

The existing `npm test` command is a placeholder that exits with an error. It is not a test suite and is not being changed in this planning stage.

## Git and GitHub workflow

- Track project work on `main` and use `origin` for the specified GitHub repository.
- Commit each verified planning sub-stage with a descriptive message; push normally.
- Inspect remote state before synchronization. Do not force-push, rewrite published history, or commit secrets, local databases, model files, or private data.
- `.gitignore` excludes environment files, local SQLite files and sidecars, model artifacts, dependencies, logs, and test coverage output. `.env.example` remains trackable.
- The repository is public. The GitHub description must describe ATHAR as a JavaScript/Node.js, local-first personal intelligent agent and must not mention TypeScript.
- The first three pushed commits used the previously configured Git author email. Those commits will not be rewritten. Future commits use the account's GitHub noreply address configured locally for this repository.

## Verification limits

Only runtime availability and installed model identity have been checked. No prompt has been sent to Ollama, so model quality, latency, context limits, and Windows resource use remain unmeasured.

## Preliminary performance observation

The owner has reported approximate local response times for `qwen3:4b`:

- Direct terminal interaction: about one minute.
- Interaction through the Ollama interface: more than five minutes.

These are preliminary observations, not controlled benchmarks. The discrepancy has no confirmed cause in this documentation. No performance acceptance threshold or model-quality conclusion is established.

Stage 2 will perform a controlled evaluation that records the exact model identifier, prompt and response sizes, whether the model was already loaded, time to first token when measurable, total response time, memory and resource usage, and differences between invocation methods.
