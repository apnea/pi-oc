# Running opencode on Cloudflare: Durable Objects, workerd, and the free tier

**Date:** 2026-12-02
**Evidence:** pinned source `~/src/upstream/anomalyco/opencode@v2.4.3`
(`packages/server/src/workerd.ts`, `packages/sdk/src/workerd.ts`, `packages/sdk/README.md`,
probes under `packages/server/script/`) — read directly, plus Cloudflare's published pricing and
limits (linked inline). Companion docs: [opencode-vs-pi.md](opencode-vs-pi.md),
[pi-opencode-parity.md](pi-opencode-parity.md).

## 1. What a Durable Object (DO) is

Cloudflare Workers are stateless functions that can run simultaneously on many machines — good
for scale, useless for state or coordination. A **Durable Object** is a Worker class instantiated
as a **single, globally-unique object per ID**: exactly one instance worldwide, single-threaded.
Each DO carries:

- **its own private SQLite database** (the `storage` opencode injects),
- **alarms** — schedule a future wake-up (`storage.setAlarm`),
- **WebSocket Hibernation** — open WebSockets survive eviction; the object sleeps at zero
  duration cost and wakes when a socket receives traffic.

Mental model: *one tiny single-threaded server per entity* (per user, per session, per document)
with built-in SQLite and push-to-wake, no servers to manage. opencode's workerd profile maps
"one agent instance" onto one DO.

- Docs: <https://developers.cloudflare.com/durable-objects/>,
  <https://www.cloudflare.com/products/durable-objects/>

## 2. What opencode's workerd support consists of

Two layers (no `wrangler.toml` exists in-repo — the repo ships the runtime profile, not a
deployment; deployable Workers are left to embedders):

1. **Server profile** — `packages/server/src/workerd.ts` (198 LOC): the same Effect route graph
   as the normal server (`createRoutes`), plus a declarative `replacements()` list swapping every
   intentionally-local service. Bundled with
   `bun build src/workerd.ts --conditions=workerd --target=node` (probe:
   `packages/server/script/workerd-probe.ts`).
2. **SDK entrypoint** — `@opencode/sdk/workerd` (Promise) and `@opencode/sdk/workerd/effect`
   (Effect): `OpenCodeWorkerd.create(...)` returns the same typed `OpenCode.Interface` as the
   standard SDK plus `fetch()` and `alarm()`.

### Platform adaptation (verified in `ServerWorkerd.replacements`)

| Local service | workerd replacement |
|---|---|
| SQLite database (bun/node backends) | Injected **`DurableObjectStorage` SQLite** (`sqlite.workerd.ts`) |
| File watcher, fff search | Disabled via option flags |
| Shell/process spawning (`CrossSpawnSpawner`) | Typed "no-execution-plane" layer; bare locations route/gate through `Environment` (works on attached remote workspaces, fails cleanly otherwise) |
| PTY, npm installs | Explicit unsupported layers with typed defects |
| Blob store (local `blobs/` dir), video generation | Unsupported layers |
| Plugin discovery (fs scan, npm install) | `ConfigPluginSource.empty` — **precompiled plugins only**, bundled with the Worker |
| Config (filesystem) | Injected as an inline string |
| Image resizing (Photon WASM) | Optional host-supplied resizer (e.g. backed by Cloudflare Images binding); omitted → images pass through unchanged |
| models.dev catalog fetch | Off by default — wakes serve the bundled snapshot with no network |
| `fetch` | Replaceable — e.g. routed through a **Service Binding** |

## 3. DO-specific design decisions

- **Zero-cost hibernation.** Idle polling off (`keepWarm: 0`, `pollInterval: null`); workspace
  idle-suspension scheduled via `storage.setAlarm()`. The DO's `alarm()` forwards to
  `handler.alarm()`, so the isolate can evict entirely while idle.
- **Eviction mid-turn is a first-class case.** From the source: "Eviction can kill the isolate
  between a turn's Started and terminal events with no teardown. The write-ahead execution claim
  plus the boot-time resume in `serve` recovers such orphaned turns by replaying the drain from
  durable history on the next wake." Durable event persistence is *forced* here
  (`events: { persist: true }`) — not opt-out.
