
<!--
Sync Impact Report:
- Version change: 0.0.0 → 1.0.0
- Modified principles: All (template → project-specific)
- Added sections: Security & Tech Constraints, Development Workflow
- Removed sections: None
- Templates requiring updates: ✅ plan-template.md, ✅ spec-template.md, ✅ tasks-template.md
- Follow-up TODOs: None
-->

# RSSFEEDREADER-RAFAELKMELO Constitution

## Core Principles


### I. Security by Design
All code and dependencies must be reviewed for security risks before merging. No secrets or credentials may be committed. User input is never executed or evaluated. Only allowlist trusted sources for dependencies.
**Rationale:** Prevents common vulnerabilities and protects user data even in MVP/prototype phases.


### II. Maintainability First
Code must be simple, modular, and well-documented. Each feature is implemented in a self-contained way, with clear separation between backend and frontend. All code must be reviewed before merging.
**Rationale:** Ensures the project can be extended and debugged easily as new features are added.


### III. Code Quality & Consistency
All code must follow project style guides and naming conventions. Linting and formatting tools are required in CI. No code is merged without passing all automated checks.
**Rationale:** Consistent code reduces bugs and onboarding time.


### IV. Minimal Viable Product Discipline
Only MVP features are implemented first: add subscription by URL and display the list. No extra features, validation, or persistence until MVP is complete and reviewed.
**Rationale:** Focuses effort on delivering value quickly and avoids scope creep.


### V. Technology Alignment
The tech stack is fixed for MVP: ASP.NET Core Web API backend and Blazor WebAssembly frontend. All code must be cross-platform and run on Windows, macOS, and Linux. No tech changes without stakeholder review.
**Rationale:** Ensures technical decisions match project goals and stakeholder expectations.


## Security & Tech Constraints

- No secrets, credentials, or tokens in code or repository.
- All dependencies must be from trusted, allowlisted sources.
- Only MVP features (add/display subscriptions) are permitted until review.
- Store all data in memory for MVP; no persistence or network operations.
- UI must be simple and accessible.

## Development Workflow

- All code changes require code review and must pass CI checks (lint, format, build).
- Use feature branches for all work; merge only after review.
- Stakeholders review and approve any change to tech stack or scope.
- Documentation must be updated with every feature or fix.

## Governance
The constitution supersedes all other practices. Amendments require documentation, stakeholder approval, and a migration plan if needed. All PRs and reviews must verify compliance with these principles. Complexity must be justified. Use README.md for runtime development guidance.

**Version**: 1.0.0 | **Ratified**: 2026-05-19 | **Last Amended**: 2026-05-19

## [SECTION_3_NAME]
<!-- Example: Development Workflow, Review Process, Quality Gates, etc. -->

[SECTION_3_CONTENT]
<!-- Example: Code review requirements, testing gates, deployment approval process, etc. -->

## Governance
<!-- Example: Constitution supersedes all other practices; Amendments require documentation, approval, migration plan -->

[GOVERNANCE_RULES]
<!-- Example: All PRs/reviews must verify compliance; Complexity must be justified; Use [GUIDANCE_FILE] for runtime development guidance -->

**Version**: [CONSTITUTION_VERSION] | **Ratified**: [RATIFICATION_DATE] | **Last Amended**: [LAST_AMENDED_DATE]
<!-- Example: Version: 2.1.1 | Ratified: 2025-06-13 | Last Amended: 2025-07-16 -->
