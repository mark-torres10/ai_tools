---
name: refine-minimal-implementation
description: >-
  Given a proposal or implemented code, proposes the smallest change that
  still covers the intended user journey or logic flow. Cuts new tables,
  endpoints, interfaces, and other added surface unless cutting them loses
  a behavior that cannot live in something that already exists. Use when
  the user runs /refine-minimal-implementation, or when a proposal or code
  change already exists and the user wants the smallest version of that
  change.
disable-model-invocation: false
metadata:
  owner: mark
  scope: global
  category: review
---

# Refine minimal implementation

Given what was implemented, a proposal or the code, propose the most minimal change that still covers the intended flow. Do not edit files.

## When to use

- The user runs `/refine-minimal-implementation`.
- A proposal or a code change already exists, and the user wants the smallest version of that change.
- The user asks to shrink a proposal, plan, diff, PR, or implementation to the smallest change that still covers the intended flow.
- The user asks for the smallest replacement after a proposal or implementation added extra tables, endpoints, interfaces, or other surface.

## Do not use

- Nothing has been proposed or written yet.
- The user wants a verdict and no replacement. Use `/review-for-simplicity`.
- The user wants a from-scratch rebuild of working code. Use `/create-second-pass-implementation`.
- The user wants the smaller version written into the repo. Propose it here, then stop.

## Inputs

Use what the user named: a proposal, a plan, a diff, a PR, or the working tree. If they named nothing, use the proposal or diff already in the thread. If two targets fit and they disagree, ask which one and stop.

## Principles

1. Have a clear idea of the intended user journey or logic flow. If it is not unambiguous, ask the user and stop.
2. Question any change that adds code, interfaces, or other surface. Be especially wary of a new table, a new endpoint, or anything else that increases complexity.
3. Assume the current version can be simplified. Keeping a piece requires ample proof.
4. Ablate. If you cut this extra table or this extra endpoint, what do you lose? Can that behavior live in a component or table that already exists?
5. Keep interfaces narrow and functionality deep.

## Workflow

```markdown
Refine:
- [ ] 1. State the intended flow
- [ ] 2. List what the current version adds
- [ ] 3. Ablate each addition
- [ ] 4. Propose the minimal change
```

### 1. State the intended flow

Read the target. Write the user journey or the logic flow in one short paragraph, naming who acts and what they get.

If you cannot write that paragraph without guessing, ask one question and stop. Do not propose a smaller design on an assumed journey.

### 2. List what the current version adds

Name each new surface with its file, symbol, or section:

- tables and columns
- endpoints
- interfaces, base classes, and wrappers
- modules, services, and types
- configuration, flags, and queues

### 3. Ablate each addition

For each item from step 2, answer both:

- What behavior in the intended flow disappears if you cut it?
- Can that behavior live in a component, function, or table that already exists?

A piece stays only when both are true: cutting it loses a behavior in the flow, and nothing that already exists can hold that behavior. A preference, a cleaner layering story, or a future case is not proof.

### 4. Propose the minimal change

Describe the change you would make instead. Name the existing component or table that absorbs the work, and the one narrow interface that remains. The behavior sits behind that interface. Do not spread the same job across new tables, endpoints, and types.

## Output

```markdown
## Intended flow
<one paragraph, or the question you are stopping on>

## What the current version adds
- <file or section>: <surface> — <why it is there>

## Ablation
- Cut `<name>`: lose <behavior or "nothing in the flow">. Fold into `<existing>` or keep, with the proof.

## Minimal change
<the change to make, including what disappears>

## Kept, and why
<pieces that survived ablation, each with the behavior that disappears and why no existing surface can hold it. If none, say none.>
```

If step 1 stops to ask a question, return only `## Intended flow` and that question.

## Rules

- Propose. Do not edit the proposal or the code.
- Do not invent a journey the target does not state.
- Do not keep a new table, endpoint, or interface because it might be useful later.
- When two existing surfaces could hold the behavior, use the one the caller already uses.
- If the current version is already minimal, say so in `## Minimal change` and leave `## Kept, and why` as the proof.
