---
name: pull-request
description: Use when opening a pull request or writing its description: reads the branch commits and diff, writes a title and a body with why, what, how to test, risks and rollback, and creates the PR only after approval.
---

# Pull Request

A pull request asks a reviewer to trust a change. The description gives them what the diff cannot: why the change exists, where to look, how to verify it and what happens if it goes wrong.

The default output is a **proposed title and body**. Create the PR only after the user approves it.

## Conventions

- Inputs: the branch's commits (written with `commit-message`), test results from `testing`, requirement IDs (`RF-NN`, `RN-NN`) from `requirements-gathering`, ADRs when a decision was made.
- Language: the one used in recent PRs or commits. English when there is no history.
- Repo rules win: `.github/pull_request_template.md`, `CONTRIBUTING.md`. If a template exists, fill it instead of using the format below.

## Gather context

Read-only, before drafting:

1. `git branch --show-current` and the base branch (usually `main`).
2. `git log <base>..HEAD --oneline`: the story of the branch.
3. `git diff <base>...HEAD --stat`, then the diff of the files that carry the change.
4. `git status`: uncommitted work means the branch is not ready. Say so, don't open the PR.
5. Whether the branch is pushed (`git rev-parse --abbrev-ref @{u}`).
6. Recent merged PRs (`gh pr list --state merged -L 5`) for tone and title style.

## Title

- Conventional Commits form, like a commit subject: `feat(reports): add CSV export`.
- A single-commit branch reuses that commit's subject.
- A multi-commit branch gets a subject for the whole outcome, not the last commit.
- `!` when any commit in the branch is breaking.

## Body rules

- **Why first.** One or two sentences on the problem. Link the ticket and requirement IDs.
- **What**, at the level a reviewer needs: the approach and the files that carry it. Not a file-by-file list.
- **How to test**: steps a reviewer can run, with commands and expected results. State what was run and its result. Never claim tests passed without running them.
- **Risks and rollback**: what could break, who is affected, how to undo (revert, feature flag, migration rollback from `data-migrations`).
- **Breaking changes**: what breaks and how consumers migrate.
- **Screenshots or recordings** when the UI changes.
- **Review guidance** for large PRs: where to start, what can be skimmed.
- Keep it scannable: headings and short bullets. Delete empty sections.

## Size

A PR that cannot be reviewed in one sitting (roughly 400 changed lines of real code) should be split. Propose the split by commit groups or by vertical slice from `backlog-slicing`. Generated files, lockfiles and moves don't count, but mention them.

## Format

```markdown
## Why
<problem, in one or two sentences>. Refs: <ticket>, <RF-NN>

## What
- <approach and main change>
- <secondary change>

## How to test
1. <command or step> → <expected result>

Ran: <test command> — <result>

## Risks and rollback
- Risk: <what could break, for whom>
- Rollback: <revert / flag / migration step>

## Breaking changes
<what breaks and how to migrate>
```

## Workflow

1. Gather context.
2. Draft title and body; flag a split if the PR is too large.
3. Show them to the user.
4. On approval: push if needed (`git push -u origin <branch>`), then create the PR with a heredoc:
   ```sh
   gh pr create --base <base> --title "<title>" --body-file - <<'EOF'
   <body>
   EOF
   ```
5. Show the PR URL.

Create as draft (`--draft`) when the user says the work is not finished. Never merge, force-push or request reviewers unless asked.

## Next

After merge, `release-notes` turns the merged commits into a version and a changelog.

## Avoid

- Repeating the commit list as the body.
- "See code" or an empty description.
- Claiming tests passed without running them.
- Hiding risky changes in a large unrelated PR.
- Inventing ticket IDs or screenshots.
- Opening the PR, pushing or requesting reviewers without approval.
- Ignoring the repo's PR template.
