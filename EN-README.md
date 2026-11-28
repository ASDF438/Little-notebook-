# Little-notebook-
A small ledger, nothing fancy, but its performance is decent...
                                          ZH-README   EN—README

Little Ledger
A lightweight desktop ledger app for bookkeeping only, with no distractions
Windows Desktop App · Liquid Glass UI · All data stays locally on your device
Little Ledger icon
Little Ledger main interface
Little Ledger statistics interface
Download Installer · User Guide · Build from Source · License

What is this
A tiny bookkeeping tool. Open it to log an entry, check records and run calculations — nothing extra.
- Transaction Logging: Record income or expense entries with category, note and date; press Enter to save instantly
- Statistics View: Switch between weekly / monthly / yearly views. Income, expense and net savings are shown on one screen, paired with trend charts and category proportion breakdowns
- Calculator: Compute how much you will accumulate after years of regular monthly deposits; calculate how many months you need to reach a savings target
- Liquid Glass Interface: 5 color schemes with light and dark modes. Background and layout are fully customizable
- Offline-First: Data stored locally. Supports JSON import and export; no network connection or cloud uploads
- One-Click Installation: Standard Windows installer with setup wizard, desktop shortcut and uninstall entry

Download
Go to the Releases page to download the latest LittleLedger-x.y.z-Setup.exe.

Project Information
System Requirements
Windows 10 / 11, 64-bit
Installer Size
Approximately 78 MB (includes Electron runtime)
Installation
Double-click the exe file → select install location → finish. Administrator privileges are not required.
Signature Status
Unsigned. On first launch, Windows may warn of an "unknown publisher". Click "More info → Run anyway" to proceed.
Data Storage
%APPDATA%\LittleLedger. Uninstalling the application will not delete your ledger data.

User Guide
Log an Entry
Select Expense / Income at the top, enter the amount, choose category and date, then press Enter. The amount field clears automatically after saving and keeps focus for continuous entry. Existing entries in the list can be edited or deleted (deletion requires double confirmation).

View Statistics
Toggle between weekly / monthly / yearly views and navigate forward or backward across periods. The four key metrics are income, expense, net savings and savings rate (net savings ÷ income). Below are daily or monthly trend charts, followed by category proportion charts.

Calculator
For Regular Savings: Input monthly deposit amount, saving duration in years and annual interest rate. It calculates total principal and interest at maturity, with separate breakdowns (estimated using end-of-month deposits and monthly compound interest). For Savings Target: Reverse calculation — enter your target amount and monthly deposit to get the required number of months.

Change Theme, Background and Layout
Click the gear icon in the top-right corner:
Group
Adjustable Options
Theme Color
Indigo / Ochre / Teal / Wine Red / Charcoal Gray, plus light / dark modes
Background
Follow Theme / 4 preset ambient styles / Solid color / Custom image / Custom video
Layout
Font size, interface density, font family, page order, display priority of income and expense

All settings are saved locally and persist after restarting the app. Custom images and videos are stored in the browser IndexedDB, accessible only on this device.

Uninstall
Choose any of the three methods:
1. Inside the app: Settings → Uninstall → Uninstall Little Ledger (double confirmation required)
2. Desktop or Start Menu: Uninstall Little Ledger shortcut
3. System: Settings → Apps → Uninstall Little Ledger

Uninstall removes only program files. Your ledger data remains intact and can be accessed again after reinstallation.

Build from Source
Node.js 18 or newer is required.
git clone <repository URL>
cd xiaozhangben
cd desktop
npm install
npm start          # Run locally for preview
npm test           # Run unit tests for the uninstaller
npm run dist       # Build the installer; outputs saved to desktop/dist/

npm run dist automatically syncs the ledger/ directory into desktop/renderer/ before packaging. You only need to edit frontend source files inside ledger/.

Directory Structure
ledger/                     Frontend source (can run directly by opening index.html in browser)
├─ index.html
└─ assets/
├─ styles/
│  ├─ theme.css          Design tokens: 5 color schemes × light/dark modes
│  ├─ app.css            Layout and component styles
│  ├─ glass.css          Base glass layer
│  └─ liquid.css         Liquid glass layer (loaded last to override styling)
└─ js/
├─ utils.js              Pure functions for monetary values (stored in cents), dates and periods
├─ store.js              Data layer + swappable storage adapter
└─ app.js                View rendering and interaction logic

desktop/                    Electron packaging project
├─ main.js                  Borderless transparent window + app:// protocol handler
├─ preload.js               Exposes minimal window controls: minimize / maximize / close / uninstall
├─ lib/uninstaller.js       Uninstaller logic (pure function with unit tests)
├─ scripts/sync.js          Sync ledger/ content into the build package
├─ test/uninstaller.test.js Unit tests
├─ build/
│  ├─ icon.png              512×512 application icon
│  └─ installer.nsh         Custom NSIS script: creates "Uninstall Little Ledger" shortcut
└─ dist/                    Build artifacts (not committed to repository)

Switch Between Local and Cloud Storage
Business logic interacts only with the Store layer, and Store communicates only with the storage adapter. To enable cloud storage, implement the same five methods (list / putAll / getSettings / saveSettings / ready) to replace LocalAdapter. No changes to app.js are needed.

Automatic Release Build
The repository includes a GitHub Actions workflow (.github/workflows/release.yml): pushing a tag starting with v* triggers automatic Windows installer building and uploads the package to Releases, with download links available immediately after completion.

Design Tradeoffs
- All monetary values are stored as integers in cents and converted to yuan only for display, eliminating floating-point accumulation errors
- No frontend frameworks or build pipelines; static files only, runnable directly by opening index.html
- True backdrop-filter is applied only to large surfaces (window, panels, cards). Small UI elements use semi-transparent colors plus inner shadows to simulate glass, preventing excessive blur and frame drops
- Glass effects require underlying shapes: backgrounds include rings, light streaks and color blocks. An extra decorative layer inside the window simulates refraction on cards
- Pages are loaded via the custom app:// protocol instead of file://, as localStorage may not work properly under file:// in some environments

Feedback
Open an Issues ticket if you encounter bugs or request new features.

License
MIT
