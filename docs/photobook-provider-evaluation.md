# PR1 — Photobook provider evaluation
Status: discovery, 2026-12-05. No supplier approval or paid orders.

## Evidence and candidates
Prodigi Studio is the first prototype candidate, not a final selection. Official sources reviewed:
- https://studio.prodigi.com/ — hosted white-label editor, merchant templates, production/shipping charges without mandatory Studio subscription; hardcover and softcover available; layflat listed as coming soon.
- https://studio.prodigi.com/developers — embedded editor completion callback and merchant cart integration.
- https://studio.prodigi.com/help/faq — merchant confirms paid order; project data and uploads retained 30 days; responsive editor. Long-term reopening and portability require validation.
- https://studio.prodigi.com/help/studio-api — server-side template API and immutable review exports; API-created books cannot be opened in embedded editor. Do not conflate the embed order flow with the export/production-handoff flow.
- https://www.prodigi.com/print-api/docs/ — v5 sandbox/live credentials, quotes, draft and submission, status/webhooks. Sandbox orders are not charged or printed; shared account resources may still be live.
- https://studio.prodigi.com/pricing — costs vary by SKU, destination and page count; production prices exclude shipping/tax.
- https://studio.prodigi.com/help — November 18 product update; validate actual Norway SKU availability.
- https://www.prodigi.com/photo-book-maker/ — identifies Peecho as partner candidate; independence and terms unknown.
- https://polotno.com/sdk/product/industries/photo-products — separate editor SDK candidate if provider-independent editing becomes necessary; vendor claims not tested.

| Candidate | Role | Evidence status |
|---|---|---|
| Prodigi Studio + Print API | First embedded-editor spike | Official documentation reviewed; account and live tests pending |
| Gelato | Alternative print fulfillment | PR0 candidate; current photobook SKU/API/editor and Norway quote not verified in this review |
| Lulu Print API | Alternative book fulfillment | PR0 candidate; photo quality and Norway quote not verified |
| Peecho | Additional photobook candidate | Identified via Prodigi partner reference; API, editor, terms and independence unverified |
| Polotno | Optional independent editor SDK, not printer | Vendor describes print exports; licensing, accessibility and cost unverified |

## Prototype contract
Use a small square hardcover template, approximately 24 pages if supported by each provider; choose closest equivalent otherwise and document differences. Use synthetic or licensed non-personal photos. Validate Norwegian text, mobile layout, resolution warnings, crop/bleed, template flexibility, edit/reopen behavior and exact SKU. Keep API keys server-side. Do not store signed URLs or personal data in logs.
First test embed completion and server-verified price/reference; separately evaluate API-created immutable export and print handoff if needed. Never trust browser price, never submit before verified payment, and use stable idempotency/reconciliation. Default to sandbox; explicit separate approval required for live orders.

## Comparable supplier worksheet
For each candidate record source/date, actual SKU, paper/finish, pages, production currency and cost, shipping to Norway, taxes/import fees, total landed cost, delivery estimate and actual delivery, packaging/branding, print color/sharpness/binding, API/editor capabilities, cancellation/refund/support, DPA/subprocessors, retention/deletion and export portability. Unknown is not zero. Record quotes privately if commercially sensitive. Score only verified evidence; no fabricated prices or test results.

## Decision gates
1. Verify account access and applicable terms, DPA and Norwegian seller/import responsibilities.
2. Confirm editor language/accessibility and 30-day retention implications; decide whether Lyzey-owned originals and independent project representation are feasible.
3. Obtain comparable delivered quotes and confirm allowed formats.
4. Complete sandbox order without charge and verify duplicate prevention, failure recovery and tracking.
5. With approval, order comparable physical samples and inspect quality.
6. Choose provider and editor only after measured margin, privacy and usability pass. No live integration or spend authorized by PR1.

## Next PR
Product catalog and seasonal collection definitions can proceed with provisional SKUs; production integration must wait for the above gates. Keep provider-neutral product IDs and separate provider SKU mappings.
