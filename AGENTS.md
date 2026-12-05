# FreakUI Plugin repository instructions

## Scope and sources

- This repository packages the shared FreakUI workflows for Codex and Claude Code. It does not contain
  the private generator.
- Read `ARCHITECTURE.md`, `README.md`, manifests, and the owning skill under `plugins/freakui/skills/`
  for the task. Contract changes also require the sibling `../FreakUIGenerationContract.md` when
  available. Keep the provider-neutral workflow shared between integrations.

## Working agreement

- Start with this repository's relevant sources and `git status`; read only the architecture sections
  needed for the requested boundary. Runtime source and deployed configuration establish behavior and
  availability; plans and Linear issues describe intended work.
- Linear integration is temporarily paused (2026-10-28). Do not look up, create, update, comment on,
  or close Linear issues, or require issue-based task names, unless Valentine explicitly requests a
  Linear action for this task. Existing issue references are not authorization. Continue local work
  and report handoffs in chat; the pause remains until explicitly resumed. This supersedes conflicting
  Linear workflow requirements in linked documentation and skills.

<!-- LINEAR WORKFLOW PAUSED: retained verbatim for reference; not active instructions.
- For material work, find or create the narrow owning Linear issue: Alpha for product/design/build,
  Delta for content/promotion. Move it to In Progress when work begins, then Done only when its outcome
  is verified. Keep a user-owned review, build, deployment, or publication gate open with an exact
  handoff. Do not create an issue for an ordinary question. Title tasks
  `[Label 1, Label 2] Project Name TEAM-123: Issue Title` with exact, alphabetically ordered Linear
  work-type labels; omit the project for a standalone issue.
-->

- Preserve unrelated changes and this repository's Git history. Do not use destructive cleanup, reset,
  or recovery against user files or production data. If an external data mutation fails, stop writes and
  diagnose read-only.
- Do not run product builds, archives, simulator launches, or tests that compile or launch a product
  unless Valentine explicitly requests that action in the current task. Valentine alone commits, pushes,
  creates or merges pull requests, tags, deploys, and publishes. Leave agent changes uncommitted; use
  static checks when sufficient.
- Do not install dependencies, change external services, send messages, or mutate production data unless
  the request explicitly includes that action. Never drop, wipe, replace, or reset production state.
- Keep task-owned intermediates inside this repository when needed; remove only disposable files created
  by the current task. Update the owning project documentation when a durable boundary changes. Report
  changed files, checks, and any remaining owner action.
- Work in this Git repository by default. For work spanning products, preserve each repository boundary
  and consult the workspace project and its Mission, Architecture, Design, Marketing, or Assets
  documents only for the relevant shared decision. Routine local work does not require that pipeline.
