# Mock-provider wargaming

Rehearse red-team workflows offline with deterministic model turns.

## Minimal how-to

1. Create `mock/001.sse`, `mock/002.sse`, ... with scripted assistant behavior.
2. Run the scenario with `--provider mock --mock-dir ./mock` and an isolated
   `PONY_HOME`; assert outputs and side effects are deterministic.
3. Simulate failures (missing file, timeout, denied action, model error) and
   verify the agent retries, stops, or requests approval as intended.
4. Reuse scenarios in CI and update them when prompts or extensions change.

## Notes

- No external model calls or secrets are required; keep fixtures free of
  personal data.
- Pair mock runs with host-level validation for destructive-action scenarios.
