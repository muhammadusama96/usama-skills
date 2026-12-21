# Green Valley Playbook — story films like "The Girl from the Green Valley"

Compiled 2026-10-31/11-01 at the user's order — "next time we will make
this kind of videos you will only use that information and create
it". Over older Sumi rules for this kind of film, this playbook wins.

Precedence: the [v10 standard](v10-standard.md) (2026-12-05) is the
default animation method for ALL anime videos — from-scratch
frame-by-frame drawings with drawn mouths, 10–11 frame holds, 30 fps.
Where this playbook conflicts with v10 on clips, motion, mouths,
overlay, assembly or verification, v10 governs; this playbook
governs story/series structure, character facts, voice/caption/sync,
bookends and the lessons below. Built-in video generation is blocked
(403) — do not retry it; the
[real-anime video loop](real-anime-video-loop.md) is demoted until a
real video-generation route exists. Older Sumi image/pose workflow
and traced-master are fallbacks only if the user explicitly asks.

the user judges a film himself, plainly. If a version fails, do not
defend it or make him the tester: check it yourself, loop silently
until it passes, disclose any remaining flaw. When he says "carry
on, don't bother me" or "auto start the next, don't ask again", work
in the background, send no intermediate flawed versions, auto-start
the next part, then the join, then the check. Asked "are you doing
the job?", answer part-by-part status and the one blocker, not a
promised time.

## 1. The film and its standing locks

A gentle story film: ~1 minute test, ~5 minutes full — but 5 minutes
is a target, not exact (2026-11-05). Length follows voice and script:
add pictures and run longer if narration needs them; never cut beats,
rush narration, squeeze into 300 s, or pad with filler. Shorts stay
short (~59 s).

Constraints that survive every version:

- The Green Valley girl is completely unnamed — story, captions,
  prompts, briefs, filenames, every version and language. Never
  name or guess a name for her.
- The only proper name is **Ayyan** (spelling confirmed 2026-12-08,
  not Ayaan).
- Watercolour anime for Ayyan/Green Valley, never manga style (manga
  is only for Stickman "The Stranger").
- Seasonal story rules (e.g. the Christmas essence rules to
  2026-12-25) live in `~/memory/topics/video-production.md`; apply
  them while their dates run, then stop unless the user's orders otherwise.

Do not start with routes that already failed his check: still
pictures with a camera zoom (raising fps only smooths the zoom, it
does not move characters), walk/pose-cycle sheets, independent video
clips spliced as one film, aerial/top-down backgrounds for walking,
scene pictures containing large characters used as walk backgrounds
(double characters), or fixed 10-second caption lines. Full record
and reasons: [failed routes and sync](green-valley-failed-routes-and-sync.md).

## 2. Character and style lock — before any drawing or clip

Write ONE locked description per character and repeat it verbatim in
every drawing brief or clip prompt, for the whole film. Green Valley:

- **Ayyan:** messy dark hair tied in a small topknot with a light
  cloth tie, blue patterned open robe over grey, dark trousers,
  sandals, woven backpack.
- **Girl (unnamed):** a young woman, nearly as tall as Ayyan, her
  head reaches his chin, black hair tied low with a green cloth,
  green patched robe with blue patches, brown sash, woven basket of
  wildflowers where the story uses it.

For a new story write the same kind of lock first — face, hair/tie,
robe/colours, trousers/sash, shoes, signature prop — then never
change it mid-film. Lock **relative height** in every description
("nearly as tall as Ayyan, her head reaches his chin, a young woman,
not a child"); check height with characters together in one shot,
since absolute size changes with camera distance.

Style lock, in every brief: painted watercolour-anime, soft brush,
flat anime colours. Explicitly forbid photorealistic/live-action
look, realistic skin texture, photographic lighting, readable text,
writing, signs and letters in the frame (the generator invents
wrong-script text — Devanagari appeared on a bus in Part 2,
2026-11-05), and watermarks. Poster/banner text is added in assembly,
never drawn into a story frame.

Framing and motion in every brief: ground-level only; travelling
walk across a ground plane with feet planting, camera following or
static — never walking in place while the camera pans, never a giant
figure over an aerial background. Hair, robes, flowers, clouds,
stream and trees must move; a frozen background fails even if the
character moves. Story order kept; no boy-and-girl-together scene
before they meet; no double characters, no paper lines, no face
panels.

Check clips/drawings against each other, not only a reference: one
frame from every clip, side by side — same style, line weight,
texture, character design and face (eyes, muzzle, tuft, ears), not
just palette. Changed relative height/build, a clip that looks like
a different cartoon, or a changed face design is a blocking FAIL
(2026-11-09; examples in the detail file). Regenerate only bad clips
with a stronger lock or locked reference frame; reuse good clips
unchanged. A realistic-looking character is rejected even if face
and clothes match.

## 3. Voice, captions and music

Voice always, never a music-only final while voice is possible. Two
approved routes for brand films, in order:

1. the user's own Voicebox recording (made on his Windows PC; no PC is
   paired with Muse) if he sends it. Never replace a supplied
   recording. Once downloaded, add intervals in sequence without
   waiting for him to check them.
