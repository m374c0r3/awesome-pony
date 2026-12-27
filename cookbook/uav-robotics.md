# UAV and robotics cognitive layer

Embed Pony as a compact cognitive/decision layer on companion computers.

## How to

1. Deploy the ~100 KB bundle to the companion computer with a local model
   endpoint configured in `PONY_HOME`.
2. Run bounded decision prompts:
   ```sh
   PONY_HOME=/run/pony ./pony --no-session-output -q --max-iter 5 -p "Choose the next safe action from the current telemetry."
   ```
3. Expose actuator/check commands only through `exec` and verify results before
   acting.

## Notes

- Use `--mode plan` for read-only diagnosis and `--max-tool-calls` for safety.
- Keep model context and output limits suitable for the onboard compute budget.
