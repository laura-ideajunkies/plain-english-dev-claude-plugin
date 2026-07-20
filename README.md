# plain-english-dev

A Claude Code plugin for people who build software with AI agents and were never trained as developers.

I run a consultancy and build products with Claude Code. I know product, strategy, comms and copy inside out; I am not a developer. Agent coding sessions kept producing plans, questions, updates and feedback I had to ask to have translated. This plugin makes the translation automatic, and keeps the technical detail intact - that detail is how I learn.

## What it does

**A standing contract.** A block installed into your global `CLAUDE.md` that tells Claude, in every session: keep the technical detail, follow each substantive block with a plain English gloss, phrase questions so a non-developer can answer them, spell out trade-offs in practical terms, and say whether each choice can be reversed later.

**Slow-down flags.** Claude flags work touching authentication, payments, secrets, data deletion or personal data before proceeding - what could go wrong in plain terms, marked "review carefully" or "get a second opinion".

**Teach mode.** Say `teach:`, "teach me", "help me understand" or "I want to learn" and Claude pauses the task and breaks the topic down properly: what it is, why it matters in your codebase, how it works, an analogy where one fits, and a check that it landed. Each session is logged, so explanations deepen over time rather than repeating.

**A learning log.** Every teach session appends one line to `~/.claude/learning-log.md`. Claude reads it at session start and calibrates - no re-explaining month one's concepts in month three.

**`/plain-english-dev:notebook`.** Packages what you just built as a Jupyter notebook with plain English commentary between the code cells. Self-contained Python arrives genuinely runnable and verified before delivery; code welded into a bigger app arrives as a clearly marked walkthrough. Every cell is tagged `[RUNS]` or `[READ ONLY]` so the notebook never overpromises.

**`/plain-english-dev:recap`.** End-of-session summary in plain English: what was built, why, the decisions with their trade-offs and reversibility, open items, next steps. Useful when sessions get broken up by real life.

**`/plain-english-dev:refresh`.** Long sessions drift. One command re-states the contract mid-session.

## Install

Add the repo as a marketplace, then install the plugin:

```
/plugin marketplace add https://github.com/laura-ideajunkies/plain-english-dev-claude-plugin
/plugin install plain-english-dev@plain-english-dev
```

Then run setup once, in any session:

```
set up plain english dev
```

This installs the contract block into `~/.claude/CLAUDE.md` - created if missing, updated in place if the block is already there (HTML comment markers keep it idempotent, meaning safe to run twice) - and offers to create the learning log.

## Why not an output style?

Output styles replace parts of Claude Code's default system prompt, including its engineering discipline. This plugin layers on top instead: the contract lives in `CLAUDE.md`, which adds to the defaults rather than displacing them. The contract changes how Claude communicates with you and leaves the engineering behaviour intact.

## Structure

```
plain-english-dev/
├── .claude-plugin/
│   ├── plugin.json          # plugin manifest
│   └── marketplace.json     # lets the repo install directly as a marketplace
├── assets/
│   └── contract.md          # the canonical contract block (single source of truth)
├── commands/
│   ├── refresh.md           # /plain-english-dev:refresh
│   └── recap.md             # /plain-english-dev:recap
└── skills/
    ├── setup/SKILL.md       # installs the contract into ~/.claude/CLAUDE.md
    ├── teach/SKILL.md       # teach mode + learning log
    └── notebook/SKILL.md    # tiered Jupyter walkthroughs
```

## Who this is for

Product people, marketers, founders and career changers building real software with agents. It assumes fluency in product and business, not programming. If that is you, the aim is that you finish each session having shipped something and having learned something.

## Licence

MIT. Fork and adapt freely.
