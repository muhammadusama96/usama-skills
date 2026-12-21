# Green Valley — original film record and measurements

Detail for [green-valley-playbook.md](green-valley-playbook.md). Open when
rebuilding, re-timing or checking the original "The Girl from the Green
Valley" film, or when its exact numbers are needed as a worked example.
These are that film's measurements, not defaults for a new film. The
current animation method is the [v10 standard](v10-standard.md); the
original was assembled at 1280×720, 24 fps, H.264/AAC, 300.000 s,
7,200 frames.

## Story and minute structure

Ayyan (spelled "Ayaan" in the original build notes; correct spelling
confirmed 2026-12-08) visits his aunt's hillside house in a green
mountain village, meets an unnamed young woman in the meadow, goes out
every day, first talk at the stream, waterfall, sunset, old tree,
notebook and pine cone farewell, bus leaving, promise to return.

- Minute 1 (0–60 s, intervals 1–2): Ayyan village path, hillside path,
  balcony with tea, girl meadow walk with basket, girl looking at
  clouds, wide meadow ending.
- Minute 2 (60–120 s, intervals 3–4): girl smiling, Ayyan watching from
  a distance, milk from neighbour's house, water from spring, little
  shop, road past meadow/stream/red-roof rose house, hello from far,
  shy smile and nod.
- Minute 3 (120–180 s, intervals 5–6): stream stones, first talk, girl
  showing flowers/birds/paths, hidden waterfall, sunset spot, old tree
  reading.
- Minute 4 (180–240 s, intervals 7–8): quiet valley without her,
  stream, gold evening, walk to old tree, notebook with pressed
  wildflower given, Ayyan speaking quietly.
- Minute 5 (240–300 s, intervals 9–10): quiet then same smile, pine
  cone given, promise spoken, bus leaving, pine cone held tight,
  closing valley, promise to return. Music fills the long tail after
  interval 10 ends at 279.06 s, to 300 s.

Minute 5 fix: the first assembly had no explicit handing shot and
bus/pine visuals ran ~10–15 s late versus voice. One independent
handing clip was made and the order became smile / handing / bus /
pine held / wave (in the music gap after 39.06 s of the minute, so no
caption contradicts it) / closing valley. After the fix, pine held was
exact (visual 30–40 s of the minute against caption 30–36.87 s) and
bus was much closer (visual 20–30 s against caption 14.65–21.34 s,
then music gap). Handing runs just after its caption line — that
trade-off was disclosed, not claimed word-perfect. Frame checks for
this film: 5, 15, 25, 35, 45, 55 s per minute; full film 5, 65, 125,
185, 245, 275, 295 s, plus 265 s (bus, music gap, no caption) and
275 s (pine held, pine caption).

Dialogue intervals in this film: interval 5's stone line ("Not that
stone — that one is loose. Step here."), interval 8's line ("I came
here to visit my aunt, but I kept coming back every day because of
you."), interval 9's promise ("Then come back next summer… The
mountains will still be here. And so will I."). Minute 1 (intervals
1–2) is narration and was not lip-synced onto a character's mouth.

## Voicebox intervals

10 intervals, roughly 30 s each, about 600 words total, files
`interval-01` through `interval-10`, one preset voice, WAV, in order.
Word counts: 65, 60, 64, 62, 60, 68, 69, 56, 67, 29.

Actual durations were not 30 s each: 01 = 21.76 s, 02 = 16.12 s,
03 = 20.72 s, 04 = 19.48 s, 05 = 18.66 s, 06 = 19.96 s, 07 = 22.62 s,
08 = 15.84 s, 09 = 21.34 s, 10 = 9.06 s. Total speech 185.56 s, not
300 s. Each interval was placed at its planned 30 s slot (0, 30, 60,
90, 120, 150, 180, 210, 240, 270 s) and music filled the gaps.

Caption example, minute 1, line-level by word count within each
interval's real duration: interval 01 lines 0–5.69, 5.69–15.73,
15.73–21.76 s; interval 02 lines 30–34.84, 34.84–38.60, 38.60–46.12 s;
no caption 21.76–30 s or 46.12–60 s. The caption file was recorded
per minute.

## Voice, music, banner and delivery measurements

- Cloned-voice setup (approved 2026-11-05): Chatterbox Turbo 350M,
  venv `~/workspace/voice-clone-local/venv`, script
  `~/workspace/voice-clone-local/generate_test.py`, reference
  `~/workspace/films/voice-clone-test/usama-voice-sample-8s.wav`.
  Generation ran at ~20× real time: ~200 s of narration took roughly
  65–70 minutes in one loaded session, run in the background.
- Raw clone boosted +6 dB at assembly. Part 2 measured voice windows
  −22 to −24 dB after the boost, music tails −38 to −39 dB, peak
  −2.7 dB, no clipping. Good minutes measured voice ~−20 dB versus
  music gaps ~−30 to −40 dB.
- Music: Sumi bundled "Tender Connection"
  (`~/workspace/custom-skills/sumi/assets/sound-library/bundled-bank/music/tender/preview.wav`,
  28.667 s, looped, faded in/out), sidechain-ducked under voice.
- If a supplied Voicebox recording cannot come through chat upload, the
  route that worked was SwissTransfer: the user pastes a link, Muse
  downloads with a browser task, no sign-in, no password guessing.
- Muse storage size limit, observed: ~94 MB succeeds, 134 MB fails
  with HTTP 413 Payload Too Large. The 300 s film at default encoding
  was 134 MB; re-encoding CRF 28 (1280×720, 24 fps, AAC 128k) gave
  77 MB, 300.0 s, with the 275 s frame checked sharp.
- Banner spoken wording (2026-11-08): "Subscribe, follow and comment.
  Have a real story? Tell us in the comments. We will turn it into an
  anime!" — the voice also spoke the poster text at the start (e.g.
  "One light stays on").
- Banner file: `~/workspace/films/brand/subscribe-banner-16x9.webp`
  (16:9, watercolour-anime, green valley style); a vertical version
  for Shorts lives next to it when made. The 30 s bookend test
  (poster 0–3 s, film 3–25 s, banner 25–30 s) is
  `~/workspace/films/brand/thumbnail-banner-test-30s.mp4`. Its v2
  joining fault measured −39.7 dB in the middle segment while the film
  itself was −22.8 dB.
- A direct concat of mixed resolutions truncated an earlier build to
  39.776 s.
- Upload approvals timed out while the user was offline
  (`approval_expired`, then timed out after ~30 minutes) with nothing
  uploaded; the file stayed ready for a fresh approved upload.
