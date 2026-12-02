---
name: content-team-analytics-api
description: Tool 09 of 10 in the billy.coder Entire Content Team. YouTube Analytics API / Instagram API: find what actually gained subs.
---

# 09. YouTube Analytics API / Instagram API: find what actually gained subs

**Job:** measure which of our own videos brought followers, not just views, so the team makes more of those.

YouTube Analytics API (enable it in Google Cloud and sign in with OAuth):
```
GET https://youtubeanalytics.googleapis.com/v2/reports
  ?ids=channel==MINE
  &startDate=2026-01-01&endDate=2026-12-31
  &metrics=views,subscribersGained,averageViewDuration
  &dimensions=video&sort=-subscribersGained&maxResults=50
```

Instagram Graph API (business or creator account, token from a Meta app):
```
GET https://graph.facebook.com/v21.0/<media-id>/insights?metric=reach,saved,shares,follows
```

How Claude uses it:
1. Pull every post's numbers.
2. Rank by subscribers or follows gained per 1,000 views.
3. Tie the winners back to their hook, topic and format.
4. Feed what won into the next round of step 01 research.

Output: a ranked list of which videos grew the account, and why.
