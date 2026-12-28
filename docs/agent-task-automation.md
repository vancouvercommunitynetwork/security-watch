# Agent task automation

The **Bootstrap agent task** GitHub Actions workflow creates a task issue, a feature branch, and a linked draft pull request. It is a manual scaffold for a human or coding agent; it does not start an agent or depend on Copilot-specific webhook or API access.

## For repository operators

1. Ensure the workflow is present on the repository's default branch and that repository settings allow GitHub Actions to create and approve pull requests.
2. Open **Actions → Bootstrap agent task → Run workflow** from the default branch.
3. Provide:
   - `task_key`: a unique 1–49 character lowercase key using letters, digits, and hyphens, such as `refresh-threat-model-2026-12`.
   - `task_title`: a single-line title of at most 200 characters.
   - `task_description`: the requirements and context for the agent, at most 12,000 characters.
4. Review the workflow summary for the issue, selected base, branch, and draft PR.

The workflow prefers `develop` when that remote branch exists and otherwise uses `main`. It refuses to proceed if neither branch exists or if dispatched from a ref other than the repository's default branch. A new branch is named `agents/issue-<number>-<task_key>` and begins with the task brief at `.github/agent-tasks/issue-<number>.md`, giving the draft PR an initial change.

## For coding agents

After an operator dispatch succeeds, continue on the branch named in the workflow summary, read its task brief, and develop the existing draft PR. Keep the task brief and PR linked to the issue; do not create a second issue, branch, or PR for the same task.

## Permissions, retries, and failures

The workflow grants only `contents: write`, `issues: write`, and `pull-requests: write` to `GITHUB_TOKEN`. It serializes runs with the same task key and records a fingerprint of the title and description in the issue. Re-running with the same key and unchanged details resumes the existing issue, branch, and open PR. Use a new key for a new task; reusing a key with changed details fails rather than silently attaching work to the wrong issue.

Failures stop the workflow and do not delete resources already created. Inspect the failed step and repository state, then retry with the same key and unchanged details. The workflow reuses an existing open PR only when it targets the expected base; it fails on closed or merged PRs, conflicting PRs, or a closed issue instead of creating duplicates. Branch protection or repository Actions settings can still prevent the token from pushing or opening a PR.
