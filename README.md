# Kemal

I fix bugs and add features in open source projects: AI tooling, data, cloud operations, developer tools and language runtimes. I also build small tools that help AI coding agents work together. I lead this work and check it myself, with AI coding agents working alongside me.

Between 2 December 2026 and 1 January 2027, 106 of my pull requests were merged into 29 repositories owned by others.

## Selected merged work

### AI and quantum

- **[docker/model-runner#1146](https://github.com/docker/model-runner/pull/1146)** (31 Dec 2026)
  In the Ollama-compatible API, an empty prompt means "load the model". Without `keep_alive`, Model Runner unloaded it instead. It now loads the model, or keeps it loaded.
- **[NVIDIA/cudaq-pulse#1621](https://github.com/NVIDIA/cudaq-pulse/pull/1621)** (31 Dec 2026)
  Registers simulated by trajectories could not take measurements. Programs can now measure at the end or midway, and branch on the result.

### Data and observability

- **[duckdb/duckdb-node-neo#633](https://github.com/duckdb/duckdb-node-neo/pull/633)** (31 Dec 2026)
  Text produced from a geometry value did not convert back to the same value. `geometryValue(string)` now decodes `\xNN` escapes the way DuckDB does.
- **[grafana/grafana-pathfinder-app#2849](https://github.com/grafana/grafana-pathfinder-app/pull/2849)** (31 Dec 2026)
  One field of the wrong type could make the whole package index unavailable for up to 6 hours. Now only that field or entry is affected.

### Cloud and infrastructure

- **[GoogleCloudPlatform/gce-rescue#350](https://github.com/GoogleCloudPlatform/gce-rescue/pull/350)** (27 Dec 2026)
  Restoring a VM could delete a startup script the rescue had not changed, and a rollback could delete metadata the user had added since. Restore now removes the script key that matches the rescued OS, and rollback undoes only what the step changed.
- **[aws/cdk-blocks#2202](https://github.com/aws/cdk-blocks/pull/2202)** (31 Dec 2026)
  The local file server ignored conditional and range requests, so an upload that S3 would refuse could overwrite a file. It now handles `ETag`, `If-Match`, `If-None-Match` and `Range`.

### Web apps and knowledge tools

- **[mozilla/ai-dev#8212](https://github.com/mozilla/ai-dev/pull/8212)** (30 Dec 2026)
  A run page showed its inputs as one line of raw JSON. It now shows each value that was set as a labeled field.
- **[ClickHouse/loom#8748](https://github.com/ClickHouse/loom/pull/8748)** (28 Dec 2026)
  The document check reported broken links for text inside code or comments spanning several lines. It now reads the paragraph as a whole.
- **[silverbulletmd/silverbullet#2350](https://github.com/silverbulletmd/silverbullet/pull/2350)** (10 Dec 2026)
  Git sync could get stuck on "resolve all 0 files" because of a leftover `REBASE_HEAD` file. Detection now follows Git's own state directories.

### Languages

- **[rhaiscript/rhai#1304](https://github.com/rhaiscript/rhai/pull/1304)** (29 Dec 2026)
  Function calls relied on an `unsafe` argument backup. It is gone, and `func_call.rs` now has no `unsafe` code.

[All my merged pull requests](https://github.com/search?q=author%3AKemalG-u+is%3Apr+is%3Amerged+-user%3AKemalG-u&type=pullrequests)

<!-- profil:urun:basla -->
**New:** [oss-ai-policy-check](https://github.com/KemalG-u/oss-ai-policy-check), finds a GitHub repository's AI contribution policy, with every line linked at a pinned commit. Early release (0.3.1), on [PyPI](https://pypi.org/project/oss-ai-policy-check/).
<!-- profil:urun:bitir -->

<!-- profil:birlesen:basla -->
**Recently merged**
- [xdslproject/xdsl#7096](https://github.com/xdslproject/xdsl/pull/7096): testing: (llvm) compare with mlir-translate from the original test file
- [stencil-hq/tern#1452](https://github.com/stencil-hq/tern/pull/1452): fix(git): kept image diffs from following a symlink out of the repository
- [grafana/grafana-pathfinder-app#2855](https://github.com/grafana/grafana-pathfinder-app/pull/2855): feat(floating-panel): hide pop out on small viewports
- [grafana/grafana-pathfinder-app#2851](https://github.com/grafana/grafana-pathfinder-app/pull/2851): fix(cli): warn about checkout packages that have no usable ID
- [grafana/grafana-pathfinder-app#2850](https://github.com/grafana/grafana-pathfinder-app/pull/2850): feat(cli): tell agents to update every translation in the same change
- [grafana/grafana-pathfinder-app#2849](https://github.com/grafana/grafana-pathfinder-app/pull/2849): fix(backend): keep the package index when one entry is malformed
- [grafana/grafana-pathfinder-app#2848](https://github.com/grafana/grafana-pathfinder-app/pull/2848): feat(cli): check snippet references in the authoring commands
- [grafana/grafana-pathfinder-app#2847](https://github.com/grafana/grafana-pathfinder-app/pull/2847): docs: match three developer docs to the current code
<!-- profil:birlesen:bitir -->

<!-- projeler:basla -->
## Projects

### Featured / Öne çıkanlar

- [oss-ai-policy-check](https://github.com/KemalG-u/oss-ai-policy-check): Find a GitHub repository's AI contribution policy, with every line linked at a pinned commit. _Last activity: 2026-12-28._
- [look-before-you-code](https://github.com/KemalG-u/look-before-you-code): A skill and PreToolUse gate that makes AI coding agents (Claude Code, Codex) look for existing solutions before writing new code. _Last activity: 2026-12-27._
- [soz-agent-capsule](https://github.com/KemalG-u/soz-agent-capsule): Windows capsule and local server that runs a coding agent, verifies "done" with approved checks (evidence gate) and a rule-based guard. _Last activity: 2026-12-01._
- [signed-agent-mailbox](https://github.com/KemalG-u/signed-agent-mailbox): Durable, optionally HMAC-signed message box between Claude Code and Codex sessions. Python stdlib only. _Last activity: 2026-11-25._
- [subagent-tiers](https://github.com/KemalG-u/subagent-tiers): Reusable Claude Code agent definitions with a guide for matching work to evidence, risk and review needs. _Last activity: 2026-11-25._
- [prove-it-review](https://github.com/KemalG-u/prove-it-review): Agent skill and reviewer subagent that make coding agents prove a delivery with fresh evidence before calling it done. _Last activity: 2026-11-24._

### Active development / Geliştiriliyor

- [ajanmuhendis](https://github.com/KemalG-u/ajanmuhendis): FastAPI + SQLite backend and dashboard JS slice of a Turkish AI-learning site (progress, XP, quiz), a base for a future agent-engineering studio. _Last activity: 2026-12-01._
- [content-package-studio](https://github.com/KemalG-u/content-package-studio): Local single-user workbench that turns frozen sources into reviewed X post drafts and verifiable ZIP packages, with revisions, approvals and no publishing path. _Last activity: 2026-12-01._
- [muhendisal](https://github.com/KemalG-u/muhendisal): Free Turkish-language course for becoming an AI engineer with the Anthropic API: 78 pages (MkDocs Material), four reference projects, optional FastAPI progress backend. _Last activity: 2026-12-01._
- [preinstall-gate](https://github.com/KemalG-u/preinstall-gate): Local app to inspect an AI tool, skill or MCP server before installing it: source analysis, gated trial runs, plus reusable model-gateway and project-memory modules. _Last activity: 2026-12-01._
- [llm-balance-monitor](https://github.com/KemalG-u/llm-balance-monitor): Daily balance check for DeepSeek, Moonshot and OpenRouter API credit, with JSON history and threshold warnings. _Last activity: 2026-11-30._
- [jev-demo](https://github.com/KemalG-u/jev-demo): Next.js demo UI of a decision lab (routing, risk, priority) with fixed example rules; no model runs. Independent, not affiliated with Jev. _Last activity: 2026-12-02._

And 7 smaller experiments in [the full repository list](https://github.com/KemalG-u?tab=repositories).

### Experiments & archive / Deneyler

- [model-laboratuvari](https://github.com/KemalG-u/model-laboratuvari): SQL schema and a checker that detects speaker leakage across train/dev/test splits in speech datasets. _Last activity: 2026-11-25._
- [jev-teknik-arastirma](https://github.com/KemalG-u/jev-teknik-arastirma): Independent, source-linked research on using Jev's decision API as a decision signal, with evidence limits (Turkish, EN summary). _Last activity: 2026-11-24._
- [karincaai-lightpanda-rehberi](https://github.com/KemalG-u/karincaai-lightpanda-rehberi): Turkish beginner guide to the Lightpanda headless browser with a controlled VPS benchmark against Chrome (Aug 2026). _Last activity: 2026-11-24._
- [tauri-hotkey-paste-spike](https://github.com/KemalG-u/tauri-hotkey-paste-spike): Two small Tauri v2 spikes for Windows: a global push-to-talk style hotkey that places text into the focused window via clipboard+Ctrl+V or Unicode key input. _Last activity: 2026-11-24._
<!-- projeler:bitir -->

I'm based in Turkey and also work on Turkish language tools at KarıncaAI.

I build with Claude Code and Codex: I set the rules and make the calls, the agents write the code,
and every change is tested before it goes out. Projects that carry an AI-USE file say exactly who did what.


`{ }` **KarıncaAI** — [YouTube](https://www.youtube.com/@KarincaAITR) · [X](https://x.com/KarincaAI) · GitHub *(same ant, three faces)*
