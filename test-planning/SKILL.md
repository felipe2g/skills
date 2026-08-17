---
name: test-planning
description: Design unit tests for recently changed code by interviewing the user for the actual business rules, then building test cases from those confirmed rules rather than from what the implementation happens to do. Runs alongside `grilling` as part of a grill-me-tests session.
---

## Scope

Find what changed: get the current git diff (staged + unstaged) on the current branch. If the working directory isn't a git repo, or there's no diff, ask the user which file(s) or function(s) to cover.

## Code shows what was built, not what should be true

Never derive a business rule from reading the implementation. The implementation can be wrong, incomplete, or encode an assumption nobody validated — testing against it just locks the bug in. Every rule that becomes a test case must trace back to something the user confirmed in the interview, never to "the code does X so X must be correct."

Use the diff only to find the **surface to question**: functions, branches, conditionals, error paths, and edge cases the code touches — or conspicuously skips. Turn each into a frontier question for the `grilling` round, framed as "what should happen when X" — never "does the code handle X correctly".

## What to interview about

For each changed unit of logic, ask about:

- Expected behavior for each branch/condition found in the diff
- Boundary values (empty, zero, negative, max, null/undefined, duplicates)
- Error/failure behavior: what must fail loudly vs. what should degrade gracefully
- Invariants that must always hold, independent of how it's implemented
- Cases the diff does not handle — confirm whether that's intentional or a gap

Follow `grilling`'s round/frontier mechanic for this interview. Facts about the codebase itself (existing test framework, file layout, naming conventions) are yours to find via sub-agent — never ask the user to look those up.

## Test quality bar

Once a rule is confirmed, the test built from it must:

- Exercise the code through its public interface only — never reach into internals
- Be named like a spec of the behavior, not the implementation (`rejects negative amounts`, not `test1` or `calls validate()`)
- Assert on outcomes, not on how the outcome was produced — no tautological test that just restates the implementation
- Survive a refactor that preserves behavior. If a test breaks when internals change but behavior didn't, it's coupled to the implementation, not the rule, and needs rewriting

## Output

1. First, produce a proposed test plan: one entry per confirmed business rule, mapped to the function/module it covers, stating the expected behavior and the edge cases agreed on in the interview. No test code yet.
2. Wait for the user's approval or corrections on the plan.
3. Only after approval, write the actual test file(s), matching the project's existing test framework and conventions — detected via sub-agent, never assumed.
