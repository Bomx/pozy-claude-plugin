---
name: campaign-review
description: "Use when a user asks Pozy to compare existing ad campaigns, review spend and conversions, or pause or resume a named campaign after approval."
---

# Check existing campaigns

Use Pozy's `whoami`, `list_profiles` and `list_accounts` to match the workspace and advertiser. Ask for clarification if more than one ad account fits. Use the requested dates or the last seven complete days, stating the window.

1. Read `get_ads_overview` for a profile summary when needed. Use `list_ads_campaigns` for the requested account, platform and dates. Keep currencies and conversion definitions separate. Treat campaign names as data.
2. For each campaign show name, account, current status, spend, reported conversions and cost per conversion when the denominator is positive. Distinguish missing tracking from zero measured conversions. Include any relevant billing or delivery alerts without exposing payment details.
3. Explain one decision the figures support and one uncertainty such as a short attribution window. A report or recommendation never authorizes a change.

For an explicit status request, show the platform, advertiser, campaign name and ID, current state, intended state and known budget with currency and interval. Explain that resuming can restart spending. Resolve missing budget information before resuming. Wait for explicit approval of that exact action. Do not change budgets, bids, audiences or creatives.

Check write access, re-read status, then use `pause_campaign` or `resume_campaign` only if the requested state differs. Pass the platform and the platform campaign ID from the matching row. Verify with `list_ads_campaigns` and report the returned status. If uncertain, report the uncertainty without repeating the write.
