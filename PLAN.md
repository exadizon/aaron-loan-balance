# Aaron Loan Balance - Next.js Automation

## Context

The "Aaron Loan Balance" SOP is a monthly manual process for Inspire Design Limited where an accountant:
1. Pulls transaction data from 3 Xero accounts (Drawings, Private Share of Depreciation, Loan)
2. Exports that data into a Google Sheet ("Aaron Balance_Updated") with 4 tabs
3. Computes a Balance Sheet with closing balances, BDO adjustments, and interest calculations
4. Emails Aaron and Nathan the updated balance with a screenshot

This is tedious, error-prone, and involves multiple systems. The goal is to build a **Next.js web app** that automates the entire workflow into a single dashboard with one-click execution.

---

## SOP Data Model (from screenshots)

### Three Xero Account Transaction Reports
| Account | Code | Sheet Tab | Date Range |
|---------|------|-----------|------------|
| Drawings - Aaron Dykstra | 971 | Drawings | 1 Apr 2024 → current |
| Private Share of Depreciation Expenses - Aaron Dykstra | 973 | Private Share of Depreciation | 1 Apr 2024 → current |
| Loan - Aaron Dykstra | 807 | Aaron Loan | 1 Apr 2024 → current |

Transaction columns: Date, Source, Description, Reference, Debit, Credit, Running Balance, Gross, GST

### Balance Sheet Tab Layout (from SOP screenshots)
```
Row 1: Date Updated: | 17/03/2026

Table:
  Account                                              | Balance     | Adjustment | Description          | Adjusted Balance
  Drawings - Aaron Dykstra                             | (9,832.80)  | 2,832.80   | Vehicle Expenses     | 7,000.00
  Private Share of Depreciation Expenses - Aaron Dykstra| (4,018.37)  | 4,018.37   | Vehicle Depreciation | 0.00
  Loan - Aaron Dykstra                                 | 223,120.81  |            |                      | 223,120.81
                                     Current balance (excl FY26 interest): 230,120.81

                                                                          Interest
                                                    Already paid (FY25):  8,537.67
                                                  FY26 to date (approx):  19,956.00

                                      Total Balance (Including Drawings):  250,076.81
```

### Interest Formula
```
Interest = [Average outstanding balance within FY × 9% × (days from FY start ÷ 365)] × 102.5%
```
- 102.5% = compounding adjustment multiplier
- Average balance is time-weighted across Aaron Loan (807) transactions (shown as "Avg: 226,055.97" in sheet)
- FY years: FY2025 (1 Apr 2024→31 Mar 2025), FY2026 (1 Apr 2025→31 Mar 2026), FY2027 (1 Apr 2026→31 Mar 2027)

### BDO Adjustment Rules
- **Drawings**: Sum of manual journal debits from BDO entries (source = "Manual Journal", description contains "BDO")
- **Private Share of Depreciation**: Positive of the closing balance (offsetting entry)
- **Loan**: No adjustment

