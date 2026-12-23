# Skills

Cursor and Codex skills. Source of truth: `skills/` in this repo.

## Sync to Cursor and Codex

- **Cursor (global):** Copy each skill to `~/.cursor/skills/`
- **Codex (global):** Copy each skill to `~/.codex/skills/`

| Skill | Description |
|-------|-------------|
| **review-persona** | Review current work using a persona from `agents/personas/`. Slash-only. |
| **review-rules** | Review current work against `agents/task_instructions/rules/`. Slash-only. |
| **review-for-simplicity** | Review plans, proposals, and diffs for unnecessary complexity, premature abstraction, and unverified assumptions. Slash-only. |
| **refine-minimal-implementation** | Given a proposal or implemented code, propose the smallest change that still covers the intended flow. Cuts extra tables, endpoints, and interfaces unless they hold a behavior nothing existing can hold. Agent can auto-apply. |
| **comprehensive-writing-cleanup** | Full prose cleanup: `/plain-writing`, `/anti-slop-writing`, `/humanizer-writing`, Addy Osmani clear writing principles, then `conventions/vocabulary.md`. Slash-only. |
| **explain-as-python** | Explain non-Python code (e.g. TypeScript) through a Python lens—concepts first, then translation. Agent can auto-apply. |
| **create-implementation-plan** | Draft-then-confirm implementation plans (`plan.md` router + `steps/`), then expand step details via `implement-from-spec`. Examples under `skills/create-implementation-plan/examples/`. Agent can auto-apply. |
| **create-second-pass-implementation** | After a first working pass (plan, design, diff, PR, or code), harvest what it learned, rebuild a cleaner version from scratch, and keep it only if the same checks still hold. Reference: `skills/create-second-pass-implementation/references/second-pass-trick-youssef-hosni.md`. Slash-only. |
| **create-epic** | From a complete plan, file a GitHub parent issue plus one child sub-issue per step (each child = one future PR). Slash-only. |
| **implement-epic** | Implements an existing GitHub epic as a stacked PR (`gh stack`): one child issue per PR, manager spawns one orchestrator per child. Slash-only. |
| **suggest-rules-additions** | At end of conversation, infers preferences from the exchange and suggests additions to `docs/RULES.md`. Slash-only. |
| **review-security** | Instructs the agent to apply code-security (Semgrep) and security-best-practices (OpenAI). Requires both installed. Slash-only. |
| **write-pr-description** | Type-specific PR bodies for experiments, features, bugs, or default (guide/template/examples under `types/`). Large features use a User journeys section. UI screenshots are hosted off the PR branch. Slash-only. Single source of truth for PR descriptions. |
| **write-docstring** | Writes Python function, class, or module docstrings (numpy-style) via routed guides. Slash-only. |
| **write-changelog** | Writes terse CHANGELOG entries for shipped PRs. Slash-only. |
| **implement-plan-and-open-pr** | One plan as one PR. Uses `implement-from-spec` for coding, then verify, `write-docstring`, `write-pr-description`, `write-changelog`, post-PR review, return the URL. Slash-only. |
| **manage-implementation** | Build an approved proposal as a series of steps and commits. Delegates each step via `delegate-work-to-subagents`, uses `implement-plan-and-open-pr` for verification and the PR, and skips `create-implementation-plan`. Agent can auto-apply. |
| **interactive-implementation** | Run a plan step-by-step via `implement-plan-and-open-pr`, then at each step run `write-docstring` and `review-for-simplicity` and await approval before committing. Slash-only. |
| **refactor-service** | Diagnose a microservice or pipeline, then plan a behavior-preserving refactor (modularity, tests, ruff/pyright, runbooks, READMEs). Planning only. Slash-only. |
| **fix-ci** | Find or use a PR, triage failing checks, reproduce locally, fix, commit, push, and summarize. Slash-only. |
| **setup-new-repo** | Bootstrap a new repo: uv/pyproject, copy global Cursor skills, npx skills add (railway/shadcn/fastapi/langgraph/vercel), pre-commit+CI, gitignore, GitHub via gh. Slash-only. |
| **handoff** | End-of-session handoff generator that writes `handoff.md` with PR link, done summary, remaining to-dos, and last left off. |
| **create-advisory-brief** | Distills repo context into a copy-paste markdown prompt for an external AI (no codebase access) to evaluate options and recommend a path. Slash-only. |
| **be-more-ambitious** | Rewrites a basic prompt into the deeper request a field-leading expert would make (altitude, depth, range) and returns that prompt with a short rationale. Does not run the task. Slash-only. |
| **implement-from-spec** | Implements a scoped unit of work from an approved design/plan: caller-first scaffold, contracts agreed upon, smallest change, tests only for production logic, then one function at a time. References under `skills/implement-from-spec/`. Agent can auto-apply. |

## Some notes on how these fit together

The `implement-*` skills fit as part of a stack. Before any of them run, `create-high-level-proposal` writes a `proposal.md` that the user confirms. We structure multi-PR builds as epics, managed by `implement-epic`. Each PR is then built using `implement-plan-and-open-pr`, which uses `implement-from-spec` to actually write the code. When the user has approved a proposal and wants it built as a series of commits, `manage-implementation` splits the work into steps, delegates each step, and uses `implement-plan-and-open-pr` for verification and the PR. It skips `create-implementation-plan`.

```
create-high-level-proposal             # proposal.md: scope, file structure, schemas, decisions; user confirms
implement-epic                         # manager: stack, CI, children
  per child:
    create-implementation-plan          # one-PR plan against current stack base; builds on proposal.md if it exists
    implement-plan-and-open-pr        # one plan → one PR (`gh stack` instead of `gh pr create`)
      implement-from-spec             # write code for one task; commits as it goes
      write-docstring
      verify
      write-pr-description
      write-changelog
      post-PR review                   # comprehensive-code-review, comprehensive-writing-cleanup, review-for-simplicity

manage-implementation                  # approved proposal → steps and commits; skip create-implementation-plan
  delegate-work-to-subagents           # orchestrator loop per step
  implement-plan-and-open-pr           # verification and the PR
```
