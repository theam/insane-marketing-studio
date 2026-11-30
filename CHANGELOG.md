# Changelog

## 0.2.1 · 2026-11-30 · Lessons from a post's analytics

- Designed for the muted feed: a cold open (the hero and the premise on screen in the first 3 s), the best gag before
  15 s, 30 s for the post and 20-30 s for the social cut. The brief asks why the video is posted now.
- End cards say where the link is ("LINK IN THE COMMENTS ↓", or "LINK IN BIO" with `?bio`) instead of a URL.
- The social cut can end on the real end card (`"card": 0`); a recipe for the 9:16 version (Instagram Reels, TikTok).
- Posting copy: the story behind the video, the hook in the first line, links in the comments. A new checkpoint F
  collects the post's analytics into `references/lessons.md`.
- Production notes: cutting music instead of stretching past 10 %, the safe speed for a fast legal line, scrolling
  fine print.

## 0.2.0 · 2026-11-20 · Insane Marketing Studio

The kit goes open source under its new name.

- Renamed from "Marketing Video Studio": plugin `insane-studio`, marketplace `insane-marketing-studio`. The first
  `studio setup` moves an earlier install's tools and keys file to the new paths.
- One-command install with `claude plugin install insane-studio --marketplace theam/insane-marketing-studio`; the first
  video sets up the tools. The GitHub-only bootstrap script is gone.
- Licences: code MIT, the kit's images CC BY 4.0; The Agile Monkeys' wordmarks are trademarks, not licensed
  (`references/credits-and-licenses.md`).
- No music ships with the kit: ElevenLabs Music's terms don't allow sharing generated music for others to reuse, so the
  Shepherdr score stays with the team. `studio fit-music --library NAME` lays a score you have the rights to, from
  `~/.local/share/insane-marketing-studio/music/` (`library/music/README.md`).
- End cards and covers no longer show The Agile Monkeys' wordmark by default: pass your own logo.
- `studio master` no longer drops the last frames of black: the picture sets the length and the sound is padded to it.
- References and skills rewritten for anyone: no private links; the director's notes in English.
- A new sample: the Insane Marketing Studio infomercial (README and the v0.2.0 release).

## 0.1.1 · 2026-11-03

Fixes from the first end-to-end run: silent sound-effect takes flagged and skipped, the storyboard opens from the disk,
connector estimates documented, the end-card music no longer fades to silence.

## 0.1.0 · 2026-11-03

First version, for The Agile Monkeys' marketing team: the skills, tools and references behind the INSANE Shepherdr
infomercial.
