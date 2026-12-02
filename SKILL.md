---
name: text-adventure-walkthrough
description: Walk the user through a complex explanation, system, codebase, design or decision as an interactive, choose-your-path tour, like an old-school text adventure. Builds a JSON topic tree first, tracks what was seen ("(seen)" markers like game dialogue trees), suggests the next unexplored topic, and can collect the user's notes during the tour to act on only when it ends. Optional adventure mode turns a whole work session into a real, game-styled quest toward the user's goal; optional session mode makes every reply (coding, debugging, anything) choose-your-path, in plain or adventure flavor, with dense microspeak content. Use when the user says "walk me through", "explain X interactively", "help me navigate this system", "give me a tour of", "I'm lost, start simple", or names text-adventure-walkthrough.
user-invocable: true
---

# Text-adventure walkthrough

Explain something big by letting the user steer through it one small step at a time. It should feel like an old-school text adventure: you describe where they are in a few lines, then they choose where to go next. Like dialogue trees in games, options already visited are marked `(seen)`, so the user always knows what's left.

## Start menu

Show this canned menu when the skill starts open-ended (invoked by name, or with no clear topic), using your harness's multiple-choice tool if it has one, or a numbered list otherwise (see "Presenting choices" below). If the request already names a topic ("walk me through the billing code"), skip the menu: use the defaults, start the first step, and mention in one line that mode, notes and density can be changed any time. Otherwise leave out only the questions already answered.

**1. "How should we run this?"** (header: `Mode`)
- **Resume <topic> (Recommended)** — only when a saved tree file exists; continue where the user left off
- **Walkthrough (Recommended when nothing to resume)** — an interactive tour of a topic, system or codebase
- **Session, plain** — every reply in this session gets the choose-your-path shape, no story ([session-mode.md](session-mode.md))
- **Session, adventure** — every reply in this session, styled as a text-adventure quest ([session-mode.md](session-mode.md) + [adventure-mode.md](adventure-mode.md))
- **Adventure quest** — one real task done as a game-styled quest with sub-quests ([adventure-mode.md](adventure-mode.md))

**2. "When you leave notes asking for changes, when should I act on them?"** (header: `Notes`)
- **Collect for the end (Recommended)** — one-line "Noted for later", handled when we finish
- **Act as we go** — offer to do each one right away

**3. "How dense should each step be?"** (header: `Density`)
- **Short + microspeak (Recommended)** — a sentence or two, then compact nested detail (`short`)
- **Plain sentences only** — 1-4 short sentences, no nested lists (`plain`)
- **Very dense** — mostly microspeak, minimal prose (`dense`)

**4. "What's the topic or goal?"** (header: `Topic`)
- Offer 2-3 likely topics from context (the current repo, recent files, what the user just mentioned), plus "Whole project overview". The user can type their own via Other.

Save the answers in the tree file (see the schema below), then build the tree and take the first step. The user can change any of these later by just saying so. Later steps never re-ask what the menu answered.

## Presenting choices

The menus in this skill define what the options are, not how many a given tool can show. Never drop or merge options to fit a tool's limits. Instead, when a question has more options than the tool allows:

- **"More options" slot:** show the top options, and make the last slot a summary of the rest, e.g. `More: Session (plain/adventure), Adventure quest`. If picked, ask again with the remaining options.
- **Or, typed answer:** list every option in the question text, numbered, and let the user type a number or their own answer.

If there are more questions than the tool allows in one call, ask the rest in a follow-up call. With no choice tool at all, use the numbered list format below.

## Before the first step: build the tree

1. **Research the subject** with tools (files, code, docs) enough to map its main areas.
2. **Write a tree file** at `.walkthroughs/<topic-slug>.json` in the project being explained (a temp folder if there is no project). When creating `.walkthroughs/` in a git repo, offer once to add it to `.gitignore`. Resuming an existing file is offered in the start menu.
3. **Map only, no content.** Up front, each node gets just a `title` and a one-line `scope` (what it covers, not what it says). Lay out the top two levels this way. Write a node's `summary` only when the user visits it, from fresh, verified research at that moment, and add its children then. If the user goes somewhere the tree doesn't cover, add a node (`"added": true`) rather than answering off the map.

### Schema

A complete file (every field shown; adventure and session fields appear only in those modes):

