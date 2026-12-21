# video-craft — merge notes (2026-11-14)

Merged from: sumi (230) + herk-edit-kit (126) + rea-video (10) +
ai-creators-lessons (1) + sumi-svg (8) = **375 files**, all preserved whole
under their original names.

## What was deduplicated

- **"Never invent numbers/results"** — appeared in youtube-agent, the Beyond
  trio and ai-creators-lessons. Stated once in this skill's "Shared rules";
  the other merged skills state it once each and cross-point. No copy was
  deleted from any original file.
- **ai-creators-lessons §2–3 (Nate Herk reel numbers) duplicate herk-edit-kit
  house numbers.** Folded into Track 2 (the herk track) in the merged
  `SKILL.md`. The original `ai-creators-lessons/SKILL.md` is kept whole; read
  Track 2 first for the numbers.
- **Sirio's 5-image character sheet** kept as its own item (Track 4) and wired
  into the character-consistency rules — it is the upgrade from sumi's locked
  text description, not a duplicate of it.
- **Jeff Su prompting** kept as its own short section (Track 4) — Task / Context
  / Exemplars / Persona / Format / Tone, Intent Check, Markdown Shortcut, Folder
  Map, never paste an API key into a prompt.

## Conflict decisions

| Conflict | Decision |
| --- | --- |
| Shot length: herk/ai-creators 1.1–1.4 s (reels) vs sumi 10 s clips (films) vs viral-daily 3–4 s | Scoped by format; no single number. Open question recorded: Nate 1.1–1.4 s tightening for Viral Daily is unanswered — keep 3–4 s until the user says otherwise. |
| Voice speed: herk "never speed the voice up" vs sumi "speed up a little" | Sumi wins for films (newer, user-ordered); herk rule kept for reel edits. |
| Intro/outro cards: herk "no intro/outro card, speech within 0.1 s" vs sumi mandatory poster frame + subscribe banner | Scoped by format: reels open on the hook with no card; story films keep poster + banner bookends. |
| Speech pace: 150 wpm (yt-script narration estimate) vs 240–282 wpm (Nate reels measured) | Scoped by context, both labelled. |
| Thumbnail words: yt-package max 3 vs Anime Valley standing rule max 5 | 5 wins for brand work; 3 kept as the generic default, scoped and labelled. |
| sumi playbook / real-anime-video-loop describe the built-in video-generator chained-clip method as the working method, but SKILL.md says that generator is blocked (403) and Kaggle abandoned | Both files carry a HISTORICAL / superseded banner at the top in this merged copy. FilmCraft-from-scratch Part 7 is the current default. Files kept whole as the record of what was proven. |
| sumi-svg style guides disagree on frame rate | Kept distinct, not unified: Original 30 fps / 20 states per second; Light/Dark 24 fps / 12 changes per second. |
| Herk SKILL.md claims sub-skills are symlinked; staging has real directories | Discrepancy noted in merged SKILL.md; do not re-symlink. |
| Herk's biggest file is a vendored Linear.app promo plan (2,675 lines) | Kept, moved to `herk-edit-kit/archive/` with a README noting it is vendored history, not editing guidance. |
| sumi `references/styles/` has 9 archived files (flow, grain, mist, noir, print, scenic, sketch, sumo, wash) | Kept as-is, labelled historical; not menu choices. |

## Other notes

- rea-video originals are Chinese-only; merged SKILL.md covers the tool in
  English and documents `--lang en` as the default.
- Sumi styles' motion clocks and the "smoother image-route" option (up to 24
  actual pose/in-between drawings per animated second) are recommendations, not
  genre restrictions; they require source artwork, not just changing FPS.

## Weekly sync — 2026-11-16

- **sumi synced:** poster-hook rule (2026-11-15, from Kallaway) in
  `SKILL.md` and in the playbook's step 1; narration direction (one real
  listener, FaceTime energy) + Chatterbox-stagger rule (never parallel — each
  run holds ~3 GB RAM, parallel runs OOM-kill each other) in `SKILL.md` §Voice;
  FilmCraft Part 7 block appended to the playbook; Kallaway hook-check section
  added to `hooks-endings-sound.md`. The Kaggle account name + notebook URL
  that the live `SKILL.md` re-added were re-scrubbed (private account ID).
  The playbook's HISTORICAL banner was kept, wording updated to point at the
  appended Part 7 block.
- **ai-creators-lessons synced:** §13 added — five content-growth creators
  (Varun Mayya, AniThing, Kane Kallaway, Mino Lee, Tatsuki) from the Dua reel
  deep study. Router Track 4 updated with a §13 summary; Track 1 standard
  procedure updated with the poster-hook rule and the narration/stagger rules.

