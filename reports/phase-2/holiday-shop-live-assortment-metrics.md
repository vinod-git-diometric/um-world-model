# Holiday Shop Phase 2 — live assortment discovery

**Scope:** read-only, robots-aware discovery on 2026-11-29 UTC. This is a merchant-review artifact, not a customer-facing listing, referral, reservation, checkout, or claim of merchant participation. Raw captures and the normalized machine-readable inventory remain private and ignored by Git.

## Aggregate result

| Merchant | Actual offering rows | With published price | Availability indicator | Principal limitation |
|---|---:|---:|---:|---|
| The Book Oasis | 18 | 18 | 16 selected rows showed add-to-cart; 2 did not retain a selected status | External Bookshop catalog; physical-store inventory and pickup unestablished |
| Patina'd | 15 | 15 | 10 observed available; 5 observed out of stock | Unique/replenishable status, fulfillment, checkout and image permission unknown |
| Food Rev Kitchen | 10 | 0 | Historical event advertising only | Food Rev is venue/aggregator; individual producer terms/current availability unknown |
| Natural Food Exchange | 0 | 0 | Not assessable | Official page embeds Ecwid store 13433173; safe public probes returned 404/403 |

43 actual offering rows were normalized privately. No row is merchant-confirmed; reservation eligibility and image-use permission remain `unknown`.

## Evidence and access outcomes

- **Book Oasis:** its official site links to a Bookshop.org storefront attributed to The Book Oasis. Selected catalog items have published price and action status. They are **external catalog products**, not evidence of physical-store stock. The internal book-search page is a form and was not submitted.
- **Patina'd:** the approved official shop exposed 15 named catalog cards with USD price and sold-out indicator where present. The catalog does not establish purchase, pickup, shipping, or durable inventory.
- **Food Rev:** `www.food-rev.com` verifies Food Rev Kitchen at 3 Marble Street as a shared culinary space. The Holiday Sip & Shop page names producer offerings, not Food Rev-owned inventory. Its Saturday Cafe pre-order link was not opened.
- **Natural Food Exchange:** the official page identifies `app.ecwid.com` store `13433173`. Robots allowed the safe probes; `/store/13433173` returned 404 and safe API paths returned 403. This is not evidence of no offerings.

## Prioritized merchant-confirmation candidates

1. Book Oasis: confirm whether selected Bookshop items are permitted referrals and nominate physical-store gifts with stock and price.
2. Patina'd: confirm the ten observed-available items, condition, one-of-one versus replenishable status, and approved checkout/image usage.
3. Food Rev: confirm the current seasonal event date and which producer—not Food Rev—may authorize each offering; obtain current price, pickup and seller links.
4. Natural Food Exchange: provide merchant-approved public product URLs or a non-transactional catalog view; reconcile advertised address with the physical graph before presentation.

## Metrics and limits

The initial sandbox-only run yielded four `robots_dns_error` outcomes. The approved execution-network retry retrieved 14 public HTML pages, one non-HTML response, one 404, and two 403 Ecwid API responses. No forms, carts, purchases, reservation flows, or checkout endpoints were opened. Per-merchant active retrieval remained below 15 minutes.
