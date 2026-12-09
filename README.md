<div align="center">

# Potnis (formerly Baaki) — Private On-Device Expense Tracker

**Automated bank-SMS and UPI payment alert parsing turned into a sovereign personal ledger — zero ads, zero bank logins.**

<p>
  <img src="https://img.shields.io/badge/Domain-Personal_Finance-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-v1.4.1_%C2%B7_Play_Store_Preparation-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `ExpenseTracker`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `ExpenseTracker-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Most expense trackers demand your bank login credentials, upload sensitive financial history to third-party aggregators, or bombard users with ads—while manual entry quickly falls behind real daily UPI spending.

### The Solution
**Potnis (formerly Baaki)** is a privacy-sovereign Android app live on Google Play (`v1.4.1`) that parses the bank SMS and UPI payment notifications your phone already receives **100% on-device**—producing a clean ledger, budgets, goals, lending records, and insights with zero bank credentials.

### Key Capabilities
- **100% On-Device Parsing**: Reads local bank/UPI payment alerts across 10+ Indian banks without asking for bank credentials or third-party aggregators.
- **Sovereign Ledger & Health Pulse**: Unified transactions ledger, quick segment filters, budgets, goals, and lending/borrowing tracking.
- **Hardened Sync & Privacy**: 4-layer deduplication, biometric app lock, OCR evidence-gate benchmark harness, and explicit privacy charter.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Current Release** | `v1.4.1+9 (Live on Google Play)` | Production Flutter Android release with automated CI & iOS build pipelines |
| **Bank Coverage** | `10+ Indian banks & UPI` | Deterministic on-device parser hardened for UPI, push alerts & credit cards |
| **Sync & Data Safety** | `4-layer dedup + biometric lock` | OCR evidence-gate benchmark harness + explicit user privacy charter |
| **Privacy Model** | `Zero ads · Zero aggregators` | No account aggregator credentials or third-party data resale |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Alerts["Local Bank SMS & UPI Notifications"] --> Parser["On-Device Deterministic Parser"]
  Parser --> Dedup["4-Layer Dedup Engine"]
  Dedup --> Ledger["Sovereign Ledger · Insights · Budgets & Goals"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant OS as Android Notification / SMS
  participant Parser as On-Device Deterministic Parser
  participant Dedup as 4-Layer Dedup Engine
  participant Ledger as Sovereign Local Ledger + Sync
  OS->>Parser: Bank / UPI debit or credit alert
  Parser->>Dedup: Extract merchant, amount, rail & timestamp
  Dedup->>Ledger: Commit unique transaction (biometric protected)
  Ledger-->>OS: Update Insights Health Pulse, Budgets & Goals
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> AlertReceived: Bank SMS or UPI Push
  AlertReceived --> Parsed: Match Bank/UPI Pattern
  Parsed --> Deduplicated: 4-Layer Hash & Window Check
  Deduplicated --> Recorded: Update Ledger & Net Worth
  Recorded --> Categorized: Insights & Budget Tracking
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **On-Device Capture Engine** | SMS & Notification Parser | Deterministic regex + rule parser handling multi-month lifecycles, UPI, and card formats. |
| **4-Layer Deduplication** | Idempotent Sync | Prevents duplicate ledger entries across SMS, push notifications, and manual edits. |
| **Sovereign Ledger UI** | Transactions · Insights · Planning | Quick filters (`All` / `Out` / `In`), health pulse, budgets, goals, and Lend/Borrow tracking. |
| **Security & QA** | Biometric Lock + Benchmark Harness | On-device biometric gate and automated OCR/parser evidence-gate tests. |

### Technology Stack
`Flutter` `Dart` `On-Device SMS/Notification Parser` `SQLite / Local Ledger` `Biometric Auth` `GitHub Actions`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **v1.4.0 Sovereign Ledger & Privacy Charter** | `Completed` | Centralized transactions tab, health pulse, and hardened UPI/card parsing. |
| **v1.4.1+9 Ledger Compatibility & Polish** | `Completed` | Live on Google Play with normalized filter segments and net-worth fixes. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Opened public product & release portal for Potnis while keeping core app source private.

### v1.4.1+9 (2026-12-07)
- Fixed ledger quick-filter case compatibility and net-worth form edge cases.

### v1.4.0 Release Overhaul (2026-11-26)
- Shipped centralized sovereign ledger, insights health pulse, planning usability polish, and hardened UPI/credit-card alert parsing.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Does Potnis require my netbanking password or OTPs?</strong></summary>

No — it parses local payment alerts already delivered to your phone and requires zero bank credentials.

</details>

<details>
<summary><strong>Where is the private codebase?</strong></summary>

Maintained privately in `ExpenseTracker-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

