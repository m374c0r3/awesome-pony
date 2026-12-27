# OpenWrt routers

Run a minimal Pony agent on OpenWrt and embedded routers for diagnostics,
controlled network policy changes, and self-maintained router automation.

## How to

1. Copy the bundle to writable storage (for example `/root/pony` or `/tmp/pony`).
2. Ensure `sh`, `awk`, and `curl` or `wget` are available; BusyBox applets are
   accepted for `tar` and `gzip` extraction.
3. Use a small writable instance:
   ```sh
   PONY_HOME=/tmp/pony-home /root/pony/pony --no-session-output -q \
     --max-iter 8 --max-tool-calls 12 -p "Check WAN status and summarize errors."
   ```
4. Keep prompts bounded with tool/turn limits and start with `--mode plan` for
   read-only inspection before any router change.

## Smart blocking bypass and resilience

- Inspect DNS, routes, firewall rules, interface state, and resolver behavior
  with read-only `exec` commands (`uci show`, `ip route`, `nft list ruleset`,
  `logread`, `nslookup`/`curl`).
- Use `--mode plan` to identify blocked or failing endpoints and propose the
  smallest route, DNS, proxy, or firewall change.
- Apply approved changes in `build` mode, then verify reachability, latency,
  and fallback behavior. Snapshot the previous config and keep rollback steps in
  the same session.
- Prefer portable, fail-safe policy: alternate DNS/route candidates, health
  checks, and a clear fallback path when a tunnel or proxy is unavailable.

## Traffic balancing

- Inspect interfaces and policy-routing tables; integrate with OpenWrt's
  `mwan3`/policy routing when present, or generate explicit routes and rules
  for the local setup.
- Ask Pony to compare link capacity, latency, and failure state, then propose a
  balanced policy with health checks and deterministic failover.
- Apply changes with bounded commands, validate with real probes, and retain an
  easy revert path.

## Self-configuration

- Let Pony manage router-local configuration scripts/extensions under its
  `PONY_HOME`, review them in `plan` mode, apply in `build` mode, and reload its
  own configuration when needed.
- Store the desired policy as explicit prompts/config so the router can
  re-apply it after reboots or provider changes.
- Validate each change with `uci`, service status checks, and connectivity
  probes; never apply unreviewed changes from untrusted input.

## Notes

- Prefer `--no-session-output -q` for low-memory one-shot tasks.
- Store `PONY_HOME` on durable overlay only if session history is required.
- Keep router management bounded by `--max-iter`, `--max-tool-calls`, and an
  isolated management instance.
