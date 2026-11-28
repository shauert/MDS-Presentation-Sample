# MDS Presentation Sample

An interactive, narrated slide presentation on Myelodysplastic Syndromes (MDS), built as a sample for the ATSU-SOMA Microlearning program. Faculty use it to see what their PowerPoint slides become after conversion: a narrated video with embedded checkpoint activities that students must complete as they watch.

Live page: https://shauert.github.io/MDS-Presentation-Sample/

## What the student experiences

The presentation is a 4:12 narrated video that pauses automatically at five checkpoints. Each checkpoint is a different kind of activity:

| # | Time | Activity | Scored |
|---|------|----------|--------|
| 1 | 0:31 | Pause-and-reveal: a reflection prompt with a 10-second think timer, then the key point appears | No |
| 2 | 1:34 | Multiple choice: one concise question on symptoms | Yes |
| 3 | 2:16 | Choose-all-that-apply on the diagnostic workup, with a required confidence rating in the answer | Yes |
| 4 | 3:09 | Sequencing: arrange the IPSS-R risk categories from lowest to highest risk | Yes |
| 5 | 4:11 | Drag-and-drop: sort six treatments into supportive care vs disease-directed therapy | Yes |

Rules the player enforces:

- **No fast-forwarding.** Students can rewind freely and return to where they left off, but they cannot seek past the furthest point they have watched, and never past an unanswered checkpoint.
- **Real retries.** A wrong answer is marked without revealing the correct one. The student can rewatch that section and try again, or continue without credit.
- **Completion scoring.** The completion card reports correct answers out of the four scored activities, plus checkpoints completed out of five. The pause-and-reveal counts toward completion only. A score of 70 percent or better reports as "passed".

## Repository layout

```
index.html              The entire player: markup, styles, and the checkpoint engine
media/mds-narrated.mp4  Narrated video (h264/aac, 10 fps slides, embedded mov_text captions)
media/mds-narrated.vtt  WebVTT captions used by the player's CC button
media/poster.jpg        Cover image shown before the presentation begins
remotelog.js            Optional per-question analytics logger (off until an endpoint is set)
confidence/             A separate, self-contained "MDS Confidence Rating" PWA;
                        not used by the presentation player
```

Everything in the player is plain HTML, CSS, and ES5-style JavaScript in one file. There is no build step and no dependency beyond two Google Fonts.

## How the player works

### Checkpoint engine

Checkpoints are declared in a single `checkpoints` array near the top of the script in `index.html`. Each entry has:

- `pauseAt`: the media time (seconds) where the video pauses and the activity opens
- `reviewAt`: where "Watch this part again" rewinds to
- `topic`, `prompt`, and a `type`: `reveal`, `mc`, `confidence`, `sequence`, or `dnd`
- `scorable: true` on activities with a correct answer
- Type-specific fields: `choices`/`correct` (mc), `choices`/`correctSet`/`confidenceLabels` (confidence), `items` in correct order (sequence), `items` with `bucket` assignments plus `buckets` (dnd)

A `timeupdate` listener watches for the next unlocked checkpoint; at `pauseAt` it pauses the video and a dispatcher renders the matching activity into a modal card. On a correct answer (or completion of an unscored activity) the checkpoint locks, its tick on the timeline turns teal, and it never fires again. On a wrong answer the checkpoint stays unlocked, so rewatching the section triggers a fresh attempt (attempt numbers are shown and logged).

To change a question, edit its entry in the array. To move a checkpoint, change `pauseAt`/`reviewAt`. To add one, add an entry; everything else (ticks, badge counts, scoring, logging IDs) adjusts automatically.

### Activity implementations

- **Pause-and-reveal** runs a one-second interval countdown from `waitSeconds`, then swaps in the reveal text and the continue buttons.
- **Multiple choice** is a radio-style list; submit is disabled until a choice is made.
- **Choose-all-that-apply with confidence** uses checkboxes plus a row of five confidence chips. Submit requires at least one selection and a rating. Grading is an exact set match. Feedback comments on calibration: confident and right, hesitant and right, or confident and wrong.
- **Sequencing** is tap-to-order: tapping a category chip appends it to the next numbered slot, tapping a placed item returns it, and the pool is shuffled (never presented in the correct order). Grading is an exact order match.
- **Drag-and-drop** supports HTML5 drag between the pool and two buckets, plus a tap fallback for touch screens (tap a chip, then tap a bucket; tap a placed chip to send it back). Grading requires every item in its correct bucket.

