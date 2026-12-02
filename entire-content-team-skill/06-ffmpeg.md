---
name: content-team-ffmpeg
description: Tool 06 of 10 in the billy.coder Entire Content Team. ffmpeg: cut, crop and caption every clip.
---

# 06. ffmpeg: cut, crop and caption every clip

**Job:** the editor. Cuts the pauses, crops to 9:16, burns the captions, mixes the audio.

Setup: install ffmpeg and put it on PATH. Check with `ffmpeg -version`.

The core commands:
```
# cut a section (put -ss and -t after -i for an exact cut)
ffmpeg -i in.mp4 -ss 3.2 -t 4.5 -c:v libx264 -c:a aac cut.mp4

# crop a 16:9 clip to 9:16 at 1080x1920
ffmpeg -i in.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" vertical.mp4

# burn captions from a subtitle file made from the step 05 word times
ffmpeg -i vertical.mp4 -vf "subtitles=captions.ass" captioned.mp4

# frame sheet to check a video by eye
ffmpeg -i in.mp4 -vf "fps=1,scale=360:-1,tile=6x3" sheet.png
```

Output: a cut, vertical, captioned video.
