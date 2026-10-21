---
name: commit-message
description: Use when committing changes or writing a commit message: reads the staged diff, branch name and repo history, writes a Conventional Commits message with type, scope and imperative subject, and commits only after approval.
---

# Commit Message

A commit message explains **why** a change exists. The diff already shows **what** changed. A good history lets anyone find when and why a behavior appeared, and lets tools generate changelogs and versions from it.

The default output is a **proposed message**. Run `git commit` only after the user approves it.

## Conventions

- Format: [Conventional Commits](https://www.conventionalcommits.org/).
- Language: the one used in recent history (`git log`). English when there is no history.
- Repo rules win over this skill: `commitlint.config.*`, `.gitmessage`, `.czrc`, `CONTRIBUTING.md`, or a clear pattern in `git log`.

## Gather context

Read-only, before drafting:

1. `git status` and `git diff --staged`. If nothing is staged, show `git diff` and ask what to stage. Never run `git add -A` on your own.
2. `git branch --show-current`: the branch's purpose.
3. `git log --oneline -20`: language, types and scopes already in use, whether the repo follows Conventional Commits at all.
4. `git log <base>..HEAD --oneline` (base is usually `main`): what the branch already contains, so the new commit fits the story.
5. The repo config files listed under Conventions, if present.

## Branch purpose → type hint

| Branch prefix | Default type |
|---|---|
| `feat/`, `feature/` | `feat` |
| `fix/`, `bugfix/` | `fix` |
| `hotfix/` | `fix` (say in the body what was broken in production) |
| `refactor/` | `refactor` |
| `docs/` | `docs` |
| `test/` | `test` |
| `perf/`, `build/`, `ci/`, `chore/` | same as the prefix |
| `release/` | `chore(release)` |

The branch is a **hint**; the diff wins. A commit that only adds tests on `feat/login` is `test`, not `feat`.

A ticket ID in the branch name (`feat/ABC-123-login`) goes in the footer as `Refs: ABC-123`. Never invent one.

## Types

| Type | Use when |
|---|---|
| `feat` | Adds a capability the user or caller can observe. |
| `fix` | Corrects an observable bug. |
| `refactor` | Changes structure without changing behavior. |
| `perf` | Same behavior, measurably faster or lighter. |
| `docs` | Documentation only. |
| `test` | Adds or fixes tests only. |
| `build` | Build system, dependencies, packaging. |
| `ci` | CI pipelines and their scripts. |
| `style` | Formatting only, no code meaning changes. |
| `chore` | Maintenance that fits nothing above. |
| `revert` | Reverts a previous commit; reference its hash in the body. |

When two types fit, pick the one describing the user-visible effect: a fix that required a refactor is `fix`.

## Scope

- The dominant module, package or folder touched (`auth`, `api`, `quality`).
- Reuse scopes already in history before creating a new one.
- Omit the scope when the change spans the whole repo. Never invent one to fill the slot.

## Format

```
<type>(<scope>)!: <subject>

<body>

BREAKING CHANGE: <what breaks and how to migrate>
Refs: <ticket>
```

- **Subject**: imperative mood, ≤ 50 characters (hard limit 72), lowercase after the colon unless history says otherwise, no trailing period. Test: "If applied, this commit will *<subject>*".
- **Body**: only when the why is not obvious from the subject. Motivation, trade-offs, side effects. Wrap at 72. Not a list of files.
- **Breaking change**: `!` after the type/scope **and** a `BREAKING CHANGE:` footer, for any break in API, contract, schema, config or CLI.
- **Trailers**: keep any the repo or tool requires (`Co-Authored-By`, `Signed-off-by`).

## Atomic commits

One commit, one reason to change. Signs the staged diff should be split:

- unrelated scopes in the same diff;
- a feature mixed with a refactor or with formatting;
- the subject needs "and" to be honest.

Propose the groups, each with its message and the command to stage it (`git add <paths>`, or `git add -p` for hunks in the same file). The user decides; do not stage on your own.

## Workflow

1. Gather context.
2. Classify type and scope; check for a split.
3. Show the proposed message (and the split, if any).
4. On approval, commit with a heredoc so the body keeps its formatting:
   ```sh
   git commit -F - <<'EOF'
   <message>
   EOF
   ```
5. Show `git log -1 --stat`.

Never `--amend`, `--no-verify` or push unless asked. If a hook fails, report it, fix the cause and create a new commit.

## Next

`pull-request` describes the branch's commits for review; `release-notes` turns them into a version and a changelog.

## Examples

| Situation | Message |
|---|---|
| `feat/ABC-42-export` adds CSV export | `feat(reports): add CSV export` + footer `Refs: ABC-42` |
| `hotfix/login-timeout` | `fix(auth): renew session before token expiry` + body on the production symptom |
| Skills moved into category folders | `refactor: group skills into category folders` |
| Endpoint renamed | `feat(api)!: rename /users to /accounts` + `BREAKING CHANGE: clients must call /accounts` |

Split proposal, when a new skill and a folder move are staged together:

```
1. git add design/ quality/ compliance/ requirements/
   refactor: group skills into category folders
2. git add git/commit-message/
   feat(git): add commit-message skill
```

## Avoid

- Past or third-person tense ("added", "adds").
- Vague subjects: "update files", "fixes", "wip", "changes".
- Listing files in the body.
- Mixing unrelated changes in one commit.
- Inventing scopes or ticket IDs.
- Claiming tests pass without running them.
- Committing without approval.
- Overriding the repo's own conventions with this skill's defaults.
