<div align="center">
  <img src="docs/assets/hero_bento.png" alt="Potnis — On-Device Bank & UPI Alert Ledger (Google Play)" width="100%" />
</div>

# Potnis (`app.baaki`) — Offline-First Personal Finance & Net Worth Tracker

> **100% offline. Zero `INTERNET` permission. Zero cloud telemetry.**  
> Track UPI & card spends, category budgets, bills/EMIs, IOUs, and true net worth completely inside local encrypted storage on your device.

[![Google Play](https://img.shields.io/badge/Google%20Play-Potnis-7C3AED?style=for-the-badge&logo=google-play)](https://play.google.com/store/apps/details?id=app.baaki)
[![Android APK](https://img.shields.io/badge/Releases-Android%20%26%20iOS%20IPA-10B981?style=for-the-badge)](./releases)

---

## Why Potnis?

Most expense trackers require uploading your SMS inbox or banking history to remote servers. **Potnis never asks for internet access on Android release builds (`INTERNET` permission stripped from `AndroidManifest.xml`), never backs up raw database files to Google Auto Backup (`allowBackup="false"`), and keeps all analytics and SQLite storage local.**

> **Latest:** v1.7.2 (build 27) was published to Google Play on 27 Dec 2026; v1.7.3 is in testing. See the [changelog](./CHANGELOG.md).

### Key Features

- **One payment, one entry (1.7):** bank SMS, UPI-app alerts and Truecaller notices for the same payment are merged using the UPI/bank reference, so nothing is counted twice.
- **Per-entry notifications with Undo (1.7):** every new entry can notify you with Undo and Change category buttons.
- **Statement import (CSV, PDF incl. Kotak, Excel .xlsx and .xls), card cycles, multi-currency totals (1.7).**
- **Scan for missed alerts, paste a bank SMS, subscriptions view, app lock for widgets (1.7.3, in testing).**
- **Real-Time Bank & UPI Capture (Android):** Extracts debits, credits, balances, and merchant names directly from local notification alerts in device memory.
- **Apple Shortcuts Quick Entry (iOS):** Pre-fill expenses via `potnis://quick-add?amount=...&merchant=...&cat=...` URL triggers + CSV/PDF import.
- **Multi-Form-Factor Adaptive UI:** Native responsive layout across **Phones**, **Tablets** and **Android Desktop** (adaptive `NavigationRail`, Master-Detail Ledger inspector, keyboard shortcuts `Ctrl+1..5` & `Ctrl+N`).
- **11 Live Home-Screen Widgets:** Safe-to-Spend ring, quick-entry keypad, next-bill countdown, budget rings and bars, week bars and no-spend streak, recent ledger, bills & IOUs due, and a net worth snapshot with a 1-tap privacy mask. With app lock on, widgets show masked values.
- **Interactive Smart Notifications:** Answer right from the shade (`✓ Category`, `Switch category`, `Add quick note`, `Mark Bill Paid ✓`, `Mark IOU Settled ✓`), plus budget milestone & spend-spike alerts.
- **Duolingo-Style Collectible App Faces:** Switch between **Potnis Classic**, **Winter Mint**, **Diwali Diya**, **Matcha Zen**, **Cyber Pulse**, and **Founder Orbit** to transform your in-app mascot and home-screen icon.
- **True Net Worth & Planning:** Derived multi-account balances (`SAVINGS`, `CURRENT`, `CREDIT_CARD`, `WALLET`, `CASH`), Recurring Bills/EMIs, Lend & Borrow IOUs, and Savings Milestones.

---

## Downloads & Distribution

- **Android (Google Play):** Search **Potnis** (`app.baaki`) or grab signed `.apk` releases from the [Releases](../../releases) tab.
- **iOS (Direct Sideload — No App Store Required):** Follow [INSTALL_IOS.md](./INSTALL_IOS.md) using **AltStore**, **SideStore**, or **Sideloadly**, or add our [AltStore Source JSON](./altstore-source.json).

---

## Privacy & Security

Read our full offline commitment in [PRIVACY.md](./PRIVACY.md).

## Roadmap & Release History

- [CHANGELOG.md](./CHANGELOG.md)
- [ROADMAP.md](./ROADMAP.md)
