# Upfera GitHub defaults

This is the organization's special `.github` repository. GitHub applies the community health files it contains to every repository in the `upfera` organization that does not define its own version.

## Applied organization-wide

- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`
- The issue forms in `.github/ISSUE_TEMPLATE/` together with `config.yml`
- `.github/pull_request_template.md`
- `profile/README.md` and `assets/`, which render the organization profile page

A repository-local file takes precedence, and issue templates are all-or-nothing: a repository that defines its own `.github/ISSUE_TEMPLATE/` keeps its own forms and does not inherit these. The forms set issue types, so `Bug`, `Feature` and `Task` must exist in the organization.

## Not applied organization-wide

Workflows, Dependabot configuration, `CODEOWNERS`, agent instructions and editor or lint settings are repository-local.
Shared workflows will live in a dedicated repository and be called from there, pinned to a full commit SHA.

## Source of truth

The standards are authored and reviewed in the private workspace `Tomasz-Marciniak/.github-upfera`, which also keeps the checks, the Dependabot configuration and the agent instructions used to maintain them. This repository holds the published result.
