# legal/

This directory holds the canonical legal text for SetTime's Terms of Service and Privacy Policy.

## Files

| File | Description |
|---|---|
| `settime-terms-of-service.md` | Canonical bilingual ToS (English + 繁體中文). Edit this file first, then sync to `terms/index.html`. |
| `settime-privacy-policy.md` | Canonical bilingual Privacy Policy (English + 繁體中文). Edit this file first, then sync to `privacy-policy/index.html`. |
| `legal.css` | Shared stylesheet used by `/terms/` and `/privacy-policy/`. Palette from `pricing/pricing.css`. |
| `README.md` | This file. |
| `CHANGE-NOTES.md` | Record of vendor-name replacements and billing wording changes from the 2026-12-07 rewrite. |

## Rules

### Keep HTML in sync with Markdown

`terms/index.html` and `privacy-policy/index.html` are hand-authored renderings of the markdown files above. When you edit the markdown, update the corresponding HTML. There is no build step — the HTML is not generated.

### No vendor names in legal text

**Do not add any payment-processor name to these documents.** Use neutral terms:
- English: "our payment processor", "our payment processor / merchant of record"
- 繁中：「我們的金流服務商」「金流服務商／登記賣方（Merchant of Record）」「付款處理商」

If the payment processor changes, only the checkout UI and receipts need to change — the legal text does not.

### noindex and unlinked until launch

Both `/terms/` and `/privacy-policy/` carry `<meta name="robots" content="noindex, nofollow">` and are **not** linked from:
- `sitemap.xml`
- `sitemap.txt`
- `robots.txt`
- `index.html`
- `i18n.js`
- any locale page
- any footer

Do not add them to those files until Sean approves publication **and** all `[bracket]` placeholders, `[LAWYER FLAG]`, and `[DECISION FOR SEAN]` items are resolved.

### Placeholders

Every `[bracket]` in the markdown and HTML is a pending decision or unconfirmed fact. Do not invent values (registered address, EU representative, hosting provider, analytics tool, cookie settings URL, publication date). Resolve them with Sean and legal counsel before launch.