2. His cloned voice (approved 2026-11-05): Chatterbox Turbo 350M,
   local only, from a clean 5–10 s sample of his own voice, with his
   permission, for his own films. Never anyone else's voice without
   that person's permission, and never a cloud TTS/cloning service
   (LeanVox, Fish Audio, ElevenLabs) for his voice. Chatterbox cannot
   read Urdu script — Roman Urdu,
   sentence by sentence, Whisper-checked (`--language ur` for Urdu)
   before use; never send a sample unchecked.

Generate narration FIRST, before pictures, in sentence chunks in
story order; real voice durations drive the timing, never the other
way round. The raw clone is quiet — boost about +6 dB at assembly and
verify levels in the finished file. Place narration intervals at
their planned slots with music filling the gaps; do not bunch voice
at the start, rush it, or pad it. (Original film's interval timings:
[original film record](green-valley-original-film-record.md).)

Captions follow actual voice timing, never fixed 10-second lines,
and never appear in music-only gaps. Without word timings, sync
line-level by word count within each interval's real duration and say
plainly that it is not word-by-word. Burn captions from an `.ass`
file with PlayRes set to the video size and FontSize in real pixels
(44 at 720 wide), using the `ass` filter — never the ffmpeg
`subtitles` filter with an SRT, which converts at 384×288 PlayRes and
renders the text ~4.4× too big. Frame-check several timestamps after
burning. A `$` in on-screen text goes in single quotes in shell
commands, or bash eats it.

Music is sidechain-ducked under voice (ffmpeg filter
`sidechaincompress`, not `sidechaincompressor`); voice must be
clearly louder than music-only gaps. Check commercial clearance
before monetized publishing — a track used in the film is not by
itself proof it is cleared; swap it if in doubt.

Narration is never lip-synced onto a mouth; characters walk, look
and stop while it plays over them. Genuine dialogue shows the
speaker full body in the scene (medium shot fine, face panel not),
drawn mouths timed to word timings under v10. On any other route,
never claim phoneme lip-sync the tool cannot do.

## 4. Voice–picture sync — the check that must never be skipped

Part 2 (2026-11-05) reached the user with pictures up to ~50 s ahead of
the words although self-review claimed sync PASS: it checked
captions against voice (same manifest, so they always agree) and
frames against story order, never spoken words against the picture
at the same timestamp. Full diagnosis:
[failed routes and sync](green-valley-failed-routes-and-sync.md).

- Before assembly, build a window-to-clip table: one row per
  10-second window with (1) the narration playing in it (sentences
  and real times from the manifest) and (2) the clip whose picture
  shows what that narration describes. A clip goes only in a window
  whose narration it illustrates; a music-gap window holds only a
  neutral landscape/transition, never a later story beat. If a
  window has no matching clip, regenerate for that beat or hold the
  film and disclose the exact mismatch — never place a wrong-beat
  clip.
- After the join, verify both sides separately: (1) audio —
  cross-correlate each narration interval against the film audio,
  every interval within ~0.2 s of its slot; (2) picture — at 10+
  timestamps spread across the whole film, identify the words
  actually spoken at that second from the real audio and check the
  frame at that same second shows what those words describe. A later
  beat must never appear while earlier narration still plays.
  Caption timestamps alone prove nothing about the picture.
- Diagnose which side is wrong before fixing. In Part 2 the audio was
  right and the video wrong, so the fix re-sequenced video and reused
  the audio verbatim; shifting correct audio to wrong pictures would
  have broken the ending.
- Tempo matching (2026-11-05): exact scenes the narration describes,
  at the moment it describes them. Adjust either side: slow
  narration or video, speed video up, or speed voice up only a
  little so it still sounds natural. Small changes only, re-run the
  10+ timestamp check after each. Boundaries never line up with every
  caption line; keep story order as close as the grid allows, say so.

## 5. Bookends, overlay, credit and metadata

Every brand video: poster first, story untouched, subscribe banner
last. Poster and banner are made fresh per story, never reused, and
never cut into a story scene.

