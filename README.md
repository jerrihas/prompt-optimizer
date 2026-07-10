# prompt-optimizer

A [Claude Code](https://claude.com/claude-code) skill that rewrites your prompt
internally before acting on it — same intent, less filler, less token overhead
carried into the rest of the session.

## What it does

1. **Understand** — reads the full prompt before reacting to the first sentence.
2. **Rewrite internally** — strips filler ("just", "basically", "I was wondering if
   you could"), pleasantries, hedging, and repetition. Preserves code, file paths,
   commands, exact error strings, numbers, and URLs verbatim. Same intent and scope,
   just compressed.
3. **Execute the rewritten version**, not the raw one.

If the rewrite would require *guessing* something the user didn't specify, it asks
instead of guessing — compression never resolves genuine ambiguity by assumption.

## The honest part: rewriting isn't free

This skill costs an extra read-and-rewrite pass before work starts. It only pays off
when:

- the original prompt is long, rambling, or repetitive, **and** the rewrite
  meaningfully shrinks what gets carried in context afterward, **or**
- the prompt is ambiguous enough that skipping the rewrite risks doing the wrong task
  — which costs far more than the rewrite pass.

For a prompt that's already short and clear, the skill skips itself — see skip
conditions below.

## Skip conditions

- Already short and unambiguous.
- A single trivial command.
- Conversational, not task-shaped (a question, small talk, feedback).
- Rewrite would require guessing missing intent — ask instead.

## Guardrails

- Never changes meaning — strict compression of the same intent.
- Never drops real constraints, even ones phrased casually ("please double-check
  before deleting" survives the rewrite).
- Never invents detail the user didn't state.
- If unsure whether a phrase is filler or a real constraint, keeps it.

## Example

Raw:
> "hey so I was wondering if maybe you could possibly go through and just kind of
> clean up the login component a bit, like really just the styling stuff, nothing
> about how it actually works though, I don't want you touching the logic at all"

Rewritten (internal): *"Clean up login component styling. Do not change logic."*

Executed against the rewritten version.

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
