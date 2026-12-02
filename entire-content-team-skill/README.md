# Entire Content Team skill

My entire content team runs on Claude Code. These are the 10 tools that do the work, one file each:
research, judging, downloading, transcribing, editing, motion graphics, b-roll, analytics and publishing.
`SKILL.md` is the index and the full loop. Each tool file covers the tool's job, how to set it up,
how Claude uses it and what it produces.

| # | Tool | What it does |
|---|---|---|
| 01 | [Apify MCP](01-apify-mcp.md) | Scrapes IG, YouTube and Reddit for winning hooks |
| 02 | [vidIQ MCP](02-vidiq-mcp.md) | Reads YouTube search demand |
| 03 | [Claude x Jev Skill](03-claude-x-jev.md) | An AI judge ranks every competitor post so Claude studies only winners |
| 04 | [yt-dlp](04-yt-dlp.md) | Downloads competitor content for review |
| 05 | [Whisper](05-whisper.md) | Listens to every video |
| 06 | [ffmpeg](06-ffmpeg.md) | Cuts, crops and captions every clip |
| 07 | [Remotion](07-remotion.md) | Motion graphics copied from the videos you point it at |
| 08 | [Higgsfield MCP](08-higgsfield-mcp.md) | B-roll and AI images on autopilot |
| 09 | [YouTube Analytics / Instagram API](09-analytics-api.md) | Finds which videos actually gained followers |
| 10 | [Skool MCP](10-skool-mcp.md) | Publishes every free resource to the community |

Run them in this order. What step 09 proves feeds the next round of step 01.

To use it as a Claude Code skill, copy this folder into `~/.claude/skills/`.
Apify, vidIQ, Jev and Higgsfield are paid or need accounts. The others are free.
