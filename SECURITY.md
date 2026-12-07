# Security Policy

## Status

Projects in this organization are in early planning and have not been deployed. There are no released
versions yet, so security fixes are made on `main` only.

## What matters here

Once built, the main application will handle user accounts (email/password and Google OAuth), session
cookies, and learners' progress data. Reports about authentication, sessions, account
recovery, authorization (one user reading or changing another's data), and secret handling
are the most valuable.

## Reporting a vulnerability

Please report privately with GitHub's **Security → Report a vulnerability** button on the
repository. Include the steps to reproduce, the affected file or endpoint, and any example
code.

Please don't open a public issue or discussion for a suspected vulnerability.

If you find a credential, API key, or database URL committed anywhere in this repository
(including its history), report it the same way and don't use it.

## Scope

Documented behavior is supported. Vulnerabilities that only arise from undocumented usage,
or from a modified copy of the code, are out of scope.

## AI-assisted reports

If AI tools helped find or write up an issue, a human must verify that it is real and
reproducible before reporting it, and the report should say that tools were used.
Unreviewed, automatically generated reports will be closed.
