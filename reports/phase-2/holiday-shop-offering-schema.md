# United Main Holiday Shop — offering schema

**Status:** product-owner review artifact; not a published marketplace, merchant representation, reservation, referral, or transaction surface. **Observation cutoff:** 2026-11-28 UTC. This schema reuses retained, public-source evidence only. It does not assert present inventory, price, fulfillment, or participation after that date.

## Common record

| Field | Meaning / permitted values |
|---|---|
| `merchant_id` | Stable existing business identifier where verified; otherwise an unresolved merchant lead identifier. |
| `merchant_display_name` | Supported display name, or cohort-provided name marked `Unverified`. |
| `product_id` | Merchant-published ID when retained; otherwise local, non-canonical review-row ID. |
| `offering_type` | `individual_product`, `merchant_published_gift_card`, `merchant_published_category`, or `proposed_collection`. |
| `published_name` | Verbatim published name; `Unknown` if none was retained. |
| `description` | Published description, labelled category statement, or `Unknown`. |
| `gifting_category` | Editorial review classification, never a merchant-supplied claim. |
| `price` / `currency` | Observed price and ISO currency, `Unknown`, or `not applicable`. Historical price is not a current offer. |
| `availability_status` | `observed_available`, `observed_out_of_stock`, `unknown`, or `not_assessed`; all observations are timestamp-bound. |
| `commercial_action_type` | `catalog_review`, `merchant_checkout_referral_candidate`, `gift_card_referral_candidate`, `inquiry_candidate`, `in_store_only_unknown`, or `none`. Candidates need merchant confirmation. |
| `published_url` / `image_url` | Public page URL and directly published asset URL only when retained; `Unknown` is not evidence that none exists. |
| `source_provenance` | Source URL, observed time, snapshot SHA-256, capture type, and resolution method. Raw snapshots remain local. |
| `evidence_status` | `supported`, `advertised`, `unknown`, `conflicting`, or `unverified`. |
| `unknowns_and_confirmation` | Specific limits: current stock, price, fulfillment, permission, and participation. |
| `reservation_eligibility` | `merchant_confirmed`, `not_eligible`, `unknown`, or `not_applicable`. A catalog does not imply reservation eligibility. |
| `merchant_confirmation_status` | `unconfirmed`, `merchant_confirmed`, `merchant_declined`, or `not_contacted`. Phase 2 contains no outreach. |
| `fulfillment_methods` | Observed published method(s), `unknown`, or `advertised_not_tested`; never infer pickup/shipping from a cart. |
| `availability_observed_at` | UTC instant associated with availability; it is not an inventory guarantee. |
| `producer_seller_relationship` | Distinguishes merchant seller, external catalog seller, venue/aggregator, and producer where supported. |
| `editorial_gifting_attributes` | Clearly editorial tags for owner review; no suitability or health claim. |
| `image_use_permission_status` | `unknown`, `merchant_granted`, `platform_terms_review_required`, or `not_applicable`. Public image is not reuse permission. |

## Guardrails

- Product rows and proposed collections are separate. A category collection is a product-owner hypothesis, not merchant inventory.
- A catalog or link does not prove checkout, pickup, or United Main referral permission.
- Refreshing evidence requires an authorized host, robots-compliant read-only retrieval, and a new timestamp. No live refresh was performed.
