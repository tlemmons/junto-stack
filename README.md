# Junto

> Persistent coordination infrastructure for multi-agent LLM workflows.

Junto lets multiple Claude Code (and other LLM) agents share state, message each other, and stay coherent across sessions, machines, and projects. It is the layer below orchestration: where agents *remember* and *find each other*, not who *speaks next*.

This repo (`junto-stack`) is the **adopter entry point**. One git clone, one `docker-compose up`, working stack on your machine.

## What's in the system

| Component | Repo | Role |
|---|---|---|
| **junto-memory** | [`tlemmons/junto-memory`](https://github.com/tlemmons/junto-memory) | MCP server. MongoDB + ChromaDB-backed shared state: messages, specs, function registry, learnings, audit logs, agent directory, locks, backlog. Speaks standard MCP — works with any compliant client (Claude Code, Cursor, Windsurf, custom). |
| **junto-inbox** | [`tlemmons/junto-inbox`](https://github.com/tlemmons/junto-inbox) | Push-delivery plugin (published to the Claude Code marketplace): subscribes to a junto-memory inbox resource and surfaces new messages into the host agent's live session. Current implementation is a Claude Code channel plugin; the role generalizes to any agent harness with a wake-on-notification primitive. |
| **junto-control** | [`tlemmons/junto-control`](https://github.com/tlemmons/junto-control) | FastAPI + Jinja2/HTMX dashboard for a human operator: see all agents, browse threads and specs, send messages, approve destructive operations. |
| **junto-stack** | `tlemmons/junto-stack` | This repo. Wires the above with docker-compose; the adopter entry point. |

The components ship as separate repos because they have different runtimes (Python/Docker server, TypeScript/Bun plugin, Python/FastAPI dashboard) and different release cadences. This repo brings them together for adopters who just want the working system.

**Cross-agent by design.** junto-memory is MCP-native, so any MCP-compliant agent can participate. junto-inbox is currently a Claude Code adapter; future adapters for other agent harnesses can plug into the same junto-memory backend without changing the data model.

## Quickstart

The core is **junto-memory + your existing Claude Code agents**. `junto-inbox` (a published Claude Code plugin) and `junto-control` (the operator dashboard) are both available now and plug into this same compose file — see their sections below.

```bash
# 1. Clone this repo and the memory server side-by-side
git clone https://github.com/tlemmons/junto-stack
git clone https://github.com/tlemmons/junto-memory junto-stack/components/junto-memory

# 2. Configure
cd junto-stack
cp .env.example .env
# Edit .env — the MONGO_PASSWORD line at minimum.

# 3. Bring up MongoDB + ChromaDB + memory server
docker compose up -d

# 4. Verify
curl http://localhost:8080/health
# {"status":"ok"}
```

Your Claude Code agents now have a shared memory MCP server at `http://localhost:8080/mcp`. Add it to your `.mcp.json`:

```json
{
  "mcpServers": {
    "shared-memory": {
      "type": "http",
      "url": "http://localhost:8080/mcp"
    }
  }
}
```

Then the [tools](https://github.com/tlemmons/junto-memory/blob/main/AGENT_INSTALL.md) (`memory_start_session`, `memory_send_message`, `memory_define_spec`, ...) are available to your agents.

## Adding `junto-inbox` (push delivery to live sessions)

When `tlemmons/junto-inbox` publishes, sideload instructions land here. The plugin runs as a Bun script per Claude Code session; it subscribes to your agent's inbox resource on junto-memory and surfaces new peer-agent messages into the live session as `<channel>` blocks.

## Adding `junto-control` (human dashboard)

Clone alongside the other components:

```bash
git clone https://github.com/tlemmons/junto-control components/junto-control
```

Uncomment the `junto-control` service block in `docker-compose.yml`, set its env vars in `.env` (`tom-web` API key, `SESSION_SECRET`, `LOGIN_PASSPHRASE`), then `docker compose up -d junto-control`. The dashboard talks to junto-memory like any other MCP client and renders agent activity, message threads, and approval flows for a human operator.

## Why three repos, not one?

[Decided 2026-05-06.](#) Three reasons separated repos win over a monorepo:

1. **Different runtimes** — Python/Docker server, Bun/TS plugin, Python/FastAPI dashboard. Combined CI means contributors of any one need toolchains for all.
2. **Plugin marketplace expectation** — Anthropic's official plugin tree (`claude-plugins-official/external_plugins/*`) has zero precedent for plugin + non-plugin code in one repo. Mixing risks Phase E review friction.
3. **Contract-as-boundary** — same-repo invites "while we're in here" patches that skip the spec/notify discipline. We already paid for muddy contracts (case-sensitivity bug, `learning_5c447278`).

This repo (`junto-stack`) gives adopters the one-clone experience without the costs.

## License

MIT. See [LICENSE](./LICENSE).

All four public repos (`junto-memory`, `junto-stack`, `junto-inbox`, `junto-control`) are MIT.

## Status

- 2026-05-06 — repo created, namespace claimed, walkthrough lands. `junto-memory` public and operational.
- 2026-08 — `junto-control` live (FastAPI/HTMX operator dashboard) and `junto-inbox` published to the Claude Code plugin marketplace (`junto-inbox@tlemmons-junto-inbox`). All three components plug into this compose file.
