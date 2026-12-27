# Multi-host agent swarm

Coordinate isolated per-host agents from a controller.

## Minimal how-to

1. Give every host its own `PONY_HOME`, credentials, and work directory.
2. Controller launches bounded jobs over authenticated SSH/remote APIs and
   records host, task, limits, and expected artifacts.
3. Collect results centrally; add retries, cancellation, health checks, and
   per-host concurrency limits; never reuse one credential across unrelated
   scopes.
4. Use `pony --send`/`message` or shared artifact queues only where explicitly
   allowed by the architecture.

## Notes

- Keep workers independently removable.
- Verify findings on the target host with read-only evidence commands.