```json
{
  "topic": "Auth service",
  "mode": "walkthrough",
  "flavor": null,
  "notesMode": "defer",
  "density": "short",
  "current": "tokens.refresh",
  "history": ["root", "tokens", "tokens.refresh"],
  "notes": [
    {"node": "tokens.refresh", "text": "15 min expiry seems short, change to 1h?", "kind": "action", "status": "open"}
  ],
  "nodes": {
    "root": {
      "title": "Overview",
      "scope": "The whole auth service at the highest level",
      "summary": "Three parts: token issuing, sessions, and the user database.",
      "parent": null,
      "children": ["tokens", "sessions", "db"],
      "seen": true
    },
    "tokens": {
      "title": "Tokens",
      "scope": "How access and refresh tokens are issued and renewed",
      "summary": "Short-lived access tokens, renewed with a long-lived refresh token.",
      "parent": "root",
      "children": ["tokens.refresh"],
      "seen": true
    },
    "tokens.refresh": {
      "title": "How refresh works",
      "scope": "Renewing access tokens with a refresh token",
      "summary": "Written when visited: what was actually explained.",
      "parent": "tokens",
      "children": [],
      "related": ["sessions"],
      "seen": true
    },
    "sessions": {"title": "Sessions", "scope": "How logged-in sessions are stored and expire", "parent": "root", "seen": false},
    "db": {"title": "User database", "scope": "Where users and credentials are stored", "parent": "root", "seen": false}
  }
}
```

Field rules:
- **Node ids** are dotted paths from the root, without the `root.` prefix: `tokens`, `tokens.refresh`. The top node is `root`. Every id named in `children`, `related`, `current`, `history` or a note must exist in `nodes`.
- **`mode`**: `walkthrough` | `session` | `adventure`. **`flavor`**: `plain` | `adventure` in session mode, otherwise `null`. **`notesMode`**: `defer` | `now`. **`density`**: `short` | `plain` | `dense`.
- **Node flags**: `seen` (visited); `done` (session/adventure work finished); `added` (created mid-tour); `subtree` (file name of a linked sub-tree, see session-mode.md).
- **Note `kind`**: `question` | `action`. **Note `status`**: `open` | `done` | `dropped`.
- Optional blocks, defined in their own files: `quest` and `subquests` (adventure-mode.md).

**Writing it:** update the file when the user moves to a different node, adds a note, or a setting changes, not on every message. On a move: mark the node `seen`, set `current`, push it onto `history`.

## Each step

1. **Say a little,** sized by `density`:
   - `plain`: 1-4 short sentences, no nested lists.
   - `short` (default): alternate a brief plain sentence with a dense microspeak block under it, once per part of the answer. The sentence says what this part is about or what it means; the block carries the facts. Repeat for the next part. No paragraph prose: if a sentence is turning into a list of facts, those facts belong in the block.
   - `dense`: a one-sentence lead, then mostly microspeak.
   You may use one tiny diagram, table or example instead. Never write a wall of text, and never cover a whole topic in one turn.
