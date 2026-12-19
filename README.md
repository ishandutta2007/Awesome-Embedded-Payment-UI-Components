# Awesome-Embedded-Payment-UI-Components

## Top Embedded Payment UI Components Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Drop-In Checkout Widgets, Secure Iframes & Self-Hosted Payment UI Libraries*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Embedded Payment UI Components**. These tools help platforms accept payments without handling raw card data—covering everything from Stripe's modular Elements and Adyen's all-in-one Drop-in to open-source UPI payment kits and community-maintained wrapper libraries that keep card data off your servers.

**Examples** include Stripe Elements, Adyen Drop-in, Braintree Drop-in UI, Square Web Payments SDK, Checkout.com Frames, PayPal JavaScript SDK, Mollie Components, Basis Theory Elements, Primer Universal Checkout, and Razorpay Standard Checkout (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted payment UI, open-source checkout components, and community-driven financial widgets—ideal for platforms seeking PCI scope reduction, avoiding per-transaction UI fees, and maintaining full control over the checkout experience. The open-source landscape is genuinely functional but fragmented: **upi-pay-kit** provides a production-grade React SDK for zero-fee P2P UPI payments [citation:6], while **vue-stripe-elements** and **vue-stripe-js** offer community-maintained Vue wrappers for Stripe.js [citation:8].

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Platform | Best For | Pricing | Free Tier / Trial Limits | Key Features & Trade-offs |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Elements](https://stripe.com/payments/elements)** | Teams on Stripe wanting the deepest ecosystem & fastest PCI-compliant checkout | `$0/mo`; **2.9% + $0.30** per US online card transaction (UI included with Stripe Payments) | **Free forever Test Mode sandbox** (test cards only, no live money moved; no free live volume) | Modular components (Payment, Address, Express Checkout) with auto-validation & PCI compliance. Trade-off: SPA integration complexity & occasional iframe issues. |
| **[Adyen Drop-in](https://www.adyen.com/)** | Large merchants seeking an acquiring stack & global acceptance | `$0/mo`; **Interchange++** (baseline **~$0.13 fixed + 0.60% markup** + interchange/scheme fees) | **Free forever Test Customer Area sandbox** (test cards & simulated flows only; no free live volume) | All-in-one Drop-in + granular per-method Components. Trade-off: enterprise readiness, contract negotiation, & potential minimums. |
| **[Braintree Drop-in UI](https://www.braintreepayments.com/)** | Merchants requiring PayPal/Venmo ecosystem integration | `$0/mo`; **2.89% + $0.29** per US card/wallet txn (ACH 0.75% capped at $5) | **Free forever Sandbox environment** (lower API rate limits than prod, test cards only; no free live volume) | Hosted Fields for SAQ A eligibility + native Recurring Billing at no extra fee. Trade-off: support reputation & developer UX lag competitors. |
| **[Square Web Payments SDK](https://developer.squareup.com/)** | Omnichannel sellers wanting one API across online & in-person | `$0/mo`; **2.9% + $0.30** online API (**2.6% + $0.15** in-person) | **Free forever Developer Sandbox** (test data only, per-app API rate limits; no free live volume) | Supports cards, Apple/Google/Cash App Pay, ACH, Afterpay, gift cards. Trade-off: risk-driven account freezes; flat rate is costly at high volume. |
| **[Checkout.com Frames](https://www.checkout.com/)** | Enterprises prioritizing authorization rates & IC++ transparency | `$0/mo` for Frames SDK; **Interchange++** (enterprise quote-based, no public rate card) | **Free forever Sandbox environment** (`pk_sandbox_` keys, mocked/test txns only; no free live volume) | Intelligent Acceptance AI (+9.5pp auth lift in beta) & 11 official SDKs. Trade-off: quote-only pricing & technical integration. |
| **[PayPal JavaScript SDK](https://developer.paypal.com/)** | Merchants wanting PayPal's brand trust & global consumer reach | `$0/mo`; **2.9% + $0.30** per transaction | **Free forever Developer Sandbox** (simulated buyer/seller accounts, dynamic API rate limits; no free live volume) | 200+ market reach, Venmo, Pay Later, & seller protection included. |
| **[Mollie Components](https://www.mollie.com/)** | EU-heavy consumer card volume | `$0/mo`; **1.8% + €0.25** EEA cards (**€0.29** iDEAL) | **Free forever Test Mode** (test subscriptions auto-cancel after 10 cycles; no free live volume) | Native SEPA support, no monthly fees, undercuts Braintree's flat rate. |
| **[Basis Theory Elements](https://basistheory.com/)** | Teams building custom orchestration on top of a secure token vault | **$995/mo** Starter plan (20,000 stored tokens/mo; **$0.05/token** overage) | **Free Developer/Test tenant** for evaluation (no permanent free production tier) | PCI Level 1 token vault (claims 95% PCI scope reduction). Trade-off: vault only—no routing or failover. |
| **[Primer Universal Checkout](https://primer.io/)** | Platforms wanting a single checkout across many PSPs | **Custom enterprise quote** (`$0` setup fee, 6-month minimum contract) | **Free Sandbox environment** with mocked Sandbox Processor (no free live production trial) | 100+ payment methods, 45+ processor integrations, PCI Level 1 & SOC 2 Type II. Trade-off: unpublished pricing. |
| **[Razorpay Standard Checkout](https://razorpay.com/)** | Indian merchants wanting no fixed costs & broad local coverage | **₹0 setup/AMC**; **2%** domestic cards/UPI/netbanking (+18% GST on fee); **3% + 1%** intl | **90-day 0% platform fee** (up to ₹5 lakh cumulative volume, new merchants) + **free forever Test Mode** | Covers UPI, cards, netbanking, wallets. Excludes prepaid/corporate/AMEX/Diners/EMI from 0% offer. |

## Open-Source GitHub Projects

- **[upi-pay-kit](https://www.npmjs.com/package/upi-pay-kit)**  
  **The most production-grade open-source React SDK for zero-fee UPI payments.** **MIT licensed**, React 19 & TypeScript, **<20kb gzipped** [citation:6]. **0% fees**—bypasses intermediaries entirely; funds go directly bank-to-bank [citation:6]. **Deep intents** launch GPay, PhonePe, Paytm, and BHIM natively on mobile [citation:6]. **Local QRs** rendered client-side with `qrcode.react`—zero data leaks [citation:6]. **Segmented UTR input** powered by `input-otp` for manual verification [citation:6]. **Trade-off**: **does not communicate with banks or verify payments**—you verify the UTR via your own backend [citation:6]. Best for Indian merchants wanting to eliminate gateway fees on P2P UPI payments.

- **[vue-stripe-elements](https://github.com/ectoflow/vue-stripe-elements)**  
  **Community-maintained Vue 2 component collection for Stripe.js.** **529 GitHub stars, 125 forks** [citation:8]. **Trade-off**: Vue 2 only—not compatible with Vue 3 projects. Best for legacy Vue 2 applications already using Stripe.

- **[vue-stripe-js](https://github.com/ectoflow/vue-stripe-js)**  
  **Vue 3 components for Stripe.js.** **137 GitHub stars, 19 forks** [citation:8]. **Trade-off**: smaller community than the Vue 2 version. Best for Vue 3 teams wanting Stripe Elements integration.

- **[Blade Design System (Razorpay)](https://github.com/razorpay/blade)**  
  **Open-source cross-platform design system powering Razorpay's payment UI.** **React Web, React Native, and Svelte** components [citation:15]. **@razorpay/blade-core** provides design tokens and utilities; **@razorpay/blade-svelte** for Svelte [citation:15]. **Blade MCP** for AI-assisted development in Cursor and Claude Desktop [citation:15]. **White-labeling and CSS variables** for non-React projects [citation:15]. **Trade-off**: it's a design system, not a drop-in payment form—you compose components into your own checkout. Best for teams wanting Razorpay's UI primitives as a foundation.

### Additional Strong Open-Source Options

- **@monei-js/components** (MIT) — **Drop-in payment UI for the web with secure iframes** for card input, PayPal, Bizum, Apple Pay, and a full payment modal [citation:14]. **Framework packages** for React, Vue, Angular, and Svelte [citation:14]. **Custom fonts** via `fonts` prop mirroring Stripe Elements [citation:14]. **Trade-off**: MONEI-specific—not a general-purpose payment UI kit. Best for merchants on MONEI wanting a Stripe-Elements-like experience.
- **commerce.js** (open source) — **JS eCommerce SDK for headless storefronts** integrating Stripe, Square, PayPal, Paymill, and Razorpay with 135+ currencies [citation:8]. **Trade-off**: not a UI component library—it's a commerce SDK. Best for teams building custom checkouts on Chec/Commerce.js.

**Frameworks for building custom systems**: Choose **upi-pay-kit** for zero-fee UPI payments in React, **vue-stripe-js** for Vue 3 + Stripe, or **Blade** for Razorpay's design primitives. For a full checkout across many PSPs, **Primer Universal Checkout** is the managed option—no open-source project replicates multi-PSP routing with a unified UI.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded payment UI components handle card data and sensitive payment credentials; **only use components that keep raw card data off your servers** (iframe-based or tokenized) to minimize PCI scope. Validate PCI compliance claims independently.
- **UI components and payment orchestration are different layers.** **Stripe Elements, Adyen Drop-in, and Braintree Drop-in UI are UI layers**—they render forms but rely on their parent processor for actual payment execution [citation:1]. **Primer Universal Checkout and Basis Theory Elements sit at the orchestration/vault layer**—Primer routes across 45+ processors [citation:12], while Basis Theory is a token vault only, not a full orchestration layer [citation:12]. **upi-pay-kit is a UPI-specific UI kit**—it generates QR codes and collects UTRs but **does not verify payments**; you build backend verification [citation:6]. **Blade is a design system, not a checkout**—it provides Razorpay's UI primitives, not a payment form [citation:15]. **Validate whether you need a processor-native UI (Stripe, Adyen, Braintree), a multi-PSP orchestration layer (Primer), or a region-specific kit (upi-pay-kit)** before committing.

---

**Made for fintech developers, frontend engineers, and organizations building payment interfaces.**  
Let's make embedded payment UI components more open, PCI-conscious, and developer-friendly.
