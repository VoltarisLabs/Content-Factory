---
name: content-team-remotion
description: Tool 07 of 10 in the billy.coder Entire Content Team. Remotion: motion graphics done for you.
---

# 07. Remotion: motion graphics done for you

**Job:** tell Claude which video from your research you want to copy the animations and graphics from, and it builds them in code and edits them into your video. Hands free editing.

Setup:
```
npx create-video@latest
npx remotion studio      # preview
npx remotion render      # export the MP4
```

How Claude uses it:
1. Watch the reference video's graphics (step 04 download, frame sheet from step 06).
2. Write React components that recreate the style: title cards, counters, the numbered tool cards, the comment keyword end card.
3. Time each graphic to the word times from step 05.
4. Render at 1080x1920 and lay it over the edit with ffmpeg.

Output: rendered motion graphics on the video.
