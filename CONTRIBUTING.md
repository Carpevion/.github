# Contributing

Carpevion projects use small, reviewable changes and evidence-based release decisions. Repository-specific instructions take precedence where they are stricter.

## Workflow

1. Read the repository README, architecture notes, and current release gates.
2. Branch from the intended integration branch; use descriptive feature/fix/docs branches.
3. Keep changes focused. Preserve public APIs, existing release gates, privacy boundaries and supported platforms unless the change explicitly proposes a migration.
4. Add regression coverage for changed behavior; run relevant checks and record exact commands, outcomes and environment.
5. Open a draft PR when work or validation is incomplete. Do not claim a release is ready based on compilation alone.
6. Promote, merge and publish only after maintainer approval and documented applicable gates.

Do not commit secrets, user data, proprietary SDKs without permission, signing material or machine-specific configuration. Do not remove tests or suppress failures to obtain a green build.

See [Engineering standards](docs/ENGINEERING_STANDARD.md) and [Release gates](docs/RELEASE_GATES.md).
