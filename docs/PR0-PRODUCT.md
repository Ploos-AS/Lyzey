# Lyzey — PR0: Photobook product and supplier feasibility

Status: proposal | Owner: Ploos AS | 2026-12-05

## Vision
Lyzey helps families create and order beautiful photobooks, initially for Norway, with accessible design, private storage and seasonal collections. It is a transactional consumer product first; optional SaaS subscriptions are not assumed. Ploos Commerce handles supplier/portfolio strategy, while Lyzey owns the customer experience.

## Initial product
One photobook format with a small number of templates, private upload, easy layout/caption editing, print preview and quality checks, transparent full delivered price, checkout, fulfillment status and customer support. Accessible/senior-friendly controls from day one.

### Customer flow
Choose template -> upload photos -> edit -> validate resolution, bleed and page count -> approve proof -> confirm final cost including shipping/taxes -> pay -> submit print order -> tracking/support -> photo retention or deletion.

## Photobook providers to research
| Candidate | What to validate |
|---|---|
| Prodigi Studio + Prodigi | Embedded/white-label editor licensing and technical handoff, print formats, Norway prices and fulfillment |
| Gelato | Photo book options, print API and requirements, delivered Norway price, whether own editor is needed |
| Lulu Print API | Book/photobook quality, paper and color, PDF production requirements, shipping and VAT |

Do NOT claim suppliers are chosen or already integrated. Place identical paid test orders where feasible. Score editor/API, book quality, SKU/finishing, print-ready validation, end-to-end Norwegian price, shipping reliability, DPA/data location, retention/deletion, webhooks, cancellations/returns and support.

## Proposed boundaries
**MVP:** Norwegian storefront, photobooks, provider-assisted editor if appropriate, minimal templates, private image storage, checkout, one provider, tracking and deletion.
**Later:** calendars, Christmas cards, annual family books, collaboration, other languages and gifts.
**Not MVP:** native complete design editor, AI image generation, marketplace, subscriptions, multi-provider automatic routing.

## Architectural direction (not committed)
SvelteKit frontend, Go services, PostgreSQL metadata, private S3-compatible image storage, signed upload URLs and least-privilege access. A provider adapter abstraction may expose quote, validate, submit order, status, cancel-if-supported and webhook. Prefer Alpine containers where appropriate. Reuse Ploos Identity/Ploos Deploy only after technical fit is checked. Do not build unnecessary backend before a provider feasibility test.

## Privacy, operational and commercial requirements
Photos must not be used for AI training or advertising profiling. Define lawful basis, processor agreements, deletion/retention, export, encryption, access restrictions and support controls. Establish legal seller, import/VAT, payment fees, refunds and reproduction rights. Test real delivered price and contribution margin before promises.

## Seasonal path
Phase 1: family photobooks and travel. Phase 2: yearly memory books and calendars. Phase 3: Christmas cards and gift collections, only with confirmed shipping deadlines. Phase 4: wedding, baby, confirmation, memorial and organization yearbooks.

## Feasibility gates
1. Obtain current supplier terms, editor/API specs, test credentials and exact Norway shipping/tax rules.
2. Order a comparable 20–30-page photobook from viable partners; inspect sharpness, binding, color, packaging and delivery.
3. Trial an end-to-end sandbox project and a paid physical order.
4. Run five to ten customer usability interviews, including older adults.
5. Document business model, launch scope and break-even assumptions.
6. Open implementation backlog only after the chosen path is technically and commercially viable.

## Exit criteria
- [ ] Document vendor comparison based on evidence and samples.
- [ ] Decide editor (embedded versus own) and primary provider.
- [ ] Define privacy, seller-of-record and support workflow.
- [ ] Decide formats, price, margin and MVP acceptance tests.
- [ ] Define interface with Ploos Commerce.
