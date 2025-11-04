# DevSecOps Workflow Overview

## Local Development
- Install the shared hooks once with `pip install pre-commit` then `pre-commit install --hook-type pre-commit --hook-type commit-msg`.
- Automatic checks run locally on commit:
  - JSON and YAML syntax validation.
  - Merge conflict marker detection.
  - Large file guard (blocks files greater than 1&nbsp;MB).
  - Private key leakage detection.
  - Conventional commit messages (`feat:`, `fix:`, `docs:`, …) enforced through CommitLint.

Keeping the local history clean simplifies cherry-picks, bisects and automated release notes.

## Branch Naming Convention
- Feature: `feature/<short-desc>`
- Bugfix: `bugfix/<short-desc>`
- Hotfix: `hotfix/<short-desc>`
- Release: `release/<version>`

CI workflows validate these patterns so naming must be lower-case with digits, dots, dashes or underscores.

## CI/CD Pipelines

### Push to feature/** or bugfix/**
- Pre-commit checks are replayed server-side.
- Lint and unit tests run on Node.js 20.
- `npm audit --audit-level=high --production` provides SCA coverage.
- CodeQL scans the code base for SAST findings.

### Push to hotfix/**
- Same validations as feature/bugfix except SCA and SAST are skipped to shorten the feedback loop.

### Pull request into `dev`
- Replays the feature pipeline.
- Adds an OWASP ZAP baseline scan against a running Juice Shop instance.
- Manual review rule: require two reviewers (excluding the author) in branch protection.

### Release stabilization (`dev` ➝ `release/*` or push to `release/*`)
- Branch naming is checked (release/<slug> or dev when promoting).
- Runs lint, tests, SCA and CodeQL.
- Executes OWASP ZAP baseline scan.
- Manual gate: two reviewers + one senior/administrator. Capture QA sign-off in the PR description/labels.

### Hotfix promotion (`hotfix/*` ➝ `main`)
- Ensures branch matches `hotfix/<slug>`.
- Runs SCA (npm audit), CodeQL and OWASP ZAP baseline scan.
- Manual gate: approval required from two senior/admin reviewers.

### Release to main (`release/*` ➝ `main`)
- Relies on previous release pipeline results. Enforce two admin approvals and QA confirmation in branch protection / PR template.

## Security Tooling Choices
- **SAST**: GitHub CodeQL (JavaScript/TypeScript support, native integration).
- **SCA**: `npm audit` (fast, no extra infrastructure).
- **DAST**: OWASP ZAP baseline scan (free, mature, fits Juice Shop).

Update `.zap/rules.tsv` to tune false positives for the ZAP scans.

## Operations Notes
- For faster CodeQL runs, consider enabling the repository-level CodeQL query suite cache.
- When ZAP findings block a merge, triage them and add rules to `.zap/rules.tsv` only after remediation or documented acceptance.
- Keep branch protection rules aligned with the manual-gate expectations above.
