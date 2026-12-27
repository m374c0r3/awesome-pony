# Approval-gated actions

Separate read-only reconnaissance from approved changes.

## Minimal how-to

1. Run discovery in `--mode plan` with bounded limits; require evidence and
   proposed exact commands.
2. Operator reviews the plan and explicitly approves a narrow command/action set.
3. Execute in `--mode build` with a saved backup/snapshot and a defined rollback
   command.
4. Verify host state and record command output, diff, and cleanup status.

## Notes

- Avoid a single prompt that mixes discovery and destructive changes.
- Keep `--mode plan` read-only in the agent workflow, then apply verified steps
  deliberately.
