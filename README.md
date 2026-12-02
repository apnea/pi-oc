# pi-oc

Research notes comparing the [opencode](https://github.com/anomalyco/opencode) and
[pi](https://github.com/earendil-works/pi) coding-agent harnesses, and what it takes to
replicate a local opencode setup on pi.

| Doc | Contents |
|---|---|
| [notes/opencode-vs-pi.md](notes/opencode-vs-pi.md) | Architecture, implementation quality, flexibility, moddability (full hook inventories), public reception with benchmarks, the 2026 CLI-harness landscape, and non-coding/proxy-harness fit. Includes full per-repo dossiers as appendices and a URL'd source list. |
| [notes/pi-opencode-parity.md](notes/pi-opencode-parity.md) | Feature-parity plan: mapping a live opencode v2.4.3 install (plugins, MCP servers, codebase semantic index, rtk, skills) onto pi v1.7.0 — what is native, what is a small extension, what is genuinely missing. |
| [notes/opencode-cloudflare-workerd.md](notes/opencode-cloudflare-workerd.md) | Running opencode as a Cloudflare Durable Object: what the workerd profile replaces, hibernation/eviction-recovery design, a deployment sketch, and free-tier fit analysis. |

Baseline: opencode v2.4.3 and pi v1.7.0 pinned source clones, read statically (no builds/tests
executed); web sources cited inline with URLs. Versions as of 2026-12-01/02.
