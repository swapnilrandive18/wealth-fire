WEALTH & FIRE TRACKER - HOME-SCREEN APP (PWA)  -  version 10
============================================================

WHAT CHANGED IN THIS VERSION
  - Redesign + reorganisation: new Home (hero net-worth card with trend line, progress rings, checklist + milestones side by side, portfolio bars vs target, trend chart switcher).
  - Every tab has a clear title; Health check grouped into Retirement & savings / Protection & debt / Portfolio & goals.
  - Portfolio tab now has: Allocation | Invest plan | Stocks & funds (holdings entry moved here). Settings: Appearance and Backup moved to the bottom.
  - Home: ONE clear headline (retire at X: funded / runs out at age Y / earliest age / extra saving needed); alerts merged into the 'This month' checklist.
  - Monthly expense entry REMOVED. Your yearly living expenses (Settings) is the only expense input; the app estimates your real spending automatically from how your corpus grows (Plan > Health check).
  - Update > Holdings: new months are PRE-FILLED from last month (EPF/NPS add your monthly amount; loan drops by one EMI). Only edit what moved; slow-moving items are collapsed.
  - FIX: monthly investment amount was understated when the first financial year is partly over (it now divides correctly).
  - Simplified to 4 tabs (Home, Update, Plan, Portfolio); Settings is the gear icon at top right.
  - Home has a 'This month' checklist. Plan = FIRE plan + Health check. Portfolio = Allocation + Invest plan.
  - NEW: loan balance in Update -> true net worth (assets minus loans); emergency fund + insurance check; loan insights.
  - Update tab has a new 'Savings / liquid funds' field and a 'Home loan outstanding' field.
  - NEW executive look: refined typography, hairline cards, navy/gold palette, underline tabs, new app icon.
  - After updating, delete the old home-screen icon and re-add it (Safari > Share > Add to Home Screen) so iPhone picks up the new icon.
  - NEW Insights tab: FIRE target deviation, savings rate, allocation deviations, upcoming goal funding, stock overexposure and fund underperformance.
  - Stocks/funds are optional: enter them at the bottom of the Insights tab (they are saved with your data and in backups).
  - Years are now FINANCIAL YEARS ending in March (shown as FY27 = Apr 2026 - Mar 2027).
  - Your birth month/year (Mar 1994) and your saved settings + Dec-2026 holdings are built in as the app's DEFAULTS.
  - Age is worked out automatically from your birth year/month and your latest logged month.

PRIVACY WARNING
  This copy of index.html contains YOUR real numbers (income, expenses, holdings) as defaults.
  On a public GitHub Pages site, anyone who gets the link (or reads the repo) can see them.
  Options: keep the repo/link to yourself, make the repo private (GitHub Pages on private repos needs a paid plan),
  or replace the defaults with neutral ones and use "Import backup" instead.

FILES (upload these 6 to the repo, replacing the old ones)
  index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, apple-touch-icon.png
  my-data-backup-PRIVATE.json = backup of the same defaults. Do NOT upload it.

UPDATING AN EXISTING INSTALL
  1. Replace the 6 files on GitHub (commit changes), wait ~1 minute.
  2. On the phone, open the app, close it fully, open again (twice) so the new version loads.
  3. If you had saved data before, the app keeps YOUR saved copy and only fills new fields from the defaults.
     To make the new defaults take effect, Settings > Backup & restore > Import backup > my-data-backup-PRIVATE.json
     (this replaces what is currently saved).

NEW INSTALL
  Open the GitHub Pages link in SAFARI > Share > Add to Home Screen. Open it from the icon.

KEEP YOUR DATA SAFE
  Data lives only inside the app on your phone. Use Settings > Export backup regularly and keep the file in iCloud Drive.

FUTURE UPDATES
  After changing files, edit sw.js and bump "wealth-v10" to "wealth-v11" so phones pick up the new version.