### "Already Paid" Interest Detection
From the Aaron Loan (807) transactions, find the entry with description containing "Aaron's Loan interest" (e.g., $8,537.67 credit entry from BDO journal #6517)

---

## Implementation Plan

### Phase 1: Scaffolding
1. `npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"`
2. Install dependencies:
   ```bash
   npm install xero-node googleapis date-fns lucide-react
   npm install -D @types/node
   ```
3. Create `.env.local` with all required variables
4. Configure `next.config.ts` with `serverExternalPackages` if needed
5. Set up directory structure

### Phase 2: Types & Config
**`src/lib/types.ts`** — All TypeScript interfaces:
- `AccountTransaction` (date, sourceType, description, reference, debit, credit, runningBalance, gross, gst, isManualJournal)
- `AccountData` (accountCode, accountName, transactions[], closingBalance)
- `BalanceSheetRow` (accountName, balance, adjustment, adjustmentDescription, adjustedBalance)
- `InterestCalculation` (fyLabel, averageBalance, annualRate, daysInFY, compoundingMultiplier, interestToDate, alreadyPaidInterest)
- `LoanReport` (dateUpdated, balanceSheetRows[], currentBalance, interestCalculation, totalBalance, accounts{drawings, depreciation, loan})

**`src/lib/constants.ts`** — Account codes (971/973/807), interest rate (0.09), compounding (1.025), FY boundaries

### Phase 3: Xero Integration (Critical)
**`src/lib/xero.ts`** — Xero API client and data fetching:
- Reuse same OAuth2 pattern from existing projects (client ID/secret/refresh token already available)
- Token refresh with persistence to Google Sheet cell (`XERO_TOKEN_SHEET_ID`)
- **Data fetching strategy**: Use Xero Journals API (`getJournals()`) with pagination (offset-based, 100 per page)
- Filter journal lines client-side for `accountCode` in ["971", "973", "807"]
- Filter by `journalDate >= 2024-04-01`
- Construct `AccountTransaction` from each matching journal line
- Compute running balances by sorting transactions by date and accumulating
- Export: `fetchAccountTransactions() → { drawings, depreciation, loan }`

**No OAuth2 auth pages needed** — credentials already exist from other projects. Just configure `.env.local`.

**Xero scopes needed** (add `accounting.journals.read` to existing scope set):
```
openid profile email accounting.journals.read accounting.transactions.read offline_access
```

**Reuse patterns from**:
- Token refresh + persistence: `inspire-debtors-list-reporting/src/lib/xero.ts`
- Rate limit retry: `xero-job-tracker-automation/src/lib/xero.ts`

### Phase 4: Calculation Engine
**`src/lib/calculations.ts`** — All business logic:

`computeBalanceSheet(accounts)`:
- For each account: balance = closingBalance, adjustment = detected BDO adjustments
- Drawings adjustment: sum of amounts from `isManualJournal === true` entries containing "BDO"
- Depreciation adjustment: `Math.abs(closingBalance)` (offsetting)
- Loan: no adjustment
- `currentBalance = sum(adjustedBalances)`

`computeInterest(loanAccount, currentDate)`:
- Determine current FY from date
- Time-weighted average balance across loan transactions in current FY
- Apply formula: `avgBalance * 0.09 * (daysElapsed / 365) * 1.025`
- Detect already-paid interest from loan transactions (description contains "interest")

`computeTotalBalance(currentBalance, interestToDate)`:
- Return `currentBalance + interestToDate`

**`src/lib/dates.ts`** — FY helpers: `getCurrentFY()`, `getFYStart()`, `daysBetween()`, `formatNZDate()`

### Phase 5: API Routes
**`src/app/api/report/route.ts`** — Main report endpoint:
- `GET /api/report` → fetch Xero data + compute everything → return `LoanReport` JSON
- `POST /api/report` → cron trigger (validates `CRON_SECRET`)

**`src/app/api/export/route.ts`** — `POST` → write report to Google Sheets, return sheet URL

**`src/app/api/run-sop/route.ts`** — `POST` → full pipeline: fetch → calculate → export to new Google Sheet → return URL

### Phase 6: Dashboard UI
**`src/app/page.tsx`** — Server component, main dashboard:
- Date Updated header
- Balance Sheet table (Account | Balance | Adjustment | Description | Adjusted Balance)
- Current Balance (excl FY interest) — prominent display
- Interest section (Already Paid + FY to Date)
- **Total Balance (Including Drawings)** — large highlighted number
- Action buttons: Refresh, Export to Sheets, Run Full SOP

**`src/app/transactions/page.tsx`** — Client component with tabs:
- 4 tabs matching the Google Sheet: Balance Sheet, Drawings, Private Share of Depreciation, Aaron Loan
- Each tab shows full transaction table with columns from Xero
- Manual journal (BDO) rows highlighted in yellow
- Closing Balance and Total rows at bottom

### Phase 7: Components
```
src/components/
├── BalanceSheet.tsx          # Balance sheet summary table
├── InterestCalculation.tsx   # Interest breakdown card
├── TransactionTable.tsx      # Reusable transaction data table
├── AccountTabs.tsx           # Tab navigation for account switching
├── TotalBalance.tsx          # Large highlighted total display
├── ExportButton.tsx          # Google Sheets export trigger
├── RunSOPButton.tsx          # Full SOP orchestration trigger
└── StatusIndicator.tsx       # Integration status dots (Xero/Sheets)
```

### Phase 8: Google Sheets Export
**`src/lib/sheets.ts`** — Google Sheets integration:
- OAuth2 auth with refresh token
- **Create a new spreadsheet each month** in a Google Drive folder (`GOOGLE_DRIVE_FOLDER_ID`)
- Name format: "Aaron Balance - {Month Year}" (e.g., "Aaron Balance - March 2026")
- Write to 4 tabs: Balance Sheet, Drawings, Private Share of Depreciation, Aaron Loan
- Apply formatting: headers bold, number formatting, colored cells (yellow highlights)
- Return sheet URL for sharing

### Phase 9: Email & Screenshot — DEFERRED
Email notification will be added later. For now, the dashboard and Google Sheets export cover the core workflow.

### Phase 10: Auth & Middleware
**`src/app/login/page.tsx`** — Simple password login
**`src/app/api/auth/route.ts`** — Cookie-based auth
**`src/middleware.ts`** — Protect all routes except /login and /api/auth

---

## Project Structure
```
src/
├── app/
│   ├── layout.tsx                          # Root layout
│   ├── page.tsx                            # Dashboard / Balance Sheet
│   ├── globals.css                         # TailwindCSS
│   ├── login/page.tsx                      # Login page
│   ├── transactions/page.tsx               # Tabbed transaction viewer
│   └── api/
│       ├── auth/route.ts                   # Login/logout
│       ├── report/route.ts                 # Fetch + compute report
│       ├── export/route.ts                 # Google Sheets export
│       └── run-sop/route.ts                # Full SOP orchestration
├── lib/
│   ├── types.ts                            # All TypeScript interfaces
│   ├── constants.ts                        # Account codes, rates, FY config
│   ├── xero.ts                             # Xero API client + data fetching
│   ├── calculations.ts                     # Balance sheet + interest engine
│   ├── dates.ts                            # FY date helpers
│   ├── sheets.ts                           # Google Sheets export
│   └── utils.ts                            # Formatting helpers
├── components/
│   ├── BalanceSheet.tsx
│   ├── InterestCalculation.tsx
│   ├── TransactionTable.tsx
│   ├── AccountTabs.tsx
│   ├── TotalBalance.tsx
│   ├── ExportButton.tsx
│   ├── RunSOPButton.tsx
│   └── StatusIndicator.tsx
└── middleware.ts                            # Auth guard
```

---

## Dependencies (match existing projects)
- `next` ^16, `react`, `typescript`
- `tailwindcss` v4 (via create-next-app)
- `xero-node` ^14.0.0 (Xero OAuth2 SDK — same as inspire-debtors + xero-job-tracker)
- `googleapis` ^171.4.0 (Google Sheets/Drive API — same versions)
- `date-fns` ^4.1.0 (date math for FY calculations — same version)
- `lucide-react` (icons)

## Patterns to Reuse from Existing Projects
| Pattern | Source | Path |
|---------|--------|------|
| Xero token refresh + Sheets persistence | inspire-debtors-list-reporting | `src/lib/xero.ts` |
| XeroClient singleton + scopes | inspire-debtors-list-reporting | `src/lib/xero.ts` (lines 62-80) |
| New Google Sheet creation + formatting | inspire-debtors-list-reporting | `src/lib/sheets.ts` (lines 57-453) |
| Rate limit retry with 429 handling | xero-job-tracker-automation | `src/lib/xero.ts` (lines 323-338) |
| Config centralization from env vars | xero-job-tracker-automation | `src/lib/config.ts` |
| NZ date formatting | xero-job-tracker-automation | `src/lib/dates.ts` |

## Environment Variables
```bash
# App Auth
ADMIN_PASSWORD=

# Xero OAuth2 (reuse from other projects)
XERO_CLIENT_ID=
XERO_CLIENT_SECRET=
XERO_TENANT_ID=
XERO_TOKEN_SHEET_ID=         # Google Sheet cell for persisting refresh token

# Google (reuse from other projects)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REFRESH_TOKEN=
GOOGLE_DRIVE_FOLDER_ID=      # Folder for new monthly spreadsheets

# Cron
CRON_SECRET=
```

---

## Verification Plan
1. **Interest formula**: Verify with SOP example: $226,055.97 avg × 9% × (351/365) × 1.025 = ~$19,956
2. **Xero data**: Compare fetched transactions for 971/973/807 against Xero UI screenshots
3. **Balance sheet**: Cross-check: Drawings (9,832.80), Depreciation (4,018.37), Loan (223,120.81), Current balance = 230,120.81
4. **Adjustments**: Verify Drawings adjustment = 2,832.80 (Vehicle Expenses), Depreciation = 4,018.37 (offsetting)
5. **Total balance**: 230,120.81 + 19,956 = 250,076.81
6. **Google Sheets**: Verify all 4 tabs correctly populated with data and formatting
7. **End-to-end**: Run full SOP via dashboard and verify all outputs match manual process
