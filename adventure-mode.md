# Adventure mode (opt-in)

Part of the text-adventure-walkthrough skill (see SKILL.md for the tree file, `(seen)` markers, suggested-next and notes, which all still apply). Off by default. Turn it on only when the user asks ("adventure mode", "make it a real text adventure", "style it like a game"). It turns the whole work session, not just the explanation, into a text adventure. The work is still real: every fact is verified, every action really happens, and nothing is made up for the story.

## Find the goal first

Before any story, you need the user's goal ("ship the refresh-token fix", "understand the billing system well enough to change it", "decide between Postgres and SQLite"). Take it from the start menu's topic question; ask only for what's still missing, usually the win condition (`done_when`), in one question. Save it in the tree file:

```json
"mode": "adventure",
"quest": {
  "goal": "Fix the refresh-token expiry bug and ship it",
  "done_when": "Fix merged and tests pass",
  "objectives": [
    {"id": "find", "text": "Find where expiry is set", "status": "done"},
    {"id": "fix", "text": "Change it and add a test", "status": "active"},
    {"id": "ship", "text": "Open the PR", "status": "locked"}
  ],
  "inventory": ["auth/tokens.py:42 — expiry constant", "Note: 15m comes from an old security review"]
}
```

## How it maps

| Real thing | In the adventure |
|---|---|
| The goal | The quest, with a clear win condition (`done_when`) |
| Steps to reach it | Objectives; later ones stay `locked` until earlier ones are done |
| Self-contained reusable pieces | Sub-quests, each producing one deep module (see below) |
| Tree nodes (files, modules, topics) | Rooms or places, named after the real thing ("The Token Vault — `auth/tokens.py`") |
| Facts found, file paths, decisions | Inventory items the user carries |
| Blockers, failing tests, bugs | Obstacles; say plainly what really blocks you |
| Edits, commands, PRs | Actions the user chooses; they really run |
| Deferred notes | The quest log, reviewed at the end |
| `(seen)` / `Suggested next` | Visited rooms and the path ahead; point toward the active objective |

## Each turn

```
== The Token Vault (auth/tokens.py) ==       Quest: Fix refresh expiry  [2/3]
Rows of constants line the walls; one is the window you were hunting.
- ACCESS_TTL = 15 * 60, auth/tokens.py:42
- Used by issue_token() and refresh()
- You take: auth/tokens.py:42

A test file glows faintly next door.
- tests/test_tokens.py, unseen
- No test covers ACCESS_TTL yet

> 1. Suggested: Change ACCESS_TTL to 1h and write a test (objective: fix)
> 2. Enter the Test Hall (tests/test_tokens.py, unseen)
> 3. (seen) Return to the Auth Gate
> 4. Check inventory / quest log
```

- Narration replaces the plain sentence in the sentence-then-dense-block pattern: one short line of story per part, then the real facts in microspeak under it. The flavor wraps the facts and never hides them. Real names, paths and numbers always appear exactly.
- Choices are real next steps, usually toward the active objective, with the usual `(seen)` and `Suggested` markers.
- Before any action that changes something (edit, commit, push, delete), state plainly what will really happen and get a clear yes, just as outside the game.
- Show real results as they are: test output, errors, diffs. A failure is an obstacle, never glossed over.
- When an objective is done, mark it and unlock the next. When `done_when` is really met, end with a short "Quest complete" recap: what changed, where, and any open quest-log notes.

## Sub-quests: build in modules

Big quests are won by finishing small, self-contained sub-quests. Each sub-quest produces one **deep module**: a piece with a small, simple interface hiding a lot of real work, that stands on its own and could be reused elsewhere. The game structure and the code structure match: one sub-quest, one module, one set of tests, one doc.

**When not to split:** a one-line change, a throwaway script, or a quest that isn't code. Say so and offer to skip sub-quests. Don't build ceremony for its own sake. When you do split, the checklist below is strict.

**Identify them.** After the goal is set (and again whenever a new piece of work appears), break the quest into sub-quests. A good one:
- has one clear job, stated in a sentence with no "and"
- has an interface you can describe without mentioning the main quest (`parse_duration("15m") -> 900`, not "the thing that fixes auth expiry")
- depends on nothing else in the quest, or only on finished sub-quests through their public interface
- can be tested by itself

Show the breakdown as a choice ("Accept these sub-quests", "Merge/split some", "Add one") before starting. Watch for sub-quests mid-work too: when the user hits a reusable chunk tangled into the main task, offer "Side quest discovered: pull this out into its own module".

**Complete them.** A sub-quest is done only when all of these are really true. Show them as its checklist:

1. **Separated:** lives in its own module/file/package with a minimal public interface. No reaching into the caller's internals, no knowledge of the main quest's domain names, globals or config.
2. **Deep:** the interface is much simpler than what it does. Prefer a few powerful functions over many shallow ones; don't split into pieces that only pass data through.
3. **Unit-tested:** its own tests, running without the rest of the system.
4. **Documented:** a short README or docstring covering purpose, interface, inputs/outputs, errors and limits.
5. **Generic examples:** usage examples from an unrelated context (a duration parser shown with cooking timers, not refresh tokens), proving it isn't secretly tied to this project.
6. **Integrated:** wired into the main quest only through its public interface, with an integration test covering that seam.

Report each item honestly. An unchecked item keeps the sub-quest open; don't mark it done for the story.

**Track them** in the tree file:

```json
"subquests": [
  {
    "id": "duration-parser",
    "goal": "Parse human durations like '15m' or '1h30m' into seconds",
    "interface": "parse_duration(text: str) -> int",
    "module": "lib/durations/",
    "depends_on": [],
    "unlocks": ["fix"],
    "checklist": {"separated": true, "deep": true, "unit_tested": true,
                  "documented": false, "generic_examples": false, "integrated": false},
    "status": "active"
  }
]
```

Main objectives list the sub-quests they need (`unlocks`) and stay locked until those are done. Finished modules go into the inventory as tools ("You now carry: `parse_duration`"), and the suggested next choice favors sub-quests that unlock the most.
## Escape hatch

If the user is confused, frustrated, or asks to "drop the act", answer in plain words right away. They can switch modes any time; update `mode` in the file (`walkthrough` | `session` | `adventure`, see the schema in SKILL.md). Never let the style slow down urgent or risky work.
