# Security Policy

## Supported version

Security fixes are intended for the current `main` branch.

## Reporting a vulnerability

Please do not publish API keys, passwords, private data, or an exploitable vulnerability in a public issue or discussion.

If GitHub's private vulnerability reporting is enabled for this repository, use the **Security** tab to submit a private report. If that option is unavailable, contact the repository maintainer privately through GitHub.

Please include:
- The affected page or file.
- A concise description of the security impact.
- Reproduction steps that do not expose real user data or credentials.

Do not attempt to access, modify, or delete another person's data.

## Important architecture note

This repository is a static GitHub Pages website containing browser games. Browser-side code and local storage must be treated as user-controlled. They cannot securely hold private API keys, enforce administrator permissions, authenticate users against a trusted server, or protect shared database records.

Any future account, administrator, payment, or shared-data feature must use a separately secured server-side service. Never commit secrets to this repository.
