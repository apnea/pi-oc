# opencode vs pi — in-depth comparison

**Date:** 2026-12-01
**Subjects:**
- `~/src/upstream/anomalyco/opencode@v2.4.3` — "The open source AI coding agent" (230k stars, MIT)
- `~/src/upstream/earendil-works/pi@v1.7.0` — "Minimal, extensible agent harness" (125k stars, MIT)

**Method:** static reading of the pinned clones only; no builds or tests executed.
Sections 8–10 (public reception and the wider harness landscape) were added on 2026-12-01 from
web research; those sections rely on third-party sources of varying rigor and cite them inline. LOC figures
from a dossier pass (whole-file `wc -l`, excluding `node_modules`/`dist`/`target`); load-bearing
claims (hook inventories, tsconfigs, largest files) were independently spot-checked and verified.
The opencode pin is a single squashed release commit, so its git history is unavailable locally —
its cadence claims are inferred from the CHANGELOG (marked INFERENCE below). Both repos are org
developments heavily diverged from their name-sakes; pi is the Mario Zechner (badlogic) project,
with Armin Ronacher as #2 committer.

---

## 1. Identity and product surface

| | opencode | pi |
|---|---|---|
| Positioning | A product/platform: "the open source AI coding agent" | A toolkit: "minimal, extensible agent harness you can make your own" |
| Ecosystem | 230k stars, 23.7k commits, weekly releases, desktop app (beta), docs in 20+ locales | 125k stars, 9.7k commits, ~weekly-biweekly releases, 338 contributors |
| Ships | `opencode` CLI (Bun), SolidJS TUI, web app, Electron desktop, SDK, Cloudflare workerd profile, Rust PTY daemon (`@opencode/pty`), unreleased Rust client port (304K LOC) | `pi` CLI (Node ≥22, esbuild bundle, standalone binaries), TUI library with native N-API addons, Rust SSH-exec daemon (`packages/env`), TS SDK; experimental p2/p3 platform apps + Swift menu-bar app |
| Size | ~913K LOC TS + ~322K LOC Rust | ~490K LOC src (TS/Rust/Swift); + ~318K LOC in the experimental chord/durable/p2/p3 axis |
| Install | curl script, npm `@opencode/cli`, brew/pacman/mise/nix, desktop cask | curl installer (pins transitive deps via generated install-lock), npm `--ignore-scripts`, nix `stable` channel |

## 2. Architecture

### opencode: client/server-first

The TUI is never in-process with core. The CLI resolves or spawns `opencode serve`
(`packages/cli/src/services/server-connection.ts`): explicit `--server`, standalone child with
stdin as an ownership lease, or an elected background service with a registration file and
password. One Effect `HttpApi` definition in `packages/protocol` is the single source of truth:
it code-gens TS clients (Promise/Effect/Solid flavors), the Rust client's `api-types`, and
OpenAPI. Events flow over SSE (`packages/server/src/event-feed.ts`); PTY and client-side MCP over
WebSocket tickets. Session state is SQLite (drizzle — vendored fork,
`packages/core/src/database/`) with a durable event log and inbox/execution-claim crash recovery
(`src/bus.ts`; AGENTS.md §Session Core). The same server runs on Bun/Node and as a Cloudflare
Durable Object (`packages/server/src/workerd.ts`). Dependency direction is lint-enforced:
Schema ← Core/Protocol ← Server; clients never touch Core.

### pi: in-process-first

`InteractiveMode` constructs `AgentSession` directly; the same session core backs all four modes
— interactive, RPC (JSONL over stdio, ~60 command types), print, JSON
(`packages/coding-agent/src/core/agent-session.ts`, header comment). Sessions are append-only
JSONL trees with parent pointers, so branching is first-class
(`src/core/session-manager.ts`). The agent loop is a zero-dependency 2,890-LOC package
(`packages/agent`). The large `chord` (193K LOC object runtime for multi-process apps),
`durable` (pluggable-storage harness), and `env` (Rust daemon for SSH remote execution) packages
are a separate product axis powering the p2/p3 apps — the coding agent does **not** depend on
them. Its 5 internal deps are agent, ai, codemode, mcp, tui (+17 external).

### Contrast

opencode's architecture buys multi-client, remote, cloud, and desktop from one design decision —
at the cost of service discovery/election and a much larger moving surface. pi's buys simplicity
and embeddability; RPC/SDK exist but the default is a plain process. Both hand-write provider
APIs (opencode: 57 protocol files; pi: 49 API files on official vendor SDKs). Neither uses Vercel
AI SDK as a backbone; only opencode offers an `@ai-sdk` `LanguageModelV3` interop shim
(`packages/core/src/aisdk.ts`).

## 3. Implementation quality

| Dimension | opencode | pi | Edge |
|---|---|---|---|
| TS strictness | `strict` via @tsconfig/bun (INFERENCE), but `noUncheckedIndexedAccess: false` explicitly in core/cli/server/tui/schema/plugin/ai; no `exactOptionalPropertyTypes`; dual TS6 + TS7-beta toolchain | `strict`, `erasableSyntaxOnly`, `verbatimModuleSyntax` in `tsconfig.base.json`; TS 7.0.2 native as primary checker | pi |
| Tests | ~505K test LOC, ~1,652 files (1.24:1 vs src); bun test; Playwright e2e (web); custom headless TUI simulator (+ Rust twin); fast-check in only 6 files | ~409K test LOC, 1,439 files (0.83:1); vitest + node:test split; conformance culture: 2,148-LOC storage spec run against 4+ backends, official MCP conformance suite w/ committed baseline, JSON-Schema suite 2222/2223, Docker-isolated docs-lift evals, `env -i` scrubbed runner | tie — opencode: volume + UI testing; pi: conformance rigor |
| Error handling | Effect 4 at unusual depth (121 `Context.Service` files, 827 `Effect.fn` sites in core); pattern correctness enforced by ast-grep rules with their own test suite | Exceptions in agent core; `Result<T,E>` canonical at env/durable/Rust boundaries — deliberate but dualist | opencode (consistency) |
| Lint/gates | oxlint + 18 custom anti-slop rules + ast-grep effect-simplification rules; TSDoc enforcement for GUI SDK | Biome + supply-chain AST checks: exact pins, no phantom deps, `.ts` import extensions, per-entry-point import-graph budgets (catches ~37MB barrel accidents), lifecycle-script allowlist | both impressive, different obsessions |
| Dependencies | core: 38 runtime deps; 21 patched upstream deps + vendored drizzle; `minimumReleaseAge` 3 days | coding-agent: 17 external deps; zero-external-dep schema/telemetry/agent/chord; exact pins, `min-release-age=2`, pre-commit lockfile blocking | pi |
| Giant files | Mild in core (max ~2.6K); one monster: `tui/src/routes/session/index.tsx` 4,088 | Real in flagship: `interactive-mode.ts` 7,397, `agent-session.ts` 4,579, `package-manager.ts` 3,029 — while chord's own style guide caps files at ~1,000 | opencode |
| Docs | 21 nested AGENTS.md, `specs/v2/` with authority table, curated CHANGELOG, self-dogfooded `.opencode/` | 45 docs pages for the CLI alone, 70 type-checked extension examples, 14 SDK examples, 6,801-line CHANGELOG, chord `design.md` + decision log, self-dogfooded `.pi/` | tie — best-in-class both |

## 4. Flexibility of use

- **Providers.** opencode: 44 native providers + ~25 hosted/credential plugins (ChatGPT OAuth,
  Claude Agent SDK, Copilot, GitLab, Databricks, Snowflake, vLLM, …) + any `@ai-sdk` V3 model;
  models.dev snapshot catalog, lenient decode. pi: ~45 built-in providers (incl. regional/CN
  variants), catalog generated from models.dev with authored corrections, Nix-pinned revision,
  runtime overlay from pi.dev. Roughly equal breadth; opencode wins escape hatches, pi wins
  catalog hygiene.
- **Config.** opencode is enterprise-grade: platform system dirs, macOS MDM managed preferences,
  global → explicit `--config` → project walk (incl. `.claude`/`.agents` dirs) → per-project
  overlays, JSONC, hot reload (`packages/core/src/config/discovery.ts`). pi is simpler:
  `~/.pi/agent/` + project `.pi/`, with a project-trust gate before project config/extension
  loads (`src/config.ts`).
- **Headless/embedding.** opencode: `run`, `serve` (default/`--service`/`--stdio`), `api`, ACP,
  in-process SDK with no listener, Cloudflare Durable Object profile — server-centric,
  network-native. pi: RPC/JSON/print modes, `createAgentSession()` SDK, `pi-agent-core` /
  `pi-durable` as embeddable libraries (OpenClaw cited as a real-world embedder) —
  process-centric.
- **Security stance.** Similar honesty, different packaging. opencode SECURITY.md: "No
  Sandbox"; permissions are UX, with a `permission.evaluate` hook. pi ships **no built-in
  permission system at all** and documents three containerization patterns instead (Gondolin
  micro-VM extension, plain Docker, OpenShell).

## 5. Moddability

### opencode — broader, more governed, three separate modding runtimes

- **Server plugins**, two flavors (Promise and Effect, identical capability domains, adapter in
  `core/src/plugin/promise.ts`): ~21 hook points — `tool.execute.before/after` (only `.before`
  may fail), 15 `session.*` hooks (`prompt`, `context`, `compaction`, `generate`, `title`,
  `model.request`, `http.request/response`, `retry`, `experimental.ws.*`, …),
  `permission.evaluate`, `shell.create.before`, `aisdk.provider.options/sdk`
  (`packages/plugin/src/effect/{tool,session,permission,shell,aisdk}.ts` — verified). Plus ~15
  **transform domains**: agent, command, provider, model, mcp, skill, integration, vcs,
  websearch, worktree, storage, event, rpc, reference.
- **TUI plugins** (`@opencode/plugin/tui`): live collections, event bus, routing, **slot system**
  with prepend/append/before/after/replace placement (`tui/src/plugin/structure.ts`), keymap
  augmentation.
