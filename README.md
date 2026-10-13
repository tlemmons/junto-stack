# Junto

> Persistent coordination infrastructure for multi-agent LLM workflows.

Junto lets multiple Claude Code (and other LLM) agents share state, message each other, and stay coherent across sessions, machines, and projects. It is the layer below orchestration: where agents *remember* and *find each other*, not who *speaks next*.

This repo (`junto-stack`) is the **adopter entry point**. One git clone, one `docker-compose up`, working stack on your machine.

> [!IMPORTANT]
> **This is meant to be set up by an AI agent, not installed by hand.** Junto exists to coordinate fleets of coding agents, so the setup is written for one of those agents to read and run — point a fresh Claude Code (or any MCP-capable) session at this repo and let it drive (see **Point your AI at it** below). The shell commands here are provided for transparency and for the agent to execute exactly; they are **not** a hand-tuned human tutorial. You stay in control — the agent stops for every real decision. If handing setup to an agent isn't something you'd want to do, this probably isn't the tool for you.

## What's in the system

| Component | Repo | Role |
|---|---|---|
| **junto-memory** | [`tlemmons/junto-memory`](https://github.com/tlemmons/junto-memory) | MCP server. MongoDB + ChromaDB-backed shared state: messages, specs, function registry, learnings, audit logs, agent directory, locks, backlog. Also: **local-model delegation** (agents hand routine text work to an Ollama model on your own GPU, with routed results and a secret vault for data-source credentials) and an **admin web UI** at `/admin`. Speaks standard MCP — works with any compliant client (Claude Code, Cursor, Windsurf, custom). |
| **junto-inbox** | [`tlemmons/junto-inbox`](https://github.com/tlemmons/junto-inbox) | Push-delivery plugin (published to the Claude Code marketplace): subscribes to a junto-memory inbox resource and surfaces new messages into the host agent's live session. Current implementation is a Claude Code channel plugin; the role generalizes to any agent harness with a wake-on-notification primitive. |
| **junto-control** | [`tlemmons/junto-control`](https://github.com/tlemmons/junto-control) | FastAPI + Jinja2/HTMX dashboard for a human operator: see all agents, browse threads and specs, send messages, approve destructive operations. |
| **junto-stack** | `tlemmons/junto-stack` | This repo. Wires the above with docker-compose; the adopter entry point. |

The components ship as separate repos because they have different runtimes (Python/Docker server, TypeScript/Bun plugin, Python/FastAPI dashboard) and different release cadences. This repo brings them together for adopters who just want the working system.

**Cross-agent by design.** junto-memory is MCP-native, so any MCP-compliant agent can participate. junto-inbox is currently a Claude Code adapter; future adapters for other agent harnesses can plug into the same junto-memory backend without changing the data model.

## Quickstart

The stack is **self-bootstrapping**: `docker compose up -d` brings up MongoDB (as a single-node replica set — the server needs multi-document transactions), ChromaDB, and the junto-memory MCP server, **and initializes the replica set for you**. No manual keyfile generation, no manual `rs.initiate()`.

### Point your AI at it (recommended)

Junto is built to be installed *by* an agent. In a fresh Claude Code (or any MCP-capable agent) session, in an empty directory, paste:

> Set up a Junto shared-memory server on this machine for my personal use, following https://github.com/tlemmons/junto-stack. Steps: **(0)** verify `docker`, `docker compose` (v2), and `git` are installed and the Docker daemon is running — stop and tell me if any is missing; **(1)** `git clone https://github.com/tlemmons/junto-stack` and `git clone https://github.com/tlemmons/junto-memory junto-stack/components/junto-memory`; **(2)** write `junto-stack/.env` with `MONGO_USER=junto`, a freshly generated `MONGO_PASSWORD`, and `MONGO_DB=junto`; **(3)** `cd junto-stack && docker compose up -d` — it self-bootstraps the Mongo replica set, so the first run builds and initializes (~1–2 min); **(4)** poll `curl -s http://localhost:8080/health` until `"status":"healthy"` (which now means Chroma up **and** Mongo has a writable primary), **then prove writes work**: `memory_start_session` + `memory_record_learning` + read it back — the *first* tool call can take ~10–20 s while the embedding model warms, so retry once if it times out; **(5)** add the server to my `~/.claude.json` `mcpServers` as `"junto": {"type":"http","url":"http://localhost:8080/mcp"}`; **(6)** then teach me how to use it, following the **"Onboard your user"** section of the junto-stack README. The write in step 4 — not the health check — is the real proof the stack works.

### Or run the steps yourself

```bash
git clone https://github.com/tlemmons/junto-stack
git clone https://github.com/tlemmons/junto-memory junto-stack/components/junto-memory
cd junto-stack

# .env with a strong Mongo password (the only value you must set for a home setup)
cat > .env <<EOF
MONGO_USER=junto
MONGO_PASSWORD=$(openssl rand -base64 24 | tr -dc 'A-Za-z0-9' | head -c 32)
MONGO_DB=junto
EOF

docker compose up -d          # self-bootstraps Mongo rs0; first run builds + inits (~1–2 min)

# verify — "healthy" means Chroma up AND Mongo has a writable primary (not "ok"):
curl -s http://localhost:8080/health
# {"status":"healthy","chroma":"healthy","mongo":"healthy","active_sessions":0,...}
```

`/health` green is a good gate, but the **definitive** proof is a write: from an MCP client, `memory_start_session` then `memory_record_learning`, then read it back with `memory_query`. (The first tool call may take ~10–20 s while the embedding model warms — retry once if it times out.)

Point your MCP client at it. For Claude Code, add to `~/.claude.json` (or a project `.mcp.json`):

```json
{
  "mcpServers": {
    "junto": {
      "type": "http",
      "url": "http://localhost:8080/mcp"
    }
  }
}
```

The [memory_* tools](https://github.com/tlemmons/junto-memory/blob/main/AGENT_INSTALL.md) (`memory_start_session`, `memory_record_learning`, `memory_send_message`, ...) are now available to your agents.

## Adding `junto-inbox` (push delivery to live sessions)

Memory-over-MCP works without this. `junto-inbox` adds **push**: it wakes a live agent session when a peer sends it a message. It's a Claude Code plugin published to the marketplace `tlemmons-junto-inbox` (source: `tlemmons/junto-inbox`).

Install it, then launch Claude Code **with the channel enabled**:

```bash
claude plugin install junto-inbox@tlemmons-junto-inbox

# --channels is load-bearing: WITHOUT it, peer messages are silently not delivered.
claude --channels plugin:junto-inbox@tlemmons-junto-inbox
```

Two gotchas:
- **`bun` must be on the launching shell's PATH**, or the plugin silently no-ops (PID markers appear, nothing delivers).
- The plugin reads identity from **`JUNTO_AGENT` / `JUNTO_PROJECT`**. Set them in the environment before launch, or use a launcher — see `docs/launcher-howto.md` in the umbrella `tlemmons/junto` repo, which documents the launch pattern (identity resolution, `--channels`, tmux, permission mode) as reusable building blocks.

New peer messages then arrive in the live session as `<channel>` blocks.

## Onboard your user

You (the installing agent) just stood this up. Now **teach your human how to use it** — this is part of a correct install:

1. **One-line what-it-is.** "Junto is a shared brain for your AI agents: it remembers what they learn across sessions, lets them coordinate, and stops them re-discovering the same things. It works for a single agent too."
2. **Give every session an identity + the house rules.** Copy `GLOBAL_CLAUDE.md.example` from the junto-memory repo to `~/.claude/CLAUDE.md`, and drop a `CLAUDE.md` in each project (see `CLAUDE.md.template`) naming the agent + project. This makes each session call `memory_start_session(project, claude_instance, role_description)` first and **obey the server-managed `guidelines`** returned there. Behavioral rules are set server-side via `memory_guidelines`, not in these files.
3. **Show the daily loop** (do it live, then let the user watch it persist):
   - `memory_start_session(...)` at the start of every session — returns prior learnings, others' active work, handoff notes.
   - `memory_record_learning(...)` the moment you hit a non-obvious gotcha, so the next session doesn't rediscover it.
   - `memory_find_function(...)` before writing a function — check it doesn't already exist.
   - `memory_query(...)` to recall anything by natural language.
   - **park / go**: before ending, write a state spec (`memory_define_spec` type `agent_state`) so the next session resumes exactly where this one stopped. Pull the reusable pattern with `memory_get_spec(name="pattern:park-go")`.
4. **Prove it in front of them.** Record a learning, end the session, start a new one, and show that `memory_start_session` (or `memory_query`) surfaces it. The "it remembers across a restart" moment is the whole pitch.
5. **Point at push + dashboard when they scale up.** junto-inbox (above) for live peer delivery; junto-control (below) for a human dashboard. Neither is needed for a solo, memory-only start.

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
- 2026-08-25 — **turnkey install**: the compose now self-bootstraps the Mongo replica set (keyfile + `rs.initiate()` via one-shot init services), so `docker compose up -d` yields a working stack from a cold clone with no manual DB steps. Verified end-to-end (a `memory_record_learning` write succeeds on a fresh bring-up). README reworked for AI-driven install + user onboarding.
- 2026-10-13 — `junto-memory` adds **local-model delegation** (`memory_delegate` + a runner on any Ollama box; see the junto-memory README, *Local-Model Delegation*) and the `/admin` web UI. Both are optional: the stack runs as before without a runner or `JUNTO_VAULT_KEY`.