- **Machine links over WebSocket Hibernation.** With `state: ctx` passed in, remote workers dial
  `machine.link` as on Node, upgraded through a `WebSocketPair`; idle links let the object
  hibernate and a wake carries the link on unchanged. Forward `webSocketMessage/Close/Error` to
  the handler. Probes: `packages/server/script/workerd-machine-link.worker.ts`,
  `probe:workerd-machine-link`.
- **HTTP surface:** full API (`/api/*`, `/api/event` SSE) plus machine-link upgrades, optional
  HTTP Basic auth (user `opencode`), CORS/cross-site checks.

## 4. What a deployment looks like

The SDK README example (~20 lines, Promise flavor):

```ts
import { OpenCodeWorkerd } from "@opencode/sdk/workerd"
import myPlugin from "./my-plugin"

export class OpenCodeDO {
  private readonly opencode: Promise<OpenCodeWorkerd.Interface>

  constructor(state: DurableObjectState) {
    this.opencode = state.blockConcurrencyWhile(() =>
      OpenCodeWorkerd.create({
        storage: state.storage,
        config: { default_agent: "build" },
        plugins: [myPlugin],
      }),
    )
  }

  async fetch(request: Request) {
    const opencode = await this.opencode
    return opencode.fetch(request)
  }

  async alarm() {
    const opencode = await this.opencode
    await opencode.alarm()
  }
}
```

Plus a thin default Worker that routes to the DO by ID, `wrangler.toml`, and `wrangler deploy`.
Practical shape:

1. Agent state, sessions, HTTP API, and SSE event feed live **in the DO**.
2. LLM calls go out from the DO via `fetch`; provider keys as Worker secrets; models.dev served
   from the bundled snapshot (no network on wake).
3. **Execution stays on machines that dial in** — a bare DO has no filesystem/shell, so your
   laptop runs a machine-link (WebSocket) into the DO; sessions live in the object, tools run
   locally where they link in. Idle links hibernate the object; a wake carries them unchanged.
4. Config as inline string; plugins must be precompiled bundle imports.

Expect glue work: no deploy template exists in-repo; the `probe:workerd*` scripts cover the
runtime but not wrangler setup or a machine-link client.

## 5. Free tier (SQLite-backed DOs, on Workers Free since Jan 2026)

| Resource | Free limit / day |
|---|---|
| Requests | 100,000 |
| Duration | 13,000 GB-s (≈3.6 h of a fully-awake 1 GB object) |
| SQLite row reads | ~5M |
| SQLite row writes | 100K |
| SQLite storage | ~5 GB total (~1 GB per object) |
| CPU per invocation | 10 ms (Workers Free) |

Workers Paid ($5/mo): 1M requests/mo + $0.15/M, 400,000 GB-s/mo duration, 25B row reads/mo,
10 GB per SQLite object, higher CPU limits.

Why opencode fits these economics unusually well: the profile was **designed for them** —
hibernation means an idle agent costs literally nothing; agent turns are I/O-bound (waiting on
LLM streams burns neither GB-s nor CPU); and the heavy work (file edits, shell) happens on your
linked machine, not the DO. Personal "agent asleep between my prompts" usage is the design
target.

Watch-outs:

- **10 ms CPU per invocation** (Workers Free) is tight for large-context assembly; streaming
  waits are fine, JSON/markdown/event-processing churn adds up.
- **The durable event log writes every event** — a chatty session eats into 100K rows/day.
- **~1 GB per-object SQLite** caps session history (a local `opencode.db` already grows to
  hundreds of MB).
- Team-shaped or long-running usage → Workers Paid ($5/mo).

## 6. Sources

- Pin: `packages/server/src/workerd.ts`, `packages/sdk/src/workerd.ts`,
  `packages/sdk/README.md` (§Workerd), `packages/server/package.json` (`probe:workerd*`)
- Cloudflare DO pricing:
  <https://developers.cloudflare.com/durable-objects/platform/pricing/>
- Cloudflare DO limits:
  <https://developers.cloudflare.com/durable-objects/platform/limits>
- Workers pricing (free plan, CPU limits):
  <https://developers.cloudflare.com/workers/platform/pricing/>
- DO product page: <https://www.cloudflare.com/products/durable-objects/>
