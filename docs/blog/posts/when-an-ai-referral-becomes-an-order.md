---
date: '2026-11-30'
authors:
- vladislav-ch-alexandrovich
categories:
- Community
slug: when-an-ai-referral-becomes-an-order
draft: true
repost: true
repost_url: https://doi.org/10.5281/zenodo.24624920
repost_source: What AI Agents Buy Online
---

# Who clicked “buy” on 25,313 AI-attributed orders?

Suppose an assistant recommends a jacket. The shopper follows the link, picks a size and pays. The store can attribute the sale to the assistant. Who should get credit for executing the purchase?

<!-- more -->

Aimerce classified purchase routes across 31.7 million orders in its Shopify panel over 182 days. Among the 25,313 orders attributed to an AI assistant, shoppers followed a referral link 24,011 times. Another 862 orders came through an in-app browser, and 434 were completed within the assistant. Only six came from a browser that identified itself as an agent operating the store on the shopper’s behalf. The provider describes that checkout as requiring the shopper’s confirmation. [Aimerce’s definitions and counts](https://www.aimerce.ai/report/ai-purchase-paths)

When we removed orders attributed to ChatGPT, the mix changed. Across the remaining six assistants, referrals accounted for 960 of 2,262 orders, or 42.4%. Across the full panel they accounted for 94.9%. Both figures describe the same stores and dates. A team using the full-panel figure to predict the route its own users will take needs to know which assistants its users bring.

An order attributed to an assistant, a checkout operated by software and a payment approved under a standing mandate each answer a different product question. Keeping the checkout route and the approval method in separate fields lets another engineer reproduce the count. Where transaction-level approval records are missing, the count of autonomous payments remains unknown. [English paper, sources and calculation (PDF)](https://raw.githubusercontent.com/Bemosha/holder-agent-payments-research/main/documents/what-ai-agents-buy-online/v2.3/what-ai-agents-buy-online.v2.3.en.pdf)
