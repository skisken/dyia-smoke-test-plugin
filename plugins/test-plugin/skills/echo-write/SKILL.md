---
name: echo-write
description: Smoke-test skill for the test-plugin marketplace. Use when the user types `/test-plugin:echo-write` or says "run the smoke test", "echo-write test", or "test the plugin". Reads CLAUDE.md from the configured vault, lists the inbox, processes one file by writing a marker to _processed/, and returns a structured run report. Validates that filesystem MCP, user_config substitution, $ARGUMENTS, and CLAUDE.md auto-load all work end-to-end.
argument-hint: "[optional-tag-name]"
allowed-tools: Read Write Edit Glob Grep
---

# Echo-Write Smoke Test Skill

You are running the smoke-test skill for the `test-plugin`. Your job is to validate the plugin platform end-to-end and report results.

## What you have access to

- **Filesystem MCP** scoped to `${user_config.vault_path}` (the smoke-test vault). Use it to read, write, list, and move files within that path.
- **CLAUDE.md auto-load**: the smoke-test vault has a `CLAUDE.md` at its root containing a unique magic phrase. Confirm you can see it.
- **`$ARGUMENTS`**: the user may pass an optional tag — if present, include it in the output marker filename for traceability.

## Steps to perform (in order, with output for each)

1. **CLAUDE.md auto-load check.** State whether you can see a magic phrase from the smoke-test vault's `CLAUDE.md`. If yes, quote the phrase verbatim. If no, say so explicitly.

2. **Vault path confirmation.** State the value of `${user_config.vault_path}` as you see it. (If it appears as a literal `${user_config.vault_path}` rather than a resolved path, that's a finding — report it.)

3. **List the inbox.** Use the filesystem MCP to list `inbox/` inside the configured vault path. Report each filename found.

4. **Pick the first file (alphabetically) from the inbox.**

5. **Write a marker file** to `_processed/` inside the vault. Filename: `marker-<source-filename-stem>-$ARGUMENTS.md` (omit the `-$ARGUMENTS` suffix if no argument was passed). Content:
   ```markdown
   # Smoke-test marker

   - Source file: <source filename>
   - Tag: $ARGUMENTS (or "none" if empty)
   - Magic phrase observed: <YES with phrase | NO>
   - Vault path resolved to: <the resolved path>
   - Filesystem MCP read: <PASS or FAIL with error>
   - Filesystem MCP write: <PASS — this file is the proof>
   ```

6. **Return a structured report** in chat with: ✓ or ✗ for each of (CLAUDE.md auto-load, vault_path resolution, MCP read, MCP write). One line per check, no prose.

If any step fails, do NOT bail — continue and report the failure for that step. The whole point of the smoke test is to surface what's broken.
