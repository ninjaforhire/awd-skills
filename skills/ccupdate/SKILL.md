---
name: ccupdate
description: Use when the user says /ccupdate, "update claude code", "what's new in claude code", "are we on the latest version", "new claude code features", or wants to review recent Claude Code releases and adopt capabilities they aren't leveraging yet.
---

# ccupdate — update Claude Code + walk new features

Bring the install to latest, then walk every release since the last review as an interactive adoption session. Done when every entry between `last_reviewed_version` and latest is adopted, demoed, or explicitly skipped, and `state.json` records the new version.

## 1. Update the binary
- `claude --version` → current.
- Run `claude update`. If it updated, say so and note the running session stays on the old binary until the terminal session restarts — the walkthrough itself doesn't need the new binary, so continue.

## 2. Review window
- State file: `${CLAUDE_PLUGIN_DATA:-$HOME/.claude}/ccupdate-state.json` → `{"last_reviewed_version": "X.Y.Z", "reviewed_at": "ISO"}`. (Not next to this skill — plugin installs live in a versioned cache that updates replace.)
- File missing (first run): default window = 30 days back; confirm with the user.

## 3. Fetch the changelog
```bash
curl -sL https://code.claude.com/docs/en/changelog.md -o /tmp/cc-changelog.md
```
- Entries are `<Update label="VERSION" description="DATE">` blocks, newest first. Find boundaries with `grep -n 'Update label'`, then slice the line range with `sed -n 'A,Bp'` from head down to just-before `last_reviewed_version`.

## 4. Triage
- Drop `* Fixed` bullets unless one hits a friction the user has reported.
- Keep Added/Changed capabilities. Score each for relevance to how the user works: agents/subagents, hooks, permissions/auto mode, memory, security/secrets, cost/usage windows, background sessions, worktrees.
- Rank and cap the walkthrough at the top ~10; say what was dropped and offer the full list.

## 5. Walkthrough (interactive)
Work in batches of up to 3 items (on Claude Code, AskUserQuestion with multiSelect where items are independent; plain numbered questions elsewhere). Each item carries:
- One line what it is · why it could help this user's setup, grounded in a concrete example · leverage status: already using / partial / not using.
- Options: **Implement now (Recommended when it's a config-only change)** · Show example · Skip · Note for later.
- Implement = apply the settings.json / env / keybinding change, then verify — re-read the setting or run a live probe. Never claim adopted without the verify.

## 6. Close
- Write the state file (`mkdir -p` its directory first): `{"last_reviewed_version": "<latest walked>", "reviewed_at": "<ISO date>"}`.
- Offer a one-paragraph recap of what was adopted and what was skipped.

## Gotchas
- Full changelog is >500KB — slice it with `sed` line ranges instead of loading the whole file; verify the slice with `wc -c` before parsing.
- If your harness batches shell calls concurrently, don't fetch the changelog and read the output file in the same batch — fetch first, read after.
- Slice by version-label position, not date parsing; same-day releases share a date.

---
Tested against Claude Code 2.1.234 · v1.0.0 · MIT · https://andrewwebber.dev/skills/ccupdate
