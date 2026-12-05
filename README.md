# Mi Dinero

A mobile-friendly personal money manager for checking and savings accounts.

## Current foundation
- Dashboard with combined account balance
- Unlimited checking and savings accounts
- Individual account registers
- Deposits and expenses
- Transfers between accounts
- Cleared/uncleared transaction tracking
- Transaction history and search
- Light, dark, and system themes
- JSON backup and restore
- Local on-device storage

## Publish
Upload every file in this folder to the root of a GitHub repository, enable GitHub Pages from the `main` branch and `/ (root)`, then open the HTTPS Pages URL in Chrome.

## Important
Data is stored in the browser on the device. Export JSON backups regularly. Clearing browser/app data can erase locally stored records.


## Bill Reminders
Add one-time or recurring bills, track upcoming and overdue due dates, and mark bills paid. Marking a bill paid records an expense in the selected account register. Recurring bills advance to the next due date. Bill reminders are stored in local app data and included in JSON backups.


## Safer backup and restore (v3)
Backups include accounts, transactions, bill reminders, payment histories and theme. Restore validates the file before changing data and automatically downloads a safety backup first. Choose REPLACE to replace current data or MERGE to combine accounts/transactions/bills by ID. Older bill backup fields such as dueDate are normalized to due. A merge keeps existing records and adds records absent from the current device.

## Payment History (v5)
The Bills screen now separates unpaid upcoming/overdue reminders from a Payment History section. Payment History lists each saved payment with the bill name, date, amount, and account when the backup recorded one. Existing payment entries are displayed from the saved bill `payments` arrays; this feature does not delete or rewrite those entries.
