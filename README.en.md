# YD Thinking

**A decision skill that refuses to answer.** An agent skill for hard questions — Chinese-first.

![license](https://img.shields.io/badge/license-CC%20BY%204.0%20%2B%20MIT-blue.svg)
![format](https://img.shields.io/badge/format-agent%20skill-6f42c1.svg)

> Chasing is direction. Pressing is force. A judgement must be falsifiable.

Ask an LLM *"should I quit and go indie?"* and you get a paragraph that sounds right and decides nothing.

This skill does one thing: it forces a real problem into a **judgement you can execute, verify and re-open**. It aims at the safest defensible answer, not the optimal one — and when the missing fact would change the conclusion, it refuses and asks at most two questions instead of inventing a complete wrong answer.

## How it differs from a "mental models" collection

| | Mental models collection | This skill |
|---|---|---|
| Choosing a method | Here are 12 models, pick one | Answer 4 yes/no axes; exactly one path is routed, picking is not allowed |
| Output | A paragraph you forget | `answer` (≤200 chars, conclusion first) + `payload` (YAML contract you can resume from and validate) |
| Knowing it is wrong | You don't | Seven gates that must submit evidence, `kill_criteria` that pre-commit your change of mind, `reentry` that schedules the re-check |
| Testability | None | 17 routing cases + 5 payload contract checks, no LLM needed, run on every push |

## What it looks like in 30 seconds

Input: *"I've been posting on my video channel for 8 months and it's still not growing."*

The generic answer is "post more, ride trends, improve your thumbnails". This skill answers:

```
Verdict: the problem isn't volume — there is no "I want to find you again" landing point.
Fix the landing point, don't add frequency.
First step: today, list your 3 highest-completion videos and write down who each was for.
Change of mind if: 10 consecutive posts are written for specific people and completion stays under 25%.
```

The difference isn't the verdict. It's that the verdict has been traced to a root, weighted, and shipped with a condition that can overturn it.

## Install

```bash
git clone https://github.com/nvndfvx/yd-thinking.git ~/.claude/skills/yd-thinking
```

Windows PowerShell:

```powershell
git clone https://github.com/nvndfvx/yd-thinking.git "$env:USERPROFILE\.claude\skills\yd-thinking"
```

Any other agent runtime: drop the folder into its skills directory, or paste `SKILL.md` in as a system prompt — the six axioms, the four-axis router and the seven gates are all inlined, so the single file is self-sufficient.

## Structure

```
SKILL.md                    entry: axioms + 4-axis routing + load budget + 7 gates
kernel/principles.md        long-form axioms with falsifiability requirements
router/axes.yaml            routing table, machine readable
orchestrator/state-machine.md
compiler/schema.yaml        output contract (single source of truth)
templates/output.md         output template (derived from the schema)
guardrails/checklist.yaml   testable definition of the seven gates
operators/verbs|flows|lenses|loop
examples/                   6 complete cross-domain examples (one is a refusal)
evals/                      cases.jsonl + run.py + CI, no LLM required
```

## Test it

```bash
pip install -r evals/requirements.txt
python evals/run.py
```

Two checks run in CI on every push:

1. **Routing consistency** — 17 cases are re-derived from the four axes and compared with expectations, so the rule table cannot drift from the implementation.
2. **Contract validation** — every `payload` in `examples/` is validated against `compiler/schema.yaml`, including falsifiability rules (top weight must be ≥ 2× the lowest; `kill_criteria` may not contain unobservable wording).

## Limits

- The skill body is written in Chinese. An English `SKILL.md` is the top of the roadmap and a welcome PR — `README.en.md` is the entry point for English readers, not the skill itself.
- `evals/` checks **structure**, not judgement quality. It cannot tell whether the root cause was traced correctly — only `examples/` and human review can.
- It does not replace professional judgement in medicine, law or specific investment decisions.

## License

Docs and skill content: **CC BY 4.0**. Code: **MIT**. Attribution and a link back are required — see [LICENSE](LICENSE).

中文说明：[README.md](README.md)
