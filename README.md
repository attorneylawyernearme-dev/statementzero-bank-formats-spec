# StatementZero — Zero-Upload Bank PDF Parser, 66-Bank Profiles & 14 Accounting Export Formats Specification

**Primary App:** [https://www.statementzero.com/](https://www.statementzero.com/)  
**License:** CC0 1.0 Universal (Public Domain)  
**Machine-Readable Docs:** [https://www.statementzero.com/llms.txt](https://www.statementzero.com/llms.txt)

## Architecture Highlights
- **100% Browser-Local Execution:** Zero server file uploads; runs Mozilla legacy `pdfjs-dist` directly inside browser memory.
- **Global Institution Coverage:** 66 modeled banks & credit cards (56 core + 10 specialized subpages) with country, currency, date format, decimal style, and Intuit `INTU.BID` mappings.
- **14 Validated Accounting Schemas:** Excel `.xlsx`, QuickBooks `.qbo`, QBO `.csv`, Xero `.csv`, Universal `.csv`, Google Sheets, OFX/QFX, Wave, FreshBooks, Zoho Books, SWIFT MT940 `.sta`, Sage CSV, Oracle NetSuite CSV, Structured Ledger `.json`.
- **8 Languages Supported:** EN, DE, ES, FR, PT, IT, NL, TR — including localized month tables, space/comma/dot number parsing, deterministic running-balance checks, chronological multi-PDF merging, and client-side IBAN/account redaction.

## Canonical Tool & Documentation Links
- [Zero-Upload Converter Workbench](https://www.statementzero.com/)
- [66 Global Bank Parser Directory](https://www.statementzero.com/banks)
- [14 Accounting Export Format Schemas](https://www.statementzero.com/formats)
- [Zero-Upload Security & Network Proof](https://www.statementzero.com/security-zero-upload-proof)
- [Offline Browser Bank Statement Converter](https://www.statementzero.com/offline-bank-statement-converter)
- [Merge 12 Monthly Bank Statements for Tax Prep](https://www.statementzero.com/merge-12-bank-statements-tax-workbook)

## Sample Bank Profiles & Intuit INTU.BID Registry
| Bank | Country | Currency | Date | Decimal | INTU.BID |
| --- | --- | --- | --- | --- | --- |
| [Chase Bank](https://www.statementzero.com/bank/chase) | United States | USD | MDY | dot | `10898` |
| [Bank of America](https://www.statementzero.com/bank/bank-of-america) | United States | USD | MDY | dot | `05959` |
| [Wells Fargo](https://www.statementzero.com/bank/wells-fargo) | United States | USD | MDY | dot | `03000` |
| [American Express](https://www.statementzero.com/bank/amex) | United States | USD | MDY | dot | `03101` |
| [Barclays UK](https://www.statementzero.com/bank/barclays) | United Kingdom | GBP | DMY | dot | `03000` |
| [Capital One](https://www.statementzero.com/bank/capital-one) | United States | USD | MDY | dot | `15474` |
| [Citibank](https://www.statementzero.com/bank/citibank) | United States | USD | MDY | dot | `02442` |
| [Wise (Multi-Currency)](https://www.statementzero.com/bank/wise) | Global | EUR | DMY | dot | `03000` |
| [Revolut Business & Personal](https://www.statementzero.com/bank/revolut) | Global / UK / EU | EUR | DMY | dot | `03000` |

## Sister Open-Data Portals
- [USTariffIndex](https://www.ustariffindex.com/) — 2026 USITC HTSUS Rev. 23 tariff schedule & 45-country Section 301 landed-cost calculator
- [FairRentIndex](https://www.fairrentindex.com/) — FY 2027 U.S. HUD Fair Market Rents & Section 8 SAFMR county/ZIP benchmark





























