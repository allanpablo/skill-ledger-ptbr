---
name: release-notes
description: Use when cutting a release or writing a changelog: collects commits since the last tag, decides the semantic version bump from Conventional Commits, writes user-facing release notes, and tags only after approval.
---

# Release Notes

Release notes tell the people who use the software what changed for **them**: what they can do now, what was fixed, and what they must change. They are not a commit log.

The default output is a **proposed version and changelog section**. Edit the changelog, tag or publish a release only after the user approves.

## Conventions

- Inputs: commits written with `commit-message` (Conventional Commits), merged PRs from `pull-request`.
- Versioning: [Semantic Versioning](https://semver.org/). Changelog: [Keep a Changelog](https://keepachangelog.com/).
- Language: the one used in the existing `CHANGELOG.md`. English when there is none.
- Repo rules win: an existing release tool (`release-please`, `semantic-release`, `changesets`, `goreleaser`) owns the process. Then only draft the text, or help configure the tool.

## Gather context

1. `git describe --tags --abbrev=0`: the last release tag. None means the first release.
2. `git log <last-tag>..HEAD --format='%h %s%n%b'`: subjects **and** bodies, to catch `BREAKING CHANGE:` footers.
3. `CHANGELOG.md`, if present, for format and tone.
4. Merged PRs since the tag (`gh pr list --state merged --search "merged:>=<tag date>"`) for user-facing context the commits lack.

## Version bump

| Commits since last tag contain | Bump |
|---|---|
| `!` or a `BREAKING CHANGE:` footer | major |
| `feat` | minor |
| only `fix`, `perf` | patch |
| only `docs`, `test`, `ci`, `chore`, `build`, `style`, `refactor` | no release needed; say so |

- Before `1.0.0`, a breaking change bumps the minor version and a feature bumps the patch version. Ask whether the project is ready for `1.0.0` instead of deciding alone.
- Commits that don't follow Conventional Commits: read the diff and classify them, and list them as uncertain.
- Pre-releases (`-rc.1`, `-beta.1`) only on request.

## Writing the notes

- **Breaking changes first**, each with the migration step.
- Group the rest as Keep a Changelog sections: Added (`feat`), Fixed (`fix`), Changed (`perf`, behavior changes), Deprecated, Removed, Security.
- Rewrite each entry for users: the effect, not the implementation. `feat(reports): add CSV export` → "Reports can be exported as CSV."
- Merge several commits into one entry when they deliver one change.
- Drop `ci`, `test`, `chore`, `build`, `style` and pure `refactor` unless users notice them (e.g. a raised minimum runtime version).
- Link the PR or ticket for each entry when available.
- Security fixes: state the impact and the affected versions. Do not include exploit details before users can upgrade.

## Format

```markdown
## [<version>] - <YYYY-MM-DD>

### ⚠ Breaking changes
- <what changed>. Migration: <what to do>.

### Added
- <user-facing effect> (#<PR>)

### Fixed
- <what was broken, now works> (#<PR>)

### Changed
- <behavior or performance change>
```

The new section goes at the top of `CHANGELOG.md`, below `## [Unreleased]` if that heading exists.

## Workflow

1. Gather context.
2. Propose the version with the commits that justify it, plus the notes.
3. On approval: update `CHANGELOG.md` and any version files the project uses (`package.json`, `pyproject.toml`, etc.), and commit with `commit-message` (`chore(release): <version>`).
4. Only if asked: `git tag -a v<version> -m "<version>"`, push the tag, `gh release create v<version> --notes-file -`.

## Avoid

- Pasting the raw commit log as release notes.
- Implementation detail users can't act on.
- Hiding a breaking change inside "Changed".
- Bumping major for a non-breaking change, or patch for a new feature.
- Tagging, pushing or publishing without approval.
- Fighting an existing release tool with manual steps.
