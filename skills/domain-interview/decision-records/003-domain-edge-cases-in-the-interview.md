# DR 003: Domain edge cases are settled in the interview

**Status:** Accepted · **Date:** 2026-11-30

## Context

The interview did not mention edge cases. Whether "empty", "on the limit" or "duplicate" came up
depended on the model. What it missed surfaced during implementation as a test without a link to
the problem space: behaviour no domain expert had agreed to.

## Decision

Edge cases are part of the frontier of `domain-interview`. Before a rule or scenario counts as
visited, its domain edge cases are gone through (empty, minimum/maximum, exactly on a limit,
duplicate, order, changed prerequisite). One the glossary, the answers or the ground settle
unambiguously is handed to the writers without a question and becomes a scenario or an example
row; an ambiguous one becomes a question with a recommendation. Technical edge cases (null
checks, type bounds) stay out; the implementation adds them without a marker.

## Considered alternatives

- **Edge cases only in the implementation, as extra tests with a marker:** the behaviour never
  reaches the FR and is not agreed. Rejected.
- **A new section in `domain-grilling`:** that skill is generic (how to ask); what the interview
  is about belongs to `domain-interview`. Rejected.
- **Asking every edge case:** floods the rounds with questions the answers already settle.
  Rejected.
