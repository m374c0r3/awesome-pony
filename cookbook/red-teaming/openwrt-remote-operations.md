# OpenWrt remote operations

Run bounded diagnostics and policy changes on routers with explicit rollback.

## Minimal how-to

1. Connect over the router's authenticated management channel; place the bundle
   on writable storage and use an isolated `PONY_HOME`.
2. Snapshot `/etc/config` and note active network/firewall rules before edits.
3. Use `--mode plan` to inspect DNS, routes, firewall, interfaces, and logs;
   approve only specific config/route/proxy changes.
4. Apply, verify connectivity/latency, and restore the snapshot on failure.
5. Remove temporary bundle/home if no persistent router agent is intended.

## Notes

- See the main OpenWrt recipe for bypass, balancing, and self-configuration
  patterns.
- Keep commands bounded and avoid locking the router out of management access.
