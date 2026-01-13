---
name: pr-review
description: Reviews pull requests thoroughly for bugs, architectural issues, and correctness. Use when asked to review a PR, analyze a diff, or audit code changes.
---

# PR Review Skill

Systematic PR review using parallel subagent analysis and expert validation.

## Phase 1: Gather Context

```bash
gh pr view <PR_NUMBER> --json title,body,files,additions,deletions,changedFiles
gh pr diff <PR_NUMBER>
gh pr view <PR_NUMBER> --json headRefName -q .headRefName
```

Read changed files from PR branch: `git show origin/<branch>:<file>`

## Phase 2: Note Concerns

As you read the diff, **write observations in your response**:

> "This changes serialization logic - MUST verify with Oracle"
> "Uses external API - MUST check with Librarian"
> "Complex state machine change - MUST spawn Task for analysis"

## Phase 3: Mandatory Expert Validation

**YOU MUST USE THESE TOOLS. A review without expert validation is incomplete.**

### Oracle - REQUIRED for Logic Changes
Any non-trivial logic change REQUIRES Oracle review. Call Oracle with:
- The specific logic to verify
- The files involved
- What edge cases to check

Example:
```
oracle(
  task="Review this state machine change. Verify: 1) all-fail scenario, 2) partial-fail scenario, 3) race conditions",
  files=["src/worker.ts", "src/types.ts"],
  context="PR changes how failures are tracked..."
)
```

### Librarian - REQUIRED for External APIs
Any external library usage REQUIRES Librarian verification:
```
librarian(query="How does [library] [function] work? What are the edge cases?")
```

### Task Subagents - REQUIRED for Complex Analysis
Spawn Task subagents for:
- Import chain analysis
- Serialization compatibility checks
- Test fixture consistency
- Cross-file impact analysis

Run multiple Tasks in parallel when concerns are independent.

## Phase 4: Compile Review

```markdown
# PR #<NUMBER> Review: `<title>`

## Summary
[What the PR does]

## 🔴 Critical Issues
[Runtime failures, data loss, security - MUST be fixed]

## 🟡 Medium Issues  
[Semantic changes, inconsistencies - SHOULD be fixed]

## 🟢 Minor Issues
[Style, suggestions - COULD be fixed]

## ✅ What's Good
[Acknowledge correct implementations]

## Action Items
| Priority | Issue | Action |
|----------|-------|--------|
```

## Checklist

Before submitting your review, verify:

- [ ] Called Oracle for any logic changes
- [ ] Called Librarian for any external API usage
- [ ] Spawned Task subagents for complex cross-file analysis
- [ ] Read files from PR branch, not local
- [ ] Noted concerns inline before investigating
