+++
date = '2026-12-10T10:00:00-05:00'
draft = false
title = 'Planned Wallet is GA'
tags = ["AWS", "engineering"]
+++

My project [Planned Wallet](https://www.plannedwallet.com) is now live and is something I'm using regularly.  It has a secure architecture including end-to-end encryption, data encryption at rest, TOTP MFA, hashed passwords using bcrypt, and a hashed key serving as an account recovery feature.  I'm confident enough with the design that I'm storing my real financial history and spending habits on it.  Earlier this week I even balanced by credit card spending for the month with its reconcile feature.  

In terms of feature progress, this week has been a great one.  On Tuesday I was approved and completed my integration with a Merchant of Record, [Polar.sh](https://polar.sh/), for selling subscription packages enabling premium features.  By design, the site is fully usable for the free tier, but will offer quality of life improvements such as persisted ordering of accounts in the sidebar as well as a single one-stop-shop button for updating snapshot accounts and asset values.  

I purchased the domain [plannedwallet.com](https://www.plannedwallet.com) on September 23rd, 2008 from [EasyDNS](https://easydns.com) with the intent of building a trustworthy personal ledger.  I started a few times over the last 18 years, and would inevitably come to the conclusion that it would have taken a minimum 6 or more months to deliver proper security, backups, redundancy, front-end code, back-end code, and quality engineering.  Quite frankly, I would have needed to chase a startup partner to execute, and my vision of this product is that the data is not for sale.  The customer is the user, and the data access ends there.  I believe any business partner would end up pushing to use customer data as a means to sell knowledge on the spending habits of the users, and I'm just not interested in building that product.

Utilizing Gemini, a very fast and affordable path forward was unlocked.  I designed the architecture, the API, and from there served as technical lead overseeing code contributions and UI layouts.  Delivery pipelines and safeguards were added with guidance, including a Shai-Hulud/Supply-Chain-Attack safeguard baked into the pull-request workflow, ensuring updates from Dependabot don't invite unwanted malware into the release.  

If you're like me and concerned about AI data mining your spending spreadsheet, figuring out how and where you spend, there's now an AI-less alternative to centralize your personal accounting.  I'm incredibly proud of what I built and look forward to the improvements I'm working on next, including an iOS app with screen widgets for quick credit card spending entries.