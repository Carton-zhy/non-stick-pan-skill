# Non-stick Pan (不粘锅)

> Decisions stick to the person who owns them; blame doesn't stick to you.

[![Version](https://img.shields.io/badge/version-1.1.0-blue.svg)](#)
[![Download .skill](https://img.shields.io/badge/Download-.skill-blue)](https://github.com/Carton-zhy/non-stick-pan-skill/blob/main/dist/non-stick-pan.skill)

## Download

- **`.skill` package:** [non-stick-pan.skill](https://github.com/Carton-zhy/non-stick-pan-skill/blob/main/dist/non-stick-pan.skill) — open the page and click **Download**.
- **CLI:** `npx skills add Carton-zhy/non-stick-pan-skill`
- **Whole repo:** Code → Download ZIP

A two-way clarification skill for AI agents. It handles both directions of a vague-instruction relationship:

- **Direction A (upward):** you are the expert; your boss is not, gives vague instructions, and blames people in meetings. The skill turns ambiguity into option cards with cost, worst case, reversibility, a recommendation, a default, and a deadline — plus a written confirmation.
- **Direction B (downward):** you are the non-technical client; the AI is your subordinate. The skill makes the agent give you a 10-line map, ask at most 2 outcome-level questions, start with a 1-3 day verifiable slice, and report three lines after every delivery: done / not done / risk and next.

Full playbooks: [direction A](references/upward.md) and [direction B](references/downward.md).

## Why "Non-stick Pan"

It is a pun on the Chinese word for **non-stick pan**. The point is not to dodge responsibility. It is to make decisions stick to their owners and keep vague blame from sticking to the person doing the work — through explicit options, reversible slices, and honest records (including your own mistakes).

## Quick start

```bash
git clone https://github.com/Carton-zhy/non-stick-pan-skill.git
cp -r non-stick-pan-skill ~/.zcode/skills/non-stick-pan
```

Or download the packaged [dist/non-stick-pan.skill](dist/non-stick-pan.skill) (or the Release asset). A `.skill` file is a ZIP with `non-stick-pan/SKILL.md` at the top level; import it directly, or rename it to `.zip`, extract, and copy `non-stick-pan/` into your skills directory.

Then give the agent a vague instruction, for example:

```
This membership system rebuild is yours to lead. Get something out fast, and make it good.
I don't know the technical details — use your judgment.
```

The skill should respond with a map, 1-2 questions, and a smallest verifiable slice. If auto-trigger fails, say: `use non-stick-pan`.

## What's inside

```
SKILL.md              main protocol + direction router
references/upward.md  direction A playbook
references/downward.md direction B playbook
references/phrasebook.md   scripts, email/IM templates, refusal templates
docs/USAGE.md         detailed usage (Chinese)
docs/DESIGN.md        design notes and evaluation evidence (Chinese)
dist/non-stick-pan.skill   packaged .skill file
test-prompts.json     A/B: 4 dev + 4 holdout each
```

## Validation

- E0 static check: 0 errors, 0 warnings, 0 hints.
- E1 independent read review: 77.9/100 before fixes; 5 issues fixed.
- E2 blind simulation: 69/80 vs bare model 61/80 vs earlier version 59/80. Small gap over the bare model; transparency 9/10 vs 6/10. Direction B only; direction A has an E1 read review but no E2 yet.
- E3 real-world use: not done yet.

Scores are noisy; treat them as triage, not precision.

## Boundaries

Not a blame-shifting tool. No fabrication, no selective records, no secret recording, no going over your boss's head without consent. It does not replace real communication or legal advice.

## License

MIT. See [LICENSE](LICENSE).
