# Changelog

All notable releases of **TaxZip — Gmail Invoice & Receipt PDF ZIP Archiver** are documented here.

## [1.0.0] — 2026-12-26

Initial public release on the [Chrome Web Store](https://chromewebstore.google.com/detail/pkcdjibipgaagpafdjpjmcahjdapiodc).

### Added
- **Chrome Manifest V3 Side Panel Workspace** alongside Gmail with automatic live sync on tab switch and checkbox selection.
- **One-Click Financial Search Presets:** *This Quarter*, *PDF Invoices Only*, *All 2026*, *Tax Year 2025*, plus custom Gmail queries.
- **100% Local Gmail Collector:** Hybrid attachment extraction (`view=pt` primary with `view=om` fallback), polite request throttling, exponential backoff, and resumable local IndexedDB caching.
- **Local Rule-Based Invoice Parser (`pdfjs-dist`):** Extracts Date, Vendor (with 120+ built-in vendor mappings + pass-through payment processor detection), ISO Currency, Total Amount (US & European decimals), Refund negation, and Invoice Number.
- **HTML-Only Receipt to Clean A4 PDF:** Extracts financial fields and converts attachment-free receipt emails into clean A4 PDFs locally.
- **Click-to-Edit Review Table:** Inline editing for Date, Vendor, Currency, and Amount, confidence badges, multi-currency totals, and clutter exclusion.
- **Accountant-Ready Archive Export:** Monthly auto-renamed PDF folders (`YYYY-MM/YYYY-MM-DD_Vendor_CurrencyAmount.pdf`) + UTF-8 BOM `summary_YYYY.csv` with formula-injection neutralization and clickable Gmail audit links.
- **Simple One-Time Pro Licensing:** Free Starter tier (up to 25 raw PDFs/ZIP + 3-row parsed preview), 30-day Tax Season Pass ($9.99), and Lifetime Pro ($19.99) via transferable License Keys.
