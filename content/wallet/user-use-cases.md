+++
title = "Planned Wallet User Journeys: Basic Users vs. Premium Subscribers"
date = "2026-11-26T07:45:00-06:00"
draft = false
tags = ["product", "saas", "personal-finance", "ux"]
categories = ["Product", "User Guide"]
summary = "A walkthrough of Planned Wallet from user onboarding and multi-type account tracking to perspectives, contrasting Basic User and Premium Subscriber capabilities."
+++

Planned Wallet is designed around a simple philosophy: **every core financial ledger capability works for Basic Users**, while **Premium Subscribers** (`subscriber: true`) unlock quality-of-life workflows that save time when managing many accounts every day.

Here is how the experience unfolds across both actor perspectives from initial signup through long-term cashflow planning.

---

## 1. User Creation & Onboarding (All Users)

Both **Basic Users** and **Subscribers** go through the same security-first onboarding flow:

1. **Registration (`POST /api/v1/users`):**
   - Choose a username, email, and strong password (10–72 bytes with upper/lower/digit/special character rules) and solve a visual PNG CAPTCHA.
   - Receive a **TOTP QR code / secret** to enroll in any standard authenticator app.
   - Receive a **single-use 12-word recovery phrase** with an interactive spot-check confirmation so users verify they saved it safely.
2. **Policy Ledger Acceptance:**
   - Review the Terms of Use and Privacy & Security Policy PDFs and record acceptance, upgrading the session JWT with `terms_approved: true`.
3. **Optional Free Trial (`SUBSCRIBER_FREE_DAYS`):**
   - When configured on the backend, brand-new accounts can automatically receive an initial trial window in `subscriptions` (`paid_date` = creation date), giving first-time users immediate access to Subscriber features.

---

## 2. Account Management

### Basic User Experience
Basic Users have full access to all five financial account types and all core record-keeping workflows:
- **Checking, Savings, and Credit Card Accounts:**
  - Enter money-out and money-in transactions (with the counterparty field adapting automatically between **Recipient** and **Sender** for positive entries).
  - Track **Pending** vs. **Cleared** balances with bottom-up running balance calculations, one-click **Mark Cleared**, bulk CSV import (`Import CSV` in 1,000-record batches), per-account **Download Data** CSV exports, and **Reconcile** statements.
  - Organize spending and income with default and custom categories, pie charts, and **Bulk Fix Categories** by vendor or payer.
- **Asset Accounts:**
  - Define asset classes (e.g., precious metals, collectibles, or digital assets), track date-keyed unit valuations, and create labeled storage locations (`asset_stores`)—including reusing the same storage label (such as `"Safe Deposit 1"`) across multiple asset classes in the same account.
- **Snapshot Accounts:**
  - Record point-in-time valuations for retirement or investment accounts and view historical value trends.
- **Recurring Bills & Income:**
  - Configure weekly, bi-monthly, monthly, or yearly recurring items with upcoming/overdue reminder banners—offering **Apply** + **Hide** when linked to an account, or **Paid** + **Hide** when unlinked so users can advance the due date without creating a ledger entry.

### Premium Subscriber Enhancements
When `subscriber: true` is present in the JWT, quality-of-life tools activate automatically in the **Finances** sidebar and top workspace:
- **Custom Account Ordering (Drag-and-Drop):**
  - Subscribers can drag accounts in the left **Finances** pane (for example, pinning a primary checking account and frequently used credit card to the very top) and persist `account_order` via `PATCH /api/v1/users/{username}/settings`.
- **Today's Numbers (Daily Updates Workflow):**
  - If any **Snapshot** account or active **Asset** class is missing a valuation for today's date, a **Today's Numbers** button appears under the **Finances** header with a pending count badge.
  - Clicking it opens a focused modal listing only the items missing today's record, allowing fast batch entry—and Subscribers can drag rows inside the modal to customize `daily_update_order` to match their daily routine. Once all items are updated, the button hides automatically.
- **Pinned Expected Balances Bar:**
  - Subscribers see a **Pin to top** checkbox in every account and perspective header, displaying a clickable summary bar of expected balances right below the top banner regardless of which view they are currently inspecting.

---

## 3. Perspective Management

### Basic User Experience
Both Basic Users and Subscribers can create **Perspectives**—aggregated viewing windows across multiple accounts and recurring items:
- **Multi-Account Linking:** Combine any mix of checking, savings, credit card, asset, and snapshot accounts into a single aggregate trend graph and net value metric.
- **Recurring Bills & Income Runway:** Link recurring bills and income to project future cashflow, average daily spend, and whether a perspective is sustainable or approaching a projected `$0` runway date.
- **Collaboration & Sharing:** Grant `read`, `edit`, or `admin` access on individual accounts or perspectives to another user (such as a partner or household member).

### Premium Subscriber Enhancements
- **Pin Perspective Balance to Top Bar:** Subscribers can pin any perspective's aggregate expected value alongside individual accounts in the top balance bar, keeping high-level net worth or household cashflow visible at a glance while working inside individual ledgers or bills.
- **Server-Enforced Entitlements:** Basic users attempting to call `GET` or `PATCH /api/v1/users/{username}/settings` receive `403 PREMIUM_REQUIRED`, while all premium UI controls remain cleanly hidden until upgraded.
