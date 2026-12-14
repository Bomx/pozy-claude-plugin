# Pozy: Social Media & Ads

Ask Claude which posts earned the most saves last week. Pick one, turn it into a new draft for each channel, and choose when each version should go live. Pozy keeps the drafts, scheduled posts and results in the workspace you select.

## Connect your accounts

Add Pozy, open the plugin's connection settings, sign in to [Pozy](https://pozy.ai) and choose your workspace. Connect the social, review or advertising accounts you want to use in Pozy. Your workspace role, account permissions and the platform determine which actions are available.

In Claude Code you can install directly from GitHub.

```text
/plugin install pozy --marketplace Bomx/pozy-claude-plugin
```

## Try these requests

- “List my connected accounts by brand. Which Instagram accounts need attention?”
- “Compare the last two full weeks on Instagram. Rank my posts by saves and suggest two ideas to try next.”
- “Write a LinkedIn post and an Instagram caption about our Saturday opening. Show me both before saving anything.”
- “Find unanswered reviews for this location and draft a reply to each one. Leave them unsent.”
- “Which active campaigns spent money last week without a recorded conversion? Leave the campaigns running.”

## What the five skills do

**Account check** matches profiles to account names. **Weekly report** compares two periods and shows the posts behind the numbers. **Post planner** separates drafts, approval requests, scheduled posts and immediate publishing. **Inbox replies** keeps private messages separate from public comments and reviews. **Campaign review** compares spend and results, with an option to pause or resume an existing campaign after you confirm.

## Data and permissions

The skills call only Pozy at `https://mcp.pozy.ai/directory`. They send the account identifiers, dates, filters, post text, media links or replies needed for the task. Depending on your request, Claude can read profile names, account handles, posts, messages, comments, reviews, analytics and campaign data. Pozy saves requested changes in your workspace and sends approved actions to the connected platforms. A scheduled or queued post can publish later. Resuming a campaign can restart spending.

The bundle has no local scripts or separate data store. Pozy retains connected account data until disconnection or workspace closure. Its [privacy policy](https://pozy.ai/legal/privacy) covers logs, backups and other records.

## If an account is missing

Check the workspace, brand profile and account connection in Pozy. If an action fails, check the account's permissions and the current post or campaign status before trying again. Contact [support@pozy.ai](mailto:support@pozy.ai) for help or security questions.

[Tool guide](https://pozy.ai/docs/mcp/directory) · [Support](https://pozy.ai/support) · [Terms](https://pozy.ai/legal/terms) · [MIT license](LICENSE)
