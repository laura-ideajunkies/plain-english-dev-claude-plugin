---
name: notebook
description: Package recently written code as a Jupyter notebook with plain English commentary so a non-developer can follow how it works block by block. Use when the user runs /notebook, or says "show this as a notebook", "make a notebook of what we built", "turn this into a jupyter notebook", or wants to walk through code just written cell by cell.
---

# Notebook Mode

Turns what was just built into a `.ipynb` the user can read top to bottom, with plain English markdown between the code cells.

## Tiers - classify first

The classification decides what kind of notebook you can honestly deliver:

- **Runnable**: self-contained Python - scripts, data work, algorithms, API logic that executes with pip-installable packages. Cells run for real.
- **Runnable with stand-ins**: Python that depends on the wider app. Where a cheap mock or sample input lets the logic run in isolation, use one and say so in the markdown cell above it.
- **Walkthrough**: code welded into a larger system, or written in a language without a kernel here (JavaScript, TypeScript, config files). Cells carry the real code for reading, marked as not executable.

Mark the markdown intro above every code cell with `[RUNS]` or `[READ ONLY]`. Open the notebook with a cell explaining the two markers.

## Building it

1. **Scope**: the code from this session, or whatever the user names. Check `git diff` if unsure, and confirm scope with the user in one line if it is ambiguous.

2. **Write nbformat 4 JSON.** Minimal valid skeleton:

   ```json
   {
     "cells": [
       {"cell_type": "markdown", "metadata": {}, "source": ["# Title\n"]},
       {"cell_type": "code", "execution_count": null, "metadata": {}, "outputs": [], "source": ["print('hello')\n"]}
     ],
     "metadata": {
       "kernelspec": {"display_name": "Python 3", "language": "python", "name": "python3"},
       "language_info": {"name": "python"}
     },
     "nbformat": 4,
     "nbformat_minor": 5
   }
   ```

3. **Structure**: title cell, marker-key cell, then for each block of code a markdown cell (plain English: what this block does and why it exists) followed by the code cell. Cells answer "what is this block for", never a line-by-line paraphrase.

4. **Verify before delivering.** For runnable cells, execute the notebook: `jupyter nbconvert --to notebook --execute --inplace <file>` if jupyter is available, otherwise extract the code cells in order and run them with python. Fix failures, or downgrade the failing cell to `[READ ONLY]` with an honest note about why. Never hand over a notebook described as runnable that has not actually been run.

5. **Save** to `notebooks/<topic>-walkthrough.ipynb` in the repo and give the user the path. It opens directly in VS Code or Jupyter.

## Voice in markdown cells

Plain English, short sentences, every term of art defined the first time. Assume product fluency, not programming fluency.
