# Changelog

## v1.7.0 (Build 17) — in Google Play review
- **Livelier widgets.** Safe-to-spend shows a glowing progress ring beside the numbers, with a 14-day spending trend on wider sizes; the Month widget adds in/out bars and a trend line.
- **Notifications you control.** A notification for each new entry (amount, merchant, category) with Undo and Change category buttons, plus a settings page to choose what you get.
- **One payment, one entry.** A payment reported by several sources (bank SMS, UPI-app alert, Truecaller) is matched by its UPI/bank reference first, then by amount and a time window, and stored once with the best name and category. Incoming payments are no longer read as expenses.
- **Smarter categories and names.** People you pay stay in Transfers; short keywords match whole words only; "Paid ₹300 to <shop>" alerts get the shop name; real bank messages whose payee contains words like "Limited" or "Recharge" are no longer dropped as ads.
- **Import bank statements** (CSV or PDF; HDFC, SBI, ICICI, Axis, Kotak) filling in only what capture missed, with the account you pick.
- **Refunds paired with the original spend**, **credit card billing cycles** with due-date reminders, and **multiple currencies in one total** (foreign accounts count toward net worth at your saved rate).
- **Capture health** shows what was read and from where, and flags entries that need a check.
- Status: submitted to Google Play on 24 Dec 2026 and awaiting review; it is not yet available to everyone.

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
