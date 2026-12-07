# LESSONS.md - ai-video-formula-entry

## Competition
Best AI Video Formula for Animation - Lock Character, Sound & Quality
Slug: u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804
Bounty: $2 (1st $0.91 / 2nd $0.64 / 3rd $0.45). Deadline: 2026-12-08 00:30 CST.
Gate: /output/entry.txt, UTF-8, 1 to 1000 characters.

## What was built
A 997-character single-line formula, LOCK-3, with one labelled block
per judge criterion: SHEET (character sheet, verbatim in every
prompt), TEMPLATE (prompt template with seed and aspect ratio),
WORKFLOW (5 numbered steps), TOOLS (Midjourney, Runway Gen-4,
ElevenLabs, DaVinci Resolve), SOUND (one ElevenLabs voice for Milo,
rain loop at -18 dB, piano 72 BPM same 8-bar loop, SFX ducking),
QUALITY (1080x1920 9:16, 24 fps, Pixar-style 3D, soft warm light,
motion 4, locked camera), SCENES (S1/S2/S3 applied to the Milo
story, naming exactly what changes and what stays), CARRY-OVER
(last frame starts the next scene; same seed, sheet, voice, style;
check each scene against the sheet).

## Why it should beat the judge brief
The judge weighs, in order: full formula, character lock, sound
lock, quality lock, clarity/repeatability. The entry gives each
criterion its own labelled block, so a pairwise judge can verify
all five in one read instead of hunting for them. Every lock is a
number or a named file, never an adjective: seed 42, milo.png,
-18 dB, 72 BPM, 1080x1920, 24 fps, motion 4. The carry-over rule
is a mechanism (last frame becomes the next first frame), which is
what makes the formula rerunnable tomorrow - the exact thing the
judge is asked to pick. The three Milo scenes each state the
change (lantern unlit / glowing gold / shared under one umbrella)
against the fixed locks, so the scene-by-scene application is
checkable.

## Drafting lesson
The first full draft ran 1300 characters - 300 over the gate.
Cutting was done by deleting filler words, not criteria: tool
roles in parentheses went, "in every scene" became "every scene",
and the workflow steps were compressed to verb-first fragments.
Two more trims (1044, then 1003) landed at 997. Lesson: write
the complete formula first, then compress wording; never drop a
judge criterion to fit the cap.

## Verification (2026-12-07, run by the builder)
- `python3 main.py` run twice with ENTRY_OUTPUT pointed at two
  temp dirs: byte-identical output (cmp clean).
- Output: 997 characters / 997 bytes, 1 line, no trailing newline,
  valid UTF-8, pure ASCII.
- Full-dir scan (Python, byte level + CJK ranges): 0 non-ASCII
  bytes, 0 CJK characters. Note: the first scan caught two U+00B7
  middle dots in README.md (copied from the roast entry's badge
  template); both were replaced with ASCII hyphens.
- Kit check: `node <kit>/cli/makefun.mjs check --kit <kit> --repo
  <entry dir> --worktree` -> 4 passed (competition_open,
  snapshot, license_osi, entrypoint), 1 failed
  (transcripts_present - expected at this stage; the parent
  bundles transcripts later), 14 skipped, 5 checked at submission.

## Status
Local build + self-test only. No GitHub repo created, nothing
submitted, no wallet or signature touched. Ready for the parent
to bundle transcripts and submit.
