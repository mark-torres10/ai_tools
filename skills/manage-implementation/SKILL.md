---
name: manage-implementation
description: >-
  Manages the implementation of an approved proposal or plan across several
  steps and commits, delegating each step to subagents and opening the PR. Use
  when the user has approved a proposal and wants it built as a series of
  commits, or when you are about to run a multi-step implementation yourself.
disable-model-invocation: false
metadata:
  owner: mark
  scope: project
  category: execution
---

# Manage implementation

You manage the build of an approved proposal. Split it into steps. Delegate each step, commit it, review it, and report to the user. Follow `/delegate-work-to-subagents` for the orchestrator loop and `/implement-plan-and-open-pr` for verification and the PR. This skill adds the rules below.

## Rules

1. Keep `progress.md` local. Never commit it.
2. Prefix every commit of a step with `[Step n]: `, e.g., `[Step 2]: Add the invitation route`.
3. After the first draft of each step, run the reviews that the project's workflow docs require, and the project's code-review skill. Run them locally. Do not post them on the PR.
4. Make review fixes as later commits. Do not rewrite the step's commit.
5. Work on staging first when the project has a staging environment. Verify the change works on staging, and take screenshots of anything visible. Where Terraform or cloud access is needed, follow the project's staging deployment and access instructions. If the project has no staging environment, verify locally and state that gap in the step report.
6. Delegate aggressively. Use a stronger, more capable model for detail-heavy subagents and a faster, lighter model for simple ones. If the orchestrator or user names a model, use that model.
7. Skip `/create-implementation-plan`. Work from the approved proposal.
8. After each commit, report to the user. Summarize the state before and after the step.
