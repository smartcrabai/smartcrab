# SmartCrab

> [!WARNING]
> This project is under active development. It is not ready for production use, and APIs, behavior, and project structure may change without notice.

SmartCrab is a framework implementing the Tool-to-AI paradigm — a macOS desktop application for building, running, and managing AI-powered workflows.

## Features

- **YAML pipeline engine** — Directed graph of nodes with conditional branches, parallel siblings, and fan-in. Authored visually in the SwiftUI editor or by hand.
- **Tool-to-AI execution model** — Non-AI work (HTTP, shell, chat events) runs first; `MatchCondition` branches decide whether to escalate to an `llm_call`.
- **Multi-agent LLM routing** — `llm_call` nodes and chat replies are dispatched through the **`seher-bridge`** binary, a Rust process built from the [`seher`](https://github.com/smartcrabai/seher) crate and bundled in the `.app`. It picks the highest-priority available agent at runtime based on user-defined priorities, time windows (weekday × hour), and rate-limit state, then runs the prompt in-process on the Rust `pi` engine. SmartCrab supports three provider kinds, all driven by the pi engine:

  | SmartCrab `kind` | UI label | Model prefix | API key env override |
  |---|---|---|---|
  | `anthropic` | Anthropic API-compatible | `anthropic/<model>` | `ANTHROPIC_API_KEY` |
  | `copilot`   | GitHub Copilot     | `github-copilot/<model>` | `GITHUB_COPILOT_API_KEY` / `GITHUB_TOKEN` |
  | `openai`    | OpenAI API-compatible | `openai/<model>` | `OPENAI_API_KEY` |

  The same router backs the chat tab, pipeline `llm_call` nodes, skill invocation, and the memory summarizer — so routing rules apply uniformly across every code path that reaches an LLM.

- **In-process tool use** — Custom tools (e.g. "what's my current Smartcrab config?") are forwarded to the chosen agent through the bridge as JSON Schema definitions, executed via a `tool_call` ⇄ `tool_result` NDJSON round-trip back to the TypeScript handler. The Rust pi engine supports tools for **every** provider.
- **Triggers** — Cron schedules and Discord chat events kick off pipelines. New triggers and chat backends plug in via a self-registering adapter registry.
- **Node actions** — `shell_command`, `http_request`, `llm_call`, and `chat_send`, composable in a single pipeline.
- **Self-learning loop** — FTS5-backed memory of chat turns and execution traces, summarized every 30 minutes; recurring patterns are distilled into reusable Markdown skills automatically.
- **Execution history & logs** — Every run is persisted in SQLite with per-node logs, viewable from the History pane.
- **Native macOS app, single binary service** — SwiftUI host + Bun TypeScript service compiled ahead of time with `bun compile` and embedded inside the `.app`. No external runtime to install.
- **Local-first & offline-capable** — All state (pipelines, history, memory, skills) lives in a local SQLite database under `$XDG_DATA_HOME/smartcrab/` (defaults to `~/.local/share/smartcrab/`; the macOS GUI app runs sandboxed, so paths are silently confined to its app container).

## Architecture

- **Frontend**: SwiftUI macOS app (`apps/macos/`). The same Xcode project also produces an iOS Simulator preview target where the service layer is mocked, used purely for UI verification.
- **Service**: Bun TypeScript service (`apps/bun-service/`) compiled ahead of time to a single binary (the API form of `bun compile`) and bundled inside the `.app` as `Resources/smartcrab-service`.
- **LLM bridge**: Rust crate (`crates/seher-bridge/`, git-depends on `seher-sdk`) built with `cargo build --release` into a `seher-bridge` binary, bundled in the `.app`'s `Contents/Resources/` next to `smartcrab-service`.
- **IPC**: Line-delimited JSON-RPC 2.0 over stdin/stdout between the SwiftUI host process and the Bun service child process.
- **Shared packages** (`packages/`):
  - `ipc-protocol` — JSON-RPC method types + adapter interfaces.
  - `seher-config-schema` — SmartCrab provider configuration shape and translator to the [`seher`](https://github.com/smartcrabai/seher) router config (`seher-config.yaml`).
- **LLM routing**: All `llm_call` nodes and chat sends go through the `seher-bridge` Rust binary (built from [`seher`](https://github.com/smartcrabai/seher) and bundled in the `.app` alongside `smartcrab-service`), which resolves the highest-priority available coding agent (Anthropic / GitHub Copilot / OpenAI) based on the user's settings and runs it on the Rust `pi` engine. The Bun service talks to the bridge over NDJSON on stdio. See [docs/content/design/llm-routing.md](docs/content/design/llm-routing.md).
- **Chat adapters**: Discord, registered via a self-registering adapter registry.
- **Self-learning**: FTS5-backed memory + 30-minute summarization loop and skill auto-generation, inspired by `hermes-agent`.

macOS is the only supported target. The previous Tauri (Rust) + React stack has been retired.

## Installation

Download the latest `.dmg` from [GitHub Releases](https://github.com/smartcrabai/smartcrab/releases/latest), copy `SmartCrab.app` to `/Applications`, then run:

```sh
xattr -cr /Applications/SmartCrab.app
```

This removes the Gatekeeper quarantine attribute so the app can launch.

## Development

### Prerequisites

- macOS 14+
- Xcode 15+ (`xcode-select --install`)
- [Bun](https://bun.sh) (the version pinned in `.bun-version`)

### Run the Bun service standalone

The service speaks line-delimited JSON-RPC on stdio, so you can drive it directly:

```sh
cd apps/bun-service
bun install
bun run start
# then type:  {"jsonrpc":"2.0","id":1,"method":"system.ping"}
```

Run the checks from the repository root:

```sh
bun run typecheck
bun run fmt        # fmt:check only reports
bun run lint
bun test
```

`bun run build` in `apps/bun-service` compiles for the machine it runs on; the AOT compiler cannot cross-compile, so the release workflow builds each macOS architecture on its own runner.

### Run the full app

The end-to-end build scripts compile the Bun service into a single binary, copy it into `apps/macos/Resources/`, then build and run the SwiftUI app:

```sh
./scripts/e2e/build-app.sh debug
open .build/dd-mac/Build/Products/Debug/SmartCrab.app
```

#### Stop repeated Keychain password prompts (optional)

Dev builds are ad-hoc signed, so the app's code-signing identity changes on
every rebuild. macOS treats each rebuild as a different app and re-prompts for
access to Keychain secrets (e.g. the Discord bot token) on launch. To get a
stable identity that survives rebuilds, create a local self-signed
code-signing certificate once:

```sh
./scripts/setup-dev-signing.sh
```

Follow the printed steps to set the certificate's **Code Signing** trust to
**Always Trust** in Keychain Access. After that `build-app.sh` signs **Debug**
builds with it automatically — no env vars or repo changes — and the prompts
stop. The certificate lives only in your login keychain; nothing is committed.

This stable-signing path applies to **Debug builds only** (Release keeps the
project's default signing). Override the identity via `APP_IDENTITY=...` (e.g.
an Apple Development cert) if you prefer. To undo, delete the **SmartCrab
Development** certificate from the *login* keychain in Keychain Access.

A no-credentials smoke test of the embedded service:

```sh
./scripts/e2e/smoke-rpc.sh system.ping
```

For UI-only iteration the iOS Simulator preview target uses a mock service:

```sh
./scripts/e2e/preview-sim.sh "iPhone 17 Pro"
```

See [`docs/E2E.md`](docs/E2E.md) for the full end-to-end verification flow.

## Documentation

https://smartcrabai.github.io/smartcrab/

## License

Apache-2.0
