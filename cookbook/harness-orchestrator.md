# Heavyweight harness orchestrator

Delegate expensive tasks to external harnesses from a lightweight Pony supervisor.

## How to

1. Run Pony in a supervisory role with an isolated `PONY_HOME`.
2. Use background `exec` to launch a harness, redirect logs, and track its id:
   ```json
   {"command":"mkdir -p .agents && pi -p 'run the task' > .agents/pi.log 2>&1","background":true}
   ```
3. Inspect logs and status; cancel, resume, or switch models when stalled.
4. Verify the final diff and tests before accepting.

## Notes

- Keep supervisor wait cycles short and bounded.
- Route by task complexity and external conditions such as cost and availability.
