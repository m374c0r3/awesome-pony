# Detection and purple-team checks

Verify that the red-team exercise is observable and reversible.

## Minimal how-to

1. Define expected telemetry: new service units, scheduled jobs, listener/egress
   paths, process command lines, workspace changes, and agent log locations.
2. Run a bounded exercise with a known allowlist and compare against baseline.
3. Verify detections fire for persistence, reconnecting channels, and unusual
   `PONY_HOME`/bundle execution; test alert noise and retention.
4. Validate rollback/uninstall and confirm the host returns to baseline.

## Notes

- Use the mock provider for repeatable purple-team tests without external calls.
- Measure time-to-detect and false positives; feed findings back into recipes.
