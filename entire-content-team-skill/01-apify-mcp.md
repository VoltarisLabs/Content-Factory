---
name: content-team-apify-mcp
description: Tool 01 of 10 in the billy.coder Entire Content Team. Apify MCP: scrape winning hooks.
---

# 01. Apify MCP: scrape winning hooks

**Job:** pull top posts from competitors on Instagram, YouTube and Reddit, with their view, like and comment counts.

Setup:
```
claude mcp add apify -e APIFY_TOKEN=<your token> -- npx -y @apify/actors-mcp-server
```
Get the token from apify.com under Settings, then API and Integrations.

How Claude uses it:
1. Pick the competitor accounts, subreddits or search terms.
2. Run an Instagram, YouTube or Reddit scraper actor through the MCP.
3. Keep each post's link, caption, first spoken line (the hook), views, likes and comments.
4. Sort by views per follower so small accounts that beat their size rise to the top.

Output: a list of competitor posts with numbers, ready for step 03.

**Paid tool.** Show the cost and get a yes before every call.
