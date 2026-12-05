# PR2 — Product catalogue and seasonal collections

Status: proposed catalogue, not a live offer. Builds on PR0 and PR1. All names, formats and launch phases are provisional; no supplier SKUs, prices or availability are confirmed.

## Product families
| ID | Working label | Scope | Phase |
|---|---|---|---|
| books | Lyzey Books | Photobooks, family albums, annual books | MVP |
| calendars | Lyzey Calendars | Wall and family calendars | 2 |
| cards | Lyzey Cards | Christmas cards, invitations, thank-you cards | 2 |
| prints | Lyzey Prints | Photo prints and posters | 3 |
| gifts | Lyzey Gifts | Mugs, puzzles and personalized gifts | 3 |
| publishing | Lyzey Publishing | Recipe, genealogy and anniversary books | 4 |
| business | Lyzey Business | Organization and business products | 4 |

Phases are planning gates, not dates. MVP remains one photobook format, one provider and a small template set. Later publishing and business offers require separate product validation.

## Provisional product definitions
| Internal ID | Proposed specification | Status |
|---|---|---|
| book.square.hardcover | Small square hardcover, approximately 24 pages | Prototype only; exact dimensions/page range pending |
| book.square.softcover | Square softcover | Candidate after MVP |
| book.landscape.hardcover | Landscape hardcover | Candidate |
| calendar.wall | Wall calendar, year-specific | Candidate |
| card.folded | Folded card | Candidate |
| card.flat | Flat card | Candidate |
| print.poster | Photo poster | Candidate |
| gift.mug | Personalized mug | Candidate |
| gift.puzzle | Photo puzzle | Candidate |

Provider mappings must record provider, SKU, destination, currency, dimensions, page-count rules, paper/finish, bleed, resolution, template compatibility, quote validity and verification date. Never expose unmapped products as orderable. No automatic provider substitution.

## Collection taxonomy
Collections are reusable merchandising and template groups, not independent stores or physical SKUs. A product/template may belong to multiple collections.

| Collection ID | Working name | Initial concepts | Phase |
|---|---|---|---|
| family | Lyzey Family | Family memories, grandparents | MVP |
| travel | Lyzey Travel | Summer and travel albums | MVP |
| our-year | Lyzey Our Year | Annual family review | 2 |
| christmas | Lyzey Christmas | Christmas memories, cards, calendar gifts | 2–3 |
| baby | Lyzey Baby | First year | 4 |
| wedding | Lyzey Wedding | Wedding albums and cards | 4 |
| celebration | Lyzey Celebration | Baptism, confirmation, anniversaries | 4 |
| memories | Lyzey Memories | Remembrance books | 4 |
| pets | Lyzey Pets | Pet memories | Later |
| nordic | Lyzey Nordic | Cabin, nature and outdoor memories | Later |

## MVP templates
Start with three original templates: family classic, travel journal and minimal photo album. Support Norwegian text and readable typography; English localization later. Each template has stable ID, revision, compatible product IDs, locale, rights record, thumbnail, editable fields, print validation constraints and accessible labels. No unauthorized stock art or fonts. Template revision is pinned to each project/order.

## Catalogue contract (design only)
Separate product family, product definition, variant, template, collection, provider mapping and offer. Stable IDs are independent of display names. Offers are destination-specific, with verified provider quote, currency, tax/shipping breakdown, effective dates and availability. Preserve immutable order snapshots. Use draft, validated, active and retired states; retirement does not invalidate existing orders. Do not store customer images in public catalogue assets.

## Seasonal operating calendar (Norway-first)
Prepare assets 4–8 weeks before each campaign, with dates and deadlines checked annually.
- January: Our Year and calendars.
- February: Mother's Day and Valentine's Day.
- Spring: Easter, confirmation, May 17.
- Summer: travel and family.
- Autumn: school memories and early Christmas preparation.
- November: Father's Day and Christmas gifting.
- December: Christmas and annual memories.
Christmas 2027 is a proposed target, not a guaranteed launch. Confirm country-specific delivery cutoffs before publishing; disable unsupported delivery promises after cutoff.

## Activation gates
A product becomes orderable only after exact SKU/format validation, sample quality, rights, accessible editor/template, server-side quote, verified taxes/shipping, privacy/retention, support and fulfillment tests. PR1 provider selection and paid sample approvals remain prerequisites. No spending or publication authorized.

## Next
PR3: technical architecture, catalogue model and editor/provider boundaries. Do not implement a full custom editor or expand MVP scope before feasibility is established.
