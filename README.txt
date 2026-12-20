CashFlow Personal Edition v0.3.5.1 — Pre-Native Test Edition

INSTALLATION
1. Export a private JSON backup of your current records.
2. Extract this ZIP and upload index.html, sw.js and README.txt (or all seven files) to the existing GitHub Pages repository root. Do not upload the ZIP or any private backup.
3. Commit changes to the existing branch. Once deployed, close/reopen the installed app; if necessary, refresh the existing CashFlow URL in Chrome.
4. Do not uninstall or clear browser storage. This version retains cashflow-v1 and the version-1 backup schema.

CHANGES
- Rebuilt home screen: centered metallic Performance brand, account selector and current balance; separate adaptive Safe-to-Spend card; calendar month navigation and aligned daily balances.
- Daily/Weekly/Monthly independent display settings. Monthly allowance covers the remaining calendar month, limited to the forecast horizon. The allowances overlap.
- Safe-to-Spend heading opens Financial Intelligence; amounts open calculation details; gear opens the same dedicated Financial Intelligence settings page as the Settings menu. Save/Back return to the originating page, with unsaved-change confirmation.
- Accounts and Settings are independent pages. Settings are grouped into Financial Planning, Personalization, Data & Security, Application. Existing financial records are retained by the settings reset; undo restores the saved preference snapshot.
- Revised pointer handling for daily and register reordering. Suppresses the subsequent edit click, persists ordering and moves the existing row rather than rebuilding the open dialog.
- Basic savings strategies and individual-account shortage warnings: conservative expense-before-income timing; additional savings allocation of 0/15/30/60% or custom percentage from the modeled daily allowance. Savings Focused (30%) is the default when a strategy has not been selected. No bank connection or automatic movement of funds. Account-level variable expense allocations and minimum reserves are not fully implemented.
- Searchable introductory guide, release notice, updated cache version, selected typography corrections, current account balances on the Accounts page.

VALIDATION
JavaScript syntax checked. Browser tests in desktop Chromium with a mobile viewport and simulated touch input, using injected local content and isolated fictional records with an in-memory storage adapter (direct browser URL navigation blocked in the test environment). Passed: dashboard, contextual settings save/return, unsaved discard, separate Accounts and Settings, daily and register drag/reorder, reopen and saved order checks, normal transaction edit tap, calculator apply, settings reset/undo preserving records, individual account shortage despite positive combined balance, Light theme, generated XLSX opened by openpyxl with numeric values. No page errors during these tests. Actual Android/PWA navigation, service worker deployment, real localStorage persistence across app restarts and real-record migration require device testing.

KNOWN LIMITATIONS
Not a finished stable release. Advanced adaptive financial coaching, full goal planning, dedicated subcategory management, complete report/export workbook sections, universal currency formatting, fully layered editor navigation, automatic external backups, full proofreading, accessibility and long-history performance testing remain incomplete. Interactive coaching currently uses detailed guidance. Privacy setting masks home screen amounts only; not a security lock. Browser Back exit is best effort, not a native Android Activity exit. External backup files are not created by local snapshots. Existing limitations in earlier transaction and transfer editors still apply. Forecasts are estimates and depend on accurate records, future posting, scheduled payments and reserves. Test on a private backup before relying on recommendations.
