# Contributing to HTTP Archive

Thank you for contributing to HTTP Archive!

## Getting Started

1. Check the target repository's `README.md` (and any repo-specific `CONTRIBUTING.md`, such as in `almanac.httparchive.org` and `wappalyzer`) for local setup instructions.
2. Search existing issues and pull requests before opening a new one.
3. For larger changes or new metrics/features, open an issue first to align on scope.

## Pull Request Guidelines

- **Keep PRs focused:** One logical change per PR makes review and testing faster.
- **Descriptive PR titles:** Repositories use squash merges with the PR title as the commit message, so write clear, concise titles.
- **Pass CI checks:** Ensure linting, validation, and tests pass locally or in CI before requesting review.
- **Testing WebPageTest changes:** In `custom-metrics` and `wappalyzer`, list test URLs under `**Test websites**:` in your PR description if you want the automated WebPageTest check to run against specific pages.

## Community Standards

All contributors and maintainers are expected to follow our [Code of Conduct](CODE_OF_CONDUCT.md).
