# TaxZip — Gmail Invoice & Receipt PDF ZIP Archiver

[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-v1.0.0-0F766E?style=flat-square&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/pkcdjibipgaagpafdjpjmcahjdapiodc)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20%C2%B7%20Zero%20OAuth-047857?style=flat-square)](./PRIVACY-AND-SECURITY.md)
[![Manifest V3](https://img.shields.io/badge/Chrome-Manifest%20V3%20Side%20Panel-1E293B?style=flat-square)](https://taxzip.app/)
[![Website](https://img.shields.io/badge/Website-taxzip.app-0D9488?style=flat-square)](https://taxzip.app/)

> **Turn messy Gmail invoices and HTML-only receipts into monthly auto-renamed PDF folders + an Excel / QuickBooks / Xero-ready CSV in 60 seconds — 100% locally in Chrome, with zero Gmail OAuth and zero cloud uploads.**

👉 **[Install Free on Chrome Web Store](https://chromewebstore.google.com/detail/pkcdjibipgaagpafdjpjmcahjdapiodc)** · **[Official Website (taxzip.app)](https://taxzip.app/)** · **[Privacy & Security Architecture](./PRIVACY-AND-SECURITY.md)**

---

![TaxZip 15-second local Gmail invoice export workflow](assets/taxzip-demo-15s.gif)

---

## Why TaxZip?

Every quarter and tax season, freelancers, solo founders, and small business owners waste hours opening dozens of Gmail threads, downloading PDFs named `KGUc_wGItQv9...=.pdf`, printing HTML-only receipts (Apple, Uber, PayPal, Airbnb) to PDF one by one, and manually typing totals into a spreadsheet.

Most existing invoice extractors either demand persistent **cloud `gmail.readonly` OAuth access** to read your inbox on remote servers, or charge a recurring monthly subscription for something you only run a few times a year.

| Feature | TaxZip (Chrome Extension) | Typical Cloud Receipt SaaS |
| :--- | :--- | :--- |
| **Gmail OAuth (`gmail.readonly`)** | **Not required** (reuses active browser tab) | Required (persistent cloud mailbox token) |
| **Server Email / PDF Upload** | **Zero bytes uploaded** (100% local in Chrome) | Emails & PDFs processed on remote servers |
| **HTML-Only Receipts → PDF** | Automatic local conversion to clean A4 PDF | Often requires manual forwarding |
| **Inline Verification Before Export** | 30-second Click-to-Edit Review Table | Often blind export or complex cloud queue |
| **Pricing Model** | **Free tier** + one-time Pass ($9.99) or Lifetime ($19.99) | $15–$40+/month recurring subscription |

---

## Before & After

![Before raw messy Gmail receipts vs. After TaxZip monthly renamed ZIP archive](assets/hero-before-after.png)

### What's Inside the Exported ZIP

```text
TaxZip_Invoices_2026_2026-03-26.zip
├── 2026-03/
│   ├── 2026-03-04_xAI_USD25.00.pdf
│   ├── 2026-03-05_AWS_USD42.50.pdf
│   ├── 2026-03-12_Apple_GBP8.99.pdf        # HTML-only receipt converted to A4 PDF
│   ├── 2026-03-19_Uber_CAD27.60.pdf        # HTML-only receipt converted to A4 PDF
│   └── 2026-03-22_Figma_USD64.00.pdf
└── summary_2026.csv                        # UTF-8 BOM, separate Amount/Currency cols, Gmail links
```

### Accountant-Ready `summary_YYYY.csv`

![Accountant-ready UTF-8 BOM CSV output in Excel/Sheets](assets/accountant-csv.png)

- **UTF-8 BOM encoded** so currency characters and international vendor names open cleanly in Windows & macOS Excel.
- **Separated numeric `Amount` and ISO `Currency` columns** so `SUM()` and `SUMIF()` work immediately without string parsing.
- **Spreadsheet formula-injection neutralization** on free-text columns (`= + - @` cells safely escaped).
- **Direct clickable Gmail thread links** on every row for instant CPA audit trails.

---

## Core Features

1. **One-Click Gmail Search Presets:** Filter Gmail for *This Quarter*, *PDF Invoices Only*, *All 2026*, *Tax Year 2025*, or any custom Gmail query directly from the Side Panel.
2. **100% Local Parsing (`pdfjs-dist`):** Extracts Date, Vendor, Currency, Total Amount, and Invoice Number locally inside your Chrome browser—supporting English, European comma-decimal formats, multi-currency totals, refunds, and Chinese invoice keywords.
3. **HTML Receipts → Clean A4 PDF:** Automatically detects no-attachment receipt emails, extracts their financial fields, and renders clean A4 PDFs locally.
4. **30-Second Click-to-Edit Review Table:** Inspect confidence indicators, edit any Date, Vendor, Currency, or Amount cell inline, and uncheck non-invoice clutter (like Terms of Service PDFs) before exporting.
5. **Pause, Resume & Polite Rate Limiting:** Built-in request jitter, automatic 429/503 backoff, and local browser IndexedDB checkpointing so large tax-year batches can pause and resume safely.
6. **Personal Gmail & Google Workspace Ready:** Automatically detects whichever Gmail account is active in your current tab.

---

## Verify 100% Local Privacy Yourself

Don't take our word for it—verify it in 30 seconds:

1. Open Gmail (`mail.google.com`) and press `F12` (`Cmd + Option + I` on macOS) → open the **Network** tab.
2. Open the TaxZip Side Panel and click **Scan** → **Export**.
3. Confirm that every request stays strictly inside Google's own Gmail hosts (`mail.google.com` and `mail-attachment.googleusercontent.com`)—**zero email content, PDF bytes, or amounts ever leave your browser.**

Read the full breakdown of Manifest V3 permissions and license verification in [PRIVACY-AND-SECURITY.md](./PRIVACY-AND-SECURITY.md).

---

## Pricing (No Recurring Subscriptions)

| Plan | Price | What's Included |
| :--- | :--- | :--- |
| **Free Starter** | **$0 forever** | Up to 25 raw PDFs per ZIP (`raw/`), HTML-to-PDF conversion, live parsed & editable preview of first 3 rows. No account required. |
| **Tax Season Pass** | **$9.99 one-time** (30 days) | Unlimited invoices per ZIP, monthly auto-renaming, full Review Table inline editing, UTF-8 BOM `summary_YYYY.csv`. Zero auto-renewal. |
| **Lifetime Pro** | **$19.99 one-time** (Early Bird) | All Pro features permanently, all v1.x updates, transferable License Key, 14-day money-back guarantee. |

👉 [Install Free on Chrome Web Store](https://chromewebstore.google.com/detail/pkcdjibipgaagpafdjpjmcahjdapiodc) · [View Pricing & FAQ on taxzip.app](https://taxzip.app/#pricing)

---

## Feedback, Bugs & Missing Invoice Formats

This repository hosts TaxZip's public documentation, privacy/security disclosures, changelog, and issue tracker (the extension source itself is closed-source).

- **Found a bug?** [Open a Bug Report](../../issues/new?template=bug-report.md)
- **Parser missed a weird invoice layout or currency format?** [Request an Invoice Format Improvement](../../issues/new?template=invoice-format-request.md) *(please never upload sensitive real PDFs publicly)*
- **Billing, License Key, or private support:** [support@taxzip.app](mailto:support@taxzip.app)

---

*TaxZip is an independent software product and is not affiliated with, endorsed by, or sponsored by Google LLC or Gmail.*
