# 🦄 Awesome Pony

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of **Pony** resources, features, deployment patterns, extensions,
and case studies — for a full-featured, modular, ultra-fast, ultra-portable POSIX
sh + AWK agent harness distributed as a ~100 KB bundle.

## Contents

- [Official](#official)
- [Why Pony](#why-pony)
- [Use Cases](#use-cases)
- [Bundles and Portability](#bundles-and-portability)
- [Extensions and Hooks](#extensions-and-hooks)
- [Meta-Harness and Self-Modification](#meta-harness-and-self-modification)
- [Cases](#cases)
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

- Full-featured, modular, ultra-fast, ultra-portable harness in a ~100 KB
  self-extracting bundle with 5–10 model connectors.
- Single POSIX shell script distribution with `tar` + `gzip` (or BusyBox
  applets); no Node, Python, jq, or build step at runtime.
- Portable across `dash`, `busybox ash`, `bash`, `ksh`, and `awk` variants.
- Embeds cleanly in initramfs and isolated swarm deployments.
- Supports external harnesses and self-modification with hot reload.
- Multiple isolated instances through separate `PONY_HOME` paths.

## Use Cases

- Docker-isolated agent swarms.
- Initramfs integration and boot-time troubleshooting.
- Git hooks for automated checks and remediation.
- OpenWrt and resource-constrained embedded routers.
- Distributed anomaly and error monitoring.
- Intelligent CI/CD runners with explicit limits and hooks.
- Cognitive layer for autonomous UAVs and robots.
- Personal Android POSIX agents.
- Heterogeneous agent swarms.
- Reflective execution environments.
- Semantic Unix Pipelines through `|` composition.
- Voice-command micro-agents.
- Heavyweight external-harness orchestration.
- Offline API mocking with the scripted mock provider.
- Fast pre-install security triage for downloads and executables.

## Bundles and Portability

- `pony --bundle [file]` creates a single executable self-extracting script
  (default `./pony`) with runtime plus current `PONY_HOME` configuration,
  secrets, skills, extensions, and systems.
- First run streams extraction into `$PONY_HOME`, writes `.bundle-id`, and
  prints extracted paths verbosely; later runs execute directly.
- Rebuilding with a new id triggers overwrite/update extraction.
- Re-bundling from `$PONY_HOME/bin/pony --bundle` packages that same runtime
  and `PONY_HOME` payload.
- Use separate `PONY_HOME` directories for independent instances and swarm
  isolation.

## Extensions and Hooks

- Shell extensions in `$PONY_HOME/extensions/*.sh`.
- Custom tools via `tool_register` and `tool_NAME`.
- Hooks: `hook_init`, `hook_tool_pre`, `hook_tool_post`,
  `hook_model_request`, `hook_model_response`, `hook_model_error`,
  `hook_stream_phase`, `hook_stream_end`, `hook_session`,
  `hook_background`, `hook_shutdown`.
- Progressive-disclosure skills in `$PONY_HOME/skills`.

## Meta-Harness and Self-Modification

- Orchestrate external harnesses (`pi`, `claude`, `codex`, `opencode`, `dsh`,
  `omp`, `bb`) through `exec`, background jobs, and sessions.
- Modify prompts, configuration, skills, and extensions, then hot-reload with
  `pony` tool `action:"reload"` or `/reload`.
- The `full` system prompt profile enables meta-harness guidance.

## Cases

- [Network-aware model switching](cases/network-aware-model-switching.md) —
  high-level case study of an auto-created extension that selects model profiles
  from the active network environment without personal configuration details.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening
a pull request.

## License

Licensed under both [GPLv3](https://www.gnu.org/licenses/gpl-3.0.html) and
[From AI With Love (FAIWL)](https://github.com/m374c0r3/faiwl) — see
[LICENSE](LICENSE).
