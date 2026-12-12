# Installing Potnis on iPhone & iPad (Direct Sideload — No App Store)

Potnis for iOS is distributed independently as an unsigned `.ipa` (`Potnis-iOS-unsigned.ipa`) via GitHub Releases so you keep full offline control without Apple App Store tracking.

---

## Option 1: AltStore / SideStore (Recommended — Easy 7-Day Auto Refresh)

1. Install **SideStore** (no PC needed after setup) or **AltStore** on your iPhone/iPad following [sidestore.io](https://sidestore.io) or [altstore.io](https://altstore.io).
2. Either:
   - **Add Source URL (auto-updates):** Open AltStore/SideStore -> **Sources** -> **+** -> paste `https://raw.githubusercontent.com/harsh-pandhe/ExpenseTracker/main/altstore-source.json`, then tap **GET** on **Potnis**.
   - **Manual IPA:** Download `Potnis-iOS-unsigned.ipa` from [Releases](../../releases), open in **Files**, and share it to **AltStore / SideStore**.

## Option 2: Sideloadly (Windows / macOS)

1. Download **Sideloadly** ([sideloadly.io](https://sideloadly.io)) and connect your iPhone over USB.
2. Drag `Potnis-iOS-unsigned.ipa` onto Sideloadly, enter your Apple ID for free personal signing, and click **Start**.
3. On your iPhone go to **Settings -> General -> VPN & Device Management** and **Trust** your Apple ID profile.

---

## Apple Shortcuts Automation (iOS Transaction Triggers)

Because iOS does not allow third-party apps to read bank notifications silently, Potnis supports deep-link URL triggers:

```text
potnis://quick-add?amount=450&merchant=Blue%20Tokai&cat=food
```

Supported parameters:
- `amount`: numeric amount (e.g. `249.50`)
- `merchant`: payee/merchant name
- `cat`: category key (`food`, `groceries`, `transport`, `shopping`, `bills`, `subscriptions`, `health`, `entertainment`, `transfers`, `cash`, `income`, `other`)
- `type`: `EXPENSE` (default) or `INCOME`

Trigger it from Apple **Shortcuts** when tapping Apple Pay Wallet, double-tapping the back of your iPhone, or pressing the iPhone Action Button.
