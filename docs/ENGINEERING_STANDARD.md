# Carpevion engineering standard

## Repository baseline

Every actively maintained product should document its actual purpose, ownership or maintainer contact, prerequisites, reproducible build and run commands, known limitations and supported environments. Review existing documents before creating new ones.

| Concern | Suggested location |
|---|---|
| Product scope and setup | README.md |
| Architecture and boundaries | docs/ARCHITECTURE.md |
| Planned versus implemented work | docs/ROADMAP.md |
| User-visible history | CHANGELOG.md |
| Testing and release evidence | docs/TESTING.md and docs/RELEASE_GATES.md |
| Contribution and security process | CONTRIBUTING.md and SECURITY.md, or organization defaults |
| Licensing | Explicit maintainer-approved license; never assume permission |

Existing equivalent documentation is acceptable. Avoid duplicate files and invented status claims. Missing licenses must be resolved by the owner, not assigned automatically.

## Architecture

Prefer explicit boundaries between UI, use cases, domain rules and platform/infrastructure code. Use interfaces at meaningful external boundaries and dependency injection where it makes behavior independently testable. Preserve behavior before refactoring; avoid speculative abstractions and framework churn. Record consequential choices as architecture decision records.

## Quality

- Use supported and reproducible toolchain versions; pin or lock dependencies as appropriate.
- Run relevant formatting, lint/static analysis, builds, unit tests, integration tests and platform/device smoke tests.
- Validate version and package identity, accessibility, performance, resource cleanup and failure handling.
- Apply security and privacy review, including credential handling, logging and dependency review.
- Preserve separate development, validation and release evidence. Treat missing capability and infrastructure failures explicitly.

## Portfolio prioritization

Use user need, differentiation, implementation maturity, support burden, distribution feasibility and monetization evidence to prioritize one or two products per cycle. Prototype scope is not production readiness. Maintain clear backlogs and avoid starting parallel products without a reason.

## Adoption

These documents and templates are proposed organization defaults. Each product must verify its own build commands, QA criteria, package identity and release process. This standard does not automatically configure repository settings, checks, branch protection, licensing or deployment.
