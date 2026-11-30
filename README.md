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
- Builds a JSON topic tree first (`.walkthroughs/<topic>.json`), so tours can be resumed.
- Marks options you've already visited with `(seen)` or `(partly seen)`, like dialogue trees in games, and shows progress (`Explored 7/18`).
- Always offers a "Suggested next" unseen topic, so following it covers the whole tree.
- Takes notes as you go. By default, action notes are collected and handled only when the tour ends, so the walkthrough isn't derailed; you can switch to acting on them immediately.

## Adventure mode (opt-in)

Ask for "adventure mode" and the whole work session becomes a text-adventure quest toward your real goal: files are rooms, findings are inventory, blockers are obstacles, and actions really run. See [adventure-mode.md](adventure-mode.md).

The quest is split into sub-quests, each producing one deep, self-contained module: its own interface, unit tests, documentation, examples from an unrelated context, and an integration test where it plugs in.

## Install

```bash
git clone https://github.com/RandyHaylor/text-adventure-walkthrough ~/.claude/skills/text-adventure-walkthrough
```

## Use

Say "walk me through ...", "explain X interactively" or "give me a tour of this codebase", or type `/text-adventure-walkthrough`.

## License

MIT
