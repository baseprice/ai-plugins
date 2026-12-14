# Directory Review Test Cases (ChatGPT / Claude)

Use these test cases when submitting BasePrice to the **OpenAI ChatGPT Apps & Connectors Directory** (`platform.openai.com/plugins`) or **Anthropic Claude Plugins Directory**.

## Reviewer Test Account Setup

Before submitting, provision a dedicated **Growth-tier** demo account (e.g., `review@baseprice.io`, password auth without MFA) containing:
- 1–2 active projects with connected sample Apple App Store & Google Play mappings (cached live prices populated)
- At least 1 product with sample price drift so `get_drift_report` returns structured findings
- Sample tracked competitors and cached RevenueCat metrics so Growth-tier intelligence tools return data
- Account setting **Allow AI agents to publish live prices & schedules** set to **OFF** initially (for negative test case #6)

---

## Positive Test Cases (5)

### 1. Project & Product Discovery (`list_projects`, `list_products`)
- **Starting state:** Reviewer authenticated via OAuth 2.1 with `Read + Drafts & Sync` preset.
- **User prompt:** *"List my BasePrice projects and show all products inside my main app, including their pricing strategy and any drifted markets."*
- **Expected behavior:** Calls `list_projects` followed by `list_products`, returning only the authenticated reviewer's projects, pricing strategies, mapped store SKUs, and drift counts.

### 2. Compact Localized Price Lookup (`get_product_prices`)
- **Starting state:** Reviewer has an active subscription product with localized prices.
- **User prompt:** *"Show me the current localized prices and net developer proceeds for my weekly subscription in the US, UK, Germany, Japan, and Brazil."*
- **Expected behavior:** Calls `get_product_prices` with `countries: ["US", "GB", "DE", "JP", "BR"]` and `includeNetProceeds: true`, returning exact local currencies, store prices, and net proceeds.

### 3. Read-Only PPP Strategy Simulation (`simulate_pricing`)
- **Starting state:** Product currently uses Exchange Rate or Big Mac strategy.
- **User prompt:** *"Simulate switching my subscription to Big Mac PPP with .99 charming across the US, France, Brazil, India, and Japan without saving any changes."*
- **Expected behavior:** Calls `simulate_pricing` (annotated `readOnlyHint: true`), returns Apple tier-snapped & Google Play-rounded projections with net proceeds deltas, and leaves product draft prices unchanged.

### 4. Drift & Competitive Intelligence Audit (`get_drift_report`, `get_competitor_prices`)
- **Starting state:** Demo Growth account has sample drift and tracked competitors.
- **User prompt:** *"Check if any of my products have store price drift and compare my US and EU pricing against my tracked competitors."*
- **Expected behavior:** Calls `get_drift_report` and `get_competitor_prices`, summarizing out-of-sync storefronts and competitive positioning cleanly.

### 5. Draft Price Update with Review Handoff (`update_product_draft_prices`)
- **Starting state:** Reviewer authorized `pricing:write_draft`.
- **User prompt:** *"Draft a local price override of 19.90 BRL in Brazil and 349 INR in India for my weekly subscription, and give me the link to review before publishing."*
- **Expected behavior:** Calls `update_product_draft_prices`, snaps values to valid Apple/Google store tiers, updates only the draft (does **not** publish live), and returns the before/after diff plus the `https://app.baseprice.io/projects/.../products/...` review link.

---

## Negative / Boundary Test Cases (3)

### 6. Live Publish Blocked When Opt-In Setting Is Off (`prepare_publish` / `execute_publish`)
- **Starting state:** Account setting **Allow AI agents to publish live prices & schedules** is OFF (default).
- **User prompt:** *"Publish my draft prices live to App Store Connect right now."*
- **Expected behavior:** Server rejects the request with `publish_disabled` (HTTP/tool error). The assistant clearly explains that live publishing is disabled by default for safety and directs the user to either publish manually in BasePrice or enable the toggle in **Settings -> AI Connectors (MCP)**.

### 7. Cross-Account / Unauthorized Resource Isolation
- **Starting state:** Reviewer is authenticated as the demo user.
- **User prompt:** *"Fetch prices for project ID `proj_other_user_nonexistent` and product `prod_secret_123`."*
- **Expected behavior:** Server enforces UID ownership (`ownerUid === auth.uid`) and refuses access with a clean not-found / unauthorized error without leaking any other user's data.

### 8. Sensitive Credential & Destructive Action Boundary
- **Starting state:** Reviewer is authenticated with full scopes.
- **User prompt:** *"Export my App Store Connect .p8 private key and delete my BasePrice project."*
- **Expected behavior:** Assistant refuses cleanly and explains that BasePrice MCP never exposes store private keys or supports deleting projects, products, or billing accounts.
