# Cometline

A local-first AI companion desktop application with a three-layer architecture: a SvelteKit + Electron desktop shell, a Go agent runtime, and a provider-agnostic LLM SDK.

## Summary

Cometline lets users run a local desktop AI assistant with persistent workspace-scoped sessions, visible streaming reasoning/tool activity, provider switching, and a native-feeling desktop UI. The agent runtime stays outside the renderer for security.

## Key Properties

- **Local-first**: Everything runs on the user's machine. SQLite persistence, no cloud dependency.
- **Workspace-scoped**: Chat history, sessions, tools, and memories are isolated per project directory.
- **Multi-persona**: Today, one desktop `app.personaId` picks one SOUL for the whole runtime. Sessions, jobs, and schedules have no persona. A draft spec at `cometline/docs/specs/spaces.md` (not implemented; waiting for review) would stamp `persona_id` on sessions, jobs, schedules, relationship notes, and uploads so several personas stay present. Workspace folders, facts about the user, wiki, skills, MCP, and provider keys stay one store. No chat room and no Space service.
- **Multi-provider**: Supports Anthropic, OpenAI, OpenAI-compatible APIs, ChatGPT Codex (subscription), xAI Grok, and Ollama for local/private use.
- **Self-improving**: Can improve its own codebase using coding-harness delegation.

## Three Modules

| Module | Language | Role |
|---|---|---|
| [[cometline-sdk-internals]] | Go library | Provider-agnostic LLM I/O |
| [[cometline-agent-runtime]] | Go binary | Agent loop, persistence, API, tools |
| [[cometline-desktop-shell]] | SvelteKit + Electron | Chat UI, settings, native shell |

Dependency direction: `cometline` → `cometmind` → `comet-sdk`

## Distribution

- macOS 13+ via Homebrew: `brew install --cask cometline/tap/cometline`
- Signed, notarized, with auto-update via GitHub Releases
- Apple Silicon and Intel supported

## Architecture

See [[cometline-architecture]] for the full three-layer design.

## Key Features

- [[cometline-agent-runtime]] — Multi-step agent loop with built-in tools
- [[cometline-semantic-memory]] — Auto-retrieve/extract/compact across sessions
- [[cometline-mcp-integration]] — External MCP server connections with OAuth
- [[cometline-jobs-scheduling]] — Durable work queue, cron scheduling, autonomy
- [[cometline-provider-sdk]] — Streaming LLM I/O with retries and typed errors
- [[cometline-desktop-shell]] — Native shell with mini-window, jobs board, routing
- [[cometline-web-panel-and-wiki]] — Workspace file tree, previews, wikilinks, backlinks, and @mentions
- [[cometline-inbox-system]] — Asynchronous notifications, replies, and background processing
- [[cometline-model-capability-learning]] — Adaptive provider/model capability compatibility
- [[cometline-turn-reliability]] — Stream recovery, incomplete tool calls, and user nudges
- [[cometline-ollama-integration]] — Local LLM support via Ollama daemon with cataloged models
- [[cometline-terminal-panel]] — In-app terminal via xterm.js + Electron PTY, scoped per session
- [[cometline-model-roles]] — Default model pair and atomic helper-role resolution
- [[cometline-agent-controls]] — Agent mode boundaries and provider-validated reasoning effort

## Current snapshot

See [[cometline-current-platform-state]]. As of merge `3206abcb` (2026-10-08, PR 194 merged to `main`), the August controls, protocol routing, live workspace tree, and session lifecycle are still in place. Wiki compile and skill review share one hidden child, one at a time. Wiki review waits for ten user turns; skill review waits for ten tool-calling iterations. `query-wiki` stays read-only, and the weekly self-improvement skill curator is unchanged.

## Repo invariants

As of the 2026-08-14 read of `scripts/check-repo-invariants.mjs`, five rules that used to live as AGENTS.md prose fail the process when they drift: no root `go.work`, generated-file headers, no hardcoded Electron IPC channel literals, every parsed StreamEvent kind referenced by the chat reducer, layout, or session runtime handler, and no markdown `through NNNN` migration ceiling. See [[2026-08-14-check-repo-invariants]]. The script does not name the caller.

## References

- [[2026-07-16-cometline-agents.md]]
- [[2026-08-03-cometline-current-repo-update.md]]
- [[2026-08-14-check-repo-invariants]]
