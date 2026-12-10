# Contributing

Thank you for helping improve Upfera. This guide applies to repositories in the organization that do not provide their own contribution guide. By taking part, you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Issues

Use the issue form that matches the work:

- **Bug** creates an issue of type `Bug`.
- **Feature** creates an issue of type `Feature`: a new capability or an improvement to an existing one.
- **Task** creates an issue of type `Task`: setup, CI, refactoring, dependencies, documentation or investigation.

Choose the type by the kind of change, not by how much context the issue needs. Every form has room for context, so a first issue that also explains the project is still a Task when the work itself is setup.

A good issue states the goal, context, constraints, and falsifiable acceptance criteria. Acceptance criteria are optional in the Feature and Task forms; if they are omitted, triage proposes them.

**Out of scope** is binding for implementers and reviewers alike. A finding that falls outside it belongs in the pull request's Follow-ups section or in a new issue, not in a request for changes.

Search existing issues first. Questions are not issues; see [SUPPORT.md](SUPPORT.md). Never report a security vulnerability in a public issue; see [SECURITY.md](SECURITY.md).

## Workflow

1. Planned work starts with an issue describing the goal and acceptance criteria. Trivial, unplanned maintenance (for example, a typo fix) may skip the issue when the repository policy allows it; explain this in the PR as `No issue: <reason>`.
2. Create a branch from `main`. Do not commit directly to `main`.
3. Make focused changes and keep each pull request about one coherent change.
4. Open a pull request that references its issue with `Closes #123`. Use `Refs #123` when the issue should remain open. Required checks must pass before merge.
5. Pull requests are squash-merged, so the **pull request title becomes the commit message on `main`**.

## Validation

Explain how you verified the change: provide the exact commands and meaningful results, or clear steps a reviewer can follow. For issue-driven work, show evidence for each acceptance criterion. Mark anything you could not verify as unverified and explain why.

Put non-blocking findings outside the scope of the change in the PR's Follow-ups section instead of widening the pull request.

## Commit and pull request titles

Titles follow [Conventional Commits](https://www.conventionalcommits.org/):

```
type(optional-scope)!: short description
```

Allowed types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.

Use `!` after the type or scope for breaking changes, for example `feat(api)!: remove legacy endpoint`.

Examples:

- `feat(website): add pricing page`
- `fix(ci): pin action versions`
- `ci: cache the Sonar scanner download`
- `docs: update contributing guide`

Repositories in the organization reject pull request titles that do not follow this format.

## Signed commits

Commits must be signed so that GitHub marks them as **Verified**. See GitHub's documentation on [commit signature verification](https://docs.github.com/en/authentication/managing-commit-signature-verification).
