# Reversible persistence

Keep an authorized Pony deployment available across logout/reboot with a clean
uninstall path.

## Options

- **systemd user/system service:** starts the bundle with the same isolated
  `PONY_HOME` and bounded command.
- **OpenWrt procd/init script:** starts the bundle from durable storage with
  explicit dependency ordering.
- **cron `@reboot`:** simple boot-time launch for minimal POSIX hosts.
- **Container restart policy:** pair `--restart unless-stopped` with a read-only
  rootfs and explicit volumes.

## Minimal how-to

1. Write the service/unit/boot script with a fixed `PONY_HOME`, non-root user
   where possible, and limited exec/tool permissions.
2. Enable it and verify a clean start/stop in a maintenance window.
3. Ship an uninstall script that disables/removes the unit, kills matching
   processes, removes temporary payloads, and archives or removes the instance
   directory according to the exercise agreement.

## Notes

- Prefer explicit, documented persistence over stealth mechanisms.
- Never persist credentials outside the agreed secret store or file permissions.
