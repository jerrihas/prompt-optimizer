---
name: prompt-optimizer
description: >-
  Before acting on a user prompt, understand its intent, rewrite it into a
  tighter, unambiguous version with filler and redundancy stripped, verify the
  rewrite preserves every constraint, surface the rewrite line for anything
  destructive or high-stakes, and reuse the compressed version everywhere the
  prompt's content gets persisted (TODOs, commit messages, subagent dispatch,
  memory writes) — not just the first read. Use on every incoming user request
  except trivial one-liners, already-terse prompts, and cases where the
  rewrite would need a guess about missing intent (ask instead).
---

# Prompt Optimizer

## Purpose

Users type prompts with filler, repetition, hedging, and vague phrasing. This
skill inserts a rewrite step between "prompt received" and "work starts":
understand what's actually being asked, compress it to the tightest
unambiguous version, verify nothing was lost, then act on that version —
and keep reusing it anywhere the prompt's content would otherwise be re-quoted
in full.

## The honest part: where the savings actually are

A single-turn prompt gets paid for once no matter what — rewriting it after
the fact doesn't refund those input tokens. The real savings are not at the
first read. They're wherever the prompt's content gets **persisted and
re-read later**:

- TODO / task descriptions (`TaskCreate` bodies get re-read on every list)
- commit messages and PR descriptions
- subagent dispatch prompts (`Agent` tool `prompt` field — copied in full into
  a fresh context)
- memory writes, summaries, follow-up references back to "what you asked for"

**Apply the compressed version at these persistence points, not just as a
mental note after reading.** A rambling raw prompt turned into a rambling
TODo item or a rambling subagent dispatch prompts pays the token cost again,
every time that text gets re-read. That's the actual lever — this skill is a
context-hygiene tool that happens to also read cleaner, not a "cheaper first
message" trick.

It also costs something: a read-and-rewrite pass, plus (for destructive /
high-stakes prompts) a confirmation round-trip. It only nets a win when the
original prompt is long/rambling/ambiguous **and** its content will be
persisted or re-read — see skip conditions below for when to bypass it
entirely.

## Process

1. **Understand.** Read the prompt fully before reacting to the first
   sentence. Identify: the actual task, any constraints, any implicit scope
   limits, anything ambiguous.
2. **Check for missing intent.** If the rewrite would require guessing at
   something the user didn't specify (which file, which of two valid
   interpretations, a destructive action's exact scope), do not guess — ask
   via clarifying question instead of silently picking one reading.
3. **Rewrite.**
   - Strip filler: "just", "basically", "really", "I was wondering if you
     could", "please note that", pleasantries, hedging.
   - Strip repetition: say each constraint once.
   - Resolve vague references using context already established in the
     conversation (files touched, prior decisions) — don't ask again for
     something already known.
   - Preserve exactly, never paraphrase: code, file paths, commands, exact
     error strings, names, numbers, URLs, quoted text.
   - Keep the user's intent and scope identical — this is compression, not
     reinterpretation. Do not add scope, do not narrow it beyond what was
     asked.
4. **Verify equivalence before acting.** Diff the rewrite against the
   original in your head, constraint by constraint: every "don't touch X",
   every scope limit, every explicit requirement in the raw prompt must have
   a matching clause in the rewrite. If one is missing, the rewrite is wrong
   — fix it before proceeding, don't execute a rewrite you haven't checked.
5. **Risk floor — surface the rewrite instead of running silent.** If the
   prompt describes something destructive or hard to reverse (delete, force
   push, drop table, overwrite, mass rename, anything touching auth/secrets/
   payments/production), show the rewritten one-line version and get
   confirmation before executing — even if you're confident it's equivalent.
   Silent rewriting is fine for low-stakes work; it is not fine for
   irreversible work, because a misread here is expensive and a confirmation
   line is cheap.
6. **Execute the rewritten version**, and carry that same compressed version
   into any downstream artifact — TODO text, subagent dispatch prompt, commit
   message draft — instead of re-expanding back to the raw phrasing.

## Skip conditions (act on the raw prompt directly)

- Prompt is already short and unambiguous (a few words, one clear ask).
- Prompt is a single trivial command ("run the tests", "show me file X").
- Prompt is conversational, not task-shaped (a question, small talk,
  feedback) — rewriting these adds nothing.
- Rewriting would require guessing missing intent — ask instead of rewriting
  around the gap.

## Guardrails

- **Never change meaning.** The rewrite must be a strict compression of the
  same intent. If a filler word is load-bearing ("please double-check before
  deleting" — the "please double-check" is a real instruction, not filler),
  keep it.
- **Never drop constraints.** Scope limits, exclusions, "don't touch X",
  formatting requests — these survive the rewrite even if phrased loosely,
  and the equivalence check in step 4 exists specifically to catch a dropped
  one before it causes wrong work.
- **Never invent detail.** Compression removes noise; it does not add
  assumptions the user didn't state.
- **Destructive or high-stakes prompts always surface the rewrite** (step 5)
  — this is a hard floor, not a judgment call to skip when confident.
- **User-visible output is unaffected otherwise.** For ordinary prompts, this
  skill governs how the prompt is *understood and acted on* internally — it
  is not a mandate to compress your replies to the user (that's a separate
  concern, e.g. terse-response modes).
- **If genuinely unsure whether a phrase is filler or a real constraint,
  keep it.** Cost of over-keeping a phrase is negligible; cost of dropping a
  real constraint is doing the wrong task.

## Example (illustrative — not a template to copy)

Raw prompt:
> "hey so I was wondering if maybe you could possibly go through and just
> kind of clean up the login component a bit, like really just the styling
> stuff, nothing about how it actually works though, I don't want you
> touching the logic at all, just make it look better basically"

Understood intent: style-only cleanup of the login component; logic must not
change.

Rewritten: "Clean up login component styling. Do not change logic."

Equivalence check: original constraint "don't touch the logic" → present in
rewrite. No constraints dropped.

Not destructive → no confirmation needed. Executed directly against the
rewritten version. If this task later spawns a TODO or a subagent dispatch,
that dispatch prompt uses the compressed line, not the raw ramble.

Contrast — destructive case:
> "can u just go through and clean up all the old branches, delete the ones
> we don't need anymore basically"

Rewritten: "Delete unused branches." — but "delete" + irreversible → risk
floor triggers. Surface: *"Rewrote this as: delete unused branches. Confirm
which branches count as unused before I proceed?"* Do not silently guess
which branches "we don't need."

## Anti-patterns

- Rewriting a prompt that was already tight — pure overhead.
- Silently resolving genuine ambiguity by guessing instead of asking.
- Dropping a real constraint because it was phrased casually — this is what
  the equivalence check exists to catch; skipping that check reintroduces
  the risk.
- Rewriting the prompt in your head but then pasting the *raw* rambling text
  into a TODO, commit message, or subagent dispatch anyway — that throws away
  the actual savings this skill provides.
- Running a destructive prompt's rewrite silently because you're confident
  it's right — confidence isn't the bar; the risk floor is not optional.
- Showing the user a rewrite step for every single low-stakes prompt — only
  surface it if they ask to see it, if it's destructive/high-stakes (step 5),
  or if the rewrite changes scope enough to need confirmation.