- **GUI plugins** (desktop/web): 12 registries — panels, settings pages, titlebar items, composer
  pills, code-block actions, style/CSS, themes, IPC contracts — with enforced TSDoc and a written
  governance doc (`packages/gui-plugins/AGENTS.md`). 15 built-ins ship this way (terminal,
  browser/CDP, SSH, WSL, Office rendering, review).
- Loading: npm/git/dir discovery, hot reload with digest tracking, org policy can deny
  `plugin.use`. Markdown agents/commands, custom tools, themes, keymaps, MCP client (+ MCP-as-
  skills with per-version approval).
- Weak spots: LSP config schema exists but **no runtime wiring** in v2.4.3; `experimental.*`
  hook names are moving ground.

### pi — deeper per-process, simpler to grasp, best-documented

- **38 typed events** on `pi.on()` (`core/extensions/types.ts:1651-1718` — verified) with
  documented handler semantics per pattern (notification / in-place mutation / chained transform
  / gate / last-override): full session lifecycle; **the entire provider pipeline is hookable**
  (`before_provider_headers`, `before_provider_request`, `after_provider_response`,
  `provider_stream_event`, `cache_warming_decision`); tool interception (`tool_call` can
  block/mutate input, `tool_result` can rewrite output); `input`/`user_bash` interception; trust
  override; custom compaction summary.
- **Registration API:** `registerTool` (TypeBox schema, codemode exposure), `registerCommand`,
  `registerShortcut`, `registerFlag`, **`registerProvider` incl. an OAuth `/login` flow and a
  custom `streamSimple` API handler**, `registerVirtualModel` (per-request routing),
  `registerMcpServer`, message/entry/tool/markdown renderers, extension-to-extension event bus.
- **`ctx.ui` is unmatched for terminal modding:** dialogs, raw key capture, widgets, custom
  footers/headers, autocomplete providers, arbitrary focused overlays (`custom<T>`), and
  **`setEditorComponent` — replace the entire input editor**. Games ship as examples (snake,
  doom-overlay).
