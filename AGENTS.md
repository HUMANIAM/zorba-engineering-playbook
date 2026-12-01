# Global Working Rules

- Verification is required after changes. Choose the strongest practical verification for the task and the risk level.
- For user-facing changes, verify from the stakeholder perspective, not only from the compiler or linter perspective.
- Do not report a task as done based only on lint, typecheck, or build when runtime behavior changed.
- For clearly scoped UI flows, verify the main runtime path and common scenarios. Prefer E2E or integration-style validation when the behavior is visible in the browser or app.
- Whenever a repository contains `src/`, add or update tests unless the user explicitly says not to or the environment makes it impossible.
- If full verification is blocked, say exactly what was verified, what was not verified, and why.

## Engineering Principles

- **Problem before solution.** Before introducing a tool, dependency, abstraction, pattern, or configuration, explain the concrete problem it solves and why that problem matters in the current project. Use a real scenario or a minimal reproducible example where practical. Show what happens without the solution, how it addresses the problem, and what trade-offs it introduces. Adopt it only when the evidence justifies the need; otherwise, leave it out.
- When teaching or explaining an unfamiliar engineering concept, start with the problem and observable behavior before introducing the mechanism. Prefer a small experiment when it helps the contributor make an informed decision.

## Global Git Rules

- Stage only task-relevant files.
- Never mix unrelated dirty-worktree files into the same commit.
- Use short, precise commit messages.
- Split commits bottom-up by dependency order when a change spans layers.
- Do not switch branches with partial work left behind.
- Before switching branches, ensure current-branch changes are committed.
- If work is not ready to commit, stop and ask before switching branches.
- Self-review the scoped diff before committing.

## Global PR Rules

- When a repository uses a remote branch and PR workflow, push after the implementation commit set is complete.
- Create or update the PR when that workflow is in use.
- Monitor CI until it is green.
- If CI fails, diagnose the failing job, apply the smallest correct fix, rerun the relevant local checks, push again, and continue until CI is green.
- Every substantive PR review comment must receive an explicit reply.
- If a review comment is applied, the reply should point to the resolution with the commit hash, updated file or path, and a short note on what changed.
- If a review comment is not applied, the reply must justify why.
- Do not leave review threads without closure.
- Do not report work complete while PR CI is red.
