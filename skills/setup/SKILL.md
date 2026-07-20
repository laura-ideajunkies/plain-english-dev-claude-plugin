---
name: setup
description: Install or update the Plain English Dev contract in the user's global CLAUDE.md so it loads automatically in every Claude Code session. Use whenever the user says "set up plain english dev", "install the contract", "pe setup", "add the plain english block", asks how to activate this plugin, or has just installed the plain-english-dev plugin.
---

# Plain English Dev - Setup

Installs the standing contract into the user's global memory file so it applies to every session without being invoked. Safe to run repeatedly.

## Steps

1. Read the canonical contract from `${CLAUDE_PLUGIN_ROOT}/assets/contract.md`.

2. Check whether `~/.claude/CLAUDE.md` exists.
   - **Missing**: create it containing only the contract block.
   - **Exists**: look for the marker `<!-- plain-english-dev:contract:start -->`.
     - Marker present: replace everything between the start and end markers (inclusive of neither marker line) with the current contract body. This is an update, never a duplicate.
     - Marker absent: append the full contract block after the existing content, separated by one blank line.

3. Offer to create `~/.claude/learning-log.md` if it does not exist, seeded with:

   ```
   # Learning Log

   Concepts covered in plain-english-dev teach sessions. One line each, newest last.
   ```

4. Confirm to the user in one short line what was installed or updated and where.

## Rules

- Never remove, edit or reorder anything else in CLAUDE.md. The marker block is the only text this skill owns.
- If the user's CLAUDE.md contains instructions that conflict with the contract, keep both, tell the user plainly where the conflict is, and ask which should win.
