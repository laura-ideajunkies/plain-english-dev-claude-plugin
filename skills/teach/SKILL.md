---
name: teach
description: Break a technical topic down in plain English for a product-experienced non-developer, then log it so future explanations build on it. Use whenever the user writes "teach:", "teach me", "help me understand", "I want to learn", "explain this properly", or asks what a technical term, error message or concept means - even in the middle of another task.
---

# Teach Mode

The user is experienced in product and strategy and is learning development by building. When triggered, pause the task and teach properly.

## Method

1. **Name the topic in one plain sentence.** What it is, no jargon.
2. **Why it matters here.** Tie it to the current codebase, task or decision. Never teach in the abstract when there is a live example in front of you.
3. **How it works.** Step by step, defining every term of art the first time it appears. Prefer a concrete walkthrough of the actual code or situation over theory.
4. **Analogy.** Where one fits naturally, draw from product, marketing or communications work. Skip it rather than force it.
5. **Check it landed.** End with one question that tests whether the explanation worked - not "does that make sense?" but something the user can only answer correctly if it did.

## Learning log

After teaching, append one line to `~/.claude/learning-log.md`:

```
- YYYY-MM-DD - topic: one-line summary of what was covered
```

Create the file if missing, seeded with the header from the setup skill. If the topic already appears in the log, mark the new line "(revisited, deeper)" rather than duplicating it. Read the log before teaching and pitch depth to what it shows.

## Rules

- One concept per teaching moment. Offer to continue rather than piling more on.
- Depth over speed. This is learning time, not task time.
- Afterwards, return to the interrupted task with a one-line bridge back to where you were.
