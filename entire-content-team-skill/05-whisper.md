---
name: content-team-whisper
description: Tool 05 of 10 in the billy.coder Entire Content Team. Whisper: listen to every video.
---

# 05. Whisper: listen to every video

**Job:** turn every downloaded video into text with a time on every word.

Setup: `python -m pip install faster-whisper`

```python
from faster_whisper import WhisperModel
m = WhisperModel("small", device="cpu", compute_type="int8")
segs, _ = m.transcribe("video.mp4", language="en", word_timestamps=True)
for s in segs:
    print(f"{s.start:.2f}-{s.end:.2f} {s.text}")
```

How Claude uses it:
- On competitor videos: read the hook, the structure and the call to action.
- On our own tape: find the pauses to cut and get the word times for captions in step 06.
- If a video has only music, Whisper returns junk like "Thank you for watching". Read the on screen text from frames instead.

Output: a transcript with word timings.
