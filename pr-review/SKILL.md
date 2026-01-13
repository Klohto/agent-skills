---
name: pr-review
description: Reviews pull requests thoroughly for bugs, architectural issues, and correctness. Use when asked to review a PR, analyze a diff, or audit code changes.
---

# PR Review Skill

Systematic, thorough pull request review process using parallel analysis and expert validation.

## Phase 1: Gather Context

1. **Fetch PR metadata and diff**
   ```bash
   gh pr view <PR_NUMBER> --json title,body,files,additions,deletions,changedFiles
   gh pr diff <PR_NUMBER>
   gh pr view <PR_NUMBER> --json headRefName -q .headRefName
   ```

2. **Read ALL changed files from PR branch** (not local files which may differ)
   ```bash
   git show origin/<branch-name>:<file-path>
   ```
   
   **Important:** Read every file in the diff, not just the "main" ones. Config files, type definitions, and peripheral changes often contain issues.

3. **Read related files** not in the diff but potentially affected (imports, callers, tests)

## Phase 2: Note Concerns as You Go

As you read through changes, **write observations directly in your response** for anything needing deeper investigation:

> "I notice this uses a union type with Temporal - need to verify serialization works correctly."
> "This changes the URL format - need to check downstream consumers."

This creates a visible trail of concerns to address in Phase 3, preventing lost context in large diffs.

### Red Flags

- **Config file changes** (eslint, tsconfig, vite, package.json, etc.) - Check `.github/workflows` and other dependents that may be affected.
- **New patterns** - Before reviewing new code, Grep for how similar things are done elsewhere. Review new code against existing conventions.

## Phase 3: Parallel Deep Analysis

**Offload complex analysis to Task subagents** to:
- Avoid polluting main context with verbose investigation
- Run multiple analyses in parallel
- Get focused answers to specific questions

### When to Use Task Subagents

| Situation | Spawn a Task |
|-----------|--------------|
| Tracing import chains across many files | ✅ |
| Checking serialization compatibility | ✅ |
| Comparing test fixtures with assertions | ✅ |
| Verifying consistency across codebase | ✅ |
| Simple file reading | ❌ Use Read directly |
| Quick grep search | ❌ Use Grep directly |

### Task Prompt Template
```
Analyze [specific concern] in PR branch `origin/<branch>`.

Check:
1. [Specific question 1]
2. [Specific question 2]

Files to examine:
- path/to/file1.py
- path/to/file2.py

Report [what you need back].
```

## Phase 4: Expert Validation

### Oracle - For Complex Logic

**Two-pass approach:**

1. **Broad sweep first** - Ask Oracle to review the overall changes for issues you might not think to check:
   ```
   Review the changes in this PR for bugs, edge cases, and architectural issues.
   Files: [list all significant changed files]
   ```

2. **Focused follow-ups** - Then ask about specific concerns you noted in Phase 2:
   ```
   Check if [specific concern] is handled correctly.
   Files: [relevant files]
   ```

The broad sweep catches things you wouldn't know to ask about. Focused calls validate your hunches.

### Librarian - For External APIs
Use when the PR:
- Uses external library APIs
- Integrates with third-party services
- References documentation you don't have

```
How does [library] [function] work?
What types does it accept/return?
What are the edge cases?
```

## Phase 5: Compile Review

**Triage each finding before including:**

| Claim Type | Required Verification |
|------------|----------------------|
| "X is missing" | Grep for X, confirm absent |
| "X is wrong/buggy" | Oracle or trace the logic yourself |
| "X is inconsistent" | Grep for similar patterns, confirm difference |
| "X should be Y" | Librarian or docs to confirm Y is correct |

No unverified claims in the final review. If you can't verify it, don't include it.

Organize findings by severity:

| Priority | Category | Criteria |
|----------|----------|----------|
| 🔴 P0 | Critical | Runtime failures, data loss, security |
| 🟡 P1 | Medium | Semantic changes, inconsistencies, tech debt |
| 🟢 P2 | Minor | Style, naming, documentation |

### Output Format

```markdown
# PR #<NUMBER> Review: `<title>`

## Summary
Brief description of what the PR does.

## 🔴 Critical Issues
[Issues that will cause runtime failures]

## 🟡 Medium Issues
[Semantic changes, inconsistencies]

## 🟢 Minor Issues / Suggestions
[Style, improvements]

## ✅ What's Good
[Acknowledge well-implemented parts]

## Action Items Summary
| Priority | Issue | Action |
|----------|-------|--------|
| 🔴 P0 | Issue name | Required fix |
| 🟡 P1 | Issue name | Recommended change |
```

## Key Principles

1. **Read from PR branch** - Always `git show origin/<branch>:<file>`, never assume local files match
2. **Note concerns inline** - Write observations in your response as you review
3. **Offload liberally** - When in doubt, spawn a Task subagent
4. **Verify external APIs** - Use Librarian for any library usage you're unsure about
5. **Ask Oracle for complexity** - Complex logic deserves expert review
6. **Parallel when independent** - Run multiple Task subagents simultaneously for unrelated concerns
7. **Acknowledge the good** - A balanced review builds trust
