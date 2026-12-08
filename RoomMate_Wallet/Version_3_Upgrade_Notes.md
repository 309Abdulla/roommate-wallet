# RoomMate Wallet — Version 3.0

## Design update
The uploaded StudentSurvive-Review project was inspected as a design and feature reference. Its index.html, style.css and modules for transactions, forecasting, simulation, payments, employment, insights and currency motivated the new navy/green dashboard, charts and personal finance tools. RoomMate Wallet remains an independently implemented shared-living prototype. The personal ledger and household debts are intentionally separate; no automatic synchronization or duplicate accounting is implied.

## Additional use cases
| ID | User goal | Scenario / system response |
|---|---|---|
| UC13 | Record personal income or spending | User selects type, amount, description, date and category; balance and reports recalculate. |
| UC14 | Search and edit personal transactions | User filters by month/type/search, edits or deletes a record; system updates totals and offers undo. |
| UC15 | Set personal spending limit | User selects reporting month, enters a limit and views remaining funds or overspending. |
| UC16 | Plan a payment | User enters amount, due date, type and recurrence; record action posts a ledger entry and removes or advances the schedule. |
| UC17 | Forecast cash balance | User selects 30/60/90 days and daily spending; system plots balance including planned payments. |
| UC18 | Simulate a purchase | User enters purchase, extra income and extra daily spending; system compares baseline and scenario. |
| UC19 | Calculate work needed for a purchase | User enters price, savings, net hourly pay, work hours and savings rate; system estimates hours, shifts and weeks. |
| UC20 | Convert currency | User chooses source and target currency and manually enters a rate; system computes result. |
| UC21 | Review financial insights | User selects a reporting month; system shows income, spending, net savings, savings rate and category breakdown. |
| UC22 | Export personal transactions | User selects month and downloads CSV for spreadsheet analysis. |

## Prototype walkthroughs
- Personal income: Dashboard → Add transaction → income → enter amount/date/category → Save → balance feedback.
- Upcoming payment: Schedule payment → set recurrence → save → Record once actually completed → ledger updated.
- Scenario: What-if simulator → enter planned purchase and extra spending → compare projected balances.
- Household: Shared expenses → add expense and split → save → shared balances → record repayment.

## Usability design rationale
Visibility: immediately recalculated KPIs and charts; consistency: common form styles and navigation; control: cancel and undo, separate personal and household ledgers; error prevention: required fields, amount bounds, explicit confirmation before recording or clearing; recognition: labeled navigation and category legends; help: settings and explanatory text. These are design choices, not results from an independent usability study.

## Evidence and limitations
See V3_Browser_Test_Results.txt for actual browser checks and design/*_v3.png for current screenshots. The previous report and V2 addendum document earlier iterations, not the new dashboard. Direct competitor testing remains pending. Demo values are fictional; clear personal records in Settings to begin at zero. No backend, account login, cloud sync, real transfers, push notifications, or live exchange rates. Recurring payments are manually recorded. Forecasts are illustrative; overdue scheduled payments are excluded and assumptions are user-entered. Local storage is used when available; reload persistence was not verified because navigation was blocked in the test browser. Opening the HTML directly may have browser-specific storage behavior; running via a local server is preferable for persistence.
