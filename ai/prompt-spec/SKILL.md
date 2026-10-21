---
name: prompt-spec
description: Use when handing implementation work to an AI coding agent: turns a story or requirement into directive, copy-ready prompts, separate for backend and frontend, that require the agent to analyze the existing code before changing anything and define scope, constraints and done criteria.
---

# Prompt Spec

A coding agent does what the prompt makes easy. A vague prompt gets a plausible implementation that ignores the codebase's patterns, adds dependencies and touches unrelated files. A directive prompt states the goal, forces the agent to learn the code first, fences the scope and defines "done" as commands that pass.

The default output is **one prompt per side (backend, frontend), ready to paste**, plus the order to run them. This skill writes prompts; it doesn't run the agent.

## Conventions

- Inputs: a story with acceptance criteria from `backlog-slicing`; the contract from `api-design`; the model from `domain-modeling`; the repo itself (read its README, CLAUDE.md/AGENTS.md and layout before writing).
- Prompt language: the user's, unless the codebase's docs and agent files are in another one.
- Imperative, specific sentences. No politeness filler, no motivational text.
- Reference real paths, types and commands from the repo. Read them first; never invent a file or a script.
- One prompt = one story or slice. A prompt that needs "and also…" is two prompts.

## Why separate backend and frontend

They have different codebases or folders, conventions, tests and reviewers. The **API contract is the seam**: the backend prompt implements it, the frontend prompt consumes it. Both prompts quote the same contract, so they can run in parallel or in sequence without drifting. Run the backend first when the contract is new; in parallel when it already exists.

## Prompt structure

Every prompt has these sections, in this order:

1. **Goal**: one or two sentences, the user-visible outcome. Reference the story ID.
2. **Step 0, analyze before implementing** (mandatory): list what to read and what to report back **before writing code**:
   - the files and packages that handle similar features (name them);
   - the patterns to copy (error handling, validation, tests, naming);
   - the agent files (CLAUDE.md, AGENTS.md) and linters' configs;
   - a short plan: files to create or change, and why.
   Instruct the agent to stop after the report if something contradicts the prompt.
3. **Context**: the domain rules (`RN-NN`), the contract (endpoint spec or types), the relevant ADRs. Quote them; don't paraphrase rules.
4. **Requirements**: acceptance criteria as Given/When/Then, verbatim.
5. **Constraints**:
   - follow existing conventions found in step 0;
   - no new dependencies without asking;
   - tests ship with the change (per `testing` / `ts-testing`);
   - no unrelated refactors, renames or formatting;
   - no changes to the contract (the other side depends on it).
6. **Out of scope**: what not to do, explicitly (the other side, future stories, migrations owned by someone else).
7. **Done when**: commands that must pass (`tsc --noEmit`, `npm test`, linters, build, as the repo defines them), and the acceptance criteria demonstrated.
8. **Stop and ask if**: the contract is impossible as written, a rule is ambiguous, the change needs a migration or a new dependency, or step 0 finds an existing implementation.
9. **Deliver**: a summary of changed files, how it was tested, and a proposed commit message (`commit-message`).

## Format

````
## Execution order
<backend → frontend | parallel>, because <reason>

## Backend prompt
```text
<sections 1–9>
```

## Frontend prompt
```text
<sections 1–9>
```
````

Omit a side when the story touches only one, and say so.

## Next

- After the agent runs: `ts-code-review` (or the language's review), then `commit-message` and `pull-request`.
- If step 0 reveals a design question: `architecture-decision-record` or `technical-spike` before continuing.

## Avoid

- "Implement feature X" with no context.
- Skipping step 0, or letting the agent code before reporting its analysis.
- One prompt for backend and frontend together.
- Paths, scripts or types that don't exist in the repo.
- Letting the agent change the contract or add dependencies silently.
- "Done" without commands that prove it.
