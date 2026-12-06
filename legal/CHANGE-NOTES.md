# Vendor-Neutral Rewrite — Change Notes

**Rewrite date:** 2026-12-07
**Author:** OpenCode (automated rewrite per Sean's 2026-12-07 00:52 Taipei instruction)
**Source files:** `legal/source-drafts-2026-11-17/settime-terms-of-service-draft-2026-11-17.md` and `settime-privacy-policy-draft-2026-11-17.md`
**Output files:** `legal/settime-terms-of-service.md`, `legal/settime-privacy-policy.md`, `terms/index.html`, `privacy-policy/index.html`

---

## 1. Every vendor name removed and what it became

### Terms of Service

| Location in source draft | Original text | Replaced with | Note |
|---|---|---|---|
| Section 6 heading (EN) | "Orders, payment and our reseller Paddle" | "Orders, payment and our payment processor" | |
| Section 6 heading (ZH) | 「訂購、付款及經銷商 Paddle」 | 「訂購、付款及金流服務商」 | |
| ToS 6.1 (EN) | "our online reseller Paddle.com. Paddle.com is the Merchant of Record for all our orders. Paddle provides all customer service inquiries and handles returns for orders placed through Paddle checkout. When you buy through Paddle checkout, the purchase is also subject to the [Paddle Buyer Terms](https://www.paddle.com/legal/checkout-buyer-terms), and Paddle processes your payment details under its own [privacy policy](https://www.paddle.com/legal/privacy)." | "our payment processor acts as the merchant of record and charges your payment method. The purchase is also subject to that processor's buyer or checkout terms, and your payment details are processed under the processor's own privacy policy. The identity of our payment processor, and links to its buyer terms and privacy policy, are provided at checkout and on the receipts or invoices the processor issues." | Removed Paddle brand name, paddle.com and paddle.com URLs; redirected identity/links to checkout and receipts |
| ToS 6.1 (ZH) | 「本公司之訂購流程由線上經銷商 Paddle.com 執行。Paddle.com 為本公司所有訂單之登記賣方（Merchant of Record）。」 + Paddle Buyer Terms URL + Paddle privacy URL | 「線上結帳訂單，由我們的金流服務商／登記賣方（Merchant of Record）向您的付款方式收款。」[金流服務商身分及條款連結於結帳頁面及收據上提供] | |
| ToS 6.4 (EN) | "we or Paddle may retry the charge" | "we or our payment processor may retry the charge" | |
| ToS 6.4 (ZH) | 「本公司或 Paddle 得重新扣款」 | 「本公司或金流服務商得重新扣款」 | |
| ToS 7.1 (EN) | "billed monthly in advance through Paddle" | "billed monthly in advance through checkout" | |
| ToS 7.1 (ZH) | 「每月經由 Paddle 預先收費」 | 「每月經由結帳頁面預先收費」 | |
| ToS 7.2 (EN) | "billed in monthly installments in advance through Paddle" | "billed in monthly installments in advance through checkout" | |
| ToS 7.2 (ZH) | 「經由 Paddle 每月預先分期收費」 | 「每月預先分期收費」 | |
| ToS 7.5 (EN) bullet 1 heading | "Orders placed through Paddle:" | "Orders placed through online checkout:" | |
| ToS 7.5 (EN) | "Paddle, as Merchant of Record, collects the remaining fees … we may arrange for Paddle to collect … by a Paddle invoice … Paddle issues the receipt or invoice, and Paddle's [Buyer Terms](https://www.paddle.com/legal/checkout-buyer-terms) apply to that payment." | "our payment processor, as merchant of record, collects the remaining fees … we may arrange for the processor to collect … by an invoice the processor issues … The processor issues the receipt or invoice, and the processor's buyer or checkout terms apply to that payment." | Removed all Paddle mentions and paddle.com Buyer Terms URL |
| ToS 7.5 (ZH) bullet 1 | 「剩餘費用由登記賣方 Paddle 收取」 + Paddle帳單 + Paddle買方條款URL | 「剩餘費用由我們的金流服務商（登記賣方）收取」 + 金流服務商帳單 + 其買方條款或結帳條款 | |
| ToS 7.5 (EN) late payment | "For orders placed through Paddle, collection is handled by Paddle under its Buyer Terms." | "For orders placed through checkout, collection is handled by our payment processor under its buyer or checkout terms." | |
| ToS 7.5 (ZH) late payment | 「經由 Paddle 之訂單，由 Paddle 依其買方條款處理收款。」 | 「線上結帳之訂單，由金流服務商依其買方條款或結帳條款處理收款。」 | |
| ToS 8.1 (EN) | "through the Paddle customer portal (the "Manage subscription" link in your Paddle emails, or https://paddle.net)" | "through the customer portal linked from your billing or receipt emails" | Removed paddle.net URL and "Manage subscription" vendor-label; Settings > Billing path retained |
| ToS 8.1 (ZH) | 「透過 Paddle 客戶入口（Paddle 郵件中之「Manage subscription」連結或 https://paddle.net）」 | 「透過帳務或收據電子郵件中的客戶入口連結」 | |
| ToS 10.1 (EN) placeholder | "confirm '1 month' or '30 days' to match the Paddle price setting" | "confirm '1 month' or '30 days' to match the billing configuration" | Removed "Paddle price setting" phrase |
| ToS 10.1 (ZH) | 「須與 Paddle 價格設定一致」 | 「須與計費設定一致」 | |
| ToS 10.4 (EN) | "is collected through Paddle checkout … Paddle checkout shows" | "is collected through checkout provided by our payment processor … Checkout shows" | |
| ToS 10.4 (ZH) | 「須經由 Paddle 結帳頁面登錄付款方式 … Paddle 結帳頁面將顯示」 | 「須經由我們金流服務商提供之結帳頁面登錄付款方式 … 結帳頁面將顯示」 | |
| ToS 10.5 (EN) | "Paddle charges the payment method on file on the day the Trial ends" | "our payment processor charges the payment method on file on the day the Trial ends" | |
| ToS 10.5 (ZH) | 「並由 Paddle 於試用結束當日向登錄之付款方式扣款」 | 「並由金流服務商於試用結束當日向登錄之付款方式扣款」 | |
| ToS 10.6 (EN) | "Paddle sends its 'trial ending soon' email at least 7 days before the Trial ends. Kairos does not control the timing of that email." | "We or our payment processor will email a reminder at least 7 days before the Trial ends." | Key substantive change: now Kairos also takes responsibility; "Kairos does not control timing" removed (Sean committed to 7-day reminder; either Kairos or processor can send it) |
| ToS 10.6 (ZH) | 「Paddle 會於免費試用結束前至少 7 日寄送「試用即將結束」通知郵件。該郵件之寄送時間非本公司所能控制。」 | 「本公司或金流服務商將於免費試用結束前至少 7 日以電子郵件通知提醒。」 | |
| ToS 10.7 (EN) | "through the Paddle customer portal (the "Manage subscription" link in your Paddle emails, or https://paddle.net)" | "through the customer portal linked from your billing or receipt emails" | Same as 8.1 |
| ToS 10.7 (ZH) | 「透過 Paddle 客戶入口（Paddle 郵件中之「Manage subscription」連結或 https://paddle.net）」 | 「透過帳務或收據電子郵件中的客戶入口連結」 | |
| ToS 16 (EN) | "third-party providers such as Paddle (payments), cloud hosting and AI model providers" | "third-party providers such as our payment processor, cloud hosting and AI model providers" | |
| ToS 16 (ZH) | 「第三方供應商，例如 Paddle（金流）、雲端主機及 AI 模型供應商」 | 「第三方供應商，例如金流服務商、雲端主機及 AI 模型供應商」 | |
| ToS 20.1 (EN) | "security, fraud or legal risk to us, Paddle or other users" | "security, fraud or legal risk to us, our payment processor, or other users" | |
| ToS 20.1 (ZH) | 「對本公司、Paddle 或其他使用者造成安全、詐欺或法律風險」 | 「對本公司、金流服務商或其他使用者造成安全、詐欺或法律風險」 | |

### Privacy Policy

| Location | Original text | Replaced with | Note |
|---|---|---|---|
| Section 2 billing row (EN) | "Card and payment details are collected and processed by Paddle, not by us." | "Card and payment details are collected and processed by our payment processor, not by us." | |
| Section 2 billing row source (EN) | "you, via Paddle" | "you, via our payment processor" | |
| Section 2 billing row (ZH) | 「信用卡及付款資料由 Paddle 蒐集處理，本公司不經手。」 | 「信用卡及付款資料由我們的金流服務商蒐集處理，本公司不經手。」 | |
| Section 2 billing row source (ZH) | 「您，經由 Paddle」 | 「您，經由金流服務商」 | |
| Section 4 first bullet (EN) | "**Paddle** (Paddle.com Market Ltd and its affiliates), our reseller and Merchant of Record … Paddle acts as an independent controller for payment data under its [privacy policy](https://www.paddle.com/legal/privacy)." | "**Our payment processor**, which acts as merchant of record … Our payment processor acts as an independent controller for payment data under its own privacy policy, which is provided at checkout and on receipts or invoices it issues." | Removed "Paddle", "Paddle.com Market Ltd", and paddle.com privacy URL |
| Section 4 first bullet (ZH) | 「**Paddle**（Paddle.com Market Ltd 及其關係企業）… Paddle 依其[隱私權政策](https://www.paddle.com/legal/privacy)以獨立控管者身分處理付款資料。」 | 「**我們的金流服務商** … 金流服務商以獨立控管者身分，依其隱私權政策處理付款資料；該政策於結帳頁面及金流服務商開立之收據或帳單上提供。」 | |
| Section 9 cookies (EN) | "strictly necessary cookies for log-in, security and checkout (including Paddle checkout)" | "Strictly necessary cookies for log-in, security and checkout (including checkout provided by our payment processor)" | |
| Section 9 cookies (ZH) | 「用於登入、資安及結帳（包括 Paddle 結帳）」 | 「用於登入、資安及結帳（包括由我們金流服務商提供之結帳）」 | |

---

## 2. Billing wording reworked for merchant-of-record neutrality

The following structural changes go beyond name substitution:

1. **ToS 6.1 — Merchant of Record clause rewritten.** The original text quoted a Paddle-style disclosure ("Paddle.com is the Merchant of Record for all our orders") and linked directly to Paddle's buyer terms and privacy policy. The new text states the merchant-of-record principle neutrally and directs readers to the processor's identity and terms at checkout and on receipts/invoices. This wording works for any MoR processor.

   After the first sentence, the rewrite also states that the payment processor handles payment-related customer service and returns for checkout orders, and that product and account support remains with Kairos at support@kairosaitech.com. (The source's 'Paddle provides all customer service inquiries and handles returns' was broader than payment-related support; product support stays with Kairos.)

2. **ToS 7.5 — Remaining fees collected by checkout processor.** Language previously said "Paddle" collects remaining annual fees or issues the invoice; now attributed to "our payment processor, as merchant of record." The direct-with-Kairos bank-transfer path (Section 6.3) is unchanged.

3. **ToS 8.1 and 10.7 — Cancellation portal.** Removed the specific URL `https://paddle.net` and the label "Manage subscription" (a Paddle-specific UI label). Retained the Settings > Billing path in the app and the support email, and replaced the vendor portal link with the generic "customer portal linked from your billing or receipt emails" — accurate for both Paddle and Creem.

4. **ToS 10.6 — Trial-ending reminder.** Substantively changed: the original said "Paddle sends its 'trial ending soon' email … Kairos does not control the timing." The rewrite says "We or our payment processor will email a reminder at least 7 days before the Trial ends." This better reflects Sean's commitment to ensuring the reminder goes out regardless of processor, and it no longer disclaim Kairos's ability to send the reminder.

5. **Privacy Section 4 — Payment processor as independent controller.** The original explicitly named Paddle.com Market Ltd and linked to paddle.com/legal/privacy. The new wording refers to "our payment processor" acting as an independent controller under "its own privacy policy, which is provided at checkout and on receipts or invoices it issues." This accurately describes both Paddle and Creem MoR model without hardcoding either.

---

## 3. Items that still require attention before publication

The following items are **not** vendor-neutral concerns but were noted during the rewrite:

| Item | Location | Action needed |
|---|---|---|
| Registered address | ToS 1 / 25; PP 1 / 12 | Fill [registered address] |
| Publication date | Throughout | Fill [publication date] once approved |
| Trial duration "1 month or 30 days" | ToS 10.1 | Sean to confirm once billing is configured |
| Pricing page URL | ToS 5.1, 5.2 | Fill [pricing page URL] |
| Dashboard tonnage display | ToS 5.5 | Confirm before launch |
| 95% accuracy citation | ToS 11.1 | Define measurement method or remove |
| AI model training opt-in | ToS 12.4 | Sean to confirm opt-in only |
| Export options / deletion | ToS 12.6 | Confirm |
| Court jurisdiction (exclusive vs non-exclusive) | ToS 23.2 | Lawyer to advise |
| EU GDPR representative | PP 1 | Lawyer FLAG |
| Taiwan PDPA purpose codes | PP 3 | Lawyer to confirm |
| Hosting / AI / email / analytics providers | PP 4 | Fill placeholders |
| Subprocessor list URL | PP 4 | Confirm |
| Data locations for international transfers | PP 5 | Confirm |
| Billing record retention period | PP 6 | Lawyer/accountant to advise |
| Cookie settings link | PP 9 | Fill once analytics decided |
| Taiwan data authority | PP 7 | Confirm competent authority at publication |
| Data protection officer | PP 12 | Confirm whether one is appointed |

---

## 4. Items confirmed as vendor-neutral — no change needed

- Company name and UBN (Kairos.ai Co., Ltd., 60656358) — unchanged
- Support email (support@kairosaitech.com) — unchanged
- Taiwan direct-pay / bank-transfer / 統一發票 path (ToS 6.3, 7.5) — unchanged; already vendor-neutral
- 5% 營業稅 wording — unchanged
- All non-payment sections (accuracy, acceptable use, IP, liability, etc.) — unchanged in substance
- Annual renewal reminder (30 days) — unchanged
- 14-day refund window (by reference to Refund Policy) — unchanged
- 12-month Annual Term commitment structure — unchanged
- Consumer protection carve-outs — unchanged
- Governing law (Taiwan) and courts — unchanged
- Pilot / order-form carve-out (ToS 10.9) — unchanged
