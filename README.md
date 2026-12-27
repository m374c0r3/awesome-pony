# 🦄 Awesome Pony

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A detailed cookbook and curated list for **Pony** — a full-featured, modular,
ultra-fast, ultra-portable POSIX sh + AWK agent harness distributed as a ~100 KB
self-extracting bundle.

## Contents

- [Official](#official)
- [Why Pony](#why-pony)
- [Cookbook](#cookbook)
  - [Deployment and Embedded](#deployment-and-embedded)
  - [Swarms and Orchestration](#swarms-and-orchestration)
  - [Automation and CI](#automation-and-ci)
  - [Extensions and Self-Modification](#extensions-and-self-modification)
  - [Composition and Utilities](#composition-and-utilities)
  - [Red Teaming and Remote Operations](#red-teaming-and-remote-operations)
  - [Case Studies](#case-studies)
- [Contributing](#contributing)
- [License](#license)

## Official

- [Pony](https://github.com/m374c0r3/pony) — main repository, documentation,
  source, tests, and benchmark harness.
- [Configuration reference](https://github.com/m374c0r3/pony/blob/main/config/pony.conf)
  — annotated configuration template.
- [Example extension](https://github.com/m374c0r3/pony/blob/main/extensions/example.sh)
  — hooks and custom tool example.

## Why Pony

- Full-featured, modular, ultra-fast, ultra-portable harness in a ~100 KB bundle
  with 5–10 model connectors.
- POSIX sh + AWK runtime with `tar` + `gzip` (or BusyBox applets); no Node,
  Python, jq, or build step required.
- Embeddable in initramfs and swarm deployments.
- Multiple isolated instances through separate `PONY_HOME` paths.
- Meta-harness orchestration and self-modification with hot reload.

## Cookbook

Each article is short, focused, and includes a minimal how-to.

### Deployment and Embedded

- [Portable bundles](cookbook/portable-bundles.md) — build, distribute, extract,
  and re-package a ~100 KB self-extracting bundle.
- [Docker-isolated swarm with the bundle script](cookbook/docker-swarm.md) —
  one agent per container, large fleets, per-agent limits and access controls.
- [Initramfs and boot repair](cookbook/initramfs.md) — embed Pony in initramfs
  and diagnose boot-stage problems.
- [OpenWrt routers](cookbook/openwrt.md) — minimal embedded agent with smart
  bypass/resilience, traffic balancing, and self-configuration workflows.
- [Personal Android agent](cookbook/android-agent.md) — use Pony in an Android
  POSIX environment.
- [UAV and robotics cognitive layer](cookbook/uav-robotics.md) — embed Pony as a
  compact cognitive/decision layer.

### Swarms and Orchestration

- [Heterogeneous agent swarms](cookbook/heterogeneous-swarms.md) — mix Pony with
  external harnesses and route work by capability and cost.
- [Heavyweight harness orchestrator](cookbook/harness-orchestrator.md) —
  delegate and monitor long-running external harnesses.
- [Reflective execution environment](cookbook/reflective-execution.md) — audit,
  adjust, and verify your own agent environment.

### Automation and CI

- [Git hooks](cookbook/git-hooks.md) — run automated review checks on commits
  and pushes.
- [Intelligent CI/CD runner](cookbook/cicd-runner.md) — use bounded agent turns
  as a context-aware CI runner.
- [Distributed anomaly monitoring](cookbook/anomaly-monitoring.md) — inspect
  logs and metrics across isolated instances.
- [Pre-install security scanner](cookbook/security-scanner.md) — triage
  downloaded installers, executables, and libraries before execution.

### Extensions and Self-Modification

- [Extensions and hooks](cookbook/extensions.md) — register tools and react to
  session, tool, model, and stream events.
- [Self-modification and hot reload](cookbook/self-modification.md) — edit
  prompts, config, skills, and extensions safely.
- [Network-aware model switching](cases/network-aware-model-switching.md) — case
  study of an auto-created extension: continue on a local model when the network
  model path fails.

### Composition and Utilities

- [Semantic Unix Pipelines](cookbook/semantic-unix-pipeline.md) — pipe text into
  Pony and chain agentic transformations with `|`.
- [Voice-command micro-agent](cookbook/voice-micro-agent.md) — filter raw voice
  transcriptions through politeness, style, expansion, clarification, weighting,
  or structured prompt variants before execution.
- [API mocker](cookbook/api-mocker.md) — use the scripted mock provider for
  offline tests and demos.

### Red Teaming and Remote Operations

- [Autonomous agent via remote shell, persistence and smart backshell](cookbook/red-teaming.md)
  — authorized-use overview, bootstrap, reversible persistence, resilient channel,
  cleanup, and ten development variations.
- [Remote-shell bootstrap](cookbook/red-teaming/remote-shell-bootstrap.md)
- [Reversible persistence](cookbook/red-teaming/reversible-persistence.md)
- [Smart reconnecting backshell](cookbook/red-teaming/smart-reconnecting-backshell.md)
- [Multi-host agent swarm](cookbook/red-teaming/multi-host-agent-swarm.md)
- [Offline/local-model failover](cookbook/red-teaming/offline-local-failover.md)
- [Approval-gated actions](cookbook/red-teaming/approval-gated-actions.md)
- [Payload cleanup and uninstall](cookbook/red-teaming/payload-cleanup-and-uninstall.md)
- [Detection and purple-team checks](cookbook/red-teaming/detection-and-purple-team.md)
- [OpenWrt remote operations](cookbook/red-teaming/openwrt-remote-operations.md)
- [Mock-provider wargaming](cookbook/red-teaming/mock-provider-wargaming.md)

### Case Studies

- [Network-aware model switching](cases/network-aware-model-switching.md) — an
  auto-created extension that keeps work on a local model when the network model
  becomes unavailable; personal network and host details omitted.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening
a pull request. Add new recipes as separate articles and link them from the
appropriate grouped list.

## License

Licensed under both [GPLv3](https://www.gnu.org/licenses/gpl-3.0.html) and
[From AI With Love (FAIWL)](https://github.com/m374c0r3/faiwl) — see
[LICENSE](LICENSE).
