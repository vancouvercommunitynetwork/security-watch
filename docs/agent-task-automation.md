# GitHub Copilot coding-agent workflow

Use GitHub Copilot's native issue-assignment flow for coding tasks in this repository. This repo does not add a task-bootstrap GitHub Actions workflow, custom webhook/API, or automation for other agents.

## Start a task

1. Create a GitHub issue with the task title, requirements, and relevant context. If GitHub's Copilot issue-creation experience is available, assign Copilot while creating the issue; otherwise create the issue and assign Copilot from its **Assignees** menu.
2. Confirm GitHub Copilot cloud agent is enabled for the repository and select **Copilot** as the assignee. Add any extra task-specific guidance in the optional prompt.
3. Select `develop` as the base branch when it exists; otherwise select `main`. This preserves the repository's develop-to-main review convention.
4. Copilot works on a `copilot/` branch and opens a draft pull request for human review. Review and merge it through the normal repository process; Copilot does not merge it.

## For coding agents

When a task is assigned to GitHub Copilot, use the issue as the source of truth and follow the selected base branch. Continue the existing Copilot task and draft PR rather than creating duplicate issues, branches, or pull requests. Add follow-up requirements to the pull request after assignment so Copilot receives them.

## Availability and scope

Issue assignment is the entry point; repository configuration does not create issues from arbitrary prompts or call Copilot APIs. If Copilot is unavailable in the repository or the requester lacks permission to use it, report that limitation instead of falling back to a generic workflow or another agent.

See GitHub's documentation for [assigning issues to Copilot](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/use-cloud-agent-on-github), [starting a task with Copilot agents](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/kick-off-a-task), and [repository custom instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions).