## Weekly sync — 2026-11-23

- **New skill added: `zsky_motion` (2 files) → Track 6.** Created live
  2026-11-18: the working free image-to-video motion route (ZSky, 5-second
  clips, no credits, no daily cap) for key shots in the anime films, with
  the "two friends" wording that gets past the people filter, the trim to
  5.0 seconds (black zsky.ai end card on the last ~1.75 s), hide-from-Explore
  and 7-day deletion rules. Placed in `video-craft/` because it is motion
  for films. Copied whole (`SKILL.md`, `skill.yaml`); the editor lock file
  (`.write-lock`) is never synced. Router updated: front-matter description,
  intro line, job table, new Track 6 section, "What came from where" table
  (375 → 377 files). Note: the skill is a managed learned skill inside its
  30-day measurement window (to 2026-12-18); its `skill.yaml` keeps its
  internal evidence handles and run ID, as the merged copy already does for
  `social_publishing_instagram_cover`.
- **Held back, not published: `beyond-gtaclips`.** A third-party Beyond Tahir
  skill (GTA 6 clipping, created live 2026-11-19, updated 2026-11-21) — held
  back from the public repo until Beyond Tahir gives written permission, per
  the standing flag. It is NOT in this tree and NOT in the weekly diff map;
  the hold is recorded here so a future run does not sync it by accident.

## Weekly sync — 2026-11-30

- **sumi synced:** low-memory Chatterbox fallback (2026-11-24, proven on
  Letters Part 16 + Green Valley Part 7) added to `SKILL.md` §Voice —
  split-phase route (`lowmem_load.py`, one submodule per process) when free
  RAM stays below ~2.5 GB. No secrets in the addition (local paths only).
  Router Track 1 updated.
- **herk-edit-kit synced:** FilmCraft-from-scratch section (standing, the
  user 2026-11-14) added to `SKILL.md` — the scheduled Anime Valley videos
  build through FilmCraft Part 7, not this kit's HyperFrames compositions;
  the house style still applies as editing judgement. Placed after "The loop
  that makes it work", as in the live file; the sumi link adapted to the
  merged tree (`../sumi/SKILL.md`). Router Track 2 updated.
