# HomeLedger v2.1.1

This package includes both versions of the same privacy-first household finance planner:

- **Standalone:** `HomeLedger_v2.1.1.html`, a browser-openable single file. The HTML/CSS/JavaScript app is self-contained.
- **Installable web app:** `installable (github ready)/`, an offline-capable PWA package for HTTPS or localhost. It is **not** a native Windows `.exe` installer.

## What's new in 2.1.1

- HomeLedger name, house-ledger emblem, custom navigation icons, browser and installed-app icons. No financial workflow changes. Existing custom planner titles are preserved; the old factory default displays as HomeLedger. The legacy JSON app identifier and storage keys are retained for compatibility.

## Previous changes in 2.1.0

- **One Archive:** Settings → Archive → People, Paychecks, Saved Months. Archived people remain editable. Paycheck archive still supports filters, restore, CSV, JSON, print. Saved Months opens historical calendar snapshots.
- **Settings → Appearance:** theme selector now belongs in Settings, not the footer.
- **Settings → About:** product purpose, version and requested creator Linktree page, with framework credit. App footer removed.
- **Settings → How to Use:** 61 detailed, searchable, offline help topics. Enter everyday phrases like “how to add someone”, “restore one profile”, or “print the calendar”; filter topics; expand steps and jump straight to relevant screens.

## Existing features retained

Smart Calendar home, Monthly List, two-page landscape calendar/list printing and PDF exports, historical snapshots, multi-person household income, bills/loans/debt, optional shared-bill contribution amounts, autopay, partial payments, per-check manual reserves, confirmed saved funds, rolling paycheck plan, year overview, Dashboard, individual and full-household JSON backup/restore, archived people and checks, original export/CSV functionality, basic calculator, install support, and privacy-first local persistence.

## Backups and upgrading

**Before switching versions, export and safely save a complete JSON backup.** The underlying data key is unchanged from v2.0.0: `p8riot.householdFinance.v2`; schema stays 9. However, opening another file path or site can expose a different browser storage origin. Use **Settings → Data & Backups → Import Backup** when necessary.

An entire-household backup includes all archived people and saved records. A selected-person backup can merge a profile without replacing other members’ information. Downloaded PDFs are printable/readable reports, not restore files.

## Installable web app

Serve the **contents** of `installable (github ready)/` together, keeping `index.html`, `manifest.webmanifest`, `service-worker.js`, all icons and image names intact. Open under HTTPS or localhost. Version 2.1.1 has a new cache key; browser update timing and installed-mode operation must be checked on the user's Windows environment.

## Notes

- The planner never automatically initiates financial transactions or verifies that an autopay has cleared.
- JSON backups and PDF reports may include private financial information and are not encrypted.
- This release was automatically tested in simulated Chromium, and needs final live Windows/device validation (see `QA_REPORT.md`).
- The original supplied v2.1.0 ZIP remains the rollback option with a matching backup.