- 70 single-file examples + dirs (including **subagent and plan-mode implemented as
  extensions** — the README's "we skip those" is literal), skills, prompt templates, themes,
  keybindings, and an npm/git **package manager** for distributing all of it.

### Verdict

If "modding" means reshaping agent behavior, pi's surface is deeper and more coherent — the
provider request pipeline, tool I/O, trust, compaction, and the editor itself are all
first-class extension points, each with a working example. If it means building UI/product on
top, opencode wins — TUI slots and 12 GUI registries are a different league, and its transform
domains cover more of the system. Raw counts aren't directly comparable: pi has ~38 events + ~10
register APIs; opencode ~21 hooks + ~15 transform domains + TUI/GUI registries. Both hot-reload.

## 6. Other criteria

- **Supply chain.** pi is extraordinary (exact pins enforced by AST, install-lock with
  lifecycle-script allowlist, `min-release-age`, npm-audit CI, publish-validated tarballs).
  opencode is solid (3-day minimum release age, signed release pipeline with an explicit
  build/publish security boundary) but carries 21 patches + vendored drizzle.
- **Trajectory/risk.** opencode's 304K-LOC Rust client is an unshipped parallel client kept in
  lockstep via parity suites — a large standing tax ("does not ship yet" per its README). pi's
  chord/durable/p2/p3 axis is ~318K LOC of declared-experimental ground (p2: "It will be gone
  soon"; durable: "API changes without notice"; p3 needs Node ≥26 and is POSIX-only) — but it is
  cleanly firewalled from the CLI.
- **Community posture.** pi auto-closes new contributors' issues/PRs pending maintainer review
  (high-bar, explicitly documented). opencode runs automated triage including a `triage-slop`
  workflow. Both MIT; both dogfood themselves (`.opencode/`, `.pi/` in-repo).
- **Telemetry.** Neither phones home by default — opencode OTLP/Sentry are opt-in via env; pi
  removed install telemetry entirely in v1.7.0.

## 7. Bottom line

| Choose | when you value | accept |
|---|---|---|
| **opencode** | a platform: client/server + remote + cloud + desktop from one protocol, enterprise config, broadest modding surface (server/TUI/GUI), Effect discipline, UI-test volume | heavier deps and patches, weaker default TS strictness, the Rust-port tax |
| **pi** | a harness: cleanest embeddable core loop (zero-dep `agent`, 4 thin I/O modes), strictest types, supply-chain discipline, conformance rigor, deepest single-process extension API with the best docs/examples | monolith files in the flagship package, dual test frameworks, churn on the experimental platform axis |

Both are top-of-class for 2026 and architecturally honest about their tradeoffs. They mainly
differ in where they placed complexity: opencode in the runtime topology, pi in the extension
surface.

---

## 8. Public reception (web research, 2026-12-01)

### 8.0 Two lineage notes the reviews force

1. **opencode v1 vs v2.** Most published reviews describe the v1.x product: Go + Bubble Tea TUI,
   Vercel AI SDK provider stack (sst lineage; repo later moved to `anomalyco` after the SST team
   rebranded to Anomaly). OpenCode 1.0 threw out the Go TUI and rebuilt it as OpenTUI (Zig core +
   SolidJS); v2 is the large TS rewrite our pin (v2.4.3) contains — hand-rolled provider stack,
   no Vercel AI SDK backbone, no LSP runtime (yet). Several review claims ("Bubble Tea", "AI SDK",
   "LSP star feature") are therefore **stale for v2**. Example: composio praises LSP as a star
   feature (https://composio.dev/content/pi-vs-opencode), but the v2.4.3 pin contains explicit
   TODOs — `packages/core/src/file-mutation.ts:191`
   and `packages/core/src/tool/plugin/edit.ts:254`: *"Notify LSP and collect diagnostics after
   LSP runtime exists"* — plus a settings UI and a v1-config migration shim. Trust the pin over
   the reviews for v2 facts.
2. **pi's move to Earendil.** pi launched 2025-11-30 as `badlogic/pi-mono`
   (https://github.com/badlogic/pi-mono); Mario Zechner's April 2026 post "I've sold out"
   announced the move to earendil-works (recapped at
   https://composio.dev/content/pi-vs-opencode), which built the p2/p3
   cloud platform axis (section 2). The pinned v1.7.0 postdates several items on Mario's famous
   launch "NO list": MCP, compaction, plan mode, and subagents all now exist — mostly as
   extensions/examples — while the no-permissions and YOLO-by-default stances remain
   (now softened by a documented containerization guide).

### 8.1 opencode reception — consensus

**Praise (recurring across
[cloudzy](https://cloudzy.com/blog/opencode-review/),
[standardcompute](https://standardcompute.com/best-ai-agent/opencode),
[dev.to](https://dev.to/onsen/opencode-the-open-source-ai-coding-agent-reviewed-595p),
[totalum](https://www.totalum.app/blog/opencode-vs-claude-code-2026),
[composio](https://composio.dev/content/pi-vs-opencode), Reddit):**
- The most polished terminal TUI in the category ("the strongest answer to 'terminal agents are
  powerful but ugly'"); desktop app; session management; parallel sessions.
- Provider freedom: 75+ providers via models.dev; the default answer for BYOK/local-model work.
- Scale: ~199K stars (Aug 2026, composio) → **230.4K stars (measured 2026-12-01)**; ~8M monthly
  active devs and ">$25M ARR" claims (composio; vendor-adjacent, unverified); Cloudflare
  publishes internal setup docs for it.

**Criticism (recurring):**
- Documentation lags the feature pace (cloudzy, dev.to, standardcompute, links above).
- Autonomous-by-default safety posture vs Claude Code's conservative permission prompts
  (totalum: "gate before actions vs undo after" —
  https://www.totalum.app/blog/opencode-vs-claude-code-2026).
- Resource use: HN thread "OpenCode is pretty resource inefficient" — 1GB+ RAM for the TUI
  (https://news.ycombinator.com/item?id=47465584).
- Token overhead: ~6,900 tokens fixed per request (Systima, below); issue #8234 — a fresh-project
  "what's the tech stack" question burned 13,088 tokens
  (https://github.com/anomalyco/opencode/issues/8234).
- Stability 3/5 and extension compatibility caveats (cloudzy); Windows second-class; "generic
  optimization" vs harness-specific tuning
  (morphllm: https://www.morphllm.com/comparisons/opencode-vs-codex).
- v1→v2 churn pain (upgrade path shipped as `opencode upgrade --major`).

**Defining event:** in January 2026 Anthropic began rejecting Claude Pro/Max OAuth tokens outside
Claude Code; opencode (which had been mimicking the Claude Code client for subscription auth)
removed Claude login after legal pressure — commit message: "anthropic legal requests". George
Hotz called the block "a huge mistake". OpenAI moved the opposite way, opening Codex subscription
auth to third-party harnesses including opencode and pi. History color: the OpenCode name descends
from TermAI (Kujtim Hoxha, 2024) → rebrand by Dax Raad/Adam Elmore → Charm hired Hoxha, pulled
the repo, rewrote history (contributor bans); Charm's fork was renamed **Crush** after backlash,
and the OpenCode name continued as a from-scratch rewrite
(composio: https://composio.dev/content/pi-vs-opencode).

### 8.2 pi reception — consensus

**Praise:**
- The philosophy resonated: four tools, sub-1,000-token system prompt, everything else on a "NO
  list" with public rationales (Mario's launch post, 2025-11-30:
  https://mariozechner.at/posts/2025-11-30-pi-coding-agent/). "Pi feels like the arch Linux
  of coding agent harnesses" (talk audience framing —
  "Building pi in a World of Slop": https://www.youtube.com/watch?v=RjfbvDXpFls); "PI is what it
  looks like when you treat your plugin SDK as the golden path"
  (HN: https://news.ycombinator.com/item?id=47143754); "Pi is model-agnostic by
  subtraction; OpenCode is model-agnostic by maintenance"
  (arcbjorn: https://blog.arcbjorn.com/state-of-cli-coding-agents-2026).
- Armin Ronacher's endorsement (https://lucumr.pocoo.org/2026/1/31/pi/, 2026-01-31): no flicker,
  no memory bloat, and
  above all **transparency** — "I need observability for planning and I don't get that with
  Claude Code's plan mode." Ronacher is pi's #2 committer; his daily extensions are agent-written.
- Measured competence: Terminal-Bench 2.0 competitive at launch
  (https://www.tbench.ai/leaderboard/terminal-bench/2.0); Cline-team runs (May 2026) on
  open-weight models: pi beat Cline on 2 of 4 models, within ~1 point on a third (yage).
- Growth: 54K stars (Jan 2026) → 72.9K (Jul, cosyra) → 94K (Aug, composio) → **125.0K (measured
  2026-12-01)** — the fastest growth in the category per multiple surveys; ~1.3M npm
  downloads/week (composio). cosyra notes the npm package declares no os/cpu constraints, making
  it the most portable install (runs on Termux where opencode's launcher misdetects):
  https://cosyra.com/guides/pi-on-phone.html.
- Ecosystem gravity: OpenClaw (Steinberger's viral multi-channel agent,
  https://github.com/OpenClaw/OpenClaw) runs on pi; `mom` (Slack bot,
  https://github.com/badlogic/pi-mono/blob/main/packages/mom); community extensions
  [pi-subagents](https://github.com/nicobailon/pi-subagents),
  [pi-interactive-shell](https://www.npmjs.com/package/pi-interactive-shell),
  pi-agentic-compaction, desktop clients (tracked at https://taoofmac.com/space/ai/agentic/pi);
  **oh-my-pi ("omp", 16K stars,** https://omp.sh/**)** is a "maximalist pi distribution" — the
  largest feature surface in the category per arcbjorn — i.e. pi's minimal core spawned its own
  opencode-equivalent.

**Criticism:**
- The adoption barrier is economic, not technical: **Anthropic subscription credits cannot be
  used with third-party harnesses**, and Claude users are the largest cohort — "I love Pi, but I
  can't use it" (Pawel Jozefiak's six-harness comparison,
  https://thoughts.jock.pl/p/ai-coding-harness-agents-2026; analysis:
  https://yage.ai/share/pi-coding-agent-locked-out-en-20260518.html — the piece's title: "Pi: A
  Better AI Coding Tool, Locked Out"). GPT/open-weight users get a clean BYOM story.
- No permission system by design — fine for Mario, alarming for teams (heyuan110's layer table:
  "No sandbox, no permissions… tool_call hook + Docker/Gondolin" —
  https://www.heyuan110.com/posts/ai/2026-09-06-pi-coding-agent-review/).
- Governance: dictatorial maintainer by his own description; new contributors' issues/PRs
  auto-closed pending review; deliberately "un-Google-able" name.
- Slower per-task (composio eval: slowest harness, most turns) — patience is part of the price of
  minimalism.

### 8.3 Head-to-head quantitative evidence

**Fixed context overhead per request** (Systima, Jul 2026; 700+ HN points —
https://systima.ai/blog/claude-code-vs-opencode-token-overhead,
https://news.ycombinator.com/item?id=48883275):

| Harness | Fixed overhead |
|---|---|
| Claude Code | ~32,800 tokens |
| OpenCode | ~6,900 tokens |
| pi | <1,000 tokens |

**composio 100-hour head-to-head** (Aug 2026; 30 hard agentic tasks, same model — DeepSeek V4
Pro — through the same tool router; https://composio.dev/content/pi-vs-opencode):

| Metric | pi | OpenCode |
|---|---|---|
| Tasks passed | **21/30 (70%)** | 19/30 (63.3%) |
| Total spend | **$1.64** | $2.25 |
| Cost per success | **$0.078** | $0.119 |
| Cost per *shared* success | $0.031 | $0.032 (tie) |
| Median time/task | 362.9s (slowest of 6) | 280.6s |
| Avg turns/task | 16.3 | 13.1 |
| Task-style edge | audit/census tasks | longer multi-step workflows |

Scorecard: **6–6 tie** ("OpenCode is VS Code, pi is NeoVim"). Matei Zaharia on the same data:
pi achieved the same success rate at ~2x less cost
(https://x.com/matei_zaharia/status/2074943619610649059).

**khanra17 token/caching benchmark** (https://github.com/earendil-works/pi/discussions/6646,
Jul 2026; the most rigorous public
measurement — isolated configs, persistent sessions, external evaluators, corrected mistakes
published):

| Scenario (gpt-5.6-terra) | pi | OpenCode | Codex |
|---|---|---|---|
| Fresh "hi" — total input | **1,148** | 6,357 | 11,882 |
| Two-turn coding task — total input | **27,249** | 69,864 | 108,453 |
| Two-turn — uncached input | 18,033 | **8,936** | 20,389 |
| Cache-hit rate (Luna run) | 48.9% | **84.8%** | — |
| MCP-heavy task — total input | **39,344** (−81%) | 208,551 | — |
| MCP task cost @ $5/$0.5/$30 per M | **$0.199** | $0.421 | — |
| MCP task wall time | **61.7s** | 143.1s | — |

Nuances that matter: OpenCode's high cache-hit percentage is partly a "large stable boilerplate"
effect; pi showed intermittent zero-cache requests (no deterministic bug found); "cache-hit
percentage alone is a poor efficiency metric." Also documented: opencode required isolating three
config paths (`OPENCODE_CONFIG_DIR`, `XDG_CONFIG_HOME`, `XDG_DATA_HOME`) plus `--pure` to get a
clean baseline — a user MCP server leaked in otherwise.

**Public beef, for the record:** Zechner has publicly criticized OpenCode's compaction (pruning
tool results, breaking prompt caching) and its then-Vercel-AI-SDK dependency. Notably, the v2
pin hand-rolls its provider stack — so at least the second complaint no longer applies to v2.

**The framing quotes that keep recurring:**
- "OpenCode is VS Code; Pi is NeoVim" (composio: https://composio.dev/content/pi-vs-opencode).
- "Pi gives you control at the runtime level. OpenCode gives you control at the configuration
  level" (disler: https://github.com/disler/pi-vs-claude-code/blob/main/PI_VS_OPEN_CODE.md).
- "OpenCode plugins extend the harness. Pi extensions can modify the harness itself" — with the
  flip side that pi extensions run in-process and need full trust
  (composio: https://composio.dev/content/pi-vs-opencode).

## 9. The wider CLI harness landscape (late 2026)

### 9.1 Market structure (per [arcbjorn](https://blog.arcbjorn.com/state-of-cli-coding-agents-2026),
[agentvera](https://agentvera.dev/en/blog/best-ai-coding-cli-tools/),
[cosyra](https://cosyra.com/guides/ai-coding-agent-clis-compared.html))

| Category | Tools | Defining trait |
|---|---|---|
| Model-lab harnesses | Claude Code, Codex CLI, Antigravity CLI (ex-Gemini CLI consumer tier), Grok Build, Kimi Code, Mistral Vibe, Qwen Code | Co-tuned model + harness; bundled subscription economics; benchmark leaders |
| Platform CLIs | Copilot CLI, Cursor CLI, Amp (spun out of Sourcegraph), Auggie, Droid, Junie, Qoder, CodeBuddy | Ride an existing platform: IDE, repo hosting, context engine, enterprise governance |
| Open multi-provider | **OpenCode**, Cline (+SDK), Goose (now Linux Foundation/AAIF), Crush (FSL, Charm's Hyper provider), Aider (slowed: last release Aug 2025) | MIT-ish + BYOK; OpenCode is the category's most-starred repo |
| Minimal cores | **pi**, oh-my-pi (omp), mini-SWE-agent (~100 lines), gptme (2023), Zot, Zerostack | Auditable cores; research/hackability; pi is the commercial-grade member |

The two model-lab leaders (Claude Code, Codex CLI) form the frontier pair in public comparisons —
"Claude faster in the loop, Codex deeper on long autonomous work; harness depth (Skills/Hooks/
Plugins/Subagents) is Claude Code's moat; Codex wins on price/surfaces/sandboxing"
([firecrawl](https://www.firecrawl.dev/blog/claude-code-vs-codex),
[composio](https://composio.dev/content/claude-code-vs-openai-codex),
[datacamp](https://www.datacamp.com/blog/codex-vs-claude-code)). The dominant real-world pattern
is running 2–3 harnesses and routing by task and by which subscription you hold.

### 9.2 2026 events that shaped the field

- **Jan 2026** — Anthropic blocks third-party use of Claude subscription OAuth (opencode removes
  Claude login under legal pressure; pi unaffected in mechanism, locked out in economics —
  recap: https://composio.dev/content/pi-vs-opencode; economics:
  https://yage.ai/share/pi-coding-agent-locked-out-en-20260518.html).
- **2026** — OpenAI opens Codex subscription auth to third-party harnesses (incl. opencode, pi —
  recap: https://composio.dev/content/pi-vs-opencode).
- **Feb 2026** — Copilot CLI GA (https://github.blog/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/;
  $10 entry, cloud delegation via `&`, first open-weight model in a major closed agent: Kimi
  K2.7 Code on Azure, Jul; Kimi Code: https://github.com/MoonshotAI/kimi-code).
- **Apr–Jun 2026** — free tiers die: Qwen Code hosted tier (Apr 15), Gemini CLI consumer tier
  (Jun 18) → users pushed to closed Antigravity CLI
  (https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/).
  "Free tiers are not foundations."
- **Dec 2025–2026** — Amp Inc. spins out of Sourcegraph
  (https://sourcegraph.com/blog/why-sourcegraph-and-amp-are-becoming-independent-companies);
  Amp Free becomes ad-funded/waitlisted (https://ampcode.com/news/amp-free).
  Goose moves to the Agentic AI Foundation at the Linux Foundation
  (https://goose-docs.ai/blog/2026/04/07/goose-moves-to-aaif/). Cline ships an SDK
  (https://www.marktechpost.com/2026/05/14/cline-releases-cline-sdk-an-open-source-agent-runtime-now-powering-its-cli-and-kanban-with-ide-extensions-being-migrated/).
  Aider goes quiet (https://github.com/Aider-AI/aider). Kimi Code, Mistral Vibe
  (https://mistral.ai/news/devstral-2-vibe-cli/), Grok Build (https://x.ai/news/grok-build-cli)
  launch; Junie GA (https://blog.jetbrains.com/junie/2026/06/junie-coding-agent-out-of-beta/).
  ACP (Agent Client Protocol) spreads as the editor-hosting standard.

### 9.3 Where opencode and pi sit

They are the two leading *independent* MIT harnesses, and public discussion increasingly treats
them as the open-source head-to-head (r/LocalLLM: "the two most popular agent frameworks come
down to opencode and pi" — https://www.reddit.com/r/LocalLLM/comments/1uirjhq/opencode_vs_pi/).
Against the lab harnesses:

- vs **Claude Code**: opencode is the standard "open Claude Code replacement" answer; pi is the
  "if you want to understand and control the harness" answer. Claude Code keeps the deepest
  first-party extension stack and the fastest loop, with total model lock-in and the harshest
  third-party policy (the thing that made pi's audience "locked out").
- vs **Codex CLI**: OpenAI's third-party-friendly subscription policy makes Codex the only
  frontier subscription that works *through* pi or opencode — a real economic ally of the
  independent-harness category.
- The shared-primitives convergence (subagents, plan mode, approval gates, memory, MCP, portable
  skill files) means harness *design philosophy* — and fixed token overhead — is now the
  differentiator, which is precisely where the opencode/pi contrast is sharpest.

## 10. Bottom line, updated with public evidence

The code-level verdict (section 7) is corroborated and sharpened by public data:

1. **"Platform vs harness" is also the public's framing** — VS Code vs Neovim, config control vs
   runtime control — not just our structural read of the repos.
2. **pi's minimalism is measurably cheaper**, not merely aesthetic: <1K fixed tokens vs ~6.9K
   (Systima), 3–4x less total context traffic in controlled runs, ~2x lower cost per success
   (composio), 2.1x cheaper on MCP-heavy work (khanra17). The measured cost is patience: slowest
   median task time, more turns.
3. **opencode's breadth is measurably heavier**: ~6.9K tokens fixed overhead, 1GB+ RAM reports,
   a 13K-token "what's the tech stack" incident, and config surface complex enough that even
   careful benchmarkers leaked user MCP servers into clean runs. It buys that weight back with
   surfaces (desktop/web/cloud), permissions, and the lowest-friction onboarding in the open
   category.
4. **Reviews lag opencode v2 badly.** Bubble-Tea/Vercel-AI-SDK/LSP claims in current articles
   describe v1.x. The v2 pin's own TODOs show LSP is not yet reimplemented. When evaluating
   either repo, date-stamp every third-party claim against the pinned version.
5. **The structural headwind is shared**: model-lab subscription lock-in. Anthropic's policy
   legally clipped opencode and economically clips pi; OpenAI's openness is the category's
   economic lifeline. For anyone building *on* these harnesses (as in `~/src/pi-oc`), BYOK /
   open-weight / OpenAI-auth paths are the durable surface, and pi's RPC/SDK runtime-control
   model vs opencode's server/SDK configuration-control model remains the pivotal architectural
   fork.

### Sources (sections 8–9)

**Launch/philosophy (pi)**
- Mario Zechner, "What I learned building an opinionated and minimal coding agent" (2025-11-30,
  the "NO list", Terminal-Bench runs): https://mariozechner.at/posts/2025-11-30-pi-coding-agent/
- Armin Ronacher, "Pi" (2026-01-31): https://lucumr.pocoo.org/2026/1/31/pi/
- Armin Ronacher, "Agents are hard" (2025-11-21): https://lucumr.pocoo.org/2025/11/21/agents-are-hard/
- Mario's agent-tools (CLI-tools-with-README pattern): https://github.com/badlogic/agent-tools
- cchistory (Claude Code prompt tracking): https://cchistory.mariozechner.at
- "Building pi in a World of Slop" talk: https://www.youtube.com/watch?v=RjfbvDXpFls

**Reception analyses**
- yage.ai, "Pi: A Better AI Coding Tool, Locked Out" (2026-05-18):
  https://yage.ai/share/pi-coding-agent-locked-out-en-20260518.html
- composio, "Pi vs OpenCode: After 100 Hours" (2026-08-21):
  https://composio.dev/content/pi-vs-opencode
- arcbjorn, "State of CLI Coding Agents, Mid-2026":
  https://blog.arcbjorn.com/state-of-cli-coding-agents-2026
- cosyra, "The eight AI coding agent CLIs, compared":
  https://cosyra.com/guides/ai-coding-agent-clis-compared.html (pi-on-phone:
  https://cosyra.com/guides/pi-on-phone.html)
- agentvera, "Best AI coding CLI tools in 2026: 18 terminal agents compared":
  https://agentvera.dev/en/blog/best-ai-coding-cli-tools/
- heyuan110, "pi Coding Agent Review 2026" (2026-09-06):
  https://www.heyuan110.com/posts/ai/2026-09-06-pi-coding-agent-review/
- Nader Dabit, "How to Build a Custom Agent Framework with PI":
  https://nader.substack.com/p/how-to-build-a-custom-agent-framework

**Benchmarks / measurements**
- Systima token-overhead study (2026-07):
  https://systima.ai/blog/claude-code-vs-opencode-token-overhead (HN:
  https://news.ycombinator.com/item?id=48883275)
- khanra17, "Pi vs OpenCode vs Codex token overhead, prompt caching, MCP, and cost"
  (2026-07-14): https://github.com/earendil-works/pi/discussions/6646
- composio 100h head-to-head: https://composio.dev/content/pi-vs-opencode
- Cline-team Terminal-Bench 2.0 runs (2026-05, open-weight models; via yage; leaderboard:
  https://www.tbench.ai/leaderboard/terminal-bench/2.0)
- opencode issue #8234 (13,088-token fresh-project query):
  https://github.com/anomalyco/opencode/issues/8234
- Matei Zaharia on pi cost: https://x.com/matei_zaharia/status/2074943619610649059

**opencode reviews**
- cloudzy: https://cloudzy.com/blog/opencode-review/
- standardcompute: https://standardcompute.com/best-ai-agent/opencode (vs-pi matchup:
  https://standardcompute.com/best-ai-agent/opencode-vs-pi)
- dev.to: https://dev.to/onsen/opencode-the-open-source-ai-coding-agent-reviewed-595p
- totalum: https://www.totalum.app/blog/opencode-vs-claude-code-2026
- morphllm: https://www.morphllm.com/comparisons/opencode-vs-codex
- datacamp: https://www.datacamp.com/blog/opencode-vs-claude-code (Codex-vs-CC:
  https://www.datacamp.com/blog/codex-vs-claude-code)
- firecrawl, "Claude Code vs Codex": https://www.firecrawl.dev/blog/claude-code-vs-codex
  (Karpathy thread it cites: https://x.com/karpathy/status/2015883857489522876)
- Rick Hightower, convergence piece:
  https://pub.towardsai.net/claude-code-vs-codex-cli-vs-gemini-cli-vs-opencode-the-real-differences-after-convergence-fe71401f3f8e
- composio, "Claude Code vs Codex, 100+ hours": https://composio.dev/content/claude-code-vs-openai-codex
- CodeXpedite (Medium): https://medium.com/@codexpedite/is-opencode-really-good-honest-deep-dive-review-2026-c2fa55b5de0a
  and https://medium.com/@codexpedite/opencode-vs-pi-which-terminal-ai-coding-agent-actually-fits-your-workflow-a9c2ab5fcc2b
- disler, pi-vs-claude-code notes:
  https://github.com/disler/pi-vs-claude-code/blob/main/PI_VS_OPEN_CODE.md
- CodeAgentSwarm, "Pi vs OpenCode": https://www.codeagentswarm.com/en/guides/pi-vs-opencode

**Hacker News / Reddit (sentiment)**
- "Pi – A minimal terminal coding harness": https://news.ycombinator.com/item?id=47143754
- "Pi 1.0": https://news.ycombinator.com/item?id=49926069
- "OpenCode is pretty resource inefficient": https://news.ycombinator.com/item?id=47465584
- Systima discussion: https://news.ycombinator.com/item?id=48883275
- r/LocalLLaMA, "Is opencode the best free coding agent currently?":
  https://www.reddit.com/r/LocalLLaMA/comments/1rcjzsk/is_opencode_the_best_free_coding_agent_currently/
- r/LocalLLaMA, "pi.dev coding agent is moving to Earendil":
  https://www.reddit.com/r/LocalLLaMA/comments/1sg37af/pidev_coding_agent_is_moving_to_earendil/
- r/LocalLLM, "Opencode vs Pi": https://www.reddit.com/r/LocalLLM/comments/1uirjhq/opencode_vs_pi/
- r/PiCodingAgent, "Pi vs Opencode": https://www.reddit.com/r/PiCodingAgent/comments/1uf6uqb/pi_vs_opencode/
- r/vibecoding, "I compared all 6 major CLI coding agents":
  https://www.reddit.com/r/vibecoding/comments/1s2ftie/i_compared_all_6_major_cli_coding_agents/
- r/ClaudeCode, "Claude Code (~100 hours) vs. Codex (~20 hours)":
  https://www.reddit.com/r/ClaudeCode/comments/1sk7e2k/claude_code_100_hours_vs_codex_20_hours/

**pi ecosystem links**
- OpenClaw: https://github.com/OpenClaw/OpenClaw
- mom (Slack bot on pi): https://github.com/badlogic/pi-mono/blob/main/packages/mom
- oh-my-pi: https://omp.sh/
- pi-subagents: https://github.com/nicobailon/pi-subagents
- pi-interactive-shell: https://www.npmjs.com/package/pi-interactive-shell
- Tao of Mac pi tracking page: https://taoofmac.com/space/ai/agentic/pi
- Providers-from-scratch discussion:
  https://github.com/earendil-works/pi/discussions/2792

**2026 landscape events (section 9.2)**
- Copilot CLI GA: https://github.blog/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/
- Gemini CLI → Antigravity CLI:
  https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/
- Amp/Sourcegraph separation:
  https://sourcegraph.com/blog/why-sourcegraph-and-amp-are-becoming-independent-companies
- Amp Free: https://ampcode.com/news/amp-free
- Goose → AAIF: https://goose-docs.ai/blog/2026/04/07/goose-moves-to-aaif/
- Cline SDK: https://www.marktechpost.com/2026/05/14/cline-releases-cline-sdk-an-open-source-agent-runtime-now-powering-its-cli-and-kanban-with-ide-extensions-being-migrated/
- Kimi Code: https://github.com/MoonshotAI/kimi-code
- Mistral Vibe / Devstral 2: https://mistral.ai/news/devstral-2-vibe-cli/
- Grok Build: https://x.ai/news/grok-build-cli
- Junie GA: https://blog.jetbrains.com/junie/2026/06/junie-coding-agent-out-of-beta/
- Aider: https://github.com/Aider-AI/aider
- Crush: https://github.com/charmbracelet/crush

**Repo pages (star counts, measured 2026-12-01)**
- https://github.com/anomalyco/opencode — 230.4k stars
- https://github.com/earendil-works/pi — 125.0k stars

---

## 11. Non-coding use: knowledge bases, graph-RAG, and proxy-harness duty (2026-12-02)

Question: Pete also runs his harness for non-coding workflows — knowledge bases, graph-RAG-style
setups, and as a proxy harness driving other agent flows. Which framework has the edge?

**Short answer:** pi for proxy-harness/embedding work and token-sensitive flow volume; opencode
for always-on, scheduled, multi-surface service duty; knowledge bases/graph-RAG themselves are a
parity wash (neither ships anything native; both are MCP clients), so the tiebreakers are
composition style and measured overhead — where pi leads.

### 11.1 Where pi has the edge

- **It is a component, not just a product.** Three embedding depths: `pi-agent-core` (zero-dep
  agent loop, https://github.com/earendil-works/pi/blob/main/packages/agent), `pi-ai` (unified
  multi-provider API, browser-capable, https://github.com/earendil-works/pi/blob/main/packages/ai),
  or the full CLI over RPC (`pi --mode rpc`, ~60 commands: prompt/steer/follow_up/abort/get_state —
  https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/rpc.md) plus the SDK
  (https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sdk.md).
- **Production non-coding precedents:** OpenClaw (https://github.com/OpenClaw/OpenClaw) runs on
  pi; `mom` is a Slack bot delegating messages to the pi agent
  (https://github.com/badlogic/pi-mono/blob/main/packages/mom, npm `@mariozechner/pi-mom`);
  Nader Dabit's build guide walks from bare `pi-ai` up through `pi-agent-core`, sessions, and
  TUI (https://nader.substack.com/p/how-to-build-a-custom-agent-framework).
- **Token economics for high-volume flows:** <1K fixed overhead vs opencode ~6.9K
  (https://systima.ai/blog/claude-code-vs-opencode-token-overhead); 81% less total input and
  2.1x lower cost on tool-heavy tasks (https://github.com/earendil-works/pi/discussions/6646);
  full head-to-head in https://composio.dev/content/pi-vs-opencode. Multiplies over hundreds of
  small non-interactive turns.
- **Context control is the design goal:** provider-pipeline hooks (`before_provider_request`,
  `cache_warming_decision`), replaceable compaction, session trees
  (https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md) —
  the levers that matter when "what enters the model" is the whole game, as in RAG/KB flows.
- **Graph-RAG composition:** `registerTool` wraps a graph store as an in-process tool (no MCP
  hop); `codemode` (QuickJS sandbox, https://github.com/earendil-works/pi/blob/main/packages/codemode)
  lets the model compose multi-hop queries against injected tools without each intermediate call
  re-entering LLM context — a good fit for graph traversal patterns. pi's steering/queue model
  (`deliverAs: steer | followUp | nextTurn`) suits supervised long flows.

### 11.2 Where opencode has the edge

- **Always-on service semantics.** Persistent server (sessions survive client death, multiple
  clients, remote access), SSE event feed, generated HTTP clients + OpenAPI — natural "service
  other software talks to over HTTP" shape. Docs: https://opencode.ai/docs.
- **Automations** — cron/event-triggered sessions, native in v2
  (https://github.com/anomalyco/opencode/blob/dev/packages/core/src/automation.ts): scheduled KB
  ingestion/digest flows out of the box. pi needs external cron driving `pi --print`/RPC (or the
  pi-chat/mom pattern).
- **Productized cloud deployment:** the workerd/Durable-Object profile
  (https://github.com/anomalyco/opencode/blob/dev/packages/sdk/src/workerd.ts) runs the whole
  harness in Cloudflare with SQLite. pi's `pi-durable` also has a Cloudflare adapter
  (https://github.com/earendil-works/pi/blob/main/packages/durable) but it is a library, not a
  product.
- **Guardrails for untrusted flows:** real permission system (`allow/ask/deny` with globs).
  pi is YOLO-by-design and expects containerization
  (https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/containerization.md).
- **Breadth out of the box:** 26 built-in tools incl. webfetch/websearch; pi's bare core assumes
  retrieval/web arrive via skills, extensions, or MCP.

### 11.3 Knowledge bases / graph-RAG: parity

Neither ships a KB or graph-RAG stack. Both are MCP clients — pi with stdio + Streamable HTTP +
OAuth and a `pi mcp` CLI (https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/mcp.md),
opencode with its MCP client incl. OAuth. A doc-ingest → graph-store → MCP-server stack (e.g.
Neo4j-style) attaches to either; Pete's existing `open-codebase-index` server supports both
(`--host opencode` / `--host pi`, verified locally). Tiebreakers: pi's per-request overhead (real
money across RAG's many small calls, §11.1) vs opencode's scheduling/server ops story (§11.2).

### 11.4 Verdict

If the harness is a *library inside your flows* → pi. If it is a *service your flows talk to* →
opencode. For KB work at volume, pi's overhead numbers and context-pipeline control are the
stronger fit; for scheduled/attended service behavior, opencode. Risk notes: pi extensions run
in-process with full trust, and its RPC is process-centric (JSONL over stdio — wrap it for
network exposure); opencode's ~6.9K/request fixed overhead and Effect-coupled SDK raise the floor
for fleet-style non-coding usage.

---

## Appendix A: full dossier — opencode v2.4.3

### A.1 Product surface

| Artifact | What it is | Entry point | Approx LOC | Runtime |
|---|---|---|---|---|
| `packages/cli` → `opencode`, `opencode2` | CLI: command dispatch, background-service lifecycle, updater, ACP, non-interactive `run` | `bin/opencode.cjs` → `src/index.ts` | 28.7K | Bun (bundled executables; Node variant via `script/build-node.ts`) |
| `packages/tui` | Terminal UI, OpenTUI + SolidJS | `src/index.tsx` re-exports `run` from `src/app.tsx` (1,528) | 122K | Bun (separate client of the server) |
| `packages/app` | Shared web UI (Solid SPA, Vite + PWA) | `src/entry.tsx` | 372.5K (incl. 107.7K Playwright tests) | Browser / Electron renderer |
| `packages/desktop` | Electron shell wrapping `app` (auto-update, deep links, main-process plugin host, WSL/SSH) | `src/main/desktop.ts` | 30.6K | Electron |
| `packages/server` | Core HTTP server; Effect `HttpApi` (not hono) | `src/routes.ts` (270); hosted by CLI `src/server-process.ts` | 20.9K | Bun/Node + workerd profile (`src/workerd.ts`, 198) |
| `packages/client` | Generated TS API client (Promise + Effect + Solid flavors) | generated by `script/generate.ts` via `packages/httpapi-codegen` | 28K | any |
| `packages/sdk` | In-process embedding host ("executes Server's assembled HTTP router in memory, opening no listener") + workerd Durable-Object profile | `src/index.ts`, `src/workerd.ts` | 3.5K | Bun/Node/workerd |
| `packages/cli-rs` → `opencode-native` | Rust rewrite of the client (CLI + TUI), "does not ship yet" (`README.md` line 4); client of the TS server; runs TS TUI plugins on its own Bun process + **Luau plugins** | `crates/cli`; `docs/architecture.md` | 304.4K Rust + 3K TS | Rust (tokio + OpenTUI Rust crates) |
| `packages/process-daemon` | `opencode-pty`: experimental Rust PTY daemon (portable-pty + libghostty-vt, authenticated IPC, owner handoff, Windows named pipes); npm `@opencode/pty` + 8 platform packages | `README.md` 416 lines | 17.6K | Rust |
| `services/*` | Cloudflare services: `site` (opencode.ai + docs, 110K), `legacy` (deprecated share API — where hono lives), `data`, `update`, `files` | `services/README.md` | 112K TS | Workers |

`salesforce/` = CRM metadata only (SFDX project for console-signup sync), not product code.
Other notable packages: `session-ui` 62.7K, `ui` 72.7K, `gui-plugins` 153.5K (15 built-in
desktop/web plugins), `schema` 9.3K (Effect Schema contracts), `plugin` 12K, `codemode` 10.9K
(sandboxed `psychoscript` interpreter), `simulation` 4.3K, `merman` 22.3K (mermaid), `theme` 2.1K.

Rust client crate layering (`packages/cli-rs/docs/architecture.md`): `util` → `api-types`
(generated) → `api` → `local` → `service` → `store` → `plugin-abi` → `ui` → `plugin` →
`latex`/`mermaid` → `tui` → `mini` → `acp` → `drive` → `parity` → `cli`. Largest crates: `tui`
110.6K, `plugin` 39K, `api-types` 19.4K. Two full TUIs (fullscreen + scrollback `mini`) in Rust;
TS-parity held via `parity/` suites.

### A.2 Architecture detail

Dependency graph (from `dependencies` blocks), rules enforced in root `AGENTS.md` lines 1–2:
runtime deps flow Schema ← Core/Protocol ← Server; clients may use Schema/Protocol but never
Core/Server; `sdk` composes Client+Core+Server.

Process model: default `opencode` resolves a server via (a) `--server`, (b) `--standalone` →
spawn `serve --stdio --port 0` with stdin as ownership lease (`src/services/standalone.ts`),
(c) elected background service via `service.json` (`src/services/service-config.ts`), else
(d) start `serve --service`. Clients subscribe to events over SSE `/api/event` (subscriber
capacity 4,096) and open WebSockets with tickets for PTY and client-MCP. The Rust client mirrors
this exactly. The desktop runs the web app in Electron against the same server; remote/LAN via
`@opentunnel/client`.

- **server**: Effect 4 `HttpApi`, groups defined in `packages/protocol/src/api.ts` (267 LOC; 42
  group files), served by `HttpApiBuilder` (`routes.ts`). `workerd.ts` boots the same core in a
  Durable Object with injected SQLite, disabled watcher/pty, alarm-based hibernation.
- **client**: codegen'd; do not edit generated files (AGENTS.md). Emits Promise/Effect/Solid
  flavors + `src/service.ts` discovery protocol shared with the Rust client.
- **Session state**: SQLite + drizzle (`core/src/database/`: WAL, busy_timeout, per-path
  semaphore bootstrap, `sqlite.{bun,node,workerd}.ts`, vendored drizzle fork). Tables: `event`,
  `event_sequence`, `session`, `session_message`, `session_part`, `session_inbox`,
  `instruction_*`, `blob`, `blob_ref`. Bus (`src/bus.ts`, 932 LOC): per-aggregate monotonic
  sequences, durable event rows, in-process Effect PubSub fanout; durable inbox execution-claim
  pattern for crash recovery.
- **LLM flow**: `core/src/session/runner/step.ts` — one explicit `llm.stream` call per step from
  reloaded history. `packages/ai` is a hand-rolled schema-first stack (LLMRequest/Response/Event
  types, `RequestExecutor` with HTTP middleware enforced by oxlint override, 57 wire-protocol
  implementations in `src/protocols/`, 44 providers in `src/providers/index.ts`). Tool loop in
  `src/loop.ts` (pendingCalls, answer-tool convention). `@ai-sdk/provider` appears only as the
  interop type surface (`core/src/aisdk.ts`, 1,063 LOC: adapts `LanguageModelV3` models).
- **codemode**: sandboxed interpreter (psychoscript) with no network/fs/process access, only
  host-provided tools; `agent()`/`llm()` behind the `codemode_agents` flag.
- **process-daemon**: see A.1.

### A.3 Implementation quality detail

- **TS toolchain**: catalog `"typescript": "npm:@typescript/typescript6@6.0.2"` +
  `"@typescript/native": "npm:typescript@7.1.0-beta"`; local typecheck = `bun check`, CI/publish
  uses `tsc -b` via the native compiler (turbo.json; documented Bun-checker divergence policy in
  AGENTS.md). `noUnusedLocals: true` everywhere; core is composite/declaration-emit.
- **Tests**: bun test; root guard (`bunfig.toml` root = "./do-not-run-tests-from-root").
  ~1,652 test files / ~505.4K test LOC. Largest: core 386 files/153.8K; app 453/107.7K (mostly
  e2e/regression Playwright); tui 219/52.9K; ai 170/55K; gui-plugins 204/32.4K; session-ui
  103/16.9K; cli 64/11.5K; server 61/13.2K. fast-check in 6 files. Playwright: `app/e2e/` (95
  files), component tests, `packages/stories`. TUI simulator: `packages/simulation` (headless
  TUI over WebSocket; Rust twin `crates/drive`/`OPENCODE_DRIVE`). Doctrine (AGENTS.md 189–194):
  avoid mocks, don't duplicate logic in tests.
- **Effect consistency**: 121 `Context.Service` files, 134 Layer constructions, 827 `Effect.fn`
  sites in core. ast-grep rules (`script/ast-grep/rules/`: no `Effect.die("string")`, no nested
  service yields, no JSON.parse casts, no star/aliased imports, drizzle snake_case) +
  `effect-simplifications/` (14 rules incl. no-module-state) each with `.tsx` twins and rule
  tests. 125 of 568 non-test core files import nothing from `"effect"` (data/schema/pure
  helpers — legitimate).
- **Largest core files**: `shell/scan.ts` 2,585; `git.ts` 1,609; `mcp/index.ts` 1,488;
  `session/compaction.ts` 1,320; `automation.ts` 1,292; `shell.ts` 1,282; `database/v1-migration.bun.ts`
  1,234; `session/projector.ts` 1,197; `mcp/client.ts` 1,189; `aisdk.ts` 1,063. TUI:
  `routes/session/index.tsx` 4,088; `component/prompt/index.tsx` 2,099.
- **Lint**: oxlint with all stock categories off, `Reflect` banned, 18 custom anti-slop JS
  plugin rules (`script/oxlint/anti-slop/`); ast-grep suites; `script/sdk-docs.ts` (fails on
  missing TSDoc in `packages/plugin/src/gui/` or stale guide code blocks); `script/check-greys.ts`.
- **Deps**: core 38, cli 24, server 8, util 22 (OpenTelemetry + npm-packing stack:
  `@npmcli/arborist`, `pacote`). 21 patchedDependencies (AI SDKs, MCP client, solid-js, vite,
  electron tooling, bun-pty). `bunfig.toml` `exact = true`, `minimumReleaseAge = 259200` (3d).
- **Comments/docs**: core comment density ~3.4%. Root AGENTS.md 221 LOC (excellent); 21 nested
  AGENTS.md files (incl. a SQLite-version compatibility dossier); specs/v2/ = 8 docs with an
  authority table mapping concerns to owning packages.

### A.4 Moddability detail

- **Plugin flavors**: `@opencode/plugin` (Promise), `/effect` (`Plugin.define({id, effect})`),
  `/tui`, `/gui`. Sources: config `plugin` entries (npm/git) + directory discovery
  (`<configDir>/plugin|plugins`, project `.opencode/{plugin,plugins}` — `source-directory.ts`);
  TUI-side equivalent. Hot reload: watchers + content digests (`plugin/src/source.ts`);
  "Server handlers never wait for them" (AGENTS.md). Runtime sharing: host injects its own
  `effect` instance into plugins (effect must be a peer dep, never bundled). Managed policy can
  deny `plugin.use` (`core/src/plugin/module.ts` line 53).
- **Hook registry**: `core/src/plugin/hooks.ts` — domains × names, `trigger(domain, name, event)`,
  per-provider filtering via `ModelHookOptions`. Registration type `ModelHooks<Spec>` in
  `plugin/src/effect/registration.ts`.
- **Transform domains** (`ctx.<domain>.transform(editor)` + `reload()`): agent
  (add/update/remove/hide/default), command (incl. MCP prompts), integration, mcp, model,
  provider, reference, skill, websearch, vcs, worktree, storage, event (any server event as a
  Stream), rpc, experimental (`generate.text`, `artifact`, `automation *`, `terminal read`).
- **GUI plugin capabilities** (`plugin/src/gui/registries.ts` 953–1101): Command, MenuItem,
  Panel, SettingsPage, Server, LinkHandler, TitlebarItem, ComposerPill, CodeBlock,
  CodeBlockAction, Slot, Style, Theme; plus `ctx.layout/sessions/storage` (typed Schema stores +
  migration `from` keys)/`desktop`/`icons`/i18n/`ctx.main(Ipc)` IPC contracts. 15 built-ins in
  `gui-plugins/src/main.ts`: context, btw, debug, terminal, file, review, details, browser,
  pairing, updater, ssh, wsl, microsoft-office, sources, goal.
- **TUI plugin context** (`tui/src/plugin/context.ts`, 565 LOC): durable `storage.store` (JSON,
  cross-instance live sync), event bus over all OpenCodeEvents, live collections
  (session/message/permission/agent/command/mcp/model/provider/skill/…), routing
  (`{type:"plugin", id, name}`), panels, slot system (`structure.ts`: prepend/append/before/
  after/replace, hierarchy-beats-timeline, last-enabled-wins). Keymap via `@opentui/keymap`
  (`context/keymap.tsx`, 519 LOC). Built-in TUI feature plugins: diff-viewer (1,380 LOC), stats,
  notifications, plugins manager, home/prompt/sidebar; storybook fixture harness
  (`app.storybook`, `OPENCODE_STORY=<id>`).
- **Other**: plugin-browser (desktop browser as code-mode tools: tabs/navigate/snapshot/click/
  fill/console/network/trace/heap/lighthouse); VCS plugins (`core/src/plugin/vcs/git.ts` 805 LOC
  + `hg.ts` 237 LOC Mercurial adapter, shared patch math in `src/vcs/patch.ts`); markdown agents
  (frontmatter incl. v2 `permissions`/`request`/`system`/`disabled`; V1 migration); commands
  (`.opencode/command/*.md` + config + MCP prompts; built-in `init`/`review`); custom tools via
  `ctx.tool.transform` + execute.before/after; 26 built-in tools in `core/src/tool/plugin/`;
  themes (`packages/theme`, semantic tokens enforced by AGENTS.md); keymaps (`cli.json`
  `keybinds` over generated defaults); MCP client (stdio/HTTP/SSE/OAuth incl. DCR, pool) +
  MCP skills with per-version approval + client-side MCP (TUI serves tools to the server);
  LSP config schema present but no runtime wiring in v2.4.3 (INFERENCE: forward-looking);
  forms/variants system; automations (cron/event-driven scheduled sessions, `automation.ts`
  1,292 LOC); skills (`SKILL.md` discovery) + instructions from AGENTS.md/CLAUDE.md files.
- **Author docs**: `packages/plugin/README.md` + `src/README.md` (Promise) + `src/effect/README.md`;
  `packages/plugins/figma` official installable example; site docs
  `services/site/src/docs/content/build/plugins/*` in 20+ locales; `cli-rs/docs/plugins.md` +
  `plugin-abi.md` (Rust/Luau).

### A.5 Ecosystem

- 24 CI workflows: check.yml, check-test.yml, check-docs.yml, check-cli-rs.yml,
  check-process-daemon.yml (Windows x64+ARM64 native, Miri on nightly), check-nix.yml,
  nightly-beta.yml, release*/deploy* (site, files, update), five triage-* workflows incl.
  triage-slop.yml and triage-pr-standards.yml.
- Release: `script/pack.ts` (rewrites workspace versions, packs 15+ npm packages), signed
  pipeline — build jobs run repo code with no secrets; sign/publish jobs only run
  `.github/release/` scripts over verified artifacts; AWS Secrets Manager via GitHub OIDC;
  R2 with 30-minute tokens. Channels latest/beta/dev; `services/update` picks updates.
- CHANGELOG: curated (Highlights/Core/TUI/Desktop), 25 release sections; v2.4.3 dated
  2026-11-29 — roughly weekly cadence at this stage (INFERENCE from CHANGELOG; pin has no
  history).
- Telemetry: no phone-home by default. OTLP activates only when `OTEL_EXPORTER_OTLP_ENDPOINT`
  is set (`util/src/observability.ts`); Sentry only in app/desktop.
- SECURITY.md: "No Sandbox" (permission system is UX, not isolation); server mode opt-in with
  `OPENCODE_SERVER_PASSWORD`; "We do not accept AI generated security reports… automatic ban."
- Install: curl `opencode.ai/v2/install`, npm `@opencode/cli`, brew tap + formula, pacman/AUR,
  mise, `nix run github:anomalyco/opencode` (hash-locked node_modules.nix), desktop cask,
  Docker buildx target.

### A.6 Key numbers

| Metric | Value |
|---|---|
| TS/TSX in `packages/*` | 913,041 LOC (7,445 files); 407,639 non-test src + 505,402 test (~1,652 files) |
| TS in `services/*` | 112,284 LOC (site 110.4K) |
| Rust | cli-rs 304,441 + process-daemon 17,581 |
| Workspace packages | 40 `package.json` under packages/ + services/ |
| Runtime deps | core 38, cli 24, server 8, util 22 |
| Patched dependencies | 21 |
| Providers | 44 native routes + ~25 hosted provider plugins + any @ai-sdk V3 model |
| Wire protocol impls | 57 files |
| Effect | 121 `Context.Service` files; 827 `Effect.fn` sites; 134 Layer constructions |
| Plugin hooks | tool×2, session×15, permission×1, shell×1, aisdk×2 (~21) |
| Transform domains | ~15 |
| GUI registries / built-ins | 12 / 15 |
| Custom lint rules | 18 oxlint + 7 ast-grep repo + 14 effect-simplification (+ twins) |
| CI workflows | 24 |
| AGENTS.md files | 21 |
| Largest source file | `tui/src/routes/session/index.tsx` — 4,088 LOC |
| Comment density (core) | ~3.4% |
| License | MIT |

---

## Appendix B: full dossier — pi v1.7.0

### B.1 Product surface

| Artifact | What it is | Entry point | Src LOC | Test LOC | Runtime |
|---|---|---|---|---|---|
| `packages/coding-agent` (`@earendil-works/pi-coding-agent`) | The `pi` CLI | `bin: {"pi": "dist/bundle/cli.js"}`; source `src/main.ts` | 98,339 | 81,110 | Node ≥22.19 (esbuild bundle; standalone binaries darwin/linux/win32 × arm64/x64) |
| `packages/tui` (`pi-tui`) | Terminal UI library (differential rendering, editor, images) | `src/index.ts` | 21,407 | 21,112 | Node + native N-API addons (clipboard + modifier keys) per platform |
| `apps/p2` | Self-hosted web UI for pi-durable built from Chord plugins — README: "EXPERIMENTAL prototype. It will be gone soon." Owner gets full agent+shell control; visitors get locked-down worker facets; Discord bot | `src/source.ts`, `src/hosts/server.ts` | 114,929 | 56,542 | Node 22.19+; React 19 client |
| `apps/p3` (`p3`) | "One Pi per person": local server + worker per session; successor of p2, currently headless; supervisor auto-restart, Unix-domain socket, trust = OS user | `src/{bin,server,worker,supervisor}.ts` | 41,610 | 33,603 | Node ≥26.3.1, POSIX only |
| `apps/p2-mac` | Native macOS menu-bar spike (WKWebView over local p2, auto-signed-in owner) | `Sources/P2Mac/main.swift` | 3,575 Swift | 0 | AppKit, macOS 14+ |

`packages/env` = Rust daemon (`daemon/`: 5,994 Rust LOC, framed-JSON protocol over stdio:
fs/exec/pty/process/watch/window; "File operations with Node's semantics") + TS client
(`ssh.ts` host-key verification, daemon deployed by SHA-256 and verified before every start).
Consumers: p2, p3, and `packages/mcp/src/transports/pipe.ts`. Purpose: remote execution
environments — agent tools run on another machine over SSH while storage/credentials stay local.

### B.2 Architecture detail

Dependency graph: schema and telemetry are 0-dep leaves; `ai` depends on schema+telemetry;
`agent` → ai, schema; `chord` → schema, telemetry; `durable` → chord, ai, codemode, schema,
telemetry; `env` → chord, durable; `coding-agent` → agent, ai, codemode, mcp, tui (NOT
chord/durable/env); `mcp` → only cross-spawn; `codemode` → only quickjs-wasi; apps/p2 and p3
depend on the platform stack.

- **ai**: hand-written provider APIs on official vendor SDKs (`@anthropic-ai/sdk` 0.129.0,
  `openai` 7.59.0, `@google/genai` 3.6.1, `@aws-sdk/client-bedrock-runtime`) + `partial-json`
  for streaming tool calls. 49 API files; every API has a `.lazy.ts` twin so entry-graph budgets
  aren't paid on import.
- **agent**: 5 files, 2,890 LOC, zero deps. `agent-loop.ts` (952): "works with AgentMessage
  throughout; transforms to Message[] only at the LLM call boundary". `agent.ts` (623): tool-call
  orchestration with before/after-tool-call hooks.
- **coding-agent**: `agent-session.ts` (4,579) shared by all run modes; `session-manager.ts`
  (2,040) — append-only JSONL trees at `~/.pi/agent/sessions/<encoded-cwd>/<ts>_<id>.jsonl`,
  entries with IDs + parent pointers, branching = new leaf, compaction = summary entry;
  `model-runtime.ts` (models/credentials/auth); `extensions/{types,runner}.ts`; `package-manager.ts`
  (3,029); `modes/interactive/interactive-mode.ts` (7,397 — largest file in the repo);
  `modes/rpc/` (837 + 617 client + ~100 command/event unions).
- **chord**: object runtime for apps whose objects live across processes and survive plugin
  hot-reload. Contracts (JSON-Schema-built), facets ("factories declare, Chord activates"),
  references (live handles, same API local or cross-link), documents (transactional JSON), jobs,
  principals, reload. Subsystems: host/ 15.8K, node/ 14.8K (HTTP, forked workers, esbuild-built
  plugins with watcher + rollout), store/ 10.4K, delta/ 4K (tracker 2,319), link/ 2.6K
  (memory/ipc/websocket), sync/ 1.4K (experimental), sqlite (node + Cloudflare DO), react, web,
  tui sandbox. 75 runnable examples in `test/examples/`.
- **durable**: "Durable agent harness" — conversations/turns/tool calls committed to storage
  **before** display; crash mid-turn = failed attempt, retried on reopen. Storage backends:
  memory, jsonl, sqlite (node + cloudflare), indexeddb.
- **mcp** (5,150 LOC): from-scratch MCP client (JSON-RPC protocol, transports stdio/pipe/http,
  OAuth, runtime). **codemode** (3,178 LOC): model-written JS in QuickJS-WASM whose only
  capability is calling injected tools. **telemetry** (1,861 LOC, 0 deps): vendor-neutral
  contracts, no exporter, no global state. **schema** (6,064 LOC, 0 deps): JSON-Schema builders
  + no-eval validator; 2,222/2,223 official suite tests.
- **TUI↔agent**: in-process; RPC mode (`pi --mode rpc`) is the out-of-process option (strict
  JSONL; framing warnings re U+2028/2029; backpressure honored via `core/output-guard.ts`).

### B.3 Implementation quality detail

- **TS config** (`tsconfig.base.json`): strict, target ES2024, Node16 resolution,
  verbatimModuleSyntax, `erasableSyntaxOnly` (Node strip-only TS; no parameter properties, enum,
  namespace, `import =`), `allowImportingTsExtensions` + `rewriteRelativeImportExtensions`.
  TS 7.0.2 native; check scripts import `typescript/unstable/*` (TS7 API).
- **Tests**: vitest via `vitest.base.ts` (workspace-source aliases; tests run against src).
  1,439 test files ≈408,840 test LOC: chord 92,271/274; coding-agent 81,110/382; durable
  55,439/109; p2 56,542/250; ai 52,740/201; p3 33,603/119; tui 21,112/51 (node:test);
  agent 4,238/5; mcp 3,358/16; schema 2,748/8; codemode 2,110/6; env 1,897/9; telemetry 842/6.
  Conformance: `durable/src/testing/storage-conformance.ts` (2,148 LOC; run against
  memory/jsonl/sqlite/indexeddb/cloudflare), env-conformance, MCP conformance vs the official
  `@modelcontextprotocol/conformance` suite with committed baseline. Evals: Docker-isolated
  docs-lift (`eval:docs`), host smoke suite, LLM-key-gated. `test.sh` runs in an `env -i`
  sandbox (fake HOME, no git credentials, isolated npm cache).
- **Error handling**: `Result<T,E>` in durable/env/Rust (`Outcome<T>` in `fs.rs`); 118 Result
  uses vs 306 throws in durable; coding-agent throws 292×, incidental Result. Deliberate
  boundary: Result for environmental/expected failures, exceptions in the agent core.
- **Lint/checks**: Biome 2.3.5 (tabs, indentWidth 3, width 120, noExplicitAny off) + Grit plugin
  + custom AST checks (all in `npm run check`): pinned deps, runtime deps vs manifest, `.ts`
  import extensions, per-entry-point import budgets ("one stray `export *` … ~37 MB";
  e.g. schema root entry maxFiles 10), install-lock with lifecycle-script allowlist. Plus
  browser smoke, model-data, released-changelogs, package-install checks; husky blocks lockfile
  commits unless `PI_ALLOW_LOCKFILE_CHANGE=1`; `.npmrc` `save-exact=true`,
  `min-release-age=2`.
- **Docs**: README (packages table, supply-chain, Nix), CONTRIBUTING ("The One Rule: You must
  understand your code"; new-contributor auto-close gate), AGENTS.md (~60 hard rules incl. the
  chord style guide), SECURITY.md (explicit trust model, no-sandbox stance), 45 docs pages in
  `packages/coding-agent/docs/` (extensions.md ~1,500 lines, rpc.md, rpc-commands.md, sdk.md,
  session-format.md, how-pi-works.md, themes, keybindings, skills, packages, containerization),
  chord `docs/design.md` + `decisions.md` + `slices.md`, 70 extension examples + 14 SDK examples
  all type-checked in CI.

### B.4 Flexibility detail

- **Providers** (`ai/src/providers/all.ts`): ~45 built-ins — amazon-bedrock, ant-ling,
  anthropic, azure, baseten, cerebras, cloudflare-ai-gateway, cloudflare-workers-ai, deepseek,
  fireworks, github-copilot, google, google-vertex, groq, huggingface, kimi-coding, meta,
  minimax(+cn), mistral, moonshotai(+cn), nvidia, openai, openai-codex, opencode(+go),
  openrouter, qwen variants, radius, together, typesafe, vercel-ai-gateway (over
  anthropic-messages API), xai, xiaomi(+3 variants), zai, zai-coding-cn. Catalog pipeline:
  sources fetch models.dev v2 (+OpenRouter, Vercel GW, NVIDIA NIM, Radius) → authored
  `catalog/providers/<id>.ts` corrections → generated provider JSON + `models.generated.ts`
  (hand-editing forbidden) + public catalog JSON; Nix pins a revision, runtime overlays newer.
- **Config**: agent dir `~/.pi/agent/` (override `PI_CODING_AGENT_DIR`/`--agent-dir`) + project
  `.pi/`; each holds settings.json, keybindings.json, mcp.json, models.json, auth.json,
  SYSTEM.md (replaces system prompt), APPEND_SYSTEM.md, AGENTS.md/CLAUDE.md context files,
  extensions/, skills/, prompts/, themes/. Project files load only after project trust
  (except sessionDir); trusted project SYSTEM.md/APPEND_SYSTEM.md override agent-dir
  counterparts.
- **Headless**: RPC mode (~60 commands: prompt, steer, follow_up, abort, get_state, set_model,
  set_thinking_level, compact, bash, fork, switch_session, export_html, extension-UI records…),
  documented RpcClient TS class; print/JSON modes; SDK `createAgentSession()` +
  `AgentSessionRuntime` (newSession/switch/fork/import); library embedding via pi-agent-core /
  pi-durable (OpenClaw cited).

### B.5 Moddability detail

- **Extension loading** (`docs/extensions.md`, `core/extensions/loader.ts`): global
  `~/.pi/agent/extensions/*.ts|js` (or subdir `index.ts`, or subdir `package.json` with a
  `pi.extensions` manifest), project `.pi/extensions/` (after trust), `settings.json`
  `extensions:` paths + `packages:` (npm/git), `builtin:<name>` replaceable entries, CLI `-e`,
  `--no-extensions`, hot `/reload`. Loaded via jiti. Factory = default export
  `(pi: ExtensionAPI) => void | Promise<void>`.
- **Events** (38 `pi.on()` overloads, `types.ts:1651-1718`): project_trust, resources_discover;
  session_start/-info_changed/-before_switch/-before_fork/-before_compact/-compact/
  -compact_failed/-shutdown/-before_tree/-tree, mcp_servers_change; context, context_with_system,
  cache_warming_decision, before_provider_headers, before_provider_request,
  after_provider_response, provider_stream_event; before_agent_start, agent_start/end/
  before_settle/settled, turn_start/end, ui_prompt_start/end; message_start/update/end;
  tool_execution_start, tool_call (block or mutate input; typed per-tool), tool_execution_update,
  tool_result (modify), tool_execution_end; model_select, thinking_level_select; user_bash,
  input. Handler semantics documented per pattern (notification / in-place mutation / chained
  transform / gate / last-override).
- **Registration API**: registerTool (TypeBox parameters, exposure incl. codemode/deferred,
  setActiveTools/getActiveTools/getAllTools), registerCommand (with arg completions),
  registerShortcut, registerFlag; registerProvider (baseUrl, models, OAuth block
  login/refreshToken/getApiKey for `/login`, streamSimple custom API handler, images/classifiers,
  refreshModels), unregisterProvider; registerVirtualModel (route per request);
  registerMcpServer/unregisterMcpServer/getMcpServers; registerMessageRenderer/registerEntryRenderer/
  registerMarkdownTransformer/registerToolRenderer; sendMessage (deliverAs steer|followUp|
  nextTurn), sendUserMessage, appendEntry (persisted custom state), setSessionName, setLabel,
  exec, getSettings; `pi.events` shared EventBus.
- **`ctx.ui`** (`types.ts:169-326`): select/confirm/input/notify dialogs (timeout + OSC 7501
  blocked status), onTerminalInput (raw keys), setStatus, setWidget (string[] or component
  factory), setFooter/setHeader factories, setTitle, custom<T> (arbitrary focused components /
  overlays w/ overlay options + input handling), pasteToEditor, setEditorText/getEditorText,
  editor() multi-line dialog, addAutocompleteProvider, **setEditorComponent** (replace the input
  editor; extend `CustomEditor`), setTheme/getTheme/getAllThemes, setWorkingIndicator,
  setHiddenThinkingLabel, setToolsExpanded. Context: mode ("tui"|"rpc"|"json"|"print"),
  sessionManager, modelRegistry, compact(), abort(), executeTool() (nested tool calls).
- **Non-extension modding**: skills (Agent-Skills-spec SKILL.md dirs, on-demand loading,
  resources_discover adds paths), prompt templates (Markdown + frontmatter → /command with
  `${1:-default}` args), themes (system/dark/light + custom files; system theme is terminal-
  derived, WCAG 4.5:1), keybindings.json (named actions; hardcoding key checks forbidden by
  AGENTS.md), packages (npm/git resources, install/lock via package-manager.ts), MCP servers
  (mcp.json agent + project).
- **Examples**: 70 single-file extensions (auto-commit-on-exit, bash-spawn-hook, bookmark,
  confirm-destructive, custom-compaction, dirty-repo-guard, dynamic-tools, file-trigger,
  git-checkpoint, github-issue-autocomplete, handoff, inline-bash, input-transform, jev-router,
  permission-gate, protected-paths, structured-output, todo, tool-override, …) + dirs:
  custom-provider-anthropic, custom-provider-gitlab-duo, doom-overlay, dynamic-resources,
  gondolin (micro-VM sandboxing), plan-mode, subagent, with-deps. RPC forwards the extension-UI
  protocol (`docs/rpc-extension-ui.md`).

### B.6 Ecosystem

- 16 CI workflows (action SHAs pinned): ci.yml (build + check + test matrix sharded
  coding-agent/durable/chord/other), build-binaries.yml, env-daemons.yml (Rust), nix.yml,
  npm-audit.yml (scheduled audit + signatures), publish-model-catalog.yml, preview-packages.yml
  (PR preview tarballs), p2-cloud-bundle.yml, p2-mac-nightly.yml, pr-gate/issue-gate/
  triage/approve-contributor workflows.
- Release (`scripts/release.mjs`, 10 documented steps): verify npm registration, pin model
  catalog for Nix, lockstep version bump, CHANGELOG flip, regenerate artifacts, checks+tests,
  commit+tag, next [Unreleased], push (tag triggers publication + pi.dev announcement).
  Local release smoke tests use the same tarball packer as npm publication.
- CHANGELOG (coding-agent): 6,801 lines, meticulous. Tags: v1.3.0 Oct 15 → v1.4.0 Oct 22 →
  v1.5.0 Nov 2 → v1.6.0 Nov 20 → v1.6.1 Nov 25 → v1.7.0 Nov 27 — weekly-biweekly.
- Telemetry: `packages/telemetry` is an in-process contract library only; user-facing
  phone-home removed in v1.7.0 ("Removed telemetry reporting from pi… `/api/report-install`,
  `enableInstallTelemetry`, `PI_TELEMETRY`").
- SECURITY.md: local user boundary; prompt injection "cannot be protected against"; no built-in
  permission system; containerization docs offer Gondolin micro-VM, Docker, OpenShell.
- Repo dogfoods pi (root `.pi/` with extensions/skills/prompts/git/npm).
- Notable README policies: new-contributor auto-close (reviewed daily); supply-chain hardening
  section; RFCs at rfc.earendil.com; pi-chat for Slack automation; session sharing via
  badlogic/pi-share-hf.

### B.7 Key numbers

| Metric | Value |
|---|---|
| Total src LOC (TS+RS+Swift, non-test) | ≈490,500 |
| Total test LOC | ≈408,840 (ratio ≈0.83) |
| Test files | 1,439 (1,027 vitest, 50 node:test) |
| Largest file | `modes/interactive/interactive-mode.ts` — 7,397 LOC |
| Runtime deps | coding-agent 22 (5 internal + 17 external); ai 11 |
| Zero-external-dep packages | schema, telemetry, agent, chord (peers optional) |
| Rust LOC (env daemon) | 5,994 |
| LLM providers | ~45 built-ins; 53 provider files; 49 API adapters |
| Extension events | 38 `pi.on()` overloads |
| Docs pages (coding-agent) | 45 |
| Example extensions | 70 single-file + 8 dirs; 14 SDK examples |
| CHANGELOG | 6,801 lines |
| Release cadence | ~weekly–biweekly |
| CI workflows | 16 |
| Telemetry | none as of v1.7.0 |
| License | MIT |
