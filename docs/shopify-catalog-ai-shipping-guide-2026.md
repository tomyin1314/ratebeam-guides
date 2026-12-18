# Shopify Catalog & AI Shopping Shipping Rate Diagnostic Guide (2026)

A shopper using an AI shopping assistant (such as ChatGPT shopping fed by Shopify Catalog) can see **"Free Shipping"** or **"Unknown"** on a product—only to hit an unexpected shipping fee at Shopify checkout.

This guide breaks down the three most common Shopify shipping configuration gaps behind AI-vs-checkout mismatches and links to free self-check tools on **[Ratebeam](https://ratebeam.app/)** to test your setup without granting store access.

---

## 1. Carrier-Calculated Rates Work at Checkout, Missing in Shopify Catalog

**Symptom:** UPS, FedEx, or USPS live carrier rates calculate accurately on your checkout page, yet AI shopping channels display no shipping estimate (`Unknown`).

**Why it happens:** Shopify Catalog may omit live third-party carrier quotes that depend on real-time external API calls.

**What to check:**
- Inspect whether the same product and shipping zone also define a **flat** or **weight-based** shipping rate you configure directly inside Shopify.
- Full walkthrough: [Why Shopify Catalog Leaves Out Carrier-Calculated Rates](https://ratebeam.app/shopify-catalog-carrier-calculated-shipping)

---

## 2. Discount Codes Push Carts Below Free-Shipping Minimums

**Symptom:** An AI product listing reflects a free-shipping threshold based on the pre-discount product price, while applying a promo code at checkout drops the subtotal below the threshold and triggers a shipping fee.

**Example:**
- Free shipping starts at `$80` after discounts; standard shipping below `$80` is `$9`.
- An `$80` item qualifies for `$0` shipping (`$80` total).
- Applying a `$3` coupon drops the cart to `$77`, adding `$9` shipping -> `$86` total (`+$6` higher than without the coupon).

**What to check:**
- Test your common coupon percentages and dollar-off codes against your hero SKUs with the [Shopify Discount & Free Shipping Calculator](https://ratebeam.app/shopify-discount-free-shipping-calculator).

---

## 3. Missing Rates or App Warnings After Moving to Shopify Markets

**Symptom:** After enabling or migrating to market-based shipping (`Market.delivery`) from legacy `deliveryProfiles`, certain destination markets show missing rates, duplicate ETA warnings, or compatibility alerts.

**What to check:**
- Verify price-tiered and weight-tiered thresholds per market rather than assuming legacy global profile rules carried over cleanly.
- Run a 4-step checkout test plan with the [Shopify Markets Shipping Compatibility Checker](https://ratebeam.app/shopify-markets-shipping-compatibility-checker).

---

## Quick Diagnostic Links (Free, No Store Access Required)

- **3-Question Self-Check:** https://ratebeam.app/shopify-ai-shipping-checker
- **AI vs. Checkout Mismatch Checker:** https://ratebeam.app/shopify-catalog-shipping-price-mismatch
- **Can ChatGPT See My Shopify Shipping Rates?:** https://ratebeam.app/can-chatgpt-see-shopify-shipping-rates
- **Home:** https://ratebeam.app/
