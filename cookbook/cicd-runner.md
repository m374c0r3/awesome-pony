# Intelligent CI/CD runner

Use Pony as a context-aware CI job runner.

## How to

1. Provide an isolated `PONY_HOME` and project checkout.
2. Run a bounded build/fix/verify turn:
   ```sh
   pony --no-session-output -q \
     --max-iter 10 --max-tool-calls 20 \
     -p "Fix the failing tests, then run the project test command and report results."
   ```
3. For review-only jobs use read-only planning:
   ```sh
   pony --no-session-output -q --mode plan -p "Review this change for correctness and security risks."
   ```

## Notes

- Use explicit tool/turn/token limits and a clean workspace.
- Prefer deterministic project test commands over model-only claims.
