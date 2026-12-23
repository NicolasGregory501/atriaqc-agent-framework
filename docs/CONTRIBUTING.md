# Contributing

Contributions should support the framework's incremental development. The
current repository is documentation only; propose future implementation work
with a clear scope and review before introducing agents, skills, or integrations.

## Modular development

- Give each component a focused responsibility and explicit boundaries.
- Prefer reusable capabilities and clear interfaces over duplicated or tightly
  coupled behavior.
- Keep changes small, independently reviewable, and consistent with the
  [architecture](architecture/framework-architecture.md).

## Naming conventions

- Use descriptive, consistent names that reflect a component's responsibility.
- Use lowercase, hyphen-separated names for new documentation files and
  directories, except established repository-level names such as `README.md`
  and `CONTRIBUTING.md`.
- Avoid ambiguous abbreviations and distinguish agent roles from reusable skills.

## Documentation standards

- Write in professional English and explain purpose, scope, and relevant usage.
- Keep documentation current with changes and distinguish planned behavior from
  implemented functionality.
- Document assumptions, limitations, security implications, and required human
  decisions when relevant. Do not include confidential information or internal
  infrastructure details.

## Security and privacy

- Follow applicable OWASP secure coding practices and grant only the minimum
  permissions needed.
- Never commit credentials, secrets, personal data, or proprietary business
  logic. Use approved secret-management mechanisms for future integrations.
- Consider privacy by design, data minimization, access, retention, and technical
  controls relevant to LGPD for any personal-data processing.
- Treat external inputs as untrusted and require human approval for consequential
  operations. Escalate security concerns through an appropriate private channel
  rather than publishing sensitive details.

## Agent and Skill contributions

For future contributions, define each agent's role, responsibilities, limits,
and expected human review. Define each skill's purpose, inputs, outputs,
dependencies, and permissions. Keep skills reusable and disclose additional
instructions only when relevant. Include appropriate validation and document any
external data access or integration. Do not add placeholder agents or skills.

## Code review expectations

Submit focused changes for review, explaining their motivation, design,
validation, and any security or privacy impact. Reviewers should check
correctness, maintainability, documentation, permissions, and human oversight.
Address feedback before merging; human reviewers remain accountable for
accepting changes.

## Versioning principles

When versioned releases are introduced, document the versioning policy and
communicate compatibility and migration impacts. Prefer semantic versioning for
public interfaces: increment major versions for incompatible changes, minor
versions for compatible functionality, and patch versions for compatible fixes.
No release or compatibility guarantees are established yet.
