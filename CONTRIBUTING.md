# Contributing Guide

Thank you for your interest in contributing to projects maintained by **NANIPRABHAS1302**! Contributions of all sizes—bug fixes, documentation improvements, tests, and feature enhancements—are welcome.

## Getting Started

1. **Check existing issues & PRs** before opening a new one to avoid duplicating work.
2. **Discuss major changes first** by opening a feature request or starting a discussion so we can align on architecture and scope.
3. **Fork & clone** the target repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   git remote add upstream https://github.com/NANIPRABHAS1302/<repo-name>.git
   ```

## Branch & Pull Request Workflow

1. Sync your local `main` branch with `upstream/main`:
   ```bash
   git checkout main
   git pull upstream main
   ```
2. Create a descriptive feature or fix branch:
   ```bash
   git checkout -b feat/<short-description>
   # or: fix/<short-description>, docs/<short-description>, test/<short-description>
   ```
3. Keep pull requests focused on a single logical change.
4. Rebase or merge the latest `main` before requesting review so conflicts are resolved cleanly.
5. Fill out the pull request template completely, including verification steps and screenshots/logs where relevant.

## Commit Conventions

Repositories follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<optional-scope>): <imperative lowercase summary>
```

Common types:
- `feat`: New feature or capability
- `fix`: Bug fix
- `docs`: Documentation or README changes
- `test`: Adding or updating unit/integration tests
- `refactor`: Code restructuring without behavior changes
- `perf`: Performance optimization
- `ci` / `chore`: Build, CI workflow, or maintenance updates

For paired contributions, include a `Co-authored-by:` trailer separated by a blank line:

```text
Co-authored-by: Collaborator Name <id+username@users.noreply.github.com>
```

## Testing & Quality Expectations

Before opening a pull request, verify that:
- All existing unit, integration, and lint checks pass locally (e.g., `pytest`, `ruff`, `mypy`, `npm test`, `npm run lint` depending on the repository stack).
- New behavior is accompanied by targeted tests; bug fixes include a regression test where practical.
- No secrets, API keys, `.env` files, or large temporary artifacts are committed.
- Documentation and inline comments are updated if public APIs, CLI flags, or architecture change.

## Code of Conduct

All participants are expected to uphold our [Code of Conduct](CODE_OF_CONDUCT.md).
