# GitHub Actions CI requirements

How continuous integration works in this repository, and the rule that the Git history carries no AI co-author
trailers (REQ-GIT-001).

## Table of contents

- [Workflows](#workflows)
- [Jobs of the CI workflow](#jobs-of-the-ci-workflow)
- [No AI co-author trailers](#no-ai-co-author-trailers)
  - [Rule](#rule)
  - [Files](#files)
  - [Verify](#verify)
  - [When the check fails](#when-the-check-fails)

## Workflows

| Workflow | File | Runs on |
| --- | --- | --- |
| CI | `.github/workflows/ci.yml` | Push and pull request to `main` / `master` |
| Forward compatibility (PHP 8.6) | `.github/workflows/forward-compat.yml` | Push and pull request to `main` |
| GitHub PR Lint (semantic pull request title) | `.github/workflows/pr-lint.yml` | Pull request |
| Release | `.github/workflows/release.yml` | Tag `v*.*.*` |
| Sync Missing Releases | `.github/workflows/sync-releases.yml` | Daily and on demand |
| Stale Issues and Pull Requests | `.github/workflows/stale.yml` | Daily |

## Jobs of the CI workflow

| Job | What it does |
| --- | --- |
| Git history (no AI co-author trailers) | Full clone (`fetch-depth: 0`), then `sh .scripts/check-no-cursor-coauthor.sh HEAD` |
| PHP 8.2, 8.3, 8.4, 8.5 | `composer validate --strict`, install, PHPUnit; on PHP 8.2 with coverage, 100% of lines and methods required |
| PHPStan | PHPStan, Rector (dry run), Igor worker-state audit, `composer audit` |
| Code style | PHP-CS-Fixer (dry run) |

## No AI co-author trailers

### Rule

Commit messages must not carry `Co-authored-by` trailers of AI assistants (Cursor, Claude / `anthropic.com`).
Commits list human authors only.

### Files

| File | Role |
| --- | --- |
| `.githooks/commit-msg` | Removes the forbidden trailers before the commit is created |
| `.scripts/check-no-cursor-coauthor.sh` | Fails when a commit reachable from the checked ref has a forbidden trailer; it calls the script below |
| `.scripts/check-no-claude-coauthor.sh` | The Claude / `anthropic.com` part of the check |
| `.cursor/rules/01-git-commits.mdc` | Editor assistant rule: do not add the trailers |

The scripts read history with `git --no-replace-objects`, so a local `git replace` cannot hide a commit.

### Verify

Install the hooks once per clone:

```bash
make setup-hooks
```

Run the check before a release, and again after the release commit and before `git push`:

```bash
make check-no-cursor-coauthor
```

`make release-check` also runs it.

### When the check fails

The script lists the offending commits. If they are not pushed yet, amend or rebase them to remove the trailer.
Commits already on the remote need a history rewrite and a force push; agree that with the maintainers first.
