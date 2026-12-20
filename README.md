<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Embedded Payment UI Components Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Embedded-Payment-UI-Components/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Embedded-Payment-UI-Components?style=social" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 💳 Awesome Embedded Payment UI Components

**Curated List of Top Embedded Checkout Widgets, Secure Payment Iframes, SaaS Payment SDKs & Open-Source GitHub Libraries**  
*Focused on PCI-Conscious Drop-In Checkout Components, Tokenization Elements & Self-Hosted Payment UI Kits*  
**Last updated: 2026**

This repository tracks notable **SaaS payment platforms** and **open-source GitHub projects** for **Embedded Payment UI Components**. These tools help web and mobile platforms accept online payments without handling raw card data—covering everything from Stripe Elements and Adyen Drop-in to open-source React, Vue, Angular, and Web Component checkout libraries that keep sensitive cardholder data off your servers.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Payment UI Platforms](#️-saas--hosted-payment-ui-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📦 Additional Open-Source Packages (npm)](#-additional-open-source-packages-npm)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Embedded Payments Market** is estimated at **$30.4 billion to $51.2 billion in 2026** (up from ~$28B–$39.1B in 2025), growing rapidly alongside vertical SaaS and headless commerce. The sector exhibits a **hybrid structure**: **concentrated at the top**—where a small oligopoly of giants (**Stripe, PayPal/Braintree, Adyen, and Block/Square**) commands the majority of enterprise volume—while remaining **moderately fragmented at the edge**, with 250+ regional gateways, orchestration layers, and vertical-specific payment UI providers serving localized and niche needs.

---

## ☁️ SaaS / Hosted Payment UI Platforms

*Sorted by Company Size (Valuation / Annual Revenue, descending).*

| Platform | Company Size (Valuation / Revenue) | Best For | Pricing | Free Tier / Trial Limits | Key Features & Trade-offs |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[Stripe Elements](https://stripe.com/payments/elements)** | **$159B valuation** (~$6.8B annual revenue) | Teams on Stripe wanting the deepest ecosystem & fastest PCI-compliant checkout | `$0/mo`; **2.9% + $0.30** per US online card transaction (UI included with Stripe Payments) | **Free forever Test Mode sandbox** (test cards only, no live money moved; no free live volume) | Modular components (Payment, Address, Express Checkout) with auto-validation & PCI compliance. Trade-off: SPA integration complexity & occasional iframe issues. |
| **[PayPal JavaScript SDK](https://developer.paypal.com/)** | **~$40B–$45B market cap** (~$32B–$33B annual revenue) | Merchants wanting PayPal's brand trust & global consumer reach | `$0/mo`; **2.9% + $0.30** per transaction | **Free forever Developer Sandbox** (simulated buyer/seller accounts, dynamic API rate limits; no free live volume) | 200+ market reach, Venmo, Pay Later, & seller protection included. |
| **[Braintree Drop-in UI](https://www.braintreepayments.com/)** | **PayPal subsidiary** (~$40B–$45B parent market cap) | Merchants requiring PayPal/Venmo ecosystem integration | `$0/mo`; **2.89% + $0.29** per US card/wallet txn (ACH 0.75% capped at $5) | **Free forever Sandbox environment** (lower API rate limits than prod, test cards only; no free live volume) | Hosted Fields for SAQ A eligibility + native Recurring Billing at no extra fee. Trade-off: support reputation & developer UX lag competitors. |
| **[Adyen Drop-in](https://www.adyen.com/)** | **~$29B–$35B market cap** (€2.6B–€2.9B+ revenue) | Large merchants seeking an acquiring stack & global acceptance | `$0/mo`; **Interchange++** (baseline **~$0.13 fixed + 0.60% markup** + interchange/scheme fees) | **Free forever Test Customer Area sandbox** (test cards & simulated flows only; no free live volume) | All-in-one Drop-in + granular per-method Components. Trade-off: enterprise readiness, contract negotiation, & potential minimums. |
| **[Square Web Payments SDK](https://developer.squareup.com/)** | **Block, Inc.** (~$22B+ annual revenue) | Omnichannel sellers wanting one API across online & in-person | `$0/mo`; **2.9% + $0.30** online API (**2.6% + $0.15** in-person) | **Free forever Developer Sandbox** (test data only, per-app API rate limits; no free live volume) | Supports cards, Apple/Google/Cash App Pay, ACH, Afterpay, gift cards. Trade-off: risk-driven account freezes; flat rate is costly at high volume. |
| **[Checkout.com Frames](https://www.checkout.com/)** | **$12B valuation** ($750M annualized net revenue) | Enterprises prioritizing authorization rates & IC++ transparency | `$0/mo` for Frames SDK; **Interchange++** (enterprise quote-based, no public rate card) | **Free forever Sandbox environment** (`pk_sandbox_` keys, mocked/test txns only; no free live volume) | Intelligent Acceptance AI (+9.5pp auth lift in beta) & 11 official SDKs. Trade-off: quote-only pricing & technical integration. |
| **[Razorpay Standard Checkout](https://razorpay.com/)** | **$7.5B valuation** (~$437M annual revenue) | Indian merchants wanting no fixed costs & broad local coverage | **₹0 setup/AMC**; **2%** domestic cards/UPI/netbanking (+18% GST on fee); **3% + 1%** intl | **90-day 0% platform fee** (up to ₹5 lakh cumulative volume, new merchants) + **free forever Test Mode** | Covers UPI, cards, netbanking, wallets. Excludes prepaid/corporate/AMEX/Diners/EMI from 0% offer. |
| **[Mollie Components](https://www.mollie.com/)** | **$6.5B valuation** | EU-heavy consumer card volume | `$0/mo`; **1.8% + €0.25** EEA cards (**€0.29** iDEAL) | **Free forever Test Mode** (test subscriptions auto-cancel after 10 cycles; no free live volume) | Native SEPA support, no monthly fees, undercuts Braintree's flat rate. |
| **[Primer Universal Checkout](https://primer.io/)** | **~$425M+ valuation** ($100M Series C, $18.5M+ ARR) | Platforms wanting a single checkout across many PSPs | **Custom enterprise quote** (`$0` setup fee, 6-month minimum contract) | **Free Sandbox environment** with mocked Sandbox Processor (no free live production trial) | 100+ payment methods, 45+ processor integrations, PCI Level 1 & SOC 2 Type II. Trade-off: unpublished pricing. |
| **[Basis Theory Elements](https://basistheory.com/)** | **$50M total funding** (~$3.4M+ est. revenue) | Teams building custom orchestration on top of a secure token vault | **$995/mo** Starter plan (20,000 stored tokens/mo; **$0.05/token** overage) | **Free Developer/Test tenant** for evaluation (no permanent free production tier) | PCI Level 1 token vault (claims 95% PCI scope reduction). Trade-off: vault only—no routing or failover. |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[stripe/react-stripe-js](https://github.com/stripe/react-stripe-js)** [![GitHub_Stars](https://img.shields.io/github/stars/stripe/react-stripe-js?style=social&color=white)](https://github.com/stripe/react-stripe-js/stargazers)  
  **Official React wrapper for Stripe.js and Stripe Elements.** Provides prebuilt, customizable React components (`PaymentElement`, `CardElement`, `ExpressCheckoutElement`) with automatic PCI compliance. Best for React and Next.js teams integrating Stripe.

- **[azmenak/react-stripe-checkout](https://github.com/azmenak/react-stripe-checkout)** [![GitHub_Stars](https://img.shields.io/github/stars/azmenak/react-stripe-checkout?style=social&color=white)](https://github.com/azmenak/react-stripe-checkout/stargazers)  
  **Lightweight React component for Stripe's classic `checkout.js` modal.** Simple drop-in integration for legacy React projects (for new apps, Stripe recommends `react-stripe-js`).

- **[razorpay/blade](https://github.com/razorpay/blade)** [![GitHub_Stars](https://img.shields.io/github/stars/razorpay/blade?style=social&color=white)](https://github.com/razorpay/blade/stargazers)  
  **Open-source cross-platform design system powering Razorpay's payment UI.** Supports React Web, React Native, and Svelte, with design tokens, CSS variables, and Blade MCP for AI-assisted development. Trade-off: it's a design system, not a drop-in payment form.

- **[ectoflow/vue-stripe-elements](https://github.com/ectoflow/vue-stripe-elements)** [![GitHub_Stars](https://img.shields.io/github/stars/ectoflow/vue-stripe-elements?style=social&color=white)](https://github.com/ectoflow/vue-stripe-elements/stargazers)  
  **Community-maintained Vue 2 component collection for Stripe.js.** Best for legacy Vue 2 applications already using Stripe. Trade-off: Vue 2 only—not compatible with Vue 3.

- **[richnologies/ngx-stripe](https://github.com/richnologies/ngx-stripe)** [![GitHub_Stars](https://img.shields.io/github/stars/richnologies/ngx-stripe?style=social&color=white)](https://github.com/richnologies/ngx-stripe/stargazers)  
  **Leading open-source Angular wrapper for Stripe.js and Stripe Elements.** Provides modern standalone Angular components, directives, and RxJS-backed services for `PaymentElement` and `ExpressCheckout`.

- **[ectoflow/vue-stripe-js](https://github.com/ectoflow/vue-stripe-js)** [![GitHub_Stars](https://img.shields.io/github/stars/ectoflow/vue-stripe-js?style=social&color=white)](https://github.com/ectoflow/vue-stripe-js/stargazers)  
  **Vue 3 components for Stripe.js.** Best for modern Vue 3 teams wanting Stripe Elements integration.

- **[hideokamoto/stripe-pwa-elements](https://github.com/hideokamoto/stripe-pwa-elements)** [![GitHub_Stars](https://img.shields.io/github/stars/hideokamoto/stripe-pwa-elements?style=social&color=white)](https://github.com/hideokamoto/stripe-pwa-elements/stargazers)  
  **Framework-agnostic Web Components for Stripe payment UI** built with Stencil.js. Works natively across React, Vue, Svelte, or plain HTML/JS.

---

## 📦 Additional Open-Source Packages (npm)

- **[upi-pay-kit](https://www.npmjs.com/package/upi-pay-kit)** — **Production-grade open-source React SDK for zero-fee P2P UPI payments** (MIT, React 19 & TypeScript, `<20kb` gzipped). Deep intents launch GPay, PhonePe, Paytm, and BHIM natively on mobile with client-side QR rendering (`qrcode.react`) and segmented UTR input. Trade-off: does not verify payments with banks—you verify UTRs via your own backend.
- **[@monei-js/components](https://www.npmjs.com/package/@monei-js/components)** (MIT) — **Drop-in payment UI for the web with secure iframes** for card input, PayPal, Bizum, Apple Pay, and a full payment modal, with framework packages for React, Vue, Angular, and Svelte. Trade-off: MONEI-specific.

---

## 🤝 How to Contribute

1. Fork the repository.
2. Add or update entries in `README.md` (follow the existing table/list format).
3. Include: name, link, pricing/free-tier details (for SaaS) or star badge (for GitHub OSS), and a concise description.
4. Submit a Pull Request with a short explanation.

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded payment UI components handle card data and sensitive payment credentials; **only use components that keep raw card data off your servers** (iframe-based or tokenized) to minimize PCI scope. Validate PCI compliance claims independently.
- **UI components and payment orchestration are different layers.** Stripe Elements, Adyen Drop-in, and Braintree Drop-in UI are UI layers relying on their parent processor, whereas Primer Universal Checkout and Basis Theory Elements sit at the orchestration/vault layer.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Embedded-Payment-UI-Components&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Embedded-Payment-UI-Components&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Embedded Payment UI Components**! If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new payment UI tools
- 📢 **Sharing** it with your developer and fintech network
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

**Made for fintech developers, frontend engineers, and organizations building payment interfaces.** 🚀
