# mcporter — Architecture

mcporter is a **skill**, not a service. It contains no runtime code of its own. Its
entire job is to (1) **declare** a dependency on the external `mcporter` node CLI and
how to install it, and (2) **teach** an agent the small set of CLI commands that let
it talk to any MCP server. This document explains that shape, the flow of a tool
call, and where the skill sits in the SKWorld ecosystem.

## What a skill is here

A SKWorld/clawdbot skill is a declarative package whose source of truth is a single
`SKILL.md` file:

- **YAML frontmatter** — `name`, `description`, `homepage`, and a `metadata` block.
  The `metadata.clawdbot` object carries the machine-actionable bits:
  - `requires.bins: ["mcporter"]` — the runtime must have this binary on PATH.
  - `install: [...]` — an ordered list of install steps. mcporter declares one
    step of `kind: "node"` for the `mcporter` npm package, exposing the `mcporter`
    binary. This lets the runtime self-provision the dependency on first use.
- **Markdown body** — the agent-facing instructions: a terse, copy-pasteable
  command cheat-sheet (list / call / auth / config / daemon / codegen) plus notes
  (default config path, prefer `--output json`).

`.clawdhub/origin.json` records registry provenance — the clawdhub `slug`, the
`installedVersion`, the `registry` URL, and `installedAt` — so the skill can be
tracked, updated, and re-resolved from the registry.

## How a tool call flows

```mermaid
sequenceDiagram
    participant A as Agent (skcapstone)
    participant S as SKILL.md (this skill)
    participant R as Runtime (clawdbot)
    participant C as mcporter CLI
    participant M as MCP server

    A->>S: load skill (need an MCP tool)
    S-->>R: requires bins:[mcporter]
    R->>R: check PATH / run node install step if missing
    A->>C: mcporter list <server> --schema
    C->>M: connect (HTTP or stdio) + list tools
    M-->>C: tool list + arg schemas
    C-->>A: schema (use --output json)
    A->>C: mcporter call <server.tool> key=value
    C->>M: MCP tools/call
    M-->>C: result
    C-->>A: result (JSON)
```

The skill's value is in steps 1-3: it makes the binary's existence guaranteed and the
command surface known, so the agent can go straight from "I need a tool on server X"
to a correct `mcporter call`.

## Command surface (what the CLI exposes)

```mermaid
flowchart TD
    MC["mcporter"] --> DISC["discover"]
    MC --> EXEC["execute"]
    MC --> CFG["configure"]
    MC --> DAEMON["daemon"]
    MC --> GEN["generate"]

    DISC --> L["list / list --schema"]
    EXEC --> CALL["call (selector · function · URL · --stdio · --args JSON)"]
    EXEC --> AUTH["auth (OAuth, --reset)"]
    CFG --> CONFIG["config list|get|add|remove|import|login|logout"]
    DAEMON --> D["daemon start|status|stop|restart"]
    GEN --> GC["generate-cli (--server / --command)"]
    GEN --> IC["inspect-cli <path>"]
    GEN --> TS["emit-ts <server> --mode client|types"]
```

Transports the `call` verb supports: configured **server** (by name), full **URL**,
and **stdio** (a spawned command, e.g. `--stdio "bun run ./server.ts"`). Argument
forms: `key=value`/`key:value` selectors, function syntax, or `--args` JSON.

## Source / content map

| Path | Role |
|---|---|
| `SKILL.md` | the whole skill — frontmatter (name/description/homepage + `metadata.clawdbot` install recipe) and the markdown command cheat-sheet the agent reads |
| `SKILL.md` → `metadata.clawdbot.requires.bins` | declares the `mcporter` binary as a hard dependency |
| `SKILL.md` → `metadata.clawdbot.install` | the node install step (`npm` package `mcporter`) the runtime runs to provision the binary |
| `.clawdhub/origin.json` | clawdhub registry provenance: `slug`, `installedVersion`, `registry`, `installedAt` |
| `README.md` | human-facing overview: value prop, usage table, where-it-lives |
| `docs/ARCHITECTURE.md` | this document |
| *(external)* `mcporter` node CLI | the actual MCP client this skill wraps — installed, not vendored |

## Configuration

- Default config file: `./config/mcporter.json`. Override per-invocation with
  `--config <path>`.
- `mcporter config …` manages this file (add/remove servers, login/logout, import).
- Agents should pass `--output json` for parseable results.
- OAuth state for a server is established with `mcporter auth <server|url>` and reset
  with `--reset`.

## Where it lives in the ecosystem

```mermaid
flowchart TD
    subgraph AUTHOR["Authoring & distribution"]
      SKSKILLS["skskills<br/>(author SKILL.md + metadata)"]
      CLAWDHUB["clawdhub<br/>(skill registry / provenance)"]
    end
    subgraph RUNTIME["Agent runtime (Core)"]
      SKCAP["skcapstone<br/>(loads + invokes skills)"]
      CAPAUTH["capauth<br/>(identity, OAuth/secrets)"]
    end
    subgraph SUBSTRATE["Substrate"]
      SKOS["skos<br/>(capability resolve · packaging)"]
    end
    MCPORTER["**mcporter** skill"]
    CLI["mcporter CLI (node)"]
    EXT["MCP servers<br/>(HTTP · stdio · URL)"]

    SKSKILLS -->|defines| MCPORTER
    CLAWDHUB -->|distributes| MCPORTER
    SKOS -->|deploys via| SKCAP
    SKCAP -->|invokes| MCPORTER
    MCPORTER -->|requires/install| CLI
    CAPAUTH -.->|tokens| CLI
    CLI -->|MCP protocol| EXT
```

mcporter is the agent's **outbound bridge to the MCP ecosystem** — a Comms-tier skill
authored in `skskills`, distributed through `clawdhub`, deployed via `skos`, and
invoked by the `skcapstone` agent framework. It owns no data and runs no daemon of
its own (the MCP daemon belongs to the wrapped CLI); it is pure declarative glue.

Part of the **[SKWorld](https://skworld.io)** sovereign ecosystem · 🐧 smilinTux
