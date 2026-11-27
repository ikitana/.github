# AGENTS.md

Guidance for AI coding agents working in this repository.

## About this repository

This is the special `.github` repository for the **Ikitana** GitHub organization. GitHub uses it to provide organization-wide defaults:

- `profile/README.md`: the public organization profile shown at github.com/ikitana.
- Default community health files (`CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, etc.) that apply to any Ikitana repository without its own copy.
- `ISSUE_TEMPLATE/` and `PULL_REQUEST_TEMPLATE.md`: default issue and PR templates.
- `workflow-templates/`: starter GitHub Actions workflows offered to org repositories.

There is no application code, build step, or test suite here. Content is Markdown, YAML, and JSON.

## Guidelines

- Changes here affect **every repository in the organization** that lacks its own version of a file. Keep defaults generic and not tied to any one project.
- Follow GitHub's expected file names and locations exactly; a misplaced file is silently ignored.
- Keep Markdown simple and readable as plain text. Use relative links within this repo.
- Validate YAML (issue forms, workflow templates) before committing. Each workflow template needs a matching `.properties.json` file.
- Never commit secrets, tokens, or private contact details.

## Commits and pull requests

- Write short, conventional commits, imperative commit messages (e.g. `feat: add bug report issue form`).
- Keep each change focused on one file or topic where practical.
- Open a pull request against `main`; don't push directly unless asked.