2. **Give a sense of place**, such as "Overview > Tokens > Refresh", plus progress as `(7 seen / 18 mapped)`. The tree grows as you go, so this counts what's mapped so far, not a fixed total. Don't role-play, and don't use gimmicky narration (unless adventure mode is on; see below).
3. **End with choices.** Every step ends with a multiple-choice question (your harness's choice tool if it has one, otherwise a numbered list) with 2-4 options, drawn from:
   - **Go deeper:** a child of the current node.
   - **Suggested next:** the best unseen node anywhere in the tree, so the user can cover everything without planning a route. Pick it in this order: unseen siblings, then unseen children of the parent, then the nearest unseen branch higher up, then `related` links. Label it, e.g. `Suggested next: Sessions (sibling, unseen)`. Always include one while unseen nodes remain.
   - **Go sideways:** a `related` node.
   - **Back:** "Back up" goes to the current node's parent. "Previous" returns to the last node in `history` (which may be elsewhere, after a sideways jump). "Top level" goes to `root`.
   - When it fits, a way to act on what was learned ("Change this", "Let's build it"). In defer mode, this becomes "Note it for later".
4. **Mark options.** Prefix visited nodes with `(seen)`, nodes with some but not all children seen with `(partly seen)`, and nodes added mid-tour with `(new)`. Prefer unseen options; show a seen one only when it's the natural path (e.g. going back).

When everything is seen, say so and offer: revisit a topic, review notes, or end the tour.

## Notes

The user's comments, questions and requests during the tour go into `notes`, tagged with the node they were on. Classify each:

- `question` — something to explain. Answer it right away in both modes; it's part of the tour.
- `action` — something to do: change code, fix a doc, investigate, decide.

**`notesMode`** sets what happens to `action` notes. It comes from the start menu; if the menu was skipped, default to `defer` and don't ask again.

- **`defer` (collect for later):** Never go do the work mid-tour. Confirm in one line ("Noted for later: change expiry to 1h"), save it, and continue the walkthrough with the usual choices. Don't research, edit or plan the fix yet. Only verify facts needed to keep explaining correctly.
- **`now` (act as we go):** Offer to do the action at that point, as a choice. Don't act without a clear yes. Then return to the tour.

The user can switch modes at any time; update `notesMode`.

### When the tour ends

In defer mode, when the user ends the tour (or everything is seen and they choose to finish):

1. List the open notes, grouped by node, with the action each implies.
2. Ask which to handle, in what order, and whether any should be dropped or merged.
3. Work through the chosen ones, marking each `status` as `done`, `dropped` or `open`.

Leave `open` notes in the file so a resumed tour can pick them up. If no open notes remain, offer to delete the tree file (and `.walkthroughs/` if it's now empty).

## Adventure mode (opt-in)

Off by default. When the user asks for it ("adventure mode", "make it a real text adventure", "style it like a game"), read [adventure-mode.md](adventure-mode.md) and follow it. It turns the whole work session into a game-styled quest toward the user's real goal, with sub-quests that each produce a deep, reusable, tested and documented module.

## Session mode (opt-in)

Off by default. When the user asks for it ("session mode", "run everything like this", "make the whole session choose-your-path"), read [session-mode.md](session-mode.md) and follow it. Every reply in the session, not just explanations, then takes this shape: place line, short lead, dense body, choices. Flavor `plain` (default) or `adventure`.

## Dense content: microspeak

At density `short` (and in session mode), facts come in microspeak following [microspeak-core.md](microspeak-core.md), a ~40-line summary: nested fragments, outcomes at the top, every fact kept, no filler. At density `dense`, load the complete rules and examples in [microspeak.md](microspeak.md). At `plain`, don't load either. A sentence or two of plain text, or adventure narration, can lead in.

## Rules

- **Start at the top.** The first step is the simplest, highest-level summary, in one or two sentences, followed by the main areas as options. Detail comes only when the user asks for it.
- **Make each question stand on its own.** The choice dialog may hide earlier text, so restate enough context in the question itself, such as "In the storage layer, which part next?". Name the thing being discussed in each option.
- **Simplify when the user is lost.** If the user picks "Other" with a question or with confusion ("you lost me", "what do you mean by X"), answer that first, in simpler words or with a concrete example. Then offer choices again. Don't push on with the planned path.
- **Use plain words.** Avoid jargon. If a term is unavoidable, define it in a few words the first time you use it. Never invent your own labels for things.
- **Verify before you state.** Check facts against the real files, code, docs or sources with tools before you say them. If something isn't verified, say so plainly. Correct any earlier step that turns out to be wrong, as soon as you find out, and fix the node's summary in the tree.
- **Follow the user's lead.** When the user asks something off the path, answer it and branch from there. The tour is a map, not a script.
- **Closing a choice dialog never ends the mode.** If the user closes, dismisses, cancels or skips a choice dialog, they almost always want to type something instead: a note, a question, a correction. Stay in the walkthrough (or session/adventure mode) with the same tree, notes mode and settings. Don't re-show the choices, act, or summarize; wait for their message and treat it as input to the tour (a question to answer, or a note to save per `notesMode`). If anything is said at all, a short "Still in the walkthrough, go ahead" is enough.
- **Only explicit words end it.** The mode ends only when the user clearly says so ("end the tour", "stop the walkthrough", "exit session mode", or picks an end option). Silence, a closed dialog, or an off-topic message is not leaving.
- **Let the user leave any time.** Stop as soon as the user says they want to. Don't summarize the whole tour unless asked, but in defer mode always show the open notes before stopping.
- **Don't decide for the user.** If the walkthrough surfaces a decision, present it as a choice. Don't act on it without a clear yes.

## Without a choice tool

If your harness has no multiple-choice tool, end each step with a short numbered list of options and ask the user to reply with a number or their own question. For example:

```
Overview > Tokens > Refresh   (7 seen / 18 mapped, 2 notes)
Where next?
1. Suggested next: Sessions (sibling, unseen)
2. Token storage (partly seen)
3. (seen) Back up to Tokens
4. Note something for later
(or ask anything)
```

## Example step

Density `short`, the default shape: a sentence, its dense block, a sentence, its dense block.

```
Overview   (1 seen / 4 mapped)

The app is three parts that talk over HTTP.
- Web page - React, in web/
- Server - does the work
	- Python, api/
	- Owns all business rules
- Database - Postgres, accessed only by the server

Most changes land in the server.
- 70% of recent commits touch api/
- Web page is mostly display

Where next?
1. Suggested next: The server (unseen)
2. The database (unseen)
3. How they talk to each other (unseen)
4. Note something for later
```
