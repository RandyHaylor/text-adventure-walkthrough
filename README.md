# text-adventure-walkthrough

An AI agent skill that explains complex things as an interactive, choose-your-path tour, like an old-school text adventure. It's plain Markdown instructions, so it works with any agent that can read files; it uses a multiple-choice tool when the agent has one, and a numbered list when it doesn't.

Ask "walk me through this" without it and you tend to get a wall of text. With it, each step is a few plain sentences followed by choices: go deeper, go sideways, or back up. The tour starts at the simplest level and only gets detailed where you steer it.

```
Overview > Tokens > Refresh   (7 seen / 18 mapped, 2 notes)

Expired access tokens are swapped using a long-lived refresh token.
- Refresh token lives 30 days
- Swap happens in refresh(), auth/tokens.py:42
	- Old refresh token revoked on use

Where next?
1. Suggested next: Sessions (sibling, unseen)
2. Token storage (partly seen)
3. (seen) Back up to Tokens
4. Note something for later
```

## Install

Claude Code:

```bash
git clone https://github.com/RandyHaylor/text-adventure-walkthrough ~/.claude/skills/text-adventure-walkthrough
```

Other agents: clone it into the folder your agent loads skills or instructions from, or just point the agent at `SKILL.md` ("read SKILL.md from this repo and follow it").

## Use

Say "walk me through ...", "explain X interactively", "give me a tour of this codebase", or invoke the skill by name (`/text-adventure-walkthrough` in Claude Code).

If your request already names a topic, it starts right away with the defaults. If not, it opens with a short start menu:

| Question | Options |
|---|---|
| Mode | Walkthrough (default) · Session, plain · Session, adventure · Adventure quest · Resume (if a saved tour exists) |
| Notes | Collect for the end (default) · Act as we go |
| Density | Short + microspeak (default) · Plain sentences only · Very dense |
| Topic | A few likely topics from context, a whole-project overview, or type your own |

You can change any of these later just by saying so.

### When not to use it

- Small questions with short answers: just ask normally.
- Long autonomous runs where you don't want to steer: use session mode's autopilot, or don't use the skill.

### Files it writes

It saves tour progress to `.walkthroughs/` in the project you're exploring. It offers to add that folder to `.gitignore`, and to delete a finished tour's file once no notes are left open.

## How it works

### A map first, content when you get there

Before the first step, the agent writes a JSON file at `.walkthroughs/<topic>.json` in the project being explained. At first it holds only the map: each topic's title and a one-line scope, two levels deep. A topic's actual explanation is researched and written only when you visit it, so what you read is checked against the real files at that moment, not guessed in advance.

The file also records where you've been, so a tour can be stopped and resumed later, even in a new session.

### Short steps, real choices

- Each step is short. By default it alternates a brief plain sentence with a dense block of detail under it, once per part; you can pick plain sentences only, or very dense.
- Every step ends with 2-4 choices, always including a way back.
- Topics you've visited are marked `(seen)`, half-explored ones `(partly seen)`, and topics added mid-tour `(new)`, like dialogue options in a game.
- A progress line shows how much you've covered, as topics seen out of topics mapped so far (the map grows as you explore).
- "Back up" goes to the parent topic, "Previous" to where you just were, "Top level" to the start.
- There's always a **Suggested next** choice pointing at the nearest unseen topic. Keep picking it and you'll cover everything without planning a route.
- If you're confused, it re-explains in simpler words before moving on.
- Closing a choice dialog just means you want to type something; the tour and note-taking carry on. Only saying you're done ends it.
- Facts are checked with tools before they're stated; anything unverified is called out.
- Works without a multiple-choice tool too: it falls back to a numbered list.

### Notes without derailing the tour

Anything you say during the tour is saved as a note on the topic you were on.

- **Questions** are answered right away.
- **Action requests** ("change this", "fix that doc") are, by default, saved with a one-line "Noted for later" and the tour carries on. When the tour ends, you get the list of notes grouped by topic, pick which to do and in what order, and the agent works through them.
- You can switch to acting on notes as you go at any time.

Open notes stay in the file, so a resumed tour picks them up.

## Adventure mode (opt-in)

Say "adventure mode" and the whole work session, not just the explanation, becomes a text-adventure quest toward your real goal. It starts by asking what you're trying to get done and what counts as finished. Then:

- Files and modules are rooms, always shown with their real names and paths.
- Findings are inventory, blockers are obstacles, and steps are objectives that unlock in order.
- Actions really run, and anything that changes something still needs your yes first.
- Real test output and errors are shown as they are, never softened for the story.
- Say "drop the act" any time to switch back to plain words.

### Sub-quests build reusable modules

The quest is broken into sub-quests, each producing one deep, self-contained module. A sub-quest is complete only when its module:

1. lives on its own, behind a small interface, with no knowledge of the main project
2. hides real work behind that simple interface
3. has its own unit tests
4. is documented: purpose, interface, inputs and outputs, errors, limits
5. has examples from an unrelated context, proving it isn't tied to this project
6. plugs into the main work only through its interface, with an integration test there

Finished modules go into your inventory as tools. For one-line changes, throwaway scripts or non-code quests, the agent says splitting isn't worth it; when it does split, all six checks are required.

Full details are in [adventure-mode.md](adventure-mode.md).

## Session mode (opt-in)

Say "session mode" and every reply in the session takes this shape, not just explanations: coding, debugging, reviews, research. Each reply has a place line with progress, a 1-2 sentence lead, a dense body, and 2-4 real next steps as choices. The session's work becomes the tree, so `(seen)` markers, suggested next, and notes all apply. You can still type any request freely.

- **Autopilot:** when the next steps are clear, pick "Autopilot" and the agent keeps working without menus until it hits a decision, a blocker, a change that needs your yes, or the objective is done.
- **Big answers become trees:** explanations, reviews and research results get their own small tree to explore, with a way back to the work.

Two flavors:

- **plain** (default): no story, just the structure
- **adventure**: the same work styled as a quest, per adventure mode

```
Auth fix > Change expiry   (2/3 objectives, 1 note)

The expiry change is in and its test passes.
- ACCESS_TTL 15m -> 1h, auth/tokens.py:42
- test_access_ttl_one_hour passes

One older test still assumes 15 minutes.
- tests/test_session.py::test_expiry_window fails, hardcodes 900 seconds
- I have NOT changed it yet

Where next?
1. Suggested next: Update test_expiry_window to 1h
2. Review the diff
3. (seen) Back to Find expiry
4. Note for later
```

Full details are in [session-mode.md](session-mode.md).

## Dense, lossless content: microspeak

When a step carries more than a few facts, and always in session mode, the facts come in microspeak: nested fragments with outcomes at the top and evidence underneath, every qualifier, number and "NOT" kept, no filler. A little plain text or narration can lead in. A ~40-line summary, [microspeak-core.md](microspeak-core.md), is loaded by default. The complete microspeak rules and worked examples are included at [microspeak.md](microspeak.md) and loaded only for "Very dense", so nothing else needs installing.

## Files

| File | What it holds |
|---|---|
| `SKILL.md` | The core walkthrough: tree file, steps, choices, notes, rules |
| `adventure-mode.md` | Adventure mode and sub-quests, loaded only when asked for |
| `session-mode.md` | Session mode: every reply choose-your-path, plain or adventure flavor |
| `microspeak-core.md` | Short summary of the dense format, loaded by default |
| `microspeak.md` | The complete microspeak skill, loaded only for "Very dense" |

## License

MIT
