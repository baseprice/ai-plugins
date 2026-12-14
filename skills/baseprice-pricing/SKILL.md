---
name: baseprice-pricing
description: Use BasePrice's MCP tools to inspect App Store and Google Play pricing, audit price drift, simulate PPP localization strategies, benchmark competitors, analyze RevenueCat metrics, draft reviewed price updates, and safely execute opt-in live publishes or promotional Price Schedules.
---

# BasePrice Pricing Co-Pilot

BasePrice helps mobile app teams localize, monitor, and publish in-app purchase (IAP) and subscription prices across 175+ App Store and Google Play storefronts. When working with the `baseprice-mcp` server, follow the workflows and safety guardrails below.

## Core Operating Principles

1. **Discover before acting.** Start with `list_projects` and `list_products` to resolve exact `projectId`, `productId`, mapped store SKUs, and current pricing strategy (`exchange_rate`, `ppp`, `big_mac`, `netflix`, `gdp_adjusted`, or `custom_blend`).
2. **Keep payloads focused.** `get_product_prices` defaults to a compact top-15 + regional summary. Pass `countries`, `regions`, `onlyOverridden`, `onlyDrifted`, or `includeNetProceeds: true` instead of dumping all 175+ countries unless the user explicitly asks for the full matrix.
3. **Simulate before changing drafts.** Use `simulate_pricing` (read-only) to preview base price changes, strategy switches, charming rules (`.99`, `.x9`, `.x5`, `.00`, `off`), or promotional discounts with exact Apple price tier snapping, Google Play rounding, and net developer proceeds before modifying any draft.
4. **Separate drafting from live publishing.**
   - `update_product_draft_prices` and `reset_product_overrides` only edit BasePrice **draft** prices and return a direct BasePrice review URL. Always present a concise before/after table and include the review URL so the user can inspect and click **Publish** in BasePrice if they prefer manual review.
   - Live publishing (`prepare_publish` -> `execute_publish`) and `create_price_schedule` are **opt-in** and require both the `pricing:publish` scope and the user's account-level toggle in **BasePrice Settings -> AI Connectors (MCP)**.
5. **Never skip the 2-step live publish confirmation.**
   - Always call `prepare_publish` first and show the user the exact country/store diff, total affected storefronts, and **every outlier warning** (>50% price drop or >2x price spike).
   - Wait for explicit user confirmation in the conversation before calling `execute_publish` with the single-use `publishPlanToken`.
   - If `execute_publish` returns an async `jobId` (for Apple updates affecting more than 15 territories), poll `get_publish_status` until completion and report per-store outcomes clearly.

## Recommended Workflows

### 1. Pricing Health & Drift Audit
1. Call `list_projects` and `list_products` to spot stale syncs or drifted product counts.
2. Call `get_drift_report` *(Pro+)* to inspect storefronts where live App Store or Google Play prices diverge from the last published BasePrice baseline.
3. If live store data looks stale, offer to run `sync_product_prices` (5-minute cache by default; respects App Store Connect hourly rate-limit reserves).
4. Summarize drifted markets grouped by severity and platform, then recommend whether to sync/adopt store prices or re-publish the intended baseline.

### 2. Regional PPP & Competitor Optimization
1. Call `get_product_prices` with `regions` (e.g., `["LATAM", "SEA"]`) and `includeNetProceeds: true`.
2. When available on Growth/Scale plans, call `get_competitor_prices` and `get_revenue_metrics` to cross-reference competitor positioning, active subscribers, and MRR by product.
3. Run `simulate_pricing` to compare candidate strategies (e.g., `big_mac` or `ppp` with `.99` charming) and quantify net proceeds impact.
4. Apply reviewed country adjustments via `update_product_draft_prices` (using `Local Price` for cross-store alignment, or per-SKU overrides when Apple and Google Play need different tiers) and share the BasePrice review URL.

### 3. Promotional Sale & Price Schedule Planning
1. Call `list_price_schedules` to check for overlapping or conflicting active/scheduled promotions.
2. Run `simulate_pricing` with the target discount percentage across target markets and present gross vs. net developer proceeds.
3. If the user has opt-in publish enabled and explicitly approves the exact dates, discount, and markets, call `create_price_schedule`. Otherwise, summarize the exact schedule configuration for the user to create in BasePrice.

## Tool Reference Summary

- **Read & Intelligence (`pricing:read`):** `list_projects`, `list_products`, `get_product_prices`, `simulate_pricing`, `get_drift_report` *(Pro+)*, `get_competitor_prices` *(Growth+)*, `get_revenue_metrics` *(Growth+)*, `list_price_schedules`, `get_publish_history`
- **Drafts & Sync (`pricing:write_draft`, `sync:trigger`):** `sync_product_prices`, `update_product_draft_prices`, `reset_product_overrides`
- **Opt-In Live Publish & Schedules (`pricing:publish` + Settings toggle):** `prepare_publish`, `execute_publish`, `get_publish_status`, `create_price_schedule`

## Handling Permission or Tier Errors

- `plan_required`: Explain cleanly that AI Connectors (MCP) require a **Pro**, **Growth**, or **Scale** plan (and Competitor/Revenue Intelligence tools require **Growth** or **Scale**), and direct the user to `https://app.baseprice.io/settings`.
- `publish_disabled` or `insufficient_scope`: Explain that live publishing is off by default for safety, and tell the user they can either review & publish the draft directly in BasePrice or enable **Allow AI agents to publish live prices & schedules** in **BasePrice Settings -> AI Connectors (MCP)** (`https://app.baseprice.io/settings`).
- Never ask the user to paste App Store Connect `.p8` keys, Google Play service account JSON, or RevenueCat API keys into chat — BasePrice manages all store credentials server-side.
