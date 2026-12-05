# Mi Dinero — Fresh GitHub Pages package

This package is a complete static web app. Upload the **contents of this folder** to the **root** of `SavageLore81/Mi-Dinero` (not the folder itself).

## Required filenames

- `index.html` — must be all lowercase; GitHub Pages looks for this exact name.
- `service-worker.js`
- `manifest.webmanifest`
- `icon.svg`
- `icon-192.png`
- `icon-512.png`

## Important deployment fix

The repository previously had `Index.html` with a capital `I`, while `index.html` had been deleted. GitHub Pages does not treat those names as the same file. Delete the old capitalized `Index.html` and upload this package's lowercase `index.html` to the repository root.

In GitHub Pages settings, use branch `main` and folder `/ (root)`.

## Data safety

The app keeps using the existing browser storage key `mi-dinero-zfold-v1`; this preserves the data already stored by the current app on the same device and website origin. Do not clear browser/app storage or uninstall the installed app as part of this update. Export a JSON backup before deployment if the app currently opens and your records are accessible.

Backups include accounts, transactions, bills, bill payment history, theme, and the backup-reminder timestamp. Restore offers `REPLACE` or `MERGE` and automatically exports a safety backup before changing current data. A backup reminder appears every 30 days and cannot be disabled.

## Included features

- Multiple checking and savings accounts
- Negative or positive opening balances
- Account registers, deposits, expenses, transfers
- Cleared/uncleared transactions
- Transaction history and search
- Light, dark, and system themes
- Bill reminders with categories and edit/delete
- Separate Overdue Bills and Upcoming Bills lists
- One-time, weekly, every-two-weeks, monthly, quarterly, and yearly bills
- Mark-paid workflow, account expense recording, recurring due-date advancement, and payment history
- JSON export/import with merge/replace and pre-restore safety backup
- 30-day backup reminder

