# Docker-isolated swarms

Run isolated Pony instances in containers.

## How to

1. Give each container its own writable instance directory:
   ```sh
   docker run --rm -v /srv/pony-a:/data/pony -e PONY_HOME=/data/pony IMAGE /data/pony/bin/pony -q -p "..."
   ```
2. Mount or extract the same bundle separately into each `PONY_HOME`.
3. Coordinate through shared work artifacts, `message` sessions, or
   `pony --send <id> '{"event":"message.created","data":"..."}'`.
4. Bound worker runs with `--max-iter`, `--max-tool-calls`, and timeouts.

## Notes

- Keep one `PONY_HOME` per container for isolated config, secrets, sessions, and
  state.
- Use a supervisor instance in `--mode plan` to assign tasks and collect results.
