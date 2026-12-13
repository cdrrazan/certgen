# Security Policy

## Supported versions

Certgen is a standalone CLI that ships from `main`. Only the latest commit on `main` receives security fixes.

| Version | Supported |
|---|---|
| `main` (latest) | ✅ |
| Older commits | ❌ |

## Reporting a vulnerability

Please **don't open a public issue** for security problems.

Report privately through either channel:

- GitHub's [private vulnerability reporting](https://github.com/cdrrazan/certgen/security/advisories/new)
- Email: github@rajan.dev

Include what you found, the steps to reproduce it, and the impact you expect. You'll get an acknowledgement within a few days, and updates as the fix progresses.

## Scope notes

Certgen handles private key material. Reports are especially welcome for:

- the ACME account key (`~/.certgen/acme_account.key`) or certificate private key (`~/.ssl_output/<domain>/private_key.pem`) being exposed, logged or written with unsafe permissions
- anything that could make Certgen request certificates for a domain the user didn't ask for
- dependency vulnerabilities that affect how Certgen talks to Let's Encrypt
