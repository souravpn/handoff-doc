# Privacy Policy

**Last updated:** 2026-07-22

`handoff-doc` is a Claude Code plugin. This document describes what data it accesses, where it goes, and what it does not do.

## What the plugin accesses

- **Session transcripts** — the `SessionEnd` hook (`scripts/generate-handoff.js`) reads the local session transcript (JSONL) that Claude Code already writes to disk, to extract files touched, tagged lines (`DECISION:`, `BUG:`, `NEXT:`, `NOTE:`), and prompt text.
- **Git state** — the same hook runs local, read-only `git` commands (`status`, `log`, `diff --stat`) in the project directory to record branch and working-tree state.
- **Handoff files** — the `SessionStart` hook (`scripts/inject-context.js`) reads `.claude/handoffs/LATEST.md` from the project directory, if present.
- **Prompt text** — the `UserPromptSubmit` hook (`scripts/nudge.js`) checks the current prompt for signal words (e.g. "decided", "bug", "fixed") to decide whether to emit a tagging nudge, and tracks a prompt counter in `.claude/handoff-nudge-state.json`.

## What the plugin does not do

- It does not make network requests, call external APIs, or transmit data anywhere.
- It does not call the Anthropic API or any LLM directly. All hook scripts are plain, deterministic Node.js — no model calls. (The `/handoff` command uses Claude Code's own built-in model access, covered by your existing Claude plan, not a separate integration.)
- It does not collect analytics, telemetry, or usage metrics.
- It does not access files outside the current project directory.

## Where data is stored

All output stays local to the project, under `.claude/`:

- `.claude/handoffs/LATEST.md` and `.claude/handoffs/HANDOFF_<timestamp>.md` — generated handoff docs.
- `.claude/handoff-nudge-state.json` — a small per-session prompt counter used to pace nudges.

These files are written to the user's own filesystem and are only as shareable or persistent as the user chooses to make them (e.g. by committing them to version control).

## Contact

Questions about this policy or the plugin's data handling can be sent to souravpn1985@gmail.com.
