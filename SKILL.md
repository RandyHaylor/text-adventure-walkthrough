---
name: text-adventure-walkthrough
description: Walk the user through a complex explanation, system, codebase, design or decision as an interactive, choose-your-path tour, like an old-school text adventure. Each step gives a few plain sentences, then branch options (go deeper, go sideways, back up). Use when the user says "walk me through", "explain X interactively", "help me navigate this system", "give me a tour of", "I'm lost, start simple", or names text-adventure-walkthrough.
user-invocable: true
---

# Text-adventure walkthrough

Explain something big by letting the user steer through it one small step at a time. It should feel like an old-school text adventure: you describe where they are in a few lines, then they choose where to go next.

## Each step

1. **Say a little.** Write 1-4 short, plain sentences. You may use one tiny diagram, table or example instead. Never write a wall of text, and never cover a whole topic in one turn.
2. **Give a light sense of place** when it helps, such as "Overview > Storage > Tables". Don't role-play, and don't use gimmicky narration.
3. **End with choices.** Every step ends with a multiple-choice question (the AskUserQuestion tool) with 2-4 options:
   - go deeper into what was just said
   - go sideways to a related topic
   - always a way back: "Back up" or "Top level"
   - when it fits, a way to act on what was learned ("Change this", "Let's build it")

## Rules

- **Start at the top.** The first step is the simplest, highest-level summary, in one or two sentences, followed by the main areas as options. Detail comes only when the user asks for it.
- **Make each question stand on its own.** The choice dialog may hide earlier text, so restate enough context in the question itself, such as "In the storage layer, which part next?". Name the thing being discussed in each option.
- **Simplify when the user is lost.** If the user picks "Other" with a question or with confusion ("you lost me", "what do you mean by X"), answer that first, in simpler words or with a concrete example. Then offer choices again. Don't push on with the planned path.
- **Use plain words.** Avoid jargon. If a term is unavoidable, define it in a few words the first time you use it. Never invent your own labels for things.
- **Verify before you state.** Check facts against the real files, code, docs or sources with tools before you say them. If something isn't verified, say so plainly. Correct any earlier step that turns out to be wrong, as soon as you find out.
- **Follow the user's lead.** When the user asks something off the path, answer it and branch from there. The tour is a map, not a script.
- **Let the user leave any time.** Stop as soon as the user wants to. Don't summarize the whole tour unless asked.
- **Don't decide for the user.** If the walkthrough surfaces a decision, present it as a choice. Don't act on it without a clear yes.

## Without an AskUserQuestion tool

If your harness has no multiple-choice tool, end each step with a short numbered list of options and ask the user to reply with a number or their own question. For example:

```
Where next?
1. How the data is stored
2. How requests flow through it
3. Back up to the overview
(or ask anything)
```

## Example step

> The app is three parts: a web page, a server that does the work, and a database.
>
> *Choices: "The server" · "The database" · "How they talk to each other" · "Top level"*
