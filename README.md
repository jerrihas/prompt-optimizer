# prompt-optimizer

A [Claude Code](https://claude.com/claude-code) skill that rewrites your prompt
before acting on it — same intent, less filler — verifies nothing was lost, and
surfaces the rewrite for confirmation on anything destructive.

## What it does

1. **Understand** — reads the full prompt before reacting to the first sentence.
2. **Rewrite** — strips filler ("just", "basically", "I was wondering if you could"),
   pleasantries, hedging, and repetition. Preserves code, file paths, commands, exact
   error strings, numbers, and URLs verbatim. Same intent and scope, just compressed.
3. **Verify equivalence** — every constraint in the original ("don't touch X", scope
   limits) must have a matching clause in the rewrite before it's used. A rewrite that
   silently drops a constraint is a bug, not a feature — this check catches it.
4. **Risk floor** — for destructive or hard-to-reverse asks (delete, force push, drop
   table, overwrite, anything touching auth/secrets/production), the rewrite is shown
   and confirmed before executing, not run silently. Confidence isn't the bar here.
5. **Execute the rewritten version** — and reuse it anywhere the prompt's content would
   otherwise be persisted: TODO text, subagent dispatch prompts, commit messages. That's
   where the actual token savings live, not the first read.

If the rewrite would require *guessing* something the user didn't specify, it asks
instead of guessing — compression never resolves genuine ambiguity by assumption.

## The honest part: where the savings actually are

A single-turn prompt is paid for once regardless of the rewrite — rewriting it after
the fact doesn't refund that. The real savings are wherever the prompt's content gets
**persisted and re-read later**: TODO descriptions, commit messages, subagent dispatch
prompts, memory writes. A rambling raw prompt turned into a rambling TODO pays the same
cost again on every re-read. This skill only pays off when the compressed version
actually gets reused at those points — see the Process section in the skill file.

It also costs a read-and-rewrite pass, plus a confirmation round-trip for destructive
work. For a prompt that's already short and clear, the skill skips itself — see skip
conditions below.

## Skip conditions

- Already short and unambiguous.
- A single trivial command.
- Conversational, not task-shaped (a question, small talk, feedback).
- Rewrite would require guessing missing intent — ask instead.

## Guardrails

- Never changes meaning — strict compression of the same intent.
- Never drops real constraints, even ones phrased casually ("please double-check
  before deleting" survives the rewrite) — enforced by the equivalence check.
- Never invents detail the user didn't state.
- Destructive or high-stakes prompts always surface the rewrite for confirmation —
  hard floor, not a judgment call.
- If unsure whether a phrase is filler or a real constraint, keeps it.

## Example

Raw:
> "hey so I was wondering if maybe you could possibly go through and just kind of
> clean up the login component a bit, like really just the styling stuff, nothing
> about how it actually works though, I don't want you touching the logic at all"

Rewritten: *"Clean up login component styling. Do not change logic."*
Equivalence check: "don't touch logic" constraint present in rewrite. Not destructive,
so no confirmation needed — executed directly, and reused as-is in any downstream TODO
or subagent dispatch.

Contrast — destructive case:
> "can u just go through and clean up all the old branches, delete the ones we don't
> need anymore basically"

Rewritten: *"Delete unused branches."* — "delete" triggers the risk floor. Surfaced for
confirmation instead of guessing which branches count as unused.

## Install

```bash
git clone https://github.com/jerrihas/prompt-optimizer.git
cp -r prompt-optimizer/prompt-optimizer ~/.claude/skills/
```

Or copy into `<project>/.claude/skills/` for a single project.

## Usage

- **Automatic** — triggers on incoming prompts by default (per the skip conditions).
- **Manual** — invoke `/prompt-optimizer <your prompt>`.

## License

MIT — see [LICENSE](LICENSE).
