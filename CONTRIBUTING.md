# Contributing to Twin Mountains Interactive

Thanks for taking the time to contribute. These guidelines apply to every repository in the organization unless a repository provides its own `CONTRIBUTING.md`.

## Workflow

1. Create a branch from `main` named after the change, e.g. `feat/shadow-maps`, `fix/crash-on-resize`, `docs/build-guide`.
2. Keep commits focused. Use [Conventional Commits](https://www.conventionalcommits.org/) for messages:
   `feat: …`, `fix: …`, `docs: …`, `refactor: …`, `test: …`, `chore: …`, `ci: …`.
3. **Sign your commits** (SSH or GPG). Unsigned commits cannot reach `main`.
4. Open a pull request against `main` and fill in the template.
5. Resolve every review conversation before merging.
6. Pull requests are merged with **squash merge** only; the PR title becomes the commit message, so keep it in Conventional Commits form.

## Branch protection

`main` is protected in every repository:

- changes go through a pull request,
- force pushes and branch deletion are blocked,
- history stays linear,
- commits must be signed.

## Reporting bugs and requesting features

Use the issue templates. For security problems, follow [SECURITY.md](SECURITY.md) instead of opening an issue.

## Code style

Follow the formatter and linter configuration in each repository. Run them before pushing.
