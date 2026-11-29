# Phase 2.3 — commercial utility validation

## Decision

Partially complete, evidence-backed dossiers can support an **L2 actionable business profile** before dossier completeness, but only when the profile exposes its evidence limits and does not represent itself as merchant-confirmed. This is a product-utility finding for the ten-case diagnostic, not a finding of merchant demand, production readiness, economic superiority, Gate A progress or Gate B compliance.

This work reuses frozen Phase 2.2R Method C outputs and the independent field-support review; it makes no live request, parser change, provider integration, merchant contact or physical-graph change. Unsupported and indeterminate historical assertions remain unchanged in private evidence. The profile rubric is separate from digital maturity, dossier completeness and the experiment gates.

## Separate profile-readiness rubric

| Level | Required evidence |
| --- | --- |
| L1 — Discoverable business | Supported display name, advertised civic location, business category and attributable provenance. |
| L2 — Actionable business profile | L1, supported product/service categories, published commercial contact channel, explicit digital-presence disposition (which may be Unknown), and clear unresolved-evidence flags. |
| L3 — Verified commercial profile | L2, independently corroborated advertised premises, recent operating evidence, and reviewed digital-commerce capabilities. |
| L4 — Merchant-confirmed digital twin | Explicit merchant confirmation, merchant-confirmed commercial attributes, and a defined maintenance/correction process. |

“Supported” means the Phase 2.2R independent agent found the frozen cited evidence supports the exact assertion at its stated scope. It does not mean that the fact is current-world truth. A field marked Conflicting can satisfy a lower profile level only when the conflict itself is supported and is shown prominently; it cannot silently become a resolved merchant identity or premise. Independent review is not human review.

## Rescoring the frozen diagnostic sample

The rescore uses Method C because it retains prior deterministic assertions and adds only bounded research. No unsupported field was used as a requirement. An unavailable unit, coordinate, parcel, official website or current-operation field remains Unknown rather than a negative fact.

| Frozen case | Readiness | Exact requirements still missing for the next level |
| --- | --- | --- |
| Sound City Entertainment — 230 Main St | L2, identity conflict shown | L3: independently corroborated premises; recent operating evidence; reviewed digital-commerce disposition beyond Unknown. Name change requires merchant confirmation. |
| Christopher Street Condo Trust — 1 Christopher St | L1 | L2: supported services/categories and an attributable commercial contact channel. Not a prototype candidate because it is residential-linked and commercial scope is unverified. |
| Winston Law Group, LLC — 2 Main St, Suite 350 | Below L1 | L1: a supported unambiguous display name. The frozen combined legacy/successor name assertion was independently reviewed as unsupported. |
| Prometheus Home Services — 76 Maple St, Suite 200 | L2, current-operation conflict shown | L3: independently corroborated premises; recent operating evidence resolving the published closure/listing conflict; reviewed digital-commerce capability. |
| Little Caesars Pizza — 200C Main St | L2 | L3: independently corroborated premises; recent operating evidence; reviewed digital-commerce capability. |
| Pignone's Cafe — 319 Main St | L2, hours conflict shown | L3: independently corroborated premises; recent operating evidence; reviewed digital-commerce capability. |
| Anderson-Bryant Funeral Home — 4 Common St | L2, identity and civic conflicts shown | L3: resolved/independently corroborated premises; recent operating evidence at the frozen civic; reviewed digital-commerce capability. The successor location must not replace the frozen location silently. |
| Christine's Sweet Shoppe & More — 1 Central St | L2, hours conflict shown | L3: independently corroborated premises and reviewed digital-commerce capability. The 2026-10-14 activity evidence meets the recency window but does not prove continuity. |
| Natural Food Exchange — 39 Pleasant St, Unit 1A | L2 | L3: independently corroborated premises; recent operating evidence; reviewed digital-commerce capability. |
| The Dirty Doodle — 236 Main St | L1 | L2: supported product/service categories. The frozen full category conflict was independently reviewed as unsupported; its civic corroboration is also indeterminate because source independence is not established. |

Distribution: **Below L1: 1; L1: 2; L2: 7; L3: 0; L4: 0.** The seven L2 cases demonstrate that useful profile utility can exist before full dossier completeness. They do not demonstrate premises occupancy, current operation, legal identity or digital-maturity level.

## Merchant-reviewable prototypes

Four unconfirmed drafts are prepared for public-facing commercial businesses with supported L2 fields and no frozen identity/closure conflict. They are review materials, not website listings, merchant representations or outreach. Each keeps commercial facts attributable and includes questions that the project owner may assess; no contact is authorized in this phase.

| Draft | Why suitable | Material limitation |
| --- | --- | --- |
| [Little Caesars Pizza](merchant-profile-drafts/little-caesars-pizza.md) | Supported identity, civic, category, contact, menu categories and advertised ordering/delivery. | No recent operating evidence or independently corroborated premises. |
| [Pignone's Cafe](merchant-profile-drafts/pignones-cafe.md) | Supported identity, civic, category, contact, menu categories and advertised ordering. | Published hours conflict; no recent operating evidence or independently corroborated premises. |
| [Christine's Sweet Shoppe & More](merchant-profile-drafts/christines-sweet-shoppe.md) | Supported identity, civic, contact, category, categories and recent dated activity evidence. | Published hours conflict; digital disposition remains Unknown; no independently corroborated premises. |
| [Natural Food Exchange](merchant-profile-drafts/natural-food-exchange.md) | Supported identity, civic/unit, category, contact, official site, categories and advertised ordering link. | No recent operating evidence or independently corroborated premises; transaction function was not tested. |

Excluded from drafts: the residential-linked trust; Winston Law Group because the combined name assertion was unsupported; Prometheus because published closure evidence conflicts with directories; Anderson-Bryant because the historical and successor identities/premises conflict; Sound City because the possible rebrand is unresolved; and The Dirty Doodle because product/service categories did not survive independent review. This is an eligibility decision, not a claim that an excluded business is inactive or unsuitable in reality.

## Product-owner human review packet

Use [the review packet](commercial-utility-review-packet.md) with the four drafts. For each draft, the project owner should separately mark: factual accuracy of displayed attributes; whether the evidence-status and unknown/conflict labels are understandable; whether the profile would help a commercial user decide a next step; corrections required before any representation; and whether the profile is useful despite its explicit limitations. The packet records human opinion as human review; it must not be replaced by another agent review.

The owner should reject or correct any statement that implies current operation, legal entity, premises occupancy, transaction availability, merchant endorsement or willingness to adopt United Main. Merchant confirmation, correction workflow and maintenance ownership remain prerequisites for L4.

## Evidence, scope and next review boundary

All scoring traces to the frozen Phase 2.2R Method C dossier output and the independent review. The independent review supported 68 substantive Method C assertions, found two unsupported and one indeterminate assertion, and retained 49 Unknown abstentions. Its private file hashes to `12300749aada71342812f4ffe49501f07082b5a5ae5e0cbb0609d6632c32e3be`; all 32 referenced snapshots passed hash checking. This report does not correct the frozen material or recalculate its historic metrics.

The source captures, row-level dossiers, selection manifest, reviewer packet and review key remain ignored outside Git. Public report content is restricted to narrow commercial facts in the four drafts and aggregate counts. No attempt is made to estimate a commercial population, revenue, adoption, willingness to pay, or the cost of a completed production dossier.

Gate A remains formally open. Its independent address/parcel accuracy, coverage and provenance requirements remain unchanged. Gate B is not evaluated. Stop for project-owner review before merchant outreach, additional acquisition, profile publication, automated workflow design or any change to the frozen cohort or physical graph.
