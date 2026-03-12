# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- **Run all tests**: `npm test` (uses Node.js built-in test runner: `node --test tests/*.test.js`)
- **Run a single test file**: `node --test tests/background.test.js`
- No build step — the extension loads directly from source files.

## Architecture

This is an unofficial Chrome Extension (Manifest V3) for Avito sellers. It collects orders with "Send Order" status, retrieves tracking numbers, and renders printable label cards with barcodes/QR codes.

### Extension Components

| File | Role |
|------|------|
| `popup.html` / `popup.js` | Main UI — triggers collection, shows progress |
| `content.js` | Content script injected into avito.ru/orders — parses orders from DOM |
| `background.js` | Service worker — resolves tracking numbers using two strategies |
| `print.html` / `print.js` | Standalone print page — renders barcode/QR label cards |
| `vendor/code128.js` | Code128 barcode generator (MIT, derived from JsBarcode) |
| `vendor/qrcode.js` | QR code generator (MIT) |

### Data Flow

1. **Collect**: popup.js → injects content.js → parses orders with status "Отправьте заказ" → stores to `chrome.storage.local` under key `avitoLabels:lastResults`
2. **Resolve tracking**: background.js runs two strategies concurrently (fetch-based, then tab-based fallback) — rate-limited with jitter delays
3. **Print**: print.js reads from storage, generates barcodes/QR codes via vendor libs, opens print dialog

### Tracking Resolution Strategies (background.js)

- **Fetch strategy** (primary): Uses `fetch()` with Avito session cookies to pull individual order pages, extracts tracking numbers via regex
- **Tab strategy** (fallback): Opens temporary hidden tabs/windows, reads DOM — used when fetch fails

Fetch is throttled (250–650ms delay, 2 concurrent workers). Tab strategy has 350–900ms delays.

### Delivery Service Logic

Special handling per service:
- **5Post**: Always fetches from order page (QR code pattern)
- **Avito**: Fetches if tracking is missing or invalid
- **Others** (Yandex, Russian Post, DPD, SDEK): Extracted from list page if present

Tracking validation: 6–12 digit numeric strings.

### Storage Keys

All data is `chrome.storage.local` — no external servers, no API keys.
- `avitoLabels:lastResults` — array of collected orders
- `avitoLabels:lastRun` — ISO timestamp of last run
- `avitoLabels:jobStatus` — job progress metadata

### Testing

Tests use Node.js built-in `test` module (no external dependencies). Test helpers in `tests/helpers/load-script.js` simulate browser globals for unit testing the extension scripts.
