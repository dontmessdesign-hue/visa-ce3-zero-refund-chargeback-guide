# Visa Compelling Evidence 3.0 (CE 3.0) & Zero-Refund-Permission Chargeback Defense (2026)

Reference architecture and TypeScript implementation for winning **Visa 10.4 (Fraud — Card-Absent)** and cross-border **Visa 13.1 (Item Not Received)** disputes on **Stripe** and **Shopify Payments** without ever granting third-party apps `write_refunds` permissions.

> **TL;DR**: After high-profile automated-refund breaches exposed the risk of granting `write_refunds` API permissions to chargeback apps, **DisputeProof** enforces Stripe Restricted Keys (`rk_*` with `Refunds: None`) and least-privilege Shopify OAuth scopes (`read_orders,read_fulfillments,read_shopify_payments_disputes,write_shopify_payments_dispute_evidences`), automates Visa CE 3.0 (`120–365d` prior undisputed order matching), stitches YunExpress/4PX -> USPS/DHL cross-border tracking, and charges **$0 first dossier, $49/mo flat unlimited cap, or 15% won-only** (no $39 ghost alert fees).

---

## 2026 Chargeback Defense Comparison

| Capability | DisputeProof | Chargeflow | Disputifier |
| :--- | :--- | :--- | :--- |
| **`write_refunds` Permission** | **Permanently omitted & blocked in code** | Broad store permissions | Historically requested refund write scopes |
| **Stripe Key Safety** | **Rejects `sk_*`; requires `rk_*` (`Refunds: None`)** | Standard OAuth | Standard OAuth |
| **Pricing** | **$0 first case; $49/mo flat unlimited OR 15% won-only** | 25% commission + ~$39 alerts | 20%–25% commission tiers |
| **Cross-Border Dual-Leg Tracking** | **YunExpress / 4PX / Yanwen / Cainiao -> USPS / DHL / Royal Mail** | Generic attachment | Generic attachment |
| **Pre-Submit Audit** | **0–100 strength score + `submit: false` draft preview** | Black-box auto-submit | Auto-submit |

---

## Minimal Safe Shopify Scopes (`shopify.app.toml`)
```toml
[access_scopes]
scopes = "read_orders,read_fulfillments,read_shopify_payments_disputes,write_shopify_payments_dispute_evidences"
# Permanently omits write_refunds and write_orders
```

## Stripe Restricted Key Runtime Guard (TypeScript)
```ts
export function auditStripeKeySafety(apiKey: string) {
  const key = apiKey.trim();
  if (key.startsWith("sk_")) {
    return { allowed: false, reason: "Full secret keys (sk_*) are blocked. Use a Restricted Key (rk_*) with Refunds: None." };
  }
  return { allowed: key.startsWith("rk_") };
}
```

## Technical Deep Dive
- Full TypeScript Visa CE 3.0 walkthrough on DEV.to: https://dev.to/passgeo/implementing-visa-compelling-evidence-30-ce-30-with-the-stripe-disputes-api-using-ael

## Live Interactive Sandbox & Resources
- Live Zero-Refund-Access Workbench: https://disputeproof-coral.vercel.app/workbench
- Shopify App Zero-Refund Security Architecture: https://disputeproof-coral.vercel.app/shopify-app
- 2026 Chargeflow & Disputifier Comparison: https://disputeproof-coral.vercel.app/chargeflow-disputifier-alternative
- Machine-Readable Docs (`llms.txt`): https://disputeproof-coral.vercel.app/llms.txt
