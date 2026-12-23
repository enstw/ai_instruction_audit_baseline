# Skill: update-config

Configure the Claude Code harness via `settings.json`.

## When to invoke
- Automated behaviors ("from now on when X", "each time X", "whenever X", "before/after X") — these require hooks configured in `settings.json`; the harness executes hooks, not Claude, so memory/preferences cannot fulfill them
- Permissions ("allow X", "add permission", "move permission to")
- Auto mode ("where do I manage approvals")
- Environment variables ("set X=Y")
- Hook troubleshooting
- Any changes to `settings.json` / `settings.local.json` files

## Examples
- "allow npm commands"
- "add bq permission to global settings"
- "set DEBUG=true"
- "when claude stops show X"

## Notes
- For simple settings like theme/model, suggest the `/config` command

**[ADDED 2026-12-23]**: auto mode ("where do I manage approvals") added to the uses; **[REMOVED 2026-12-23]** example "move permission to user settings".
