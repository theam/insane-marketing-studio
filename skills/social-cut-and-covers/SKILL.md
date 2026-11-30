---
name: social-cut-and-covers
description: Make a video's derivatives — the 30-45 s social cut taken from the long video at its own cut times and re-mixed, its call-to-action card, and the covers (PNG plus a JPEG under 5 MB for X). Use for "make a short version", "a cut for LinkedIn/X", "a thumbnail", "a cover image".
allowed-tools: Bash(${CLAUDE_PLUGIN_ROOT}/scripts/studio *), Bash(open *), Read, Write, Edit
---

# Social cut and covers

From the project folder, with `"${CLAUDE_PLUGIN_ROOT}/scripts/studio"` (below: `studio`). The long video must be
final (`out/silent.mp4`, `audio/mix.wav`, `timing/points.json` current).

## The social cut

Cut it **from the long one at the edit's own cut times** and **re-mix** it; never slice the finished audio (the music
would jump at every join).

1. `studio sheet` and pick the stretches: the cold open, the reveal, the two or three best features, the price gag,
   the name. Leave out what needs context (an epilogue, testimonials). Aim for 20-30 s. If the end card carries a gag
   (a fast legal line), end on the real end card with `"card": 0`: the `?short` card is silent.
2. Write `short.json`: `"cuts"` as cut numbers from the sheet (`3` or `[5, 7]` for 5 through 7), `"card"` seconds of a
   call-to-action card, `"name"`.
3. The card: in `video.html`, **after** `setEnding(…)`, add
   ```js
   shortCard(3.5, at => endCard(at, 'green', { title: 'THE PRODUCT!', lines: ['theproduct.example'], credits: window.PROJECT.credits }));
   ```
   It is drawn after the film's end only when the page is opened with `?short`, so the long video doesn't change; it
   fades and holds black for its last 0.6 s. Set `"card": 3.5` in `short.json`.
4. `studio short` → `out/<project>-<name>.mp4`: each stretch after the first starts one frame late (so the previous
   caption doesn't flash), the voice keeps each stretch's first sound, effects come with their stretch, and the bed
   is one continuous slice per anchor, ducked under the short's own phrases. It's mastered and checked like the long one.
   For better musical joins, add `"music": [[stretch, music time], …]` anchors so each slice starts on a hit.

## One end card per platform

The end card says where the link is, and that differs per platform. In `video.html`:

```js
const LINK = location.search.includes('bio') ? 'LINK IN BIO' : 'LINK IN THE COMMENTS ↓';
```

Use `LINK` in every `endCard(…, { lines: [LINK, …] })`. `studio render`, `master` and `short` make the LinkedIn/X
versions. For Instagram: keep `out/silent.mp4` aside, run `PAGE_QUERY='?bio' studio render`, then `studio short` with
`"name": "bio-src"` in `short.json`, and put the name and `out/silent.mp4` back.

## The 9:16 version (Instagram Reels, TikTok)

The engine draws only 1920×1080, so the vertical version frames the social cut:

1. Write `out/vertical/frame.html`: a 1080×1920 page, transparent from y 656 to 1264, with a big caption above
   ("POV: …") and the name, a round photo or logo, and "link in bio" below. Render it to `out/vertical/frame.png` with
   Playwright (`omitBackground: true`).
2. Compose it, fading 1.25 s before the end so the file still ends on 15+ black frames:

```sh
SRC=out/<project>-bio-src.mp4
D=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$SRC"); ST=$(python3 -c "print(round($D-1.25,2))")
ffmpeg -y -i "$SRC" -i out/vertical/frame.png -filter_complex \
 "color=c=black:s=1080x1920:r=30[bg];[0:v]scale=1080:608:flags=lanczos[v];[bg][v]overlay=0:656:shortest=1[b];[b][1:v]overlay=0:0,fade=t=out:st=$ST:d=0.6,format=yuv420p[o]" \
 -map "[o]" -map 0:a -c:v libx264 -crf 18 -preset medium -c:a copy -movflags +faststart out/<project>-reel-9x16.mp4
```

`studio qc` flags "picture" on it because it checks for 16:9; every other check must pass.

## Covers

Covers are HTML pages like the video (`cover.html` in the project: the same blocks, one frame). **No spoilers**, and
the mascot or hero object must appear. `studio cover` → `out/cover.png` and `out/cover.jpg` (under 5 MB, for X). For a
second cover, copy `cover.html` to `cover-2.html` and run `studio cover cover-2.html`.