### Anti-skip seeking

The player tracks `maxWatched`, the furthest media time reached during normal playback. Every `seeking` event clamps the target to the smaller of `maxWatched` and the next unanswered checkpoint's `pauseAt`. The progress strip shows two fills: teal for the current position and a lighter fill for the watched frontier, so students can see how far they are allowed to jump.

### Custom control bar

The native video controls are removed at startup (they remain in the markup as a no-JavaScript fallback). The custom bar provides:

- Play/pause (also by clicking the video)
- Back 10 seconds
- A seekable progress strip (subject to the anti-skip clamp), with a time readout
- CC toggle for the WebVTT captions
- Playback speed cycling through 1x, 1.25x, 1.5x, 0.75x
- Full screen on the whole player stage, so checkpoint cards still appear while full screen

On devices that do not allow element full screen (iPhones), the button instead maximizes the stage to fill the browser viewport; Escape or a second tap exits. The bar wraps to a second row rather than clipping on narrow windows, and the page runs edge to edge on phones.

### Logging

`remotelog.js` posts small JSON events (start, answer, review, skip, complete) to a Google Apps Script web app that appends them to a Google Sheet. It does nothing until its `endpoint` constant is set. Answer events carry the question number, attempt, response, correct response, result, and latency; the confidence activity encodes its rating in the response as `ab;conf=4`, sequencing sends the chosen order, and drag-and-drop sends item-to-bucket codes such as `1a,2b`. If a SCORM wrapper is present on `window.ScormWrapper`, interactions, score, session time, and status are reported there as well.

## Media pipeline

The narration was quickened by 8 percent with pitch preserved, taking the video from 4:33 to 4:12. If the speed is changed again, three things must stay in sync: the video, the captions, and every `pauseAt`/`reviewAt` in `index.html` (divide the old times by the factor).

```bash
# 1. Re-time the video and audio (pitch preserved)
ffmpeg -i in.mp4 \
  -filter_complex "[0:v]setpts=PTS/1.08,fps=10[v];[0:a]atempo=1.08[a]" \
  -map "[v]" -map "[a]" -c:v libx264 -preset slow -crf 26 -pix_fmt yuv420p \
  -c:a aac -b:a 96k -movflags +faststart out.mp4

# 2. Re-time the captions (scale every hh:mm:ss.mmm timestamp by 1/factor)
python3 - <<'EOF'
import re
factor = 1.08
def scale(m):
    h, mi, s = int(m.group(1)), int(m.group(2)), float(m.group(3))
    t = (h*3600 + mi*60 + s) / factor
    return f"{int(t//3600):02d}:{int((t%3600)//60):02d}:{t%60:06.3f}"
src = open("media/mds-narrated.vtt").read()
open("media/mds-narrated.vtt", "w").write(
    re.sub(r"(\d{2}):(\d{2}):(\d{2}\.\d{3})", scale, src))
EOF

# 3. Embed the captions in the file itself (see below)
ffmpeg -i out.mp4 -i media/mds-narrated.vtt -map 0:v -map 0:a -map 1:0 \
  -c:v copy -c:a copy -c:s mov_text -metadata:s:s:0 language=eng \
  -movflags +faststart final.mp4
```

**Why the captions are embedded twice.** The player reads the separate WebVTT file for its CC button. The same captions are also muxed into the mp4 as a `mov_text` track because recent iPhones overlay their own auto-generated subtitles, prefixed "Transcribed:", on any video whose file carries no caption track. With the embedded track present, iOS treats the video as captioned and leaves subtitling to the player. The embedded track adds about 8 KB and is ignored by desktop browsers.

## Deployment

The site is served by GitHub Pages from the `main` branch; pushing to `main` publishes. Pages caches pages for up to 10 minutes, so allow a moment (or add a throwaway query string such as `?new`) before judging a change in the browser.

## Known limitations

- iPhones get the maximize fallback rather than true full screen, and Safari's own browser chrome can remain visible; iOS reserves real full screen for bare video players, which would hide the checkpoint activities.
- Browsers only honor the full screen request from a real user tap or click.
- Checkpoint detection rides on the `timeupdate` event, which fires roughly four times a second, so a pause can land a fraction of a second after its nominal `pauseAt`.
- A student with the browser console open could defeat the anti-skip clamp; the control is a guardrail for honest use, not a security boundary.
