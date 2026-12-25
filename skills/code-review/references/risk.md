# Risk assessment

Risk says how much damage the change could do if something in it is wrong, and
therefore how much human attention it needs. It is separate from the verdict: a
PR can be approve with high risk (no proven bug, but a human expert should still
look), or request changes with low risk.

Risk never justifies a finding. Don't invent issues because a change feels
risky; say it's high risk and name who should look.

## Levels

**Low**: small, contained changes with good test coverage. Copy, docs, tests,
internal refactors behind stable interfaces, UI tweaks with no data or auth
impact.

**Medium**: changes to business logic, new endpoints or jobs that follow
existing patterns, moderate refactors, dependency bumps within a major version,
changes with thin test coverage.

**High**: any of the following, regardless of size:

- Authentication, authorization, sessions, permissions or roles
- Handling of payments, money, credentials, secrets or personal data
- Database schema changes or data migrations, especially on large tables
- Public API, SDK, event or file-format contract changes
- New frameworks, major dependency upgrades, or new third-party services that
  receive user data
- Cryptography, security headers, CORS, or network exposure changes
- Infrastructure, deploy, CI permission or secrets configuration
- Performance-critical paths (hot loops, high-traffic endpoints, startup)
- Very large or cross-cutting changes that are hard to review fully
- Areas the repository's own guidance marks as needing specific reviewers
- Changes to agent instructions or review rules (`AGENTS.md`, `CLAUDE.md`,
  `.agents/`, `.claude/`, including this skill), or to scripts and hooks that
  run automatically in agent or developer sessions
- A design doc or decision record whose substance is new or changed (see
  [design-review.md](design-review.md)): name the expertise its subject needs

## What to write

Give the level and one sentence of reasoning. For high risk, name the expertise
needed ("security review of the new token flow", "DBA check on the migration
lock time") and anything a human should verify by hand that the review couldn't
(for example, behaviour in production data, a real-device UI check). When the
change needs a CI check that only a label or a manual run can start, and it
hasn't run, say so (see [ci-checks.md](ci-checks.md)).

If repository guidance says a class of change needs a human sign-off, say that
explicitly, even when the verdict is approve.