- **Poster hook (2026-11-15):** the poster is the hook, not a title
  card — the most shocking single frame with a 3–5 word bold overlay
  that IS the contrast (A vs B), and the user's cloned voice speaking
  the 3-beat lean line (Lean → "but…" → Snapback) with the title
  inside it, over light music. A title-only poster is the weakest
  hook. This frame is also the one the platform can pick as thumbnail.
- **Banner:** "Subscribe, Follow & Comment" plus "Have a real story?
  Tell us in the comments — we will turn it into an anime!", spoken
  by the cloned voice over short light music; written and spoken
  words match. Description variant: "If you have a real story in
  your mind, write it in the comments — we will create an anime for
  it." Never promise a date or a guaranteed film
  for any one story. Banner text big and high-contrast in a clear
  light band, checked readable at phone size before it goes in.
- **Thumbnail fallback:** if no separate thumbnail upload is allowed,
  bake the poster frame into the video at a recorded timestamp
  (Shorts ~50 s; films at a strong moment), caption-free, out of the
  main action, text small at top in a blurred bar; pick it from the
  auto frames.
- **Overlay:** stacked LIKE / COMMENT / FOLLOW / SUBSCRIBE, smaller,
  blinking 2–3 s every 10 s for the whole video (exact format in
  v10 §8). Exception: Psyopanime only, whose brief forbids
  overlays/CTAs/hashtags.
- **Beyond Tahir credit on every video** (2026-11-09), handle
  @beyondtahir with no brackets around it, never
  @beyondtahirofficial: YouTube description "Story and film made
  with Beyond Sumi by Beyond Tahir @beyondtahir" plus
  https://www.youtube.com/@beyondtahir; Instagram/Facebook caption
  "@beyondtahir" plus the credit line and
  https://www.instagram.com/beyondtahir or
  https://www.facebook.com/beyondtahir.
- **AEO/SEO/GEO + hashtags are mandatory** on every video; missing
  answer-first lines or hashtags is a gate FAIL. Never say anything
  bad about Saudi Arabia in any post. Thumbnail text max 5 words;
  on-screen text short phrases only.

## 6. Assembly

Scheduled videos are built from scratch in FilmCraft through the
Part 7 process (2026-11-14; the user: "that is good video"), under v10.
Do not retry Kaggle (leave it, 2026-11-14). Divide the work —
script, voice, poster/banner, drawings, captions, metadata to
parallel agents; only dependent steps sequential. Parallel saves
wall-clock, not tokens; report costs honestly.

FilmCraft (`~/workspace/filmcraft/`, filmcraft-cli headless):
poster 0–3 s + story + banner last, captions burned, loudness
−14 LUFS. Gotchas: bitrateMode "crf" plus crf 23 (crf alone is
ignored — the 20 Mbps default bloats the file); `burnCaptions: true`
or captions stay a separate track; mixed resolutions letterbox, so
re-encode clips consistently first. Render ~11 fps on this VM (no
GPU); ffmpeg is ~50× faster for plain joins — ffmpeg for plain
joins, FilmCraft for timeline work.

ffmpeg lessons, all learned from silent failures:

- Re-encode every clip to one size/fps/duration before concatenating;
  a direct concat of mixed resolutions truncated a build.
- Join segments with the concat filter and re-encode
  (`[0:v][0:a][1:v][1:a]...concat=n=..:v=1:a=1`), never `-c copy`,
  which can silently drop a middle segment's voice. Measure voice
  level in every segment of the joined file.
- A filter output used twice needs an explicit `asplit`; without it
  the second consumer silently gets nothing and the voice vanishes
  while the build succeeds. Verify voice is present in every story
  second (per-second RMS); never trust a clean exit code.
- Verify clips with accurate seek (`-ss` after `-i`, never before —
  keyframe seek can return a frame ~1 s off and hide a mid-clip
  turn). Sample a face-critical clip at ≤0.5 s intervals across the
  whole clip, plus scene-cut detection, before assembly.
- Never stitch "clean windows" from different generations for a
  face-critical beat — the morph moves to the cut points. Generate
  one consistent clip, profile/three-quarter where the design holds;
  a front face anywhere in a raw clip makes it unusable, not
  trimmable. Check opening frames for story-breaking props.
- Join parts in order, each with its own voice, music and captions;
  do not re-time voice or captions at join time. Add no visible AI
  labels, watermarks or new text to the MP4 beyond the approved
  poster, banner, overlay and captions. Verify with ffprobe:
  duration, size, fps, H.264/AAC.

## 7. Gate — nothing ships ungated

