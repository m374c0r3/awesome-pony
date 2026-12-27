# OpenWrt routers

Run a minimal agent on OpenWrt and embedded routers.

## How to

1. Copy the bundle to writable storage (for example `/root/pony` or `/tmp/pony`).
2. Ensure `sh`, `awk`, and `curl` or `wget` are available; BusyBox applets are
   accepted for `tar` and `gzip` extraction.
3. Use a small writable instance:
   ```sh
   PONY_HOME=/tmp/pony-home /root/pony/pony --no-session-output -q -p "Check WAN status and summarize errors."
   ```
4. Keep prompts bounded with tool/turn limits.

## Notes

- Prefer `--no-session-output -q` for low-memory one-shot tasks.
- Store `PONY_HOME` on durable overlay only if session history is required.
