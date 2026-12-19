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

- **[Stripe Elements](https://stripe.com/payments/elements)**  
  **The most widely adopted embedded payment UI framework.** **Modular components** (Payment Element, Address Element, Express Checkout) that handle validation, formatting, and PCI compliance automatically [citation:1]. **Included with Stripe processing**—no separate SKU for the UI layer; standard processing fees apply [citation:1]. **Trade-offs**: integration complexity in SPA frameworks, occasional iframe rendering issues, and limited control in some automatic payment-method scenarios [citation:1]. Best for teams already on Stripe wanting the deepest ecosystem and fastest path to PCI-compliant checkout.

- **[Adyen Drop-in](https://www.adyen.com/)**  
  **All-in-one checkout with per-method Components.** Distinguishes between a full Drop-in and granular Components, with an active web library and clear release notes [citation:1]. **Interchange++ pricing** passes actual card network costs through—often lower TCO for high-volume merchants [citation:9]. **Trade-off**: requires enterprise readiness and contract negotiation; may involve minimums and operational complexity [citation:1]. Best for large merchants seeking an acquiring stack and global acceptance strategy.

- **[Braintree Drop-in UI](https://www.braintreepayments.com/)**  
  **Fastest way to accept PayPal alongside credit cards.** **Hosted Fields** keeps card data off merchant servers via a nonce-based flow and supports SAQ A eligibility [citation:1]. **US standard rate: 2.89% + $0.29** per card/wallet transaction; ACH at 0.75% capped at $5 [citation:3]. **Native Recurring Billing engine** ships at no extra fee—unlike Stripe Billing's 0.7% add-on [citation:3]. **Trade-off**: support reputation and developer UX differ from competitors; competitive edge is stronger on PayPal/Venmo access than UI features [citation:1]. Best for merchants requiring PayPal/Venmo ecosystem integration.

- **[Square Web Payments SDK](https://developer.squareup.com/)**  
  **Unified online, in-app, and in-person payments.** **Transparent flat-rate pricing**: 2.6% + $0.15 in-person, 2.9% + 30¢ online API [citation:10]. **Broad payment-method support**: cards, Apple/Google/Cash App Pay, ACH, Afterpay, gift cards [citation:10]. **Trade-offs**: risk-driven account freezes and fund holds are a recurring complaint; flat-rate pricing becomes expensive at high volume [citation:10]. Best for omnichannel sellers wanting one API across channels.

- **[Checkout.com Frames](https://www.checkout.com/)**  
  **Enterprise unified payments API with Interchange++ transparency.** **Intelligent Acceptance AI** reportedly lifts authorization rates up to +9.5pp in beta; +1.9% for NordVPN [citation:10]. **11 official SDKs** including iOS/Android Frames/Flow [citation:10]. **Trade-off**: no publicly published rates—pricing is entirely quote-based; integration can feel technical [citation:10]. Best for enterprises prioritizing reliability and full interchange transparency.

- **[PayPal JavaScript SDK](https://developer.paypal.com/)**  
  **Consumer-trusted checkout with 200+ market reach.** **2.9% + $0.30** per transaction; Venmo integration, Pay Later options, and seller protection included [citation:11]. Best for merchants wanting PayPal's brand trust and global consumer familiarity.

- **[Mollie Components](https://www.mollie.com/)**  
  **European payment processor with competitive EEA rates.** **Cards: 1.8% + €0.25**; iDEAL: €0.29 [citation:11]. **Native SEPA support**; no monthly fees. Best for EU-heavy consumer card volume—undercuts Braintree's flat rate [citation:3].

- **[Basis Theory Elements](https://basistheory.com/)**  
  **Developer-first token vault, not a full orchestration layer.** **$995/month for 20,000 stored tokens**, $0.05/token overage [citation:12]. **PCI Level 1 compliant**; vendor claims 95% PCI scope reduction via tokenization [citation:12]. **Trade-off**: fits teams that want to own routing logic and just need a vault underneath—poor match for teams wanting routing, failover, and vaulting together [citation:12]. Best for teams building custom orchestration on top of a secure token vault.

- **[Primer Universal Checkout](https://primer.io/)**  
  **Unified checkout with 100+ payment methods and 45+ processor integrations** including Stripe, Adyen, Checkout.com, Worldpay, Braintree, and Klarna [citation:12]. **No setup fee**, 6-month minimum contract; integration described as roughly one-week effort [citation:12]. **Universal Checkout tokenization** keeps card data off merchant servers; **PCI DSS Level 1 and SOC 2 Type II certified** [citation:12]. **Trade-off**: pricing not published; account-creation flow not independently confirmed [citation:12]. Best for platforms wanting a single checkout across many PSPs.

- **[Razorpay Standard Checkout](https://razorpay.com/)**  
  **India-focused payment gateway with zero setup and AMC.** **Standard domestic cards, UPI, netbanking, wallets: 2%** plus 18% GST on the fee; international cards: 3% + 1% chargeback protection + FX [citation:5]. **₹0 setup fee, ₹0 annual maintenance** [citation:5]. **90-day 0% platform fee offer** for new merchants: 90 days or ₹5 lakh cumulative eligible transaction value, whichever comes first; excludes prepaid cards, corporate cards, AMEX, Diners, and EMI methods [citation:5]. Best for Indian merchants wanting no fixed costs and broad local payment method coverage.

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
