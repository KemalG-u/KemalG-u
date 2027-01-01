# Kemal

I direct AI coding agents to fix bugs and build features in open source projects. I set the direction, rules and limits. Claude Code and Codex find issues, write the code and run checks. I also build tools for coordinating agents and checking their work.

Independent contributor; not employed by or affiliated with these organizations.

## Merged work by repository

### [GoogleCloudPlatform/gce-rescue](https://github.com/GoogleCloudPlatform/gce-rescue) · [15 merged PRs](https://github.com/GoogleCloudPlatform/gce-rescue/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u)

Fixed recovery and rollback behavior that could discard user metadata, including SSH keys added during an interrupted rescue. Added a firmware check that can catch a mismatch before the VM is stopped. [#350](https://github.com/GoogleCloudPlatform/gce-rescue/pull/350) · [#366](https://github.com/GoogleCloudPlatform/gce-rescue/pull/366)

### [grafana/grafana-pathfinder-app](https://github.com/grafana/grafana-pathfinder-app) · [12 merged PRs](https://github.com/grafana/grafana-pathfinder-app/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u)

One field of the wrong type could make the whole package index unavailable for up to 6 hours; now only that field or entry is affected. [#2849](https://github.com/grafana/grafana-pathfinder-app/pull/2849)

### [grafana/dataviz](https://github.com/grafana/dataviz) · [19 merged PRs](https://github.com/grafana/dataviz/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u)

Fixed pie and funnel chart links that sent the wrong value. In one reported case, a slice displaying 106 linked to 25. Also fixed bar labels that failed to resize with the chart. [#1306](https://github.com/grafana/dataviz/pull/1306) · [#1288](https://github.com/grafana/dataviz/pull/1288)

### [xdslproject/xdsl](https://github.com/xdslproject/xdsl) · [8 merged PRs](https://github.com/xdslproject/xdsl/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u)

Added a `convert-func-to-llvm` pass, then support for functions with several results. [#7074](https://github.com/xdslproject/xdsl/pull/7074) · [#7093](https://github.com/xdslproject/xdsl/pull/7093)

### [NVIDIA/cudaq-pulse](https://github.com/NVIDIA/cudaq-pulse) · [7 merged PRs](https://github.com/NVIDIA/cudaq-pulse/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u)

Added support for final and mid-circuit measurements and measurement-based branching in the CPU trajectory simulator. [#1621](https://github.com/NVIDIA/cudaq-pulse/pull/1621)

### [ClickHouse/loom](https://github.com/ClickHouse/loom) · [6 merged PRs](https://github.com/ClickHouse/loom/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u)

Added a preflight check to `loom backup restore --apply` that blocks restoration when it detects a materialized view in another database referencing the restore target. [#9622](https://github.com/ClickHouse/loom/pull/9622)

<!-- projeler:basla -->
## Tools I build

I built [oss-ai-policy-check](https://github.com/KemalG-u/oss-ai-policy-check) to help contributors find a repository's rules on AI-assisted contributions. It links each cited passage to a specific commit and flags unclear policies for human review. [Available on PyPI](https://pypi.org/project/oss-ai-policy-check/).

- [soz-agent-capsule](https://github.com/KemalG-u/soz-agent-capsule): A Windows app that runs coding agents, checks their results against tests you approve and sends failed tasks back for another attempt. _Last activity: 2027-01-01._
- [look-before-you-code](https://github.com/KemalG-u/look-before-you-code): A skill and hook that ask coding agents to research existing solutions and can block new code files when a research note is missing. _Last activity: 2026-12-27._
- [signed-agent-mailbox](https://github.com/KemalG-u/signed-agent-mailbox): Durable, optionally HMAC-signed message box between Claude Code and Codex sessions. Python stdlib only. _Last activity: 2026-11-25._
- [subagent-tiers](https://github.com/KemalG-u/subagent-tiers): Reusable Claude Code agent definitions with a guide for matching work to evidence, risk and review needs. _Last activity: 2026-11-25._
- [prove-it-review](https://github.com/KemalG-u/prove-it-review): A review checklist and Claude Code subagent for challenging completion claims, checking evidence and identifying unverified work. _Last activity: 2026-11-24._

[Full repository list](https://github.com/KemalG-u?tab=repositories)
<!-- projeler:bitir -->

<details>
<summary>More merged work</summary>

### [NVIDIA/nodewright](https://github.com/NVIDIA/nodewright) · [6 merged PRs](https://github.com/NVIDIA/nodewright/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u)

Added a scrape interval and metric relabeling to the chart's ServiceMonitor, and corrected the documented list of status conditions the operator sets. [#1225](https://github.com/NVIDIA/nodewright/pull/1225) · [#1234](https://github.com/NVIDIA/nodewright/pull/1234)

### [mozilla/ai-dev](https://github.com/mozilla/ai-dev) · [4 merged PRs](https://github.com/mozilla/ai-dev/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u)

Replaced raw JSON with labeled input fields in Hackbot and revised Review Helper's prompt to leave the final judgment to human reviewers. [#8212](https://github.com/mozilla/ai-dev/pull/8212) · [#8211](https://github.com/mozilla/ai-dev/pull/8211)

### [stencil-hq/tern](https://github.com/stencil-hq/tern) · [2 merged PRs](https://github.com/stencil-hq/tern/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u)

Fixed Tern's image diff viewer so it displays a symlink's target path without reading the target file. [#1452](https://github.com/stencil-hq/tern/pull/1452)

### [aws/cdk-blocks](https://github.com/aws/cdk-blocks) · [1 merged PR](https://github.com/aws/cdk-blocks/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u)

Added conditional requests and byte-range support to the local S3 development server. Uploads using `If-None-Match: *` now preserve existing files. [#2202](https://github.com/aws/cdk-blocks/pull/2202)

### [docker/model-runner](https://github.com/docker/model-runner) · [1 merged PR](https://github.com/docker/model-runner/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u)

In the Ollama-compatible API, an empty prompt without `keep_alive` now loads the model instead of unloading it. [#1146](https://github.com/docker/model-runner/pull/1146)

### [duckdb/duckdb-node-neo](https://github.com/duckdb/duckdb-node-neo) · [1 merged PR](https://github.com/duckdb/duckdb-node-neo/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u)

`geometryValue(string)` now decodes `\xNN` escapes the way DuckDB does, so geometry text converts back to the same value. [#633](https://github.com/duckdb/duckdb-node-neo/pull/633)

### [rhaiscript/rhai](https://github.com/rhaiscript/rhai) · [1 merged PR](https://github.com/rhaiscript/rhai/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u)

Removed the `unsafe` argument backup from function calls; `func_call.rs` now has no `unsafe` code. [#1304](https://github.com/rhaiscript/rhai/pull/1304)

### [silverbulletmd/silverbullet](https://github.com/silverbulletmd/silverbullet) · [1 merged PR](https://github.com/silverbulletmd/silverbullet/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u)

A leftover `REBASE_HEAD` file no longer leaves Git sync stuck on "resolve all 0 files". [#2350](https://github.com/silverbulletmd/silverbullet/pull/2350)

### Also merged into

[vyncint/termlens](https://github.com/vyncint/termlens/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (5) · [grafana/viz-contract](https://github.com/grafana/viz-contract/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (4) · [cdklabs/cdk-from-cfn](https://github.com/cdklabs/cdk-from-cfn/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (3) · [aws-samples/aws2tf](https://github.com/aws-samples/aws2tf/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (2) · [opencart/opencart](https://github.com/opencart/opencart/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (2) · [skillshield-hq/skillshield](https://github.com/skillshield-hq/skillshield/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (2) · [vprusso/toqito](https://github.com/vprusso/toqito/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (2) · [videojs/video.js](https://github.com/videojs/video.js/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (1) · [Automattic/harper](https://github.com/Automattic/harper/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (1) · [google/cybernetic-agent-governance-engine](https://github.com/google/cybernetic-agent-governance-engine/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (1) · [GoogleCloudPlatform/professional-services-data-validator](https://github.com/GoogleCloudPlatform/professional-services-data-validator/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (1) · [holoviz/lumen](https://github.com/holoviz/lumen/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (1) · [brekkylab/backlot](https://github.com/brekkylab/backlot/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (1) · [missionpinball/mpf](https://github.com/missionpinball/mpf/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (1) · [pymeasure/pymeasure](https://github.com/pymeasure/pymeasure/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (1) · [pyvisa/pyvisa](https://github.com/pyvisa/pyvisa/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (1) · [mannietech15/system-design-mastery](https://github.com/mannietech15/system-design-mastery/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (1) · [RizgarOzan/turkish-rag-eval](https://github.com/RizgarOzan/turkish-rag-eval/pulls?q=is%3Apr+is%3Amerged+author%3AKemalG-u) (1)

</details>

[All my merged pull requests](https://github.com/search?q=author%3AKemalG-u+is%3Apr+is%3Amerged+-user%3AKemalG-u&type=pullrequests)

I'm based in Turkey and also work on Turkish language tools at KarıncaAI.

I test what I can and say so when I can't. Where available, AI-USE files document how the work was divided, what was checked and what remains unverified.

`{ }` **KarıncaAI** — [YouTube](https://www.youtube.com/@KarincaAITR) · [X](https://x.com/KarincaAI) · GitHub *(same ant, three faces)*
