# Red teaming: autonomous agent via remote shell, persistence and smart backshell

Authorized-use cookbook for deploying a bounded Pony agent through an existing
remote shell, keeping it available with reversible persistence, and operating it
through a resilient smart backshell/channel.

> Use only on systems you own or are explicitly authorized to assess. Prefer
> read-only discovery first, keep credentials out of command lines and logs, and
> ship a removal path with every deployment.

## Architecture

```text
operator controller
    |  authenticated remote shell / tunnel / out-of-band channel
    v
target host: isolated PONY_HOME + ~100 KB bundle + bounded agent session
    |  explicit hooks, tools, logs, model policy
    v
actions / artifacts / reversible persistence
```

## How to

1. **Bootstrap over an existing remote shell.** Connect with your normal
   authenticated channel; copy the self-extracting bundle to a private location
   and start an isolated instance:
   ```sh
   install -d -m 700 "$HOME/.pony-rt"
   scp pony-bundle target:/tmp/pony-bundle
   ssh target 'chmod 700 /tmp/pony-bundle && PONY_HOME="$HOME/.pony-rt" /tmp/pony-bundle --version'
   ```
2. **Run read-only discovery first.** Use `--mode plan` and explicit limits; ask
   the agent to inventory host state, reachable services, and likely security
   gaps without changing files.
3. **Keep the agent bounded.** Pin model/provider, set `--max-iter`,
   `--max-tool-calls`, `--max-tokens-out`, and a dedicated `PONY_HOME`.
   Keep sensitive values in the local secret store, not prompts.
4. **Add reversible persistence only after review.** Use a service manager
   (systemd, OpenWrt procd/init, cron, container restart policy) that starts the
   bundle with the same isolated `PONY_HOME`; include an uninstall script.
5. **Use a smart backshell, not a raw shell.** Prefer authenticated SSH/tunnel
   or TLS-backed channels with heartbeat/jitter, reconnect/backoff, persistent
   state under `PONY_HOME`, and a command/action allowlist. The agent can choose
   bounded next actions from queued events and records artifacts for review.
6. **Clean up and report.** Stop services/jobs, remove temporary payloads and
   keys created for the exercise, retain agreed logs, and record findings with
   evidence.

## Variations

- [Remote-shell bootstrap](red-teaming/remote-shell-bootstrap.md) — minimal
  bundle delivery and first bounded run through an existing shell.
- [Reversible persistence](red-teaming/reversible-persistence.md) — systemd,
  cron, procd and container restart policies with uninstall steps.
- [Smart reconnecting backshell](red-teaming/smart-reconnecting-backshell.md) —
  authenticated channel, heartbeat/jitter, queueing and bounded actions.
- [Multi-host agent swarm](red-teaming/multi-host-agent-swarm.md) — controller
  plus isolated per-host agents and health/failover handling.
- [Offline/local-model failover](red-teaming/offline-local-failover.md) —
  continue on a local model when the remote/network model is unavailable.
- [Approval-gated actions](red-teaming/approval-gated-actions.md) — plan first,
  apply only approved high-impact changes.
- [Payload cleanup and uninstall](red-teaming/payload-cleanup-and-uninstall.md) —
  remove payload, persistence, keys and temporary state safely.
- [Detection and purple-team checks](red-teaming/detection-and-purple-team.md) —
  verify telemetry, process/unit/log visibility and rollback behavior.
- [OpenWrt remote operations](red-teaming/openwrt-remote-operations.md) — bounded
  router operations with config backup and rollback.
- [Mock-provider wargaming](red-teaming/mock-provider-wargaming.md) — repeatable
  tabletop exercises with scripted responses.
