# Green Valley — failed routes, the chained-clip record, and the Part 2 sync diagnosis

Detail for [green-valley-playbook.md](green-valley-playbook.md). Open
when someone proposes one of these routes again, when a real
video-generation route becomes available, or when diagnosing a
voice/picture mismatch. The current animation default is the
[v10 standard](v10-standard.md); built-in video generation is blocked
(403, country/region) and is not retried.

## Routes that failed the user's check (October 29–31, 2026 and after)

1. **Still pictures with a slow camera zoom (ffmpeg zoompan).**
   4-picture film, 20-picture film, 60 fps and 180 fps versions. They
   are still pictures, not movement; raising fps only smooths the
   camera zoom. the user said the 24 fps film "did not move like real
   anime". Do not offer fps as a fix.
2. **Walk sheets / pose cycles.** A sheet returns 18 boxed poses, not
   24, even when asked for 24. Cutting them (grid 6×3, central crop of
   each cell, paper colour-keyed) leaves thin paper box lines, and
   cycling them gives a walk repeating every half second with sliding
   feet and head/body/hair/clothes frozen except the changed part. A
   face-swap portrait panel for dialogue is not acceptable: a talk
   test must show the full body in the scene with only the mouth
   moving. Even the proper redo — mouth-only edits of one base scene,
   continuous walk with no standing pose — was rejected as "not real".
   Cycling still drawings, however clean, does not meet the bar.
3. **Independent video clips, each generated on its own.** Loop 1:
   motion inside each clip was continuous, but characters and style
   changed between clips (girl turned realistic, different boy/girl in
   one clip, different boy later), one clip broke story order, and
   walking was mostly in-place / camera pan. Do not splice independent
   clips and call it one film.
4. **Aerial / top-down backgrounds for a walking character.** Ayyan
   walking huge across a top-down village looks like walking over a
   map of houses. Ground-level backgrounds only for walking.
5. **Scene pictures that already contain large characters as walk
   backgrounds.** Double characters at two scales. Use backgrounds
   with no large characters for walk scenes.
6. **Fixed 10-second caption lines.** Captions must follow actual
   voice timing, not the clock. A caption change in the middle of a
   picture, or a caption during a music-only gap, is a failure.

Style drift example (loops 2–3): loop 2 passed identity but Ayyan
drifted from watercolour-anime in clip 1 to more realistic in clips
2–3 while the girl stayed anime. the user: "the man is looking too real
as compared to girl." Loop 3 remade only Ayyan's clips 1–3 in anime
style and reused the girl's clips unchanged.

Consistency and assembly examples behind the gate checks
(2026-11-09; the first two were caught by the user in jury-PASS files):

- Part 2 Short 1: the girl was nearly Ayyan's height in one shot,
  child-sized with her head at his shoulder in the next, then nearly
  his height again.
- Buster & Pip ep. 1: some clips flat watercolour cartoon, others
  near-photorealistic (Pip a realistic bird in clips 3–4, a simple
  cartoon bird in clips 1 and 5). Each clip alone looked fine; the
  mismatch only showed side by side.
- Buster & Pip ep. 2: every clip flat watercolour, every Buster a
  brown dog, so the style check passed — but the face changed design
  three times (flat watercolour → orange Disney-style close-up with
  lashed eyes and spiky tuft → light-tan big-eyed puppy → medium-brown
  dog with smaller eyes). The gate caught it.
- Buster & Pip ep. 2 assembly: an ffmpeg filter output used twice
  without `asplit` silently starved the second consumer and the first
  build lost all story narration (music only, clean exit code). Fixed
  with `asplit=2` and a rebuild.
- Buster & Pip ep. 2 round 2: fast/keyframe seek (`-ss` before `-i`)
  returned frames ~1 s off and missed Buster turning to camera at
  raw-clip ~3.9–4.7 s, so a Disney front face shipped in the "clean"
  beat-6 window. The jury caught it with accurate-seek frames and
  scene-cut detection. The same round's beat-4 opening had a hanging
  basket/nest under a market awning that read as a second nest.

## The chained-clip method (historical; only if a video-gen route returns)

What worked in loop 2, before the route was blocked: 10 s per clip,
6 clips per minute, 30 clips for 5 minutes, every clip chained from
the previous clip's snapshot (`resume_from_snapshot_id` from clip 1
onward) — that chaining is what locked identity where independent
clips failed. If a chained-resume call failed with an invalid resume
id, that exact request was not retried in the same cycle; the beat was
generated independently with the full locked descriptions and reported
as independent. In minute 5 that failure is why the pine-cone handing
shot was missing at first.

Observed limit then: 6 video generations per user message, including
videos made by subagents; a user approval for "up to 20" did not
override it. Work was planned in rounds of 6 clips = 1 minute, good
minutes reused unchanged, only bad clips regenerated, and a film was
never claimed complete when only some minutes were done. Gate-fail
regenerations went in a follow-up job with a fresh budget.

Free GitHub tools evaluated and not a shortcut on this VM: no GPU
(`nvidia-smi` not found), 7.7 GB RAM with only ~400 MB free at the
time. Wan2.2 / LTX-Video, ComfyUI video and ToonCrafter need GPU/VRAM;
OpenToonz needs hand-drawing; RIFE only interpolates existing motion.
Check GPU and free RAM before proposing a GitHub tool. Paid/hosted
character-consistent video needs separate approval — never pay or
sign in without it. Kaggle was also tried and abandoned; the user said
leave it (2026-11-14).

## Part 2 sync diagnosis (2026-11-05)

the user watched the finished Part 2 and said video and audio do not
match — he was right, although the build's own review had claimed sync
PASS. Full record: `films/green-valley/part2/full/SYNC-FIX.md`.

- The audio was correct. Cross-correlation of the final film's audio
  against each narration interval wav showed every interval within
  0.15 s of its intended 30 s slot (normalised correlation ~0.98).
  Captions were also correct, because captions and voice are timed
  from the same narration manifest.
- The video was wrong. The 30 clips were generated in plain story
  order, one beat per 10 s clip, with no anchoring of each clip to the
  narration playing during that clip's 10 s. Narration runs in 30 s
  slots with 10–13 s music gaps in minutes 1–2 (intervals ~17–20 s
  inside a 30 s slot), so narration beats land later than video
  beats. The video ran ahead of the voice by up to ~50 s in minutes
  1–2 (balcony shown at 31.5 s while the aunt narration played;
  red-roof house shown at 55 s while its narration comes at ~102 s;
  the girl already standing with Ayyan at 115 s while the reunion
  narration comes at ~133 s). Later intervals fill their slots almost
  fully (interval 7: 24.0 s, interval 10: 29.7 s of 30 s), so drift
  shrank to ~0–8 s by minutes 4–5 — the second half looked fine, the
  first half did not.
- Why the gate missed it: the build ran only one agent's four
  self-review passes (the token-saving rule was used to skip the
  mandatory reviewer gate). It checked captions against voice — both
  from the same manifest, so they agree even when the picture is
  wrong — and frames against story order, which looks right as stills.
  It never checked the spoken words against the picture at the same
  timestamp.
- The fix re-sequenced the video clips to the narration and reused the
  original audio track verbatim (script
  `films/green-valley/part2/fix_sync.sh`; fixed file
  `… - SYNC-FIXED.mp4`). Shifting correct audio to match wrong
  pictures would have broken the ending instead.
