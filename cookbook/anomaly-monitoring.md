# Distributed anomaly monitoring

Organize a distributed control and analysis layer across hosts.

## How to

1. Run one Pony instance per host with a separate `PONY_HOME`.
2. Collect local logs/status with bounded `exec` commands and analyze:
   ```sh
   pony --no-session-output -q --max-iter 8 -p "Inspect recent service errors and report anomalies with evidence."
   ```
3. Forward confirmed events to a central session with `pony --send` or the
   `message` tool.
4. Verify each anomaly against raw logs before escalation.

## Notes

- Use `plan` mode for read-only triage.
- Keep secrets in the local secret store and never print them in reports.
