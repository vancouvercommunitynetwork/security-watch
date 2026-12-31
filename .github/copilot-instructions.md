# GitHub Copilot instructions

- Treat the assigned GitHub issue as the source of truth for Copilot coding-agent work.
- Follow the repository's branch convention: use `develop` when it exists, otherwise `main`; never merge or push unreviewed work to `main`.
- Use GitHub Copilot's native issue-assignment flow to create the `copilot/` working branch and draft pull request. Do not add generic task-bootstrap Actions, custom issue/agent APIs, or duplicate issues, branches, or pull requests.
- If a task is not attached to an issue or Copilot cloud agent is unavailable, tell the requester to start from an issue assigned to Copilot rather than claiming the repository can bootstrap the task automatically.
