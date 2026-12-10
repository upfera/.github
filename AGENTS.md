# AGENTS.md

Instructions for AI coding agents and automation working in this repository. Humans: see the
organization's [CONTRIBUTING.md](https://github.com/upfera/.github/blob/main/CONTRIBUTING.md).

## Workflow

- Work from an issue. Branch from `main`; never commit directly to `main`.
- One focused change per pull request, linked with `Closes #N`.
- Pull request titles and commit messages follow [Conventional Commits](https://www.conventionalcommits.org/).
- Pull requests are squash-merged; the PR title becomes the commit message.

## Scope

- The issue's Why, Context and Out of scope bind both implementation and review.
- Do not widen a change beyond its issue. Put findings outside the scope in the PR's Follow-ups
  section, not into the change.
- When reviewing, do not request changes for anything the issue declares out of scope; record it as
  a follow-up instead.

## Commits

- Commits are signed and authored by the configured git identity. Do not change `user.name` or `user.email`.
- Do not add `Co-authored-by` or `Signed-off-by` trailers, or any other attribution lines.

## Quality

- Run the project's build, tests, and linters before opening a pull request, and say what you ran in the PR.
- Update documentation together with the code it describes.
- Never commit secrets or credentials. Local configuration belongs in `.env` (ignored); document variables in `.env.example`.

## More context

Longer agent-facing material (specs, decisions, prompts, skills) lives in [`.ai/`](.ai/).
