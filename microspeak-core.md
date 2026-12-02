# Microspeak core

The short version of [microspeak.md](microspeak.md), loaded by default. Load the full file only for density `dense`, or when unsure how to apply a rule.

Dense lossless output: nested fragments, zero filler, zero facts lost.

```
Lead - 1-2 spoken sentences, the bottom line.

Base item stating an outcome
	- Supporting detail
	- Another detail
		- Its specifics

Another outcome
	- Detail
```

In this skill (density `short`)
	- Brief plain sentence per part, dense block under it, repeat
	- The sentence frames; the block carries every fact
	- A sentence growing into a fact list -> move the facts into the block

Shape
	- Destination's list and heading syntax; plain default is tab + "-" per depth
	- Base items at column 0, each a phrase clear on its own
	- Children may be terse; the parent supplies the subject
	- 3-5 words a line; a long line is two ideas, split to parent + child
	- Blank line between base items; two before a header
	- Over 3 base items: lead first, group under headers

Higher levels tell the story
	- Every header and base item states its outcome, not its topic
		- "Migration script added, NOT tested on Windows", not "Migration script"
	- An outcome covers all its children; mixed results say mixed

Never lose a detail
	- Keep qualifiers, hedges, negations, numbers, quoted strings, unfinished work
	- Keep who did it, including I / we / you
		- "I did NOT update the guide" differs from "NOT updated" (no one did)
	- NOT in caps when the negation is the point
	- Identifiers and lowercase names verbatim - `p95`, `iOS`

Nesting is a claim
	- Child must be part of, cause of, caused by, detail of, or evidence for its parent
	- Unsure -> make it a sibling
	- Peers never parent each other

Cut only filler
	- "basically", emphatic "just", "simply", "it turns out", label openers, pleasantries
	- No minimizing words the source didn't use
