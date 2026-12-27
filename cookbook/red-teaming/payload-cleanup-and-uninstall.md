# Payload cleanup and uninstall

Remove the bundle, persistence, keys, and temporary state when an exercise ends.

## Minimal how-to

1. Stop the service/container/cron job and verify no matching processes remain.
2. Remove the copied bundle, downloaded config, temporary scripts, and tunnel
   keys created for the exercise.
3. Remove or archive `$PONY_HOME` according to the agreed evidence-retention
   policy; remove `.bundle-id` and local logs if not needed.
4. Run a post-cleanup inventory (`ps`, listening sockets, service units, cron,
   authorized keys) and record the clean state.

## Notes

- Keep a versioned uninstall script alongside any persistence mechanism.
- Do not delete shared artifacts or logs without owner approval.
