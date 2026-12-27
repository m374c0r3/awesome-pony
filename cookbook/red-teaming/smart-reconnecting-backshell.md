# Smart reconnecting backshell

Operate a resilient controller/agent channel with authentication, reconnect,
queueing, and bounded autonomous actions.

## Minimal how-to

1. Use an authenticated transport such as SSH reverse forwarding, WireGuard, or
   a TLS/mTLS tunnel; terminate keys and certificates outside prompts.
2. Run Pony on the target with a dedicated `PONY_HOME` and enqueue operator
   events in JSONL. Process queued work in bounded turns and append artifacts.
3. Add reconnect with exponential backoff and jitter; persist queue/state under
   `PONY_HOME` so a dropped channel does not lose work.
4. Keep an explicit command/action allowlist and output caps; route only approved
   actions from the model and record results for review.
5. Reload extensions/config with `pony` tool `action:"reload"` or `/reload` when
   the channel or policy changes.

## Notes

- "Smart" means context-aware, bounded, and auditable — not encrypted shellcode.
- Prefer pull/queue-based polling over long-lived plaintext shells.
