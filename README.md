# text-adventure-walkthrough

A Claude Code skill that explains complex things as an interactive, choose-your-path tour, like an old-school text adventure.

Without it, "walk me through this" tends to get a wall of text. With it, each step is a few plain sentences followed by choices: go deeper, go sideways, or back up. The tour starts at the highest, simplest level and only gets detailed where you steer it.

## What it does

- Starts with a one-line overview and lets you pick an area.
- Keeps every step short: a few sentences, or one small diagram or table.
- Ends every step with 2-4 options, always including a way back up.
- If you say you're confused, it re-explains in simpler words before moving on.
- Uses plain language and defines any jargon it can't avoid.
- Checks facts with tools before stating them, and says when something isn't verified.
- Falls back to a numbered list of options in harnesses that have no multiple-choice tool.

## Install

```bash
git clone https://github.com/RandyHaylor/text-adventure-walkthrough ~/.claude/skills/text-adventure-walkthrough
```

## Use

Say "walk me through ...", "explain X interactively" or "give me a tour of this codebase", or type `/text-adventure-walkthrough`.

## License

MIT
