# mcporter — the MCP server porter 📦

> **Every MCP server, one CLI — list it, auth it, call it, generate against it.**
> A thin agent **skill** that puts the `mcporter` command-line tool in your agent's
> hands so it can talk to any MCP server (HTTP or stdio) without bespoke glue.

`mcporter` is an [SKWorld](https://skworld.io) **skill**: a small, declarative
capability package (a `SKILL.md` manifest + clawdhub install metadata) that teaches
an agent how and when to drive the [`mcporter`](http://mcporter.dev) CLI. The skill
itself ships no runtime — it **declares a dependency** on the `mcporter` node binary
and the recipe to install it, then hands the agent a tight cheat-sheet of the
commands that matter.

**The core idea:** MCP servers are a fast-growing zoo (one per tool, per vendor, per
local stdio process). `mcporter` is the universal porter that carries your agent's
requests to *any* of them — list servers, inspect tool schemas, call a tool, run the
OAuth dance, edit config, run a connection daemon, and even generate a typed
CLI/TypeScript client. This skill is the wrapper that makes all of that
agent-invocable.

## The 60-second version

```mermaid
flowchart LR
    AGENT["agent needs a tool<br/>on some MCP server"] -->|loads| SKILL["**mcporter** skill<br/>(SKILL.md cheat-sheet)"]
    SKILL -->|ensures installed| BIN["mcporter CLI<br/>(node binary)"]
    BIN -->|HTTP or stdio| MCP["any MCP server<br/>(linear · github · local stdio · URL)"]
    MCP -->|JSON result| AGENT
```

You don't write a client per server. The agent reads the skill, the skill ensures the
`mcporter` binary is present, and one CLI speaks MCP to all of them.

## Quickstart

```bash
# The skill declares this install (clawdbot does it for you on first use):
npm install -g mcporter            # provides the `mcporter` binary

mcporter list                      # discover configured MCP servers
mcporter list <server> --schema    # inspect a server's tools + arg schemas
mcporter call <server.tool> key=value   # call a tool, print the result
```

Default config lives at `./config/mcporter.json` (override with `--config`). Prefer
`--output json` for machine-readable results an agent can parse.

## Usage — what the skill teaches

| Task | Command |
|---|---|
| **List servers** | `mcporter list` |
| **Inspect tools/schema** | `mcporter list <server> --schema` |
| **Call a tool (selector)** | `mcporter call linear.list_issues team=ENG limit:5` |
| **Call (function syntax)** | `mcporter call "linear.create_issue(title: \"Bug\")"` |
| **Call a full URL** | `mcporter call https://api.example.com/mcp.fetch url:https://example.com` |
| **Call a stdio server** | `mcporter call --stdio "bun run ./server.ts" scrape url=https://example.com` |
| **Call with JSON args** | `mcporter call <server.tool> --args '{"limit":5}'` |
| **OAuth a server** | `mcporter auth <server\|url> [--reset]` |
| **Manage config** | `mcporter config list\|get\|add\|remove\|import\|login\|logout` |
| **Run the daemon** | `mcporter daemon start\|status\|stop\|restart` |
| **Generate a CLI** | `mcporter generate-cli --server <name>` (or `--command <url>`) |
| **Inspect a generated CLI** | `mcporter inspect-cli <path> [--json]` |
| **Emit TypeScript** | `mcporter emit-ts <server> --mode client\|types` |

## When to use it

- An agent (or you) needs to reach an MCP server that isn't already wired into the
  runtime — ad-hoc, by URL, or a local stdio process.
- You want to **inspect** a server's tools and arg schemas before calling.
- You need a one-shot OAuth flow against an MCP server.
- You want to **generate** a typed CLI or TS client from a live MCP server.
- You're editing MCP server config from the command line.

## What's in the package

| Piece | What it is |
|---|---|
| **`SKILL.md`** | the skill manifest — frontmatter (name/description/homepage + clawdbot install recipe) plus the agent-facing command cheat-sheet |
| **`metadata.clawdbot`** | `requires.bins: ["mcporter"]` + a node install step (`npm` package `mcporter`) so the runtime can self-provision the binary |
| **`.clawdhub/origin.json`** | clawdhub registry provenance (slug, installed version, registry URL) |
| **the `mcporter` CLI** | the *external* node binary this skill wraps — not vendored here; pulled via the declared install |

## Where it lives in SKStack v2

mcporter is a **Comms-tier skill**: it is how a SKWorld agent reaches the wider world
of MCP servers. It rides on top of [skos](https://skos.skworld.io) (which packages
and resolves capabilities) and is loaded into agents the same way every other skill
is — authored under `skskills`, installed via clawdhub, invoked from the agent
runtime (`skcapstone`).

```mermaid
flowchart TD
    OP["operator / agent"] -->|loads skill| MCPORTER
    subgraph CORE["Core"]
      SKCAP["skcapstone<br/>(agent framework / skill loader)"]
      CAPAUTH["capauth<br/>(identity / secrets)"]
    end
    subgraph COMMS["Comms (reaching out)"]
      MCPORTER["**mcporter** skill<br/>→ mcporter CLI"]
      SKCHAT["skchat"]
      SKCOMMS["skcomms"]
    end
    subgraph PLATFORM["Platform substrate"]
      SKOS["skos<br/>(packaging · capability resolve)"]
      SKSKILLS["skskills<br/>(skill authoring/registry)"]
      CLAWDHUB["clawdhub<br/>(skill registry)"]
    end
    EXT["the MCP zoo<br/>(linear · github · stdio servers · URLs)"]

    SKCAP -->|invokes| MCPORTER
    SKSKILLS -->|authored as| MCPORTER
    CLAWDHUB -->|distributes| MCPORTER
    SKOS -->|deploys skills via| SKCAP
    CAPAUTH -.->|OAuth / tokens| MCPORTER
    MCPORTER -->|HTTP / stdio| EXT
```

Part of the **[SKWorld](https://skworld.io)** sovereign ecosystem · 🐧 smilinTux
