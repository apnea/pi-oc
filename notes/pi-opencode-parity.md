# A pi installation with feature parity to the local opencode install

**Date:** 2026-12-01
**Baseline:** local opencode v2.4.3 (binary `~/.opencode/bin/opencode`, config `~/.config/opencode/`,
provisioning `~/src/cepat` tag `opencode_stack`, content under yadm `apnea/dotfiles`)
**Target:** pi v1.7.0 (pinned clone `~/src/upstream/earendil-works/pi@v1.7.0`; not yet installed locally)
**Method:** inventory of the live config (read directly), mapped against the pi v1.7.0 dossier
(`notes/opencode-vs-pi.md`) and live checks of installed tooling (rtk, open-codebase-index-mcp).

---

## 1. What the local opencode install actually consists of

From `~/.config/opencode/README.md` (Pete's own ops doc) and the live config:

| Group | Component | Mechanism |
|---|---|---|
| Core | build / plan / general / explore / scout agents, each with a custom system prompt (`prompts/*.md` via `{file:...}`) | `opencode.json` `agents` map |
| Model | `zai-coding-plan/glm-5.3-flash`; Ollama at `localhost:11434` registered via the `@ai-sdk` interop shim (`aisdk:@ai-sdk/openai-compatible`, `nomic-embed-text`) | `opencode.json` `model`, `providers` |
| **Codebase index** | `open-codebase-index@0.40.2` npm plugin (pinned, Ansible-matched) + `codebase-index.json` (custom embedding provider: Ollama `nomic-embed-text`, 768 dims) + `open-codebase-index-mcp` stdio server over `~/src/upstream` (`upstream_src` MCP entry) | plugin + MCP + config file |
| MCP servers | `upstream_src` (local stdio, active); `searxng` (remote HTTP, disabled); `docfork` (remote HTTPS + `${DOCFORK_API_KEY}`, disabled) | `opencode.json` `mcp.servers` |
| TUI plugins | `@slkiser/opencode-quota@6.3.0` (quota toast), `opencode-tps-meter@0.4.2` (tokens/sec) | `opencode.json` + `cli.json` pins; state in `opencode-quota/`, `tps-meter.json` |
| Local plugin | `plugins/rtk.ts` — rewrites every bash call through `rtk` for token savings (thin shim; logic lives in rtk's Rust registry via `rtk hook opencode`) | `plugins/` auto-load |
| Permissions | allow rules for `playwright-cli *` / `npx *playwright-cli*`; `external_directory: ask`; policy `provider.use zai: deny` | `opencode.json` `permissions`, `policies` |
| Commands | `/analyze`, `/diagnose`, `/i`, `/recover` | `command/*.md` |
| Skills | `playwright-cli` (copy of the `@playwright/cli` skill + local edit), `upstream` (this repo's workflow) | `skills/*/SKILL.md`; global `~/.agents/skills/{find-skills,style-review}` |
| Client config | theme, diff wrap, sidebar, animations, TUI plugin pins | `cli.json` |
| Services | Ollama (docker compose, GPU/iGPU), SearXNG, docfork | `~/docker/stacks/`, cepat |
| State | sessions in `~/.local/share/opencode/opencode.db` (SQLite, hundreds of MB); background service (`service.json`) | opencode runtime |

Provisioning split (from the README): binaries/services → Ansible (`cepat`); content → yadm.
Any parity plan must respect that boundary.

## 2. The punchline: the codebase index already supports pi

`open-codebase-index-mcp --help`:

```
--host <mode>   opencode, codex, claude, pi (alias: omp), or jcode (default: opencode)
```

The semantic-index stack is harness-agnostic upstream: the MCP server natively targets pi, has
standalone commands (`index`, `eval`, `visualize`, `history`), starts its own embedding provider
(the `--history-only` flag exists precisely to skip "code-index or embedding-provider startup"),
and takes `--project`/`--config` exactly as opencode passes them today. The npm *plugin* half
(`open-codebase-index@0.40.2`) is only the opencode-side integration (auto-loading, config
discovery, status surface).

**pi path:** add to `~/.pi/agent/mcp.json`:

```json
{
  "upstream_src": {
    "command": ["open-codebase-index-mcp", "--host", "pi", "--project",
                "/home/pete/src/upstream", "--config",
                "/home/pete/src/upstream/index-config.json"]
  }
}
```

or `pi mcp add upstream_src -- open-codebase-index-mcp --host pi …`. pi's MCP client
(packages/mcp) supports stdio and Streamable HTTP, `${VAR}` expansion, OAuth (`pi mcp login`),
exposure control, and per-server enable/disable — so `searxng` (`url`) and `docfork`
(`url` + `headers`/OAuth) attach natively too.

**Open questions (verify on first install):**
- Who triggers (re)indexing? In opencode the plugin likely triggers incremental indexing; under
  pi you may need to run `open-codebase-index-mcp index` manually or on a watcher/cron. The
  `--mcp-idle-timeout` default (900s for codex, 0 otherwise) hints at per-host tuning worth testing.
- Whether pi host mode reads the same embedding config shape (`codebase-index.json`) or expects
  it merged into the `--config` file.
- The `history` subtools (opt-in GitHub history) are host-independent.

pi itself has **no embeddings API** (verified: nothing in `packages/ai/src/api/`) — irrelevant
here because embeddings live inside the index server, but it means a *hand-rolled* pi-side index
would need direct Ollama HTTP from an extension. Don't hand-roll; reuse the server.

## 3. Component-by-component parity

Effort scale: **0** = native/config-only; **S** = small extension (<~100 lines); **M** = medium
extension or external wiring; **H** = hard / needs upstream work.

| Local opencode capability | pi v1.7.0 equivalent | Effort |
|---|---|---|
| Default model `zai-coding-plan/glm-5.3-flash` | zai is among pi's ~45 built-in providers; select via `/model` or settings | 0 (verify the coding-plan route exists; else add via `models.json`/`registerProvider`) |
| Ollama chat models via `@ai-sdk` shim | pi speaks openai-compatible endpoints natively (custom `Model` object or `models.json`); no shim needed | 0 |
| **`upstream_src` semantic index** | `mcp.json` + `open-codebase-index-mcp --host pi` (see §2) | 0–S (verify reindex trigger) |
| `searxng` MCP (remote, disabled) | `mcp.json` http entry | 0 |
| `docfork` MCP (remote, `${DOCFORK_API_KEY}`) | `mcp.json` http entry + `${VAR}` expansion; OAuth via `pi mcp login` if needed | 0 |
| `@slkiser/opencode-quota` quota toast | pi extension: fetch the same plan endpoints, render via `ctx.ui.setWidget`/`setStatus` | S–M (depends on endpoint auth) |
| `opencode-tps-meter` tokens/sec | pi extension: compute from `provider_stream_event`/`message_update`, render via `setWidget` | S |
| `rtk.ts` bash rewriter | Three options, see §4 | S–M, or 0 with the pi-native idiom |
| Permissions: `playwright-cli` allow rules | Unneeded — pi is YOLO by default; playwright-cli is just bash | 0 |
| Permission: `external_directory: ask` | No native equivalent; guard in a `tool_call` hook if wanted | M (or accept pi's trust model; containerize per docs/containerization.md) |
| Policy `provider.use zai: deny` | `model_select` extension hook can enforce provider restrictions | S (note: this policy looked stale in opencode.json anyway — zai *is* the default model) |
| Per-agent system prompts (build/plan/general/explore/scout) | One system prompt (SYSTEM.md / APPEND_SYSTEM.md) + `before_agent_start` hook can rewrite `systemPrompt` per invocation; plan-mode and subagent exist as example extensions; community `pi-subagents` | M |
| Custom commands `/analyze /diagnose /i /recover` | pi prompt templates (`prompts/*.md` + frontmatter → slash commands with args) | 0 (copy files) |
| Skills: `playwright-cli`, `upstream` | pi reads Agent-Skills-spec `SKILL.md` from `<agent-dir>/skills/`; copy or symlink; `resources_discover` hook can add `~/.agents/skills/` for the global pair | 0 |
| Global skills `~/.agents/skills/{find-skills,style-review}` | Same spec; point pi at the dir (extension or copies) | 0–S |
| `AGENTS.md` global instructions | pi loads AGENTS.md natively (agent dir + project + ancestors) — content moves to `~/.pi/agent/AGENTS.md` | 0 |
| `AGENTS_PYTHON.md` | Not loaded by opencode either (per README) — non-item | 0 |
| `cli.json` TUI prefs (theme, diff wrap, sidebar, thinking hide) | pi themes (custom theme files, `setTheme`), keybindings.json; no 1:1 for every widget pref | S (author a theme; accept differences) |
| Session store (SQLite + background service, survives terminal exit, multi-client) | pi sessions are append-only JSONL trees (resumable, branchable — `/tree`, `/fork`); no persistent server in v1.7.0; `--mode rpc` for programmatic clients; p3 (server-per-session) is the roadmap answer | H for server-like durability; 0 for resume-in-same-terminal workflows |
| Subagent plumbing (`scout` `mode: subagent`, `@general`) | Subagents are an example extension (`examples/extensions/subagent`) or `pi-subagents` package; or Mario's idiom: `pi --print`/tmux spawn-self | M |
| Session DB size management (opencode.db cleanup) | JSONL files per session — trivially deletable per session | 0 (arguably better) |
| Compaction (v2 `agents.compaction`) | pi has compaction; replaceable via `session_before_compact` (custom summary) | 0 |
| V1-lost model whitelists/blacklists (README §5) | pi `model_select` hook can curate — a parity *win* over v2 | S if wanted |

## 4. rtk under pi (three options)

`rtk hook` ships adapters for claude, codex, cursor, gemini, copilot, droid, antigravity, vibe,
trae, opencode — **not pi** (checked `rtk hook --help`).

1. **pi-native idiom (0 code):** rtk is exactly Mario's "CLI tools with README" pattern. Teach
   the agent via AGENTS.md/SYSTEM.md to prefer `rtk ls / rg / git / diff / test …` (progressive
   disclosure, no interception). Loses: automatic coverage of arbitrary bash calls.
2. **Extension shim (S):** `pi.on("tool_call")` filtered to bash → run the command through rtk's
   rewrite path → return the rewritten command. Caveat: rtk's `opencode` hook answers `{}` when
   a rewrite would change what *opencode's permission rules* decide — that coupling is
   opencode-specific; under pi (no permission rules) the shim can apply rewrites unconditionally,
   or upstream may add `rtk hook pi` (they already carry 10 adapters; file the request).
3. **Both:** shim for interception + AGENTS.md for direct proxy usage.

## 5. Proposed `~/.pi/agent/` layout (mirroring the current content layer)

```
~/.pi/agent/
  AGENTS.md            # from ~/.config/opencode/AGENTS.md (behavior rules)
  SYSTEM.md            # optional: replaces pi's ~1.4K-token default — keep default unless needed
  settings.json        # default model, extension paths
  mcp.json             # upstream_src (--host pi), searxng, docfork
  models.json          # ollama-compatible endpoints / zai route tweaks if needed
  keybindings.json     # from cli.json equivalents
  prompts/             # analyze.md, diagnose.md, i.md, recover.md  (frontmatter → /commands)
  skills/              # playwright-cli/ , upstream/   (copies or symlinks)
  extensions/
    tps-meter.ts       # port of opencode-tps-meter
    quota.ts           # port of opencode-quota (if endpoint auth allows)
    rtk-rewrite.ts     # option 2 from §4
    subagents.ts       # or install pi-subagents package instead
    model-policy.ts    # optional curation/deny rules
  themes/              # optional ported theme
```

Provisioning changes in `cepat` (`opencode_stack` tag): add pi binary (installer pins transitive
deps via its install-lock; or npm `--ignore-scripts`), keep ollama + `nomic-embed-text`,
playwright-cli + chromium, rtk, and the `open-codebase-index` npm pin (the MCP binary ships in
the same package). Everything else in the current boundary rule survives: content stays in yadm.

Install modes worth noting: pi's installer pins transitive dependencies (stronger than plain
npm); `pi update --self` for upgrades; nix also available.

## 6. Honest losses / risks in the port

- **No persistent multi-client server.** opencode's background service (attach from any
  terminal/desktop; sessions survive disconnects) has no pi equivalent in v1.7.0. Workarounds:
  tmux + resume, RPC mode for tooling, p3 later. If Pete relies on service.json attaching from
  multiple surfaces today, this is the biggest functional regression.
- **One agent, not five.** The agents map (build/plan/general/explore/scout with distinct
  prompts) doesn't map 1:1; you get one configurable system prompt plus extension-based
  subagents/plan-mode. Achievable, but it's composition, not configuration.
- **TUI polish differences.** Sidebar, diff-wrap, animations, quota toast placement — pi's TUI is
  a different (simpler, scrollback-native, differential-render) design; some cli.json comforts
  have no counterpart. pi's differentiators (branching session trees, full-visibility planning)
  cut the other way.
- **Extension trust.** pi extensions run in-process with full user privileges (by design); the
  quota/tps/rtk ports are Pete's own code, so acceptable — but it's a different security model
  than opencode's permission-gated plugins.
- **Two unmapped opencode-native bits:** LSP diagnostics (absent in opencode v2.4.3 too —
  explicit TODOs in the pin — so parity holds, amusingly) and opencode's GUI/desktop plugins
  (not used locally).

## 7. Suggested milestones

1. **Hour 1:** install pi; `pi mcp add upstream_src -- open-codebase-index-mcp --host pi …`;
   verify semantic search tools appear; copy prompts/, skills/, AGENTS.md. Model: `/model` zai.
2. **Hour 2:** rtk decision (AGENTS.md idiom vs shim); set up `~/.pi/agent` in yadm following the
   layout in §5; update cepat with a `pi_stack` tag (binary + reindex cron/watch if needed).
3. **Day 1:** port tps-meter (easiest extension), evaluate pi-subagents vs spawn-self for
   scout-style searches; decide on external-directory guard.
4. **Later:** quota extension (endpoint auth permitting), theme port, keybindings, and revisit
   p3/mom-style durability if the server-mode gap matters.

**Overall effort: a working pi setup matching ~90% of daily-used functionality in a day;
100% (excluding server-mode durability) within a few extension-sized increments.** The
hardest-sounding piece — the semantic codebase index — turns out to be near-zero because the
tooling upstream already speaks `--host pi`.
