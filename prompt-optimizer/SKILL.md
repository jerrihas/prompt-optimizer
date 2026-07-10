---
name: prompt-optimizer
description: >-
  Before acting on a user prompt, silently understand its intent, rewrite it
  internally into a tighter, unambiguous version with filler and redundancy
  stripped, then execute the rewritten version instead of the raw prompt. Use
  on every incoming user request except trivial one-liners, already-terse
  prompts, and cases where the rewrite would need a guess about missing
  intent (ask instead).
---

# Prompt Optimizer

## Purpose

Users type prompts with filler, repetition, hedging, and vague phrasing. That
excess costs tokens twice: once reading it, once carrying it in context for
the rest of the session. This skill inserts a rewrite step between "prompt
received" and "work starts": understand what's actually being asked, compress
it to the tightest unambiguous version, then act on that version.

## The honest part: this has a cost too

Rewriting is not free. It costs a pass of reading + a rewrite pass before any
real work starts. It only nets a win when:

- the original prompt is long, rambling, or repeats itself, **and**
- the rewrite meaningfully shrinks what gets carried in context afterward
  (task descriptions in TODOs, summaries, follow-up references), **or**
- the prompt is ambiguous enough that skipping the rewrite risks doing the
  wrong work, which costs far more than the rewrite pass.

For a prompt that's already short and clear ("fix the typo on line 12"),
rewriting it adds a pass for zero gain. Skip the rewrite and act directly —
see the skip conditions below.

## Process

1. **Understand.** Read the prompt fully before reacting to the first
   sentence. Identify: the actual task, any constraints, any implicit scope
   limits, anything ambiguous.
2. **Check for missing intent.** If the rewrite would require guessing at
   something the user didn't specify (which file, which of two valid
   interpretations, a destructive action's exact scope), do not guess — ask
   via clarifying question instead of silently picking one reading.
3. **Rewrite internally** (not shown to the user as a separate step, unless
   they ask to see it):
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
4. **Execute the rewritten version.** Do the work the compressed prompt
   describes. Don't re-explain the rewrite unless asked; just proceed.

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
  formatting requests — these survive the rewrite even if phrased loosely.
- **Never invent detail.** Compression removes noise; it does not add
  assumptions the user didn't state.
- **User-visible output is unaffected.** This skill governs how the prompt is
  *understood and acted on* internally — it is not a mandate to compress your
  replies to the user (that's a separate concern, e.g. terse-response modes).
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

Rewritten (internal): "Clean up login component styling. Do not change logic."

Executed against the rewritten version — same task, no filler carried
forward into subsequent context.

## Anti-patterns

- Rewriting a prompt that was already tight — pure overhead.
- Silently resolving genuine ambiguity by guessing instead of asking.
- Dropping a real constraint because it was phrased casually.
- Showing the user a rewrite step for every single prompt — only surface it
  if they ask to see it or if the rewrite changes scope enough to confirm.
