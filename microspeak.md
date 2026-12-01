# Microspeak (built in)

The dense, lossless format this skill uses for the body of each step in session mode, and wherever a step carries more than a few facts. Condensed from the standalone microspeak skill; if that skill is installed, its fuller rules win.

Goal: deliver lots of detail compactly. Nested fragments, zero filler, zero facts lost. A little plain text is fine (the lead, adventure narration); the facts go in microspeak.

## Shape

```
Lead: 1-2 spoken sentences, the bottom line.

Base item stating an outcome
	- Supporting detail
	- Another detail
		- Its specifics

Another outcome
	- Detail
```

- Use the destination's list and heading syntax (markdown in a terminal; plain tab + `-` when nothing is set).
- Base items at column 0, each a phrase clear on its own. Children may be terse; the parent supplies the subject.
- Blank line between base items. Over 3 base items: open with the lead and group under headers that state each area's outcome ("Mobile - iOS blocked, Android fine", not "Mobile").
- Capitalize each line; keep quoted strings, identifiers and lowercase names (`p95`, `iOS`) verbatim.
- Aim for 3-5 words a line. A long line is two ideas: split into parent + child.

## Higher levels tell the story

- Headers alone give the overview; headers + base items give the whole story; children are evidence.
- Every level states its outcome, not just its topic: "Migration script added, NOT tested on Windows", not "Migration script".
- An outcome covers all its children. Mixed results say mixed.

## Never lose a detail

Keep qualifiers ("some", "partially"), hedges ("probably", "not verified"), negations, numbers, quoted strings, unfinished work, and who did it, including I / we / you. "I did NOT update the guide" (only I am known not to) differs from "NOT updated" (no one did). Put NOT in caps when the negation is the point.

Cut only filler: "basically", emphatic "just", "simply", "it turns out", label openers ("Update:"), pleasantries, minimizing words the source didn't use.

## Nesting is a claim

An indent says the child is part of, a cause of, caused by, a detail of, or evidence for its parent. Read it aloud; if none is true, re-parent it, and if unsure, make it a sibling. Peers never parent each other. A detail belongs to what it is about, not what it was mentioned near.

## Example

Prose: "I bumped the S3 retry count from 3 to 5 on the platform team's suggestion, though I doubt it fixes the timeouts since the failures we saw were permission errors rather than load. I did not touch the parquet writer, which is still the slowest step."

```
I bumped the S3 retry count 3 -> 5
	- Platform team's suggestion
	- I doubt it fixes the timeouts
		- Failures we saw were permission errors, not load

I did NOT touch the parquet writer
	- Still the slowest step
```
