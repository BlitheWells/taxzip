# Privacy & Security Architecture

TaxZip is engineered from day one around a strict **local-first, zero-OAuth** security model.

## 1. Zero Gmail OAuth (`gmail.readonly`)

Unlike cloud bookkeeping plugins, TaxZip never requests Google OAuth tokens, refresh tokens, or offline background access to your Google account.

- TaxZip runs only when you explicitly open the Chrome Side Panel on an active `mail.google.com` tab and click **Scan**.
- It reuses your browser's existing authenticated Gmail session locally to read only the selected or visible receipt threads.
- All PDF parsing (`pdfjs-dist`), HTML-to-PDF conversion, field extraction, ZIP creation (`JSZip`), and CSV generation execute strictly inside your local Chrome browser.

## 2. Minimal Chrome Manifest V3 Permissions

TaxZip requests the narrowest Manifest V3 permissions required to function:

| Permission | Purpose |
| :--- | :--- |
| `sidePanel` | Renders the TaxZip workspace alongside Gmail without closing when you switch or inspect emails. |
| `storage` | Persists lightweight scan checkpoints and optional Pro License activation state in `chrome.storage.local`. |
| `downloads` | Saves the locally assembled `.zip` archive directly into your computer's Downloads folder. |
| `scripting` | Injects the Gmail helper into an already-open Gmail tab so you don't need to manually reload Gmail after installing. |
| `https://mail.google.com/*` | Reads selected receipt threads in your active Gmail tab when you initiate a scan. |
| `https://mail-attachment.googleusercontent.com/*` | Follows Gmail's official attachment redirect host to download PDF bytes locally into browser memory/IndexedDB. |

**Permissions TaxZip explicitly does NOT request:** `<all_urls>`, `tabs`, `cookies`, `history`, `debugger`, `identity`, or any remote analytics/tracking SDKs.

## 3. Local Storage & Cleanup

- Scanned PDFs and parsed metadata are stored temporarily in your browser's local **IndexedDB** (`taxzip-local-cache`) to enable pause/resume and inline editing before download.
- Clicking **Clear** inside TaxZip (or uninstalling the extension) deletes this local cache completely.

## 4. Optional Pro License Verification

If you purchase a one-time Tax Season Pass or Lifetime Pro License Key via our Merchant of Record (**Creem**), the **only** external request TaxZip ever sends outside Gmail is to `https://taxzip.app/v1/licenses/*` containing strictly:

- `key`: your License Key
- `instance_name` (generic platform label such as `TaxZip-Chrome-MacIntel`) or `instance_id`

No email addresses, subjects, vendor names, filenames, PDF contents, or financial amounts are ever transmitted.

Full legal Privacy Policy: https://taxzip.app/privacy.html
Security or privacy questions: support@taxzip.app
