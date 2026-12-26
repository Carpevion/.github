# Release and merge gates

Record evidence for the exact commit being reviewed. Distinguish pass, fail, not run, unavailable, and not applicable with a justification.

| Gate | Minimum evidence |
|---|---|
| Source review | Scope, changes, affected platforms and reviewer decision |
| Build and tests | Reproducible configuration, logs and results |
| Security | Applicable checks, dependency review, privacy and permission review |
| Compatibility | Supported toolchain, runtime and device smoke tests |
| Distribution | Version, identity, signing requirements, licenses and release notes |
| Acceptance | Product acceptance criteria and documented remaining limitations |

A successful package or compilation alone does not prove end-user readiness. Platform-specific device QA remains required where relevant. A failing or unavailable workflow, artifact upload, security scan or test must be recorded as unresolved when it is a required gate. Do not bypass it with continue-on-error, disabled checks, or unsupported substitutions.

## Operational changes

Keep CI artifacts scoped and use reasonable retention for new artifacts. Do not delete existing artifacts, change paid settings, alter repository visibility, merge changes, sign or publish releases without appropriate approval. Do not trigger a release workflow during ordinary PR validation.

Before release, rerun required gates against the final release candidate and obtain approval under the repository's release procedure. This organization baseline does not override stricter project-specific gates.
