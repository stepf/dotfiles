# Notes for agents

Client profiles in `~/.claude-profiles/` hold copies of `claude/client-settings.json`, not
links, so a change to `claude/settings.json` doesn't reach them. When you change
`claude/settings.json`, offer to make the same change in `claude/client-settings.json` and in
each profile's `settings.json`. Ask for each change, because a profile can differ on purpose:
it has no `defaultMode` and no `model`. `claude/setup.sh` prints what differs.
