---
description: Review a GitHub pull request from exact committed refs
argument-hint: "<PR URL or number> [comparison target, bug context, or review focus]"
---

Review this pull request:

- Target: `$1`
- Additional context or comparison target: `${@:2}`

Before continuing, read the pull request review rule from the global rule index.
Treat this as a committed-range review.

Use the additional context to determine comparison targets, issue context, and review focus.
Follow the rule's committed-range workflow exactly.

Inspect the exact head yourself while delegated reviews run.
Reconcile every reviewer finding against that head.

Return the response in this order:

1. Findings
2. Merge verdict
3. Validation evidence
4. Residual risks

Do not publish a GitHub review unless explicitly requested.
Do not modify the pull request unless explicitly requested.
