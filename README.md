# StatementCSV — 100% Browser-Local Bank Statement PDF to Excel (.xlsx) & QuickBooks/Xero CSV

**Live Tool (0 Bytes Uploaded)**: **[https://statementcsv.edgesites.workers.dev/](https://statementcsv.edgesites.workers.dev/)**

Convert multi-month **Chase, Bank of America, Wells Fargo, American Express (Amex), Citibank, and Capital One** PDF statements into clean, reconciliation-verified spreadsheets purely inside your web browser — no cloud uploads and no `$30/mo` recurring subscriptions.

## Key Engineering Features
- **Zero-Upload Local Privacy**: Runs client-side via PDF.js coordinate extraction + pure-JS OpenXML `.xlsx` generation. Verify `0 bytes` uploaded in DevTools Network tab (or disconnect Wi-Fi after page load).
- **Automatic Mathematical Balance Tie-Out**: Audits `Opening Balance + Deposits - Withdrawals = Closing Balance` plus sequential running daily balances (`Matched ($0.00)` vs `[Check]`).
- **Native 2-Sheet Excel (`.xlsx`)**: Real numeric currency cells ready for `=SUM()` and PivotTables + Reconciliation Summary tab.
- **QuickBooks Online & Xero Ready**: Exports exact QBO 3-column (`Date,Description,Amount`), QBO 4-column (`Date,Description,Credit,Debit`), and Xero (`*Date,*Amount,Payee,Description,Reference`) CSVs with automatic credit-card sign normalization.
- **Encrypted & Scanned PDF Guardrails**: Decrypts password-protected bank PDFs locally in memory and immediately warns on image-only scanned PDFs with no selectable text layer.

## Supported Bank Guides
| Bank / Format | Direct Converter Page |
|---|---|
| Chase Checking & Credit Card | [Chase PDF to CSV & Excel](https://statementcsv.edgesites.workers.dev/chase-bank-statement-pdf-to-csv) |
| Bank of America | [Bank of America PDF to Excel](https://statementcsv.edgesites.workers.dev/bank-of-america-statement-pdf-to-excel) |
| Wells Fargo (Multi-Page) | [Wells Fargo PDF to CSV](https://statementcsv.edgesites.workers.dev/wells-fargo-bank-statement-pdf-to-csv) |
| American Express (Amex) | [Amex PDF to Excel & QuickBooks](https://statementcsv.edgesites.workers.dev/amex-statement-pdf-to-excel) |
| Capital One | [Capital One PDF to CSV](https://statementcsv.edgesites.workers.dev/capital-one-statement-pdf-to-csv) |
| Citibank | [Citi Bank PDF to Excel](https://statementcsv.edgesites.workers.dev/citi-bank-statement-pdf-to-excel) |
| QuickBooks Online (3/4-Col) | [PDF to QuickBooks Online CSV](https://statementcsv.edgesites.workers.dev/pdf-bank-statement-to-quickbooks-csv) |
| Xero Accounting | [PDF to Xero CSV](https://statementcsv.edgesites.workers.dev/pdf-bank-statement-to-xero-csv) |
| Offline Zero-Upload Proof | [Zero-Upload Privacy Verification](https://statementcsv.edgesites.workers.dev/convert-bank-statement-pdf-offline-privacy) |

## Pricing
- **Free Forever**: Full local preview + automatic balance tie-out + export first 15 rows to `.xlsx` / CSV / QBO / Xero.
- **Optional Lifetime Pro (`$9.90` One-Time)**: Unlimited rows + multi-month batch merge into one chronological Excel workbook (no monthly subscription).
