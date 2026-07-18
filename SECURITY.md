# Security Policy

## Supported Versions

The following versions of VITAL are currently supported with security updates:

| Version | Supported          |
| ------- | ------------------ |
| latest (main) | ✅ Yes      |
| older branches | ❌ No      |

## Reporting a Vulnerability

We take the security of VITAL seriously. If you discover a security vulnerability, please **do not** open a public GitHub issue.

Instead, please report it responsibly by emailing the maintainer directly or by using [GitHub's private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability) feature.

### What to Include

When reporting a vulnerability, please provide:

- A clear description of the vulnerability and its potential impact
- Steps to reproduce the issue
- Any relevant screenshots, logs, or proof-of-concept code
- Your suggested fix (optional, but appreciated)

### What to Expect

- **Acknowledgement** within 48 hours of your report
- **Status update** within 7 days with our assessment
- **Resolution** as quickly as possible depending on severity

We kindly ask that you give us reasonable time to address the issue before any public disclosure.

## Security Considerations

VITAL connects to a user-supplied **Google Apps Script URL** to read and write health data. Please be aware of the following:

- **Your data is stored in Google Sheets** — it is not stored on any server managed by this project.
- **Your Apps Script URL is sensitive.** Treat it like a password. Anyone with access to this URL can read and write health records under your user name.
- **Do not share your Apps Script URL** publicly or commit it to version control.
- The app stores your name and script URL in **browser `localStorage`** (via `shared_preferences` for Flutter Web). Clear site data in your browser to remove it.
- All communication between the app and Google Apps Script is made over **HTTPS**.

## Dependencies

This project uses the following key dependencies. We recommend keeping them up to date:

- [Flutter](https://flutter.dev) — frontend framework
- [http](https://pub.dev/packages/http) — HTTP client
- [shared_preferences](https://pub.dev/packages/shared_preferences) — local storage

You can audit current dependency versions in [`app/pubspec.yaml`](app/pubspec.yaml).

## Scope

This security policy applies to the source code in this repository. It does **not** cover:

- The user's own Google Sheets or Google Apps Script deployment
- Third-party services or infrastructure outside this repository

---

Thank you for helping keep VITAL safe! 🛡️
