# Backlog

GitHub Issues are the executable work queue. This document holds ideas and work that are not yet ready to become active implementation issues.

## Version 1 Candidates

- Central product and listing schema.
- Product SKU Generator connection or migration path.
- SKU photo-folder readiness detection.
- AI-assisted product listing drafts.
- Owner review and approval workflow.
- Shopify draft publishing.
- Marketplace identifier storage.
- Etsy publishing after Shopify workflow validation.
- Sold-state and duplicate-listing protection.

## Version 2

- Marketing calendar and campaign assistance.
- Listing performance analysis.
- Pricing recommendations based on costs and market conditions.
- Automated stale-listing identification and refresh suggestions.
- Deeper GM Money integration.

## Flagged architectural risks (not yet actionable — no code changed)

- **GM Commerce's Product SKU Generator integration is local-filesystem-only,
  which conflicts with its own stated Vercel deployment target.**
  `lib/sources/sku-generator.ts` and `lib/photo-root.ts` (plus the photo-
  folder creation in `app/pipeline/actions.ts`) read/write the SKU
  Generator's local files (`data/sku-log.json`, `data/config.json`) and
  the local OneDrive photo root directly via `fs`. This works today
  because GM Commerce only runs on `localhost` on the same machine as the
  SKU Generator. The moment GM Commerce is deployed to Vercel (its own
  intended stack) this breaks completely — a Vercel serverless function
  has no access to a local Windows filesystem at all. Concretely: this
  also means nobody but Phil, at his own desktop, can ever select or
  process a non-plant product — Crystal couldn't do this from her phone
  the way she already does in GM Money, even after Version 1 ships.
  Skrybix's own pattern (a small authenticated HTTP endpoint,
  `sku-registry`) is the proven fix once this needs solving — the Product
  SKU Generator would need an equivalent tiny local API instead of GM
  Commerce reading its files directly. Not urgent while GM Commerce is
  local-only; becomes a real blocker the moment real deployment or
  phone-based use is wanted.
- **GM Commerce has no authentication at all.** Fine while it only runs on
  `localhost`; becomes a real exposure (a public URL with unauthenticated
  write access to real product data and local photo-folder creation) the
  moment it's deployed. Skrybix's shared-password-plus-signed-cookie
  pattern is the nearest proven precedent, though the eventual direction
  for this business is real per-person accounts (see `gm-money-webapp`'s
  `CLAUDE.md`), not another shared password.

## Phase F deferred

- **Photography recommendation service: migrate photo-set signal derivation to canonical photo claims when the GMCOM-011-to-canonical bridge lands.** Currently reads `photo_sets`/`photo_assets`/`photo_derivatives` legacy tables directly. Once product reset Phase B creates canonical photo claim predicates, the photography service's data-reading layer should consume those claims rather than the legacy tables. The recommendation value shape and §18 SelectionTrace contract remain unchanged — this is a data-source migration, not a contract change. Tracked in `DECISIONS.md` (2026-08-05).
- **Phase F Slice 6 (SEO) and Slice 7 (merchandising)** — planned in `phase-f-slice-plan.md`, not yet started. No briefs exist yet.

## Future

- More autonomous merchandising and marketing execution.
- Additional sales channels.
- Advanced forecasting and business intelligence.

## Open items from 2026-11-28/29 review (not yet actionable — awaiting Phil's decision)

- **Nursery terminology & grouping model.** "Propagation"/"Propagated Plant"
  is the wrong word for what's actually recorded (a finished, potted,
  sellable unit that may bundle several individually-rooted cuttings, not
  a single cutting-rooting event). Decision: do a small rename + bundle-
  count fix later, no schema/route changes; defer full three-stage
  cutting-level tracking until Phil's physical cutting-tracking process is
  ready. Full proposal: `gm-commerce` PR #182,
  `docs/nursery-terminology-and-grouping-model-proposal.md`.
- **`GM_Commerce_2.0_AI_Enhancement_Proposals.md` (`gm-commerce/docs`, dated
  2026-08-27) has never been decided on.** Five concrete AI features
  (vision-based specimen auto-fill, per-channel copy translation, a chat-
  based listing editor, photo auto-matching, live market pricing) with no
  tracked GitHub issue for any of them. Needs an explicit yes/no/prioritize
  pass, not more drift.
- **Embedded operational AI assistant inside Commerce Center itself**
  (distinct from the content-generation features above) — Phil asked
  whether a direct AI connection with a skill set for running the
  application/business generally would be worthwhile. Not yet speced;
  needs its own proposal before becoming actionable.
- **`gm-commerce-owner-experience-plan.md` Phase 3** ("retire owner-facing
  legacy terminology and remove the duplicate review experience") appears
  still open — `/review` (the legacy editor) still exists in the codebase,
  fail-closed by configuration since 2026-08-06 but not removed. Worth an
  explicit decision: delete it now that it's been closed for months, or
  leave it as a documented fallback.
- **Product Workspace redesign stall** — tracked as `gm-commerce` issue
  #178 (do not raw-merge `agent/round2-phase1-product-workspace`; it has
  diverged 352 commits from `main` since 2026-08-22).
- **`PRODUCT_RESET_2026-08-03.md` disposition** — tracked as this repo's
  issue #33 (formally retire vs. pick surviving sections, e.g. RBAC).
- **`scripts/verify-catalog-source-concurrency.mjs` lets
  `gmcom_catalog_reconcile`'s `invalid_reconciliation_request` error
  propagate uncaught**, crashing the script's Node process with a raw
  stack trace instead of asserting on it the way the script already
  handles the other four expected rejections
  (`stale_reconciliation_revision`, the `canonical_variants_weight_check`
  violation, `idempotency_key_reused`, `invalid_source_variant_identity`).
  Confirmed pre-existing: the `schema-from-empty` CI job fails on this
  exact line on commits before and after the 2026-11-29 catalog repair
  migration (`gm-commerce` commit `b6fc02d`) with an identical stack,
  so the migration did not cause it. Small, independent fix — add the
  missing assertion branch for `invalid_reconciliation_request`, same as
  the other four. Not blocking anything; CI has been red on this one job
  since before this was noticed.

## Explicitly Outside GM Commerce

- HydraCore.
- HydraCloud.
- General-purpose cultivation automation unrelated to selling Gathering Moss products.
