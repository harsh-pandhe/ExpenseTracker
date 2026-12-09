<div align="center">

# Potnis (formerly Baaki) — Private On-Device Expense Tracker

**Automated bank-SMS and UPI payment alert parsing turned into a sovereign personal ledger — zero ads, zero bank logins.**

<p>
  <img src="https://img.shields.io/badge/Status-v1.4.1_%C2%B7_Play_Store_Preparation-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `ExpenseTracker`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `ExpenseTracker-core`.

## Overview

Potnis (ExpenseTracker): privacy-first Flutter & React Native personal finance app with on-device Indian bank SMS/UPI parsing, 4-layer sync dedup, and biometric lock. Public docs & changelog.

## Key Capabilities

- **100% On-Device Parsing**: Reads local bank/UPI payment alerts across 10+ Indian banks without asking for bank credentials or third-party aggregators.
- **Sovereign Ledger & Health Pulse**: Unified transactions ledger, quick segment filters, budgets, goals, and lending/borrowing tracking.
- **Hardened Sync & Privacy**: 4-layer deduplication, biometric app lock, OCR evidence-gate benchmark harness, and explicit privacy charter.

## High-Level Architecture

```mermaid
flowchart LR
  Alerts["Local Bank SMS & UPI Notifications"] --> Parser["On-Device Deterministic Parser"]
  Parser --> Dedup["4-Layer Dedup Engine"]
  Dedup --> Ledger["Sovereign Ledger · Insights · Budgets & Goals"]
```

## Technology Stack

| Component / Technology |
|---|
| `Flutter` |
| `Dart` |
| `On-Device SMS/Notification Parser` |
| `SQLite / Local Ledger` |
| `Biometric Auth` |
| `GitHub Actions` |

## Latest Updates

### v1.4.1+9 (2026-12-07)
- Fixed ledger quick-filter case compatibility and net-worth form edge cases.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
