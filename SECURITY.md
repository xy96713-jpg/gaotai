# Security Policy

## Local-First Security Model

Gaotai is designed to keep drafts, revision history, and style memory on the user's local machine:

- Model API keys belong only in `.env.local` (gitignored) and must never be committed to the repository.
- The local workbench binds to `127.0.0.1` by default and does not send telemetry.

## Reporting a Vulnerability

If you discover a security issue (such as unintended credential exposure, path traversal in the local server, or unsafe command execution in media tooling), please report it privately via GitHub Security Advisories on this repository instead of opening a public issue.

Please include:

- Affected file(s) or endpoint(s)
- Minimal reproduction steps
- Potential impact

Reports are triaged by the primary maintainer, and confirmed issues will be patched and disclosed responsibly in `CHANGELOG.md`.
