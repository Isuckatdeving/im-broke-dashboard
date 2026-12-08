# 💳 FinPulse — Personal Finance & Overdraft Guard

**🌐 Live App:** [https://isuckatdeving.github.io/im-broke-dashboard/](https://isuckatdeving.github.io/im-broke-dashboard/)

A single-file, local-first, mobile-friendly personal finance dashboard for categorizing expenses, tracking recurring bills, forecasting cash flow up to 12 months out, and preventing overdrafts — powered by **IndexedDB (Dexie.js)**, **Chart.js**, and **Google Gemini AI**.

---

## 🔒 100% Free, Private & Local-First

Unlike subscription budgeting apps that require linking your bank credentials through third-party aggregators, FinPulse runs completely locally in your browser:

- **No bank logins, no subscriptions, no ads** — just drop in a bank CSV export and go.
- **Zero tracking or external servers** — all transactions, balances, recurring bills, settings, and chat history live privately on your device inside your browser's **IndexedDB (`FinPulseDB`)**.
- **Bring Your Own Key (optional)** — the AI Financial Assistant uses your own **Google Gemini API key** (free tier available at [aistudio.google.com](https://aistudio.google.com), no credit card required), stored locally in IndexedDB and sent only directly to Google's API when you chat.

---

## 🚀 Quick Start

1. **Open the Dashboard:**
   * Launch the live app at **[https://isuckatdeving.github.io/im-broke-dashboard/](https://isuckatdeving.github.io/im-broke-dashboard/)** (or double-click [index.html](index.html) locally in any modern browser — no Node.js, Python, or build step required).
2. **Import Your Bank CSV:**
   * Drag and drop your bank CSV export (e.g., `ExportedTransactions.csv`) onto the landing zone, or click **Import CSV** in the top bar.
   * **Safe Incremental Imports:** Every row is deduplicated by `Transaction ID`. You can freely upload older history or newer monthly statements later — FinPulse merges them automatically, recalculates your balance timeline, and preserves your recurring bills and manual edits.
   * Once imported into IndexedDB, you can safely delete the original CSV file from your desktop.
3. **Configure Your Buffer & Gemini AI (Optional):**
   * Click **⚙️ Settings & AI Key** to adjust your **Overdraft Safety Buffer** (default **\$200**, adjustable or toggleable on/off), verify your auto-detected paycheck schedule, and paste your **Google Gemini API key**.
4. **Back Up or Transfer Your Data:**
   * Open **⚙️ Settings → IndexedDB Data Management** to download a timestamped JSON backup (`FinPulse-Backup-YYYY-MM-DD.json`) or restore it on another browser or device. You can also export your cleaned/edited data back out via **Export CSV** on the **Transactions** tab.

---

## 📱 Install as an App on Your Phone

You can install FinPulse straight to your Home Screen so it launches **full-screen with its own FinPulse app icon** — no app store required:

- **Android (Chrome):**
  1. Open [https://isuckatdeving.github.io/im-broke-dashboard/](https://isuckatdeving.github.io/im-broke-dashboard/) in **Chrome**.
  2. Tap the **`⋮`** menu in the top-right corner.
  3. Tap **Add to Home screen** (or **Install app**) → **Add**.
- **iPhone / iPad (Safari):**
  1. Open [https://isuckatdeving.github.io/im-broke-dashboard/](https://isuckatdeving.github.io/im-broke-dashboard/) in **Safari**.
  2. Tap the **Share** button (square with an up arrow).
  3. Scroll down and tap **Add to Home Screen** → **Add**.

> **Syncing between Desktop & Phone:** Because IndexedDB is stored locally per device/browser, use **Export JSON Backup** on one device and **Restore JSON** on the other whenever you want to sync your transactions, bills, and settings.

---

## 🤖 Setting Up Google Gemini AI (Free Tier)

The **AI Assistant** tab lets you ask plain-English questions about your finances and even **directly edit your transactions** in IndexedDB.

1. Visit **[aistudio.google.com](https://aistudio.google.com)** and sign in with your Google account.
2. Click **Get API key** → **Create API key** (no paid billing account needed for personal free-tier usage).
3. In FinPulse, open **⚙️ Settings & AI Key** and paste your key (starts with `AIzaSy...`).
4. Click **`↻ Fetch Available Models`** to load the exact Gemini models enabled for your key (e.g., `gemini-3.1-flash-lite`, `gemini-3.8-flash`, `gemini-3.1-pro-preview`, or a custom model ID).
5. Click **`⚡ Test API Connection`** to verify round-trip speed, then click **Save Settings**.

---

## ✨ Features

### 📊 Overview Dashboard & Extended Cash Flow Forecast
- **4 Live KPI Cards:**
  - **Latest Balance** with color-coded health status (*Safe*, *Below Buffer*, or *Overdrawn*).
  - **Safe Daily Spend** — calculates `($Balance − $Buffer) ÷ Days Until Next Payday` and highlights in green or amber compared to your actual daily burn rate.
  - **Total Outflow** & 60-day daily burn rate.
  - **Net Cash Flow** (Inflow vs. Outflow) with global timeframe filtering (*All Time*, *30 / 60 / 90 Days*, *This Month*, *Last Month*).
- **Balance Timeline & Forecast (21 Days up to 12 Months):**
  - Extend projections to **21 Days, 1, 3, 6, 8, 10, or 12 Months**, and toggle between **History + Forecast** and **Forecast Focus** modes.
  - Draws reference lines for **\$0 Overdraft** (red) and your configurable **Safety Buffer** (amber).
  - **Two-Layer Smart Forecast Engine:** Scheduled recurring bills drop your balance on their exact day of the month, while non-bill variable daily spending is calculated *excluding* tracked bills so nothing is double-counted (toggleable on/off to test fixed-bills-only scenarios).
- **Color-Coded Bill Dots & `$` Paycheck Icons:**
  - **Auto-Detected Paychecks (Solid Emerald `$`)** and **Projected Future Deposits (Dashed-Ring Emerald `$`)** appear directly on the balance line with projected deposit amounts from your CSV.
  - **Recurring Bills** (Mortgages, Education, Utilities, Telephone Services, Online Services, etc.) appear as color-coded dots on both past actuals and future forecast dates.
  - Click the **`$ Paychecks`** or category pills above the chart to toggle markers on/off, and hover any marker for full details.
- **Interactive Category Breakdown, Monthly Inflow vs. Outflow & Top Merchants:** Click any category slice or legend row to jump straight to those filtered transactions.

### 🛡️ Overdraft & Forecast Tab
- **Quick Buffer Controls:** Adjust your safety buffer threshold or toggle alerts on/off in real time.
- **14-Day Pay-Cycle Curve:** Plots your average balance from Payday through Day 14 so you can visually spot the exact pre-payday crunch window.
- **Tracked & Auto-Detected Recurring Bills:** Manage bills directly from the **Bills** modal — auto-detect from CSV (including separating multi-bill merchants), add/edit/delete bills, change dot colors, or toggle bills on/off to test "what-if" scenarios.
- **Overdraft & Low-Balance Incident History:** Logs every historical negative balance, overdraft protection transfer, and below-buffer dip with severity badges.

### 🧾 Transactions Tab (Full Manual & Batch Editing)
- **Fast Search & Multi-Filtering:** Filter by keyword (description, extended description, memo), category, type (*Debits*, *Credits*, *Low Balance / Overdraft*), with pagination.
- **Inline / Modal CRUD:** Click any transaction to edit its date, amount, description, category, or memo, delete it, or add manual transactions.
- **Bulk Selection & Batch Edit:** Check multiple rows (or select all matching your filter) to rename descriptions or reassign categories in one click.
- **One-Click Undo:** Every manual edit, bulk edit, and AI edit is recorded in IndexedDB (`editLog`) so you can revert the last change from the top bar or inline in chat.

### ✨ Gemini AI Financial Assistant (With Live Data Editing)
- **Conversational Financial Analysis:** Ask questions like *"Why do I keep overdrafting before payday?"*, *"Where can I cut \$300/month?"*, or *"How much did I spend on Dining vs. Groceries?"* — Gemini uses live `query_transactions` tool calls to compute exact numbers from your database.
- **Direct Database Mutations:** Tell the AI *"Change all Netflix transactions to Hulu"* or *"Re-categorize all Steam transactions to Gaming"* — it executes `update_transactions` directly against IndexedDB, refreshes every chart and table, and displays an inline **Undo** button.
- **Resilient Client:** Includes automatic retry on temporary `503`/`429` high-demand spikes, live step-by-step progress with an elapsed timer, and fast low-latency thinking configuration for Gemini 3.x models.

### 🎨 UI & Mobile Experience
- **Dark Mode Default + Light Mode Toggle:** Refined fintech UI with tabular currency alignment, live-synced mobile status bar `theme-color`, and persistent theme preference.
- **Mobile & Standalone App Optimized (iPhone & Android):** Automatically switches from a desktop sidebar to a touch-friendly 5-tab mobile bottom navigation bar with live overdraft badges, horizontally swipeable AI quick-prompt pills, top/bottom safe-area viewport insets, dynamic PNG app icons (`180×180`, `192×192`, `512×512`), and an inline Web App Manifest (`display: standalone`) for full-screen Home Screen installation.

---

## 📄 Expected CSV Format

FinPulse works out of the box with standard bank transaction exports containing columns such as:

```text
Transaction ID, Posting Date, Effective Date, Transaction Type, Amount, Description, Transaction Category, Type, Balance, Memo, Extended Description
```

- **`Transaction ID`** is used for deduplication (if omitted, a deterministic fallback ID is generated).
- **`Posting Date`** (or `Date`), **`Amount`**, **`Description`**, **`Transaction Category`** (or `Category`), and **`Balance`** power the charts, recurring bill detector, and overdraft engine.
