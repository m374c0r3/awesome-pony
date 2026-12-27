# Heterogeneous agent swarms

Combine Pony instances with external harnesses in one workflow.

## How to

1. Give each agent a separate `PONY_HOME` and working directory.
2. Launch external harnesses in the background with `exec`:
   ```json
   {"command":"pi -p 'fix the failing test'", "background":true}
   ```
3. Monitor `<background-result>`, process state, and artifacts; route work by
   model capability, cost, latency, and context.
4. Coordinate with `message` sessions or shared files.

## Notes

- Supported external harnesses include `pi`, `claude`, `codex`, `opencode`,
  `dsh`, `omp`, and `bb`.
- Verify generated changes with tests before accepting results.
