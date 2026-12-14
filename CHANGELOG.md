# Changelog

## v1.6.1 (Build 13)
- **Payments no longer counted twice.** A payment alerted by both your bank SMS and PhonePe/GPay is stored once, and doubles already in your ledger are merged on first launch, so In/Out totals stop inflating.
- **Real names, proper capitalisation.** No more "your linked bank account", "Unknown" or raw handles. IRCTC reads "IRCTC"; coffee is Food; people you pay are Transfers; bank fees are "Bank charges".
- **Only real money movements are recorded.** Refunds merely "initiated", debits that "will be debited", card bill reminders and card-payment receipts are ignored.
- **IMPS/NEFT transfers** ("transferred from your A/c to ...") are now captured.
- **More reliable background capture:** Android is asked to reconnect after a disconnect or an app update. Truecaller (only notifications with an amount), BHIM, Freecharge and MobiKwik are also watched.

## v1.6.0 (Build 12)
- Flow-made art, three new home-screen widgets (Next Bill, Budget Rings, No-Spend Streak), Alerts and Profile hub, guided spotlight tour, editable bills and IOUs, a "How to use Potnis" page, per-type notification channels.
- Better bank alert parsing (SBI "debited by", cleaner merchant names, card alerts name the merchant).

## v1.5.0 (Next Major Release)
- **Adaptive Multi-Form-Factor UI:** Full support for Tablets, Android Desktop, and Android XR spatial windows (`NavigationRail`, Master-Detail Ledger inspector, side-by-side Category & Trajectory Insights, 2-column Planning grid, `Ctrl+1..5` & `Ctrl+N` shortcuts).
- **6 High-Utility Home-Screen Widgets:** Safe-to-Spend Gauge, Quick Entry + Category Shortcuts bar, Monthly Budget Bars, Bills & IOUs Due Soon, Recent Ledger + Review Queue, and Net Worth Snapshot with instant on-widget privacy toggle.
- **Interactive Smart Notifications:** 1-tap category switch, inline Quick Note replies, interactive `"Mark Paid ✓"` bill reminders, interactive `"Mark Settled ✓"` IOU check-ins, and quiet-day check-ins + Spend Spike & Budget Milestone alerts.
- **Collectible App Faces:** Switchable Duolingo-style personas (`Potnis Classic`, `Winter Mint`, `Diwali Diya`, `Matcha Zen`, `Cyber Pulse`, `Founder Orbit`) updating both in-app badge and Android launcher icon.
- **iOS Sideloading Support:** Unsigned `.ipa` CI pipeline for AltStore / SideStore / Sideloadly, Face ID unlock support, and Apple Shortcuts `potnis://quick-add` URL trigger support.
- **Android Vitals & Performance:** Backward-compatible `enableEdgeToEdge()` and R8 full-mode shrinking (~31% DEX reduction).

## v1.4.1 (Build 9)
- Dedicated Transactions Ledger with search, All/Out/In filters, swipe actions, and quick-entry keypad.
- Redesigned Home Dashboard, Insights Health Pulse, and Planning/Lend & Borrow screens.
- Improved Indian bank & UPI notification capture, decimal input, and Net Worth guidance.
