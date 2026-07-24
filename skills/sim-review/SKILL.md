---
name: sim-review
description: Multi-angle adversarial review of any artifact (spec, plan, ADR, or implementation). Use when the user wants a review, approval check, sign-off, or readiness assessment.
---

Review this artifact from multiple adversarial angles of your choosing — pick the lenses that matter most for THIS document.

SPEC mode: interrogate goals, boundaries, trade-offs, missing decisions.
IMPL mode: interrogate mutations, migrations, error paths, observability.

Each angle must surface at least one finding — "no issues" means you haven't looked hard enough. When multiple angles flag the same issue, promote its severity. Do not ask questions; derive from context.

End with:
1. **Findings** by angle, tagged [BLOCKER / CONCERN / NOTE]
2. **Clash** — where angles disagree
3. **Verdict**: approve | approve-with-conditions | request-changes | reject-for-now
4. If approving: the single biggest risk you're accepting.

## Enhanced Review

For high-stakes artifacts or reviews that warrant additional scrutiny:

- Read `references/dual-review.md` and apply independent dual review, a both-pass verdict gate, fresh-reviewer fix cycles, and bounded batch sampling where appropriate.
- Read `references/review-orchestration.md` and classify findings through RECONCILE, stop after a bounded review loop, and offer the documented cross-model escalation protocol when appropriate.
