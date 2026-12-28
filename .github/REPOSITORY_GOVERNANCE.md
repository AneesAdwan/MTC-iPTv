# Repository Governance Baseline

**Status:** Proposed baseline — review and merge through a pull request.
**Effective date:** 2026-12-28

This document defines the minimum repository governance and CI/CD expectations. It does not claim that GitHub settings have already been enabled.

## 1. Protected branch policy

The default branch is the production/integration baseline and must remain stable.

- Require pull requests for changes to the default branch.
- Disallow force pushes and branch deletion on the default branch.
- Require conversation resolution before merge.
- Require the repository's existing CI checks only after those checks have completed successfully on a representative pull request.
- Do not require an approval count that a single-maintainer repository cannot satisfy. When collaborators are added, require at least one independent approval.
- Restrict bypass to repository administrators and document every exception.
- Do not enable linear-history requirements unless the project merge strategy supports them.

## 2. Branch conventions

- `main`: stable integration/release baseline.
- `feature/<short-name>`: feature work.
- `fix/<short-name>`: defect fixes.
- `chore/<short-name>`: maintenance and repository governance.
- `release/<version>`: release preparation where the project needs a release branch.

Existing branches are not deleted or renamed by this policy. Before closing or merging a branch, compare it with the default branch and confirm that its work is preserved.

## 3. Pull request requirements

Every pull request should state:

- What changed and why.
- Which application, package, workflow, database, or deployment surface is affected.
- Tests and validation commands run, with results.
- Configuration, migration, or operational impact.
- Rollback or recovery notes for deployment-sensitive changes.

Do not merge a failing required check. Do not claim a check is required until its workflow has produced a successful run.

## 4. CI/CD security baseline

- Set workflow-level permissions explicitly; default to `contents: read`.
- Grant write permissions only to the job that needs them.
- Use GitHub-hosted runners unless a documented project requirement says otherwise.
- Keep credentials, signing keys, deploy keys, and service-role keys in GitHub Actions Secrets or protected Environments; never commit them.
- Never expose secrets to untrusted pull-request code.
- Use concurrency groups to prevent conflicting deployments and release jobs.
- Pin third-party Actions to full commit SHAs when hardening workflows; keep the upstream action and pinned version documented.
- Set timeouts and artifact retention deliberately.
- Separate build/test workflows from production release and deployment workflows.
- Use protected GitHub Environments for production deployments when available.

## 5. Dependency and security maintenance

- Enable Dependabot alerts and security updates where supported.
- Add Dependabot version-update configuration only after identifying the repository's actual package manifests and lockfiles.
- Run language-native dependency audits in the existing CI pipeline where supported.
- Use secret scanning and push protection where available on the account/repository plan.
- Review Actions permissions, third-party actions, and release tokens periodically.
- Do not rotate or revoke existing credentials as part of this baseline; handle suspected exposure as a separate incident.

## 6. Project-specific CI

CI must validate the actual technology stack and existing project scripts. Do not copy a generic workflow over a working project workflow.

- Preserve all existing workflows and their triggers until their behavior has been reviewed.
- Add checks incrementally: format/lint, static analysis/typecheck, unit tests, integration tests, build, then packaging/release.
- Keep release publishing separate from pull-request validation.
- For repositories that contain only release artifacts or are empty, do not invent a source-build workflow.

## 7. Rollout and acceptance

1. Review current branches, workflow files, recent workflow runs, and release dependencies.
2. Introduce this policy in a dedicated maintenance branch.
3. Review and merge the policy pull request.
4. Configure branch protection/rulesets in GitHub repository settings.
5. Confirm CI checks on a test pull request before making them required.
6. Verify the resulting settings and record evidence in this document or the repository's operations documentation.

## 8. Non-destructive change rule

This baseline does not authorize deleting branches, rewriting history, force-pushing, replacing existing workflows, changing release channels, modifying secrets, or changing production deployments. Each such action requires a separate review and explicit approval.
