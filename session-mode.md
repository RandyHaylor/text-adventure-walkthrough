# Session mode (opt-in)

Part of the text-adventure-walkthrough skill. Off by default. Turn it on only when the user asks ("session mode", "run everything like this", "make the whole session choose-your-path"). It applies the walkthrough's shape to **every reply in the session**, not just explanations: coding, debugging, reviews, research, planning, status updates.

Two flavors, picked by the user (default `plain`):

- **`plain`** — the walkthrough's style: a place line, dense content, choices. No story.
- **`adventure`** — the same, styled as a text adventure, following [adventure-mode.md](adventure-mode.md) (quest, rooms, inventory, sub-quests).

Switch flavors, or turn session mode off, whenever the user says so. Save the state in the tree file as `"mode": "session"`, `"flavor": "plain" | "adventure"` (schema in SKILL.md).

## Autopilot

Choices on every turn would break long, multi-step work (edit-test loops, refactors, investigations). So among the choices, offer **"Autopilot: keep going until a decision or blocker"** whenever the next several steps are clear. On autopilot:

- Work without stopping for choices. Send a one-line place + progress update per meaningful step if the harness shows progress.
- Stop and return to the full reply shape at: a real decision the user should make, a blocker or unexpected failure, any change that needs a yes (anything outside the user's standing permissions), the objective being done, or the user interrupting.
- On stopping, summarize what was done in microspeak, then choices as usual.

## Every reply

1. **Place line.** Where the work is, plus progress. `Auth fix > Find expiry > tokens.py   (2/3 objectives, 1 note)`
2. **Lead.** 1-2 plain sentences: the bottom line of this turn. What happened, biggest blocker, anything the user must act on. In `adventure`, this is the short narration, still carrying the real news.
3. **Body: sentence, dense block, repeat** (see [microspeak-core.md](microspeak-core.md); full [microspeak.md](microspeak.md) at density `dense`). For each part of the turn (what changed, what failed, what's next), one brief plain sentence, then a microspeak block with the facts: results, evidence, file paths, numbers, test output, open work. Every fact kept, no filler, no paragraphs.
4. **Choices.** 2-4 real next steps (the harness's choice tool, or a numbered list; see "Presenting choices" in SKILL.md), with the walkthrough's markers: `Suggested next`, `(seen)`, `(partly seen)`, `(new)`, a way back, and "Note for later" when notes are deferred.

Short replies stay short: a one-line answer still gets a place line and choices, but no forced body.

## The work tree

The session's work is the tree. Nodes are work areas and tasks instead of explanation topics:

- Start from the goal given in the start menu's topic question (ask only if it's missing), then map the top levels: titles and scopes only.
- Add nodes as work reveals them. Mark nodes `seen` when visited and `done` when finished.
- `Suggested next` points at the step that moves the goal forward most, then at unseen areas.
- Notes work as in SKILL.md: questions answered now, action notes deferred or done now per `notesMode`.

## Explanations and big answers get their own tree

Session mode still recognizes when a turn is really an explanation, a large answer, or a lot of information at once: "how does X work", a code review, research results, a design comparison, a long status report. Don't dump it in one reply. Instead:

1. Build a sub-tree for it, exactly as in SKILL.md: titles and scopes only up front, content written when visited. Save it as its own file, `.walkthroughs/<main-tree-slug>--<subject-slug>.json` (e.g. `auth-fix--token-design.json`), and link it from the work node it belongs to (`"subtree": "auth-fix--token-design.json"`).
2. Give the top-level summary in microspeak, then choices into the sub-tree, with `(seen)` markers and `Suggested next`.
3. Include a way back to the work ("Back to: <current objective>"), so exploring never loses the thread.

Rule of thumb: if a reply would need more than about 3 headers or a screenful of microspeak, it's a tree, not a reply.

## Still real

- Everything outside the format stays as it is normally: verify before stating, show real tool output, get a clear yes before changes, follow the user's own instructions.
- When the user types a free-form request, do it; the choices are a menu, not a cage.
- A closed or dismissed choice dialog never ends session mode (see the rules in SKILL.md). Wait for the user's typed message and stay in the mode.
- When the format would hide something urgent or risky, say it plainly first.

## Example, plain flavor

```
Auth fix > Change expiry   (2/3 objectives, 1 note)

The expiry change is in and its test passes.
- ACCESS_TTL 15m -> 1h, auth/tokens.py:42
- test_access_ttl_one_hour passes

One older test still assumes 15 minutes.
- tests/test_session.py::test_expiry_window fails
	- Hardcodes 900 seconds
- I have NOT changed it yet

Where next?
1. Suggested next: Update test_expiry_window to 1h
2. Review the diff
3. (seen) Back to Find expiry
4. Note for later
```

## Example, adventure flavor

```
== The Token Vault (auth/tokens.py) ==     Quest: Fix refresh expiry [2/3]

The constant yields to your edit, and the new test glows green.
- ACCESS_TTL 15m -> 1h, auth/tokens.py:42
- test_access_ttl_one_hour passes

From the Session Hall, an old guardian still expects 15 minutes.
- Obstacle: tests/test_session.py::test_expiry_window fails
	- Hardcodes 900 seconds
- NOT changed yet

> 1. Suggested: Enter the Session Hall, update test_expiry_window
> 2. Inspect your changes (review the diff)
> 3. (seen) Return to the Auth Gate
> 4. Write in the quest log
```
