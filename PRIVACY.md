# Privacy Commitment

Potnis is engineered so your financial life never leaves your hardware unless you explicitly export an encrypted `.potnis` backup file, CSV, or password-protected PDF.

1. **No Network Collection:** Release builds omit all cloud analytics, ad SDKs, crash telemetry uploads, and background sync endpoints.
2. **Encrypted Local Exports Only:** Backups use AES encryption with your chosen passphrase.
3. **Device-Local Processing:** Merchant normalization, rule categorization, safe-to-spend calculations, budgets, bills, and net worth run 100% inside local SQLite (`expensetracker.sqlite`).
4. **Auto-Backup Opt-Out:** Android sets `android:allowBackup="false"` so Google Drive never silently copies your ledger.
5. **No Internet Permission (Android release):** the release build declares no `INTERNET` permission, so it cannot send data even by mistake. The extra permissions added by the 1.7.3 background capture check (`WAKE_LOCK`, `ACCESS_NETWORK_STATE`, `FOREGROUND_SERVICE`, merged in from WorkManager) do not collect or transmit anything.
6. **You Decide What Is Shared:** pasted bank messages, imported statements and the "Export anonymised samples" file stay on the device. The samples export writes a redacted file and opens Android's share sheet; Potnis sends nothing itself.

