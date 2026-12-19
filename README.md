# Ratebeam Guides — Shopify AI Shopping & Catalog Shipping Rate Diagnostics

> **Official Website:** https://ratebeam.app/  
> **Free 3-Question Self-Check (No Store Access or Email Required):** https://ratebeam.app/shopify-ai-shipping-checker  
> **Structured Reference Checklist (JSON):** [`benchmarks/2026-shopify-ai-shipping-diagnostics.json`](benchmarks/2026-shopify-ai-shipping-diagnostics.json)

**Ratebeam Agent Shipping Check** (`ratebeam.app`) helps Shopify merchants discover why shipping rates that work at checkout can go missing, look wrong, or change unexpectedly in **Shopify Catalog** and AI shopping channels (such as ChatGPT shopping).

---

## Free Self-Check Tools & Guides on `ratebeam.app`

All web checkers below run with **no store login, no installation, and no email required**:

| Tool / Guide | What Problem It Diagnoses | Direct Link |
|---|---|---|
| **Shopify AI Shipping Checker** | Checks which Shopify shipping setups (flat, weight-based, carrier-calculated) AI shopping agents can see across destinations and free-shipping thresholds | https://ratebeam.app/shopify-ai-shipping-checker |
| **Shopify Shipping Mismatch Checker (AI vs. Checkout)** | Diagnoses why an AI shopper sees "Free Shipping" or an unknown quote while Shopify checkout charges a shipping fee, and produces a step-by-step store test | https://ratebeam.app/shopify-catalog-shipping-price-mismatch |
| **Shopify Markets Shipping Compatibility Checker** | Checks shipping app warnings, data access requests, or missing rates after moving from legacy `deliveryProfiles` to Shopify Markets (`Market.delivery`) | https://ratebeam.app/shopify-markets-shipping-compatibility-checker |
| **Shopify Discount & Free Shipping Calculator** | Shows when a coupon/discount code drops a cart below the free-shipping threshold (causing total checkout cost to rise compared to a single-item AI estimate) | https://ratebeam.app/shopify-discount-free-shipping-calculator |
| **Can ChatGPT See My Shopify Shipping Rates? (Guide)** | Explains what Shopify Catalog shares with ChatGPT, how single-item shipping estimates work, and why checkout totals differ | https://ratebeam.app/can-chatgpt-see-shopify-shipping-rates |
| **Why Shopify Catalog Leaves Out Carrier-Calculated Rates (Guide)** | Traces why UPS/FedEx live carrier quotes work at checkout yet show "Unknown" in Shopify Catalog, comparing carrier-only vs. mixed setups | https://ratebeam.app/shopify-catalog-carrier-calculated-shipping |

---

## Core Shipping Failure Modes Covered

1. **Carrier-Only Live Rates Returning `Unknown` in Catalog:** A store relying exclusively on live UPS/FedEx/USPS carrier-calculated quotes may show a valid checkout fee (`$8.25`) while Shopify Catalog omits the live carrier estimate unless a flat or weight-based fallback rate exists for that zone.
2. **Discount Codes Breaking Free-Shipping Thresholds:** When free shipping starts at `$80` after discounts, a `$3` coupon turns an `$80` cart into `$77 + $9 shipping = $86`—an edge case single-item AI estimates cannot predict.
3. **Shopify Markets Migration (`deliveryProfiles` -> `Market.delivery`):** Migrating to market-based shipping options can silently drop zone rates or break legacy rate groups unless verified per market.

---

## Detailed Guide

- **[Shopify Catalog & AI Shopping Shipping Rate Diagnostic Guide (2026)](docs/shopify-catalog-ai-shipping-guide-2026.md)**
- **[Shopify Shipping GraphQL Engineering (`deliveryProfiles` vs. `Market.delivery`) on Hashnode](https://aiquantnav.hashnode.dev/shopify-shipping-graphql-engineering-comparing-legacy-deliveryprofiles-vs-market-delivery-and-why-carrier-rates-disappear-in-shopify-catalog)**
- **Community & Directory Links:** [Ratebeam on Indie Hackers](https://www.indiehackers.com/product/ratebeam) · [Ratebeam Guides on LibHunt](https://www.libhunt.com/r/ratebeam-guides)

---

## About Ratebeam

- **Web tools (`ratebeam.app`):** Free interactive self-checkers and diagnostic guides requiring no store connection.
- **Ratebeam Agent Shipping Check (Shopify App):** Manual store shipping configuration check with issue explanations and fix steps (free), plus planned optional weekly re-checks (`$9/month`).
- **Contact:** `support@ratebeam.app`

## License

Documentation and diagnostic checklists in this repository are released under the [MIT License](LICENSE).
