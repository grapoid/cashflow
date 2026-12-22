CASHFLOW PERSONAL EDITION
Version 0.3.6 | Validation Build A
Final Pre-Native Validation Edition (candidate)

INSTALL / UPDATE
1. Save an independent, private JSON backup and verify it is available.
2. Extract this ZIP. Upload index.html, sw.js, README.txt and User_Guide.pdf
   to the existing application repository root, replacing the old files.
   Alternatively upload all eight application files together.
3. Open the deployed site and refresh it, then close and reopen CashFlow.
   Check About for version 0.3.6. Do not uninstall or clear browser storage.
4. Open Financial Intelligence > Review Account Setup (or the Home setup
   prompt). Review all accounts before using Safe-to-Spend. Assign account
   purpose, spending eligibility, warning preference, preferred balance,
   any additional expenses not already recorded, optional monthly limit,
   and the expected order of same-day payments and deposits.
5. Confirm account balances and recurring schedules against your records.

WHAT CHANGED
Separate account forecasts and spending eligibility; distinct warnings for
negative balances, same-day timing risks and preferred balances; traceable
period-specific allowances; guided account setup; variable recurring income
and expenses; until-paid-off schedules with actual balance confirmation;
recurring deletion options; notification read/dismiss/open behavior; fixed
navigation header; X-only bullet-based information popups; frequency labels;
default subcategory bullets; editable payee defaults and budget rollover;
updated offline User Guide.

IMPORTANT
Forecasts depend on accurate, complete records. CashFlow does not connect to
banks or move money. Daily, weekly and monthly allowances overlap and should
not be added. Planning allowances assume spending is spread over the chosen
period; large purchases need their own What-If check. Calendar recorded
balances may differ from planning forecasts that include estimated expenses
and exclude overdue unconfirmed income. Until-paid-off forecasts assume no
additional interest or fees; update the actual amount owed after payments.

VALIDATION STATUS
41 scripted checks passed; 25 main/settings screens rendered in simulated
mobile Chromium. Independent reconstruction of a seven-account scenario
matched daily minimum and ending balances to the cent. Ten deterministic
scenario groups and 1,000 seeded randomized capacity-safety cases passed.
Excel test workbook opened with 14 sheets and two charts. These are not
installed Android tests. Device migration, offline service worker operation,
secure-origin encrypted backup round trips, exhaustive financial edge cases,
full app-wide proofreading and long-term performance still require validation.
Advanced adaptive optimization, custom-colored vector icons and some prior
requirements are not fully closed. APK-only security, widgets and background
services remain separate. Do not rely exclusively on this validation build
for actual spending decisions. See User_Guide.pdf and the separate release
verification report.

PRIVACY
The ZIP contains application files only, not personal financial data.
Never upload a personal backup to the public repository.
