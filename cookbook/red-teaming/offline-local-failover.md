# Offline/local-model failover

Keep an isolated agent productive on a local model when the remote/network model
is unavailable.

## Minimal how-to

1. Configure both the primary network model and a local fallback profile in
   `$PONY_HOME`.
2. Detect failures through model errors or local health probes; switch with an
   extension using `config_switch_model` (or run explicitly with `-m <local>`).
3. Preserve explicit CLI model overrides and log every switch; test with the
   remote endpoint down.
4. Keep prompts, tool limits, and tools appropriate for the local model's
   context/speed.

## Notes

- This mirrors Pony's network-aware model switching case, adapted to model
  availability rather than subnet.
- Verify that local fallback secrets/config are available offline and that the
  retry loop does not stall indefinitely.
