---
name: content-team-yt-dlp
description: Tool 04 of 10 in the billy.coder Entire Content Team. yt-dlp: download competitor content.
---

# 04. yt-dlp: download competitor content

**Job:** save the winning videos locally so Claude can watch and study them.

Setup: `python -m pip install --upgrade yt-dlp`

```
python -m yt_dlp --cookies-from-browser firefox --write-info-json -o "downloads/%(id)s.%(ext)s" "<post url>"
```

On this machine:
- Run it as `python -m yt_dlp`. There is no `yt-dlp` command on PATH.
- Instagram and Facebook need Firefox cookies. Chrome and Edge cookie reads fail.
- "Empty media response" usually means yt-dlp is out of date. Upgrade it first.
- YouTube: if downloads get 403 errors, use `--extractor-args "youtube:player_client=android" -f "22/18/worst"`.

Output: the video file plus a .info.json with caption, uploader and counts.
