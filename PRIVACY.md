# Privacy Commitment

Potnis is engineered so your financial life never leaves your hardware unless you explicitly export an encrypted `.potnis` backup file, CSV, or password-protected PDF.

1. **No Network Collection:** Release builds omit all cloud analytics, ad SDKs, crash telemetry uploads, and background sync endpoints.
2. **Encrypted Local Exports Only:** Backups use AES encryption with your chosen passphrase.
3. **Device-Local Processing:** Merchant normalization, rule categorization, safe-to-spend calculations, budgets, bills, and net worth run 100% inside local SQLite (`expensetracker.sqlite`).
4. **Auto-Backup Opt-Out:** Android sets `android:allowBackup="false"` so Google Drive never silently copies your ledger.