- **Held back, not published: `anthropic-craft` + the sumi "Anthropic craft"
  section.** New live skill (created 2026-11-25, 8 files: learnings from
  Anthropic's GitHub repos, adapted in our own words). Its own `SKILL.md`
  says nothing from it goes into the public repo without a separate license
  confirmation per item — so the skill itself is NOT in this tree, and the
  "Anthropic craft — prompting and gate loops" section the live sumi
  `SKILL.md` added 2026-11-25 (which points at the `anthropic-craft`
  references) is NOT synced either; syncing it would leave dangling links to
  files that are not in the repo. Both are recorded here so a future run
  picks them up once the license confirmation lands. Candidates once
  confirmed (per the skill itself): the prompt-template structure, the
  hook-rules checklist, the skill-structure rules (Apache 2.0, keep the
  notice). Never copy `doc-coauthoring` or prompt-tutorial text.
- **Held back, still: `beyond-gtaclips`.** No change — still awaiting Beyond
  Tahir's written permission. NOT in this tree, NOT in the weekly diff map.
- **Excluded (unchanged):** sumi bundled-bank `.wav` files (61 files,
  219 MB, generated media), `__pycache__/`, `.write-lock`. The Kaggle
  account name + notebook URL the live sumi `SKILL.md` carries stay
  re-scrubbed. No other live changes existed: every other diff is a
  merge-time edit (2026-11-14) or a 2026-11-16 sync adaptation — left
  untouched.

## Weekly sync — 2026-12-07

- **sumi synced — the v10 standard is now the default (user decision
  2026-12-05).** New file `sumi/references/v10-standard.md` (130 lines):
  from-scratch frame-by-frame drawings with drawn mouths, 10–11 frame holds
  per drawing (~3 drawings/s), 30 fps, 2,258 frames for a 75.27 s film,
  −14 LUFS. Synced into `SKILL.md`: the new "v10 standard — DEFAULT"
  section, the traced-master method demoted to FALLBACK (full section kept),
  the real-anime video loop DEMOTED (use only when a real video-generation
  route becomes available), the 24-drawings-per-second smoother option
  REMOVED (disproven by Clip B, MAD 37.86), the tools-only motion style
  section (approved 2026-12-01, scoped as the layer vocabulary, not a
  complete-film method). Synced references: `dialogue-and-lip-sync.md`
  (wedge-mouths section — the proven lip-sync route for profile masters),
  `living-frames.md` (traced-master base + float-resample + blink rules),
  `motion-detail.md` (traced-master default wording, 24-drawings offer
  deleted, short-clip rule), `real-anime-video-loop.md` (DEMOTED title +
  status note), `green-valley-playbook.md` (v10 banner at the top — the
  playbook remains for story/series structure; v10 governs where they
  conflict). The merge-time HISTORICAL banners on the playbook and the loop
  are REPLACED by the live files' own status notes, which now say the same
  thing more currently — nothing is lost, the record is kept whole.
  Re-scrubbed on copy: the Kaggle account name + notebook URL the live
  `SKILL.md` carries stay removed. "Usama" → "the user" adaptation applied
  throughout, as in prior syncs. Router updated: shared-rules build default
  is now the v10 standard, Track 1 gains the v10 bullet, "What came from
  where" sumi 230 → 231 files (total 377 → 378).
- **Known discrepancy (recorded, not hidden):** the live loop file's status
  note still says "The default for dialogue films is now the traced-master
  method", while the live `SKILL.md` (updated later the same day) says v10
  is the default and traced-master is the fallback. The merged copy mirrors
  the live files as-is; the fix belongs in the live skill, not here.
- **zsky_motion synced:** demoted to explicit-request-only (user decision
  2026-12-01 — tools-only programmed motion is the default for lantern and
  other videos; ZSky only when the user explicitly asks for true motion).
  `SKILL.md` + `skill.yaml` (review metadata renewed 2026-12-01,
  review_after 2026-12-31). No secrets in either file. Router Track 6
  updated.
- **Held back, not published: the 14 official Remotion skills
  (`remotion-*`).** Installed live 2026-11-30 21:43 from
  `remotion-dev/skills` (public repo, 8,912 stars): a router
  (`remotion-best-practices`, which embeds REFERENCE.md copies of the other
  13) plus 13 standalone skills — create, markup, studio, render, maps,
  elements, captions, saas, interactivity, docs, license, upgrade,
  multimedia (~270 files, ~1.6 MB). Held back for two reasons: (1) the
  upstream repo carries NO licence file, so the terms for republishing its
  content verbatim in a third-party public repo are unconfirmed — same
  caution as `anthropic-craft`; (2) placing 14 skills needs a call on the
  5-skill cap (a 6th merged skill vs a video-craft track). NOT in this tree,
  NOT in the weekly diff map; recorded here so a future run picks them up
  once the licence/placement call lands. The `remotion-license` skill inside
  the pack is about Remotion's own commercial licence, not the skills'
  licence.
- **Held back, still: `anthropic-craft` + the sumi "Anthropic craft"
  section.** No licence confirmation has landed. The section is still in
  the live sumi `SKILL.md` and is still NOT synced (removed on copy again
  this run); syncing it would leave dangling links to files not in the
  repo.
- **Held back, still: `beyond-gtaclips`.** Still awaiting Beyond Tahir's
  written permission. Its live `SKILL.md` changed 2026-11-30 15:03 (after
  the last run) — the change is not synced; the hold covers the whole skill.
- **Excluded (unchanged):** sumi bundled-bank `.wav` files (61 files,
  219 MB, generated media), `__pycache__/`, `.write-lock`. No other live
  changes existed: every other diff is a merge-time edit (2026-11-14) or a
  2026-11-16 sync adaptation — left untouched.

## Weekly sync 2026-12-14

- **New original added: `paradox-story` (1 file) as Track 7.** Created live
  2026-12-12, updated 2026-12-13 with the storytelling-pace narration
  standard; the richer-scene standard (2026-12-12) is in the same file.
  Copied whole with the usual adaptations: "Usama" → "the user", the local
  watch-report path (`~/workspace/research_notes/…`, not shipped) and the
  first video's TikTok ID removed on copy. No secrets in the file. Router
  updated: description, intro, job table (Track 7 row), new Track 7 section,
  "What came from where" (total 378 → 379).
- **Held back, still:** `beyond-gtaclips`, `anthropic-craft` + the sumi
  "Anthropic craft" section, and the 14 `remotion-*` skills — reasons as
  recorded in the 2026-12-07 sync above; none changed this week.
- **Excluded (unchanged):** sumi bundled-bank `.wav` files, `__pycache__/`,
  `.write-lock`. No other live video-craft changes existed this week.

## Weekly sync 2026-12-21

2026-12-21 sync: sumi Beyondsumi 2.0 + sumi-svg Vector + paradox-story final structure synced; character-creation added as Track 8. Anthropic-craft section and Kaggle account/URL re-scrubbed out; beyond-gtaclips, anthropic-craft and remotion-* still held back.
