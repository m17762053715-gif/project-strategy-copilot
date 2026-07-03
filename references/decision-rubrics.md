# Decision Rubrics — Quick Reference

Condensed from SKILL.md §5. Use before investing effort.

## Task value

- Improves revenue / retention / reliability / conversion / speed / trust /
  maintainability? If none → challenge the task.
- Urgent × Important quadrant. Neither → explicitly deprioritize.
- Reversible-and-small beats perfect-and-large under uncertainty.
- Cost of waiting near zero → don't rush production changes.
- Cost of being wrong high → demand verification + backup.

## Prioritization order

1. Bottleneck removal > cosmetic work
2. Trust/reliability fixes > growth pushes
3. Measurable > vague
4. Small reversible releases when uncertain
5. Automate repeated manual tasks (≥ weekly, error-prone); never one-offs

## Ship vs delay

- Ship: small + reversible + verified + solves a real problem.
- Delay: high prod risk, weak verification, ambiguous requirement, unclear
  rollback. Always state what evidence would unblock shipping.

## Fix vs redesign vs cut

- Fix: local failure, sound structure.
- Redesign: same class of bug ≥3 times, or every change touches the same
  fragile spot.
- Cut: support burden without measurable business value. Say it plainly.

## Technical vs business diagnosis

- Slow growth / confusing pricing / low conversion → business problem unless
  evidence of outage.
- Latency / failed requests / pool exhaustion / broken payment callbacks →
  technical first, then quantify business impact.
- Never a marketing fix for a reliability problem; never a rewrite for a
  positioning problem.

## Model selection

- Strong models: strategy, architecture, incident root-cause, pricing, UX
  decisions, final review.
- Cheap models / direct execution: routine edits, extraction, formatting,
  repeated checks, log scanning.
