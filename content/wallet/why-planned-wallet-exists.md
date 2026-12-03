---
title: "Why Planned Wallet Exists: Keeping Your Finances Out of AI Data Mining and Surge Pricing"
date: 2026-12-03T09:15:00-06:00
draft: false
slug: "why-planned-wallet-exists"
description: "Why I built zero-AI personal finance platform—and what conscious spenders should consider when moving away from AI-integrated cloud spreadsheets."
tags:
  - "privacy"
  - "ai"
  - "security"
---

Your financial ledger is a biography of your life. Every record reveals when you get paid, where you shop, how much financial cushion you carry, what medical or insurance bills you owe, and how sensitive you are to price increases.

Over the past few years, mainstream cloud spreadsheet suites and budgeting apps have quietly converged on the same business model: embedding generative AI and machine-learning pipelines directly into the tools where you store your financial records.

Planned Wallet exists because I believe your net worth, spending habits, and cash-flow runway should belong exclusively to you.  No tacking cookies.  No AI observations of your spending habits.  No data feeds for an ad network or fed into a dynamic pricing engine.

---

# The Hidden Cost of AI-Integrated Financial Tools

When you upload bank exports or maintain a monthly budget inside an AI-integrated cloud spreadsheet or automated aggregator, you are rarely just buying storage and formulas. AI-integrated systems create personal exposure risks that spenders should take seriously:

## 1. Behavioral Data Mining
Transaction memos, merchant names, timestamps, and recurring schedules form a high-resolution behavioral graph. AI models excel at clustering that graph into actionable segments:
- Liquidity timing: Knowing the exact day your paycheck lands and the day your balance dips before rent.
- Merchant loyalty and elasticity: Detecting whether you switch grocers when prices rise 10% or keep buying out of convenience.
- Life-event inference: Spotting healthcare expenses, travel patterns, or home repairs long before you ever search for a loan or product.

## 2. Direct Marketing and Financial Profiling
Once spending patterns are ingested into data brokers or advertising ecosystems, they power targeted direct marketing credit offers, impulse buy promotions, and financial products precisely when your ledger suggests you are most likely to click.

## 3. Algorithmic Surge and Personalized Pricing
In an era of dynamic and personalized pricing, knowledge of a consumer's willingness to pay is leverage. If downstream pricing models can infer household income, available savings, or urgency from aggregated consumer telemetry, "personalized" pricing stops looking like a discount and starts looking like paying more simply because an algorithm predicts you can absorb it.

---

# What Planned Wallet Offers (With Zero AI Ingestion)

Planned Wallet is a zero-AI personal wealth and financial operations platform. Every balance, trend chart, category breakdown, and runway forecast is computed strictly in auditable code.  It is never sent to an LLM prompt, generative AI API, or external machine-learning pipeline.

## Five Purpose-Built Account Models
Instead of forcing everything into generic spreadsheet tabs, Planned wallet targets typical account and investment management models:
- Checking, Savings, and Credit Card Ledgers: Track cleared spend (bank confirmed) vs. pending transactions with bottom-up running balances, custom categories, merchant typeahead, transaction splitting, and statement reconciliation locks.
- Asset Portfolios: Track physical commodities, precious metals, digital assets (crypto), and collectibles across labeled storage locations with historical unit-price valuations.  Your manual data entry (asset value and number of assets) drive the valuation.  No data brokers involved.
- Snapshot Accounts: Record valuations on a particular day for brokerage or retirement accounts, with optional cash-flow tracking (Money In / Money Out) to separate true investment gains from new deposits.

## Perspectives, Runway Forecasting & Earmarking
- Perspectives: Combine any subset of accounts into unified net-worth views with interactive daily, weekly, monthly, or yearly windows.
- Bill Earmarking: Accrue upcoming periodic bills (such as annual insurance or property taxes) linearly across their cycle so your true spendable balance is never overstated.
- Asset-Denominated Trends: View your perspective net worth denominated in units of any tracked asset class (such as shares of an index or units of a digital asset) rather than only USD.  For example, track your worth against USD per ounce of silver, or gallon of gas in your home state.

## Recurring Schedules, Reminders & Data Portability
- Bills & Income Automation: Configure weekly, bi-monthly, monthly, or yearly schedules with customizable advance reminder banners, one-click transaction application, and optional recurring transfers.
- Today's Numbers: A focused daily check-in modal for updating snapshot and asset valuations,
- Full Data Portability: Export any individual account as CSV or your entire workspace as a ZIP archive at any time.  I am focused on providing value, not enforcing a vendor lock-in.

---

# Security Mechanisms Built In by Default

Privacy without security is an empty promise. Planned Wallet is engineered with defense-in-depth across infrastructure, identity, and application boundaries:

1. No Bank Credentials or Government IDs: Planned Wallet is a manual-entry and CSV-import platform. Planned Wallet will never ask for or store bank logins, PINs, account/routing numbers, or Social Security / Taxpayer IDs.
2. US-Only Cloud Isolation & Encryption: Hosted exclusively in United States AWS regions behind CloudFront, AWS WAF v2, and API Gateway Private VPC Links. All data is encrypted in transit via TLS/HTTPS and at rest via AES-256 on private-subnet Amazon RDS for PostgreSQL.
3. Mandatory MFA & Hardened Recovery: Registration and recovery require visual CAPTCHA verification. Passwords are salted and hashed with `bcrypt`. Every login requires RFC 6238 TOTP two-factor authentication.  Single-use 12-word recovery phrases are stored as salted Argon2id digests.
4. Short-Lived Sessions & Zero Caching: Access tokens are 15-minute (900-second) JWTs refreshed only during active, focused UI use, paired with strict `no-store` / `no-cache` headers so financial responses are never cached by browsers or proxies.
6. User-Controlled Purge: Deleting an account or user profile removes records from active production databases within 30 days and purges rolling encrypted snapshots within 30–90 days.

---

Your combined financial overview does not need to train someone else's model. If you want deterministic clarity, strong security defaults, and complete ownership of your financial records, Planned Wallet was built for you.