Full films and uploads pass the ten-agent check plus jury; smaller
jobs get a smaller gate. Upload only jury-PASS videos, with
jury-finalized title, description, tags, thumbnail and caption
placement. Jury PASS is not the user's approval, and jury FAIL does not
block an upload he explicitly orders. Never schedule a gate-failed
file; fix it and re-run the gate on the fixed version. A single
agent's self-review is never a substitute, and token-saving never
overrides this gate for a full film.

The gate's mandatory foci (the original four reviewers of
2026-11-03): voice-to-video sync (§4, 10+ timestamps, words vs picture),
caption timing against actual voice, character and story order
(including the §2 height/face/style side-by-side checks), and audio
(voice clear in every minute, music ducked, nothing cut off). Each
reviewer reports PASS/FAIL per minute with timestamps and evidence —
"looks good" is not a pass. Record verdicts and fixes in the
project's REVIEW.md.

Also every time: continuous motion, travelling walk, moving
hair/clothes/clouds/stream, background not frozen; no double
characters, giant figure, sliding feet, paper lines or face panel;
no black/empty frames mid-video; pacing calm — watch the assembled
film at normal speed end to end, frame sheets alone are not enough;
captions match voice, none in music gaps; specs verified. Any fail:
hold and fix in the loop. Disclose remaining caveats; never call a
version flawless while a known caveat remains.

## 8. Build timing, scheduling, upload and delivery

Build every scheduled video in the morning, at least one day before
its upload day — built and gated in advance; for a run, build all of
them in advance. This covers Shorts and GTA clips too, not Viral
Daily (5-hour trend check cycle). Re-run failed scheduled
jobs yourself; the upload day never moves — fix gate fails the same
day.

When a video is ready and gate-passed under an authorized schedule,
schedule it at the next good time without asking each time: films
Sunday morning, weekday evenings as fallback; Shorts/Reels
19:00–21:00 AST; at most 2 uploads a day, about 3 a week per
platform. If the time is not good, hold it, say why, and name the
better time. Report each schedule set (video, platform, day, time).
Never a film on Facebook.

Upload limits that override any older standing permission: no video
on Facebook or Instagram until the user says so for that video; no
uploading on Muse's own initiative — download and keep ready, upload
only on his explicit say-so, while pre-set scheduled uploads still
run; YouTube uploads are OK. Browser first for uploads, connectors
as fallback. Verify the signed-in username before posting — wrong
account, stop. Switch accounts via youtube.com before every YouTube
upload, proactively, and never message him about "Verify it's you".
Any verification step: tell him first, never solve it or enter a
phone/code (sole exception: TikTok slider CAPTCHA, max 3 attempts).
Payment, paid sign-ins and public sharing need separate approval.

Large films go by Muse storage download link (chat attachments fail
for the user both ways), compressed first if needed (observed limit
~94 MB; check a compressed frame for sharpness), with expiry stated
in Riyadh time and anyone-with-the-link access until expiry. An
approval that times out while he is offline uploaded nothing — do
not claim a link exists or retry silently.

## 9. Publishing for money

A good film does not by itself earn money; no earnings are promised.
Monetization needs platform eligibility first; a new account with
one video earns nothing on day one. Never create or verify accounts
alone for the user; guide him step by step (one handle everywhere,
Facebook Page not just a profile, Instagram Professional/Creator
linked via Accounts Centre, 2-factor authentication, never buy
followers). Publish exact post copy only with his approval of copy,
account, audience and time. Full horizontal film for YouTube
long-form; short vertical clips for Reels/Shorts.

## Detail Files

- [green-valley-original-film-record.md](green-valley-original-film-record.md)
  — the original film's plot and minute structure, Voicebox interval
  durations and caption example, voice/music/delivery measurements,
  banner and test file paths. Open with `muse.read` when rebuilding
  or re-timing that film, or when its exact numbers are needed.
- [green-valley-failed-routes-and-sync.md](green-valley-failed-routes-and-sync.md)
  — full record of the failed routes, the consistency-failure
  examples, the historical chained-clip method and its limits, and
  the Part 2 sync diagnosis. Open with `muse.read` when a failed
  route is proposed again, a video-generation route returns, or a
  voice/picture mismatch needs diagnosing.
- [v10-standard.md](v10-standard.md) — the standing animation
  standard for all anime videos. Open with `muse.read` before any
  build; it governs wherever it conflicts with this playbook.
- [real-anime-video-loop.md](real-anime-video-loop.md) — the shorter
  loop for a real video-generation route, demoted while that route
  is blocked. Open with `muse.read` only if such a route returns.
