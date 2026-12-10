# Security policy

## Reporting a vulnerability

Please do not open a public issue.

Report it privately through GitHub: **Security → Report a vulnerability** on this repository.

Include what you found, how to reproduce it, and the version or commit affected. Expect a first reply within 7 days.

## Supported versions

Only the latest release and `main` get security fixes.

## Scope notes

- Televerse is meant to run on a home network. Exposing it to the internet is at your own risk; put it behind a reverse proxy with authentication.
- Never commit API keys. Report any key found in the history so it can be revoked.
