# Merge note — 19 skills → 5 (2026-11-14)

## Why the merge happened

User order, 2026-11-14: merge the 19 skills into 3–5 total (min 3, max 5),
grouped so they make sense. **Do NOT delete any skill** — merge by affinity,
every skill survives inside a merged skill. Five study agents read all 19
skills first; the grouping below was decided from their reports. The merge was
built in `~/workspace/skills-repo-merged/` (staging only). Nothing was uploaded
to GitHub.

## The 5-group rationale

| Merged skill | Rationale — why these belong together |
| --- | --- |
| **video-craft** (375) | Everything that makes moving pictures: story films (sumi), reel edits (herk-edit-kit), format reverse-engineering (rea-video), how the best creators work (ai-creators-lessons), vector art (sumi-svg). One craft, five angles. |
| **youtube-agent** (26) | YouTube writing, research and packaging only. Keeps the established name. youtube-automation contributes only its metadata/subtitle sliver — the rest is out of scope (see its MERGE-NOTES.md). |
| **beyond-growth** (179) | Get found + get clicked. Both by Beyond Tahir: website SEO/AEO/GEO (beyond-seo) and the thumbnails/posters that earn the click (beyond-artist). |
| **ai-services** (20) | Everything with a key, a price or a setup: voice narration routes (leanvox, sumi-voicebox, sumi-elevenlabs), local LLM inference (colibri), decision models (jev). One place for the shared security posture. |
| **publish** (125) | Getting finished work out: social publishing routes, the Viral Daily runbook, book publishing (beyond-words), story writing (oh-story). |

## Standalone-vs-merged decisions

- **viral-daily** and **oh-story** are kept WHOLE as clearly-separated
  runbook/appendix sections inside `publish/` (Tracks 3 and 5), not as
  standalone skills, so the 5-total holds with nothing deleted. viral-daily is
  a complete runbook for one account (@usamabkr85); oh-story is a writing
  appendix whose pre-read references are absent from staging. Both are flagged
  as such in `publish/SKILL.md` and `publish/MERGE-NOTES.md`.
- **youtube-automation** is a hollow shell (marketing copy, zero implementation
  files). Preserved whole as a sub-document; only its metadata/subtitle sliver
  is routed to. The rest stays explicitly out of scope.
- **beyond-seo is docs-only as staged** — its executable core (`scripts/run.py`,
  `src/`) is missing from staging AND from `~/workspace/custom-skills/beyond-seo/`
  (checked 2026-11-14). Labelled docs-only; `run.py doctor` is not presented
  as step one.

## What was done to the files

- Every original skill copied whole (`cp -r`) under its original name inside
  its merged skill. Originals in `~/workspace/skills-repo/` and
  `~/workspace/custom-skills/` were NOT modified.
- Each merged skill got a new English `SKILL.md` (router + shared rules +
  tracks + "What came from where"), a `MERGE-NOTES.md` (every dedup and
  conflict decision) and a `CREDITS.md` (verbatim attribution).
- Fixes applied ONLY where listed in the task: herk Linear promo plan moved to
  `archive/`; facebook-instagram broken `../` link fixed (2 occurrences) +
  canonical pointer; Voicebox setup.md spacing fixed (8 glitches); LeanVox
  legacy `/v1/tts/jobs` aliases dropped; youtube-agent "Before you write"
  (6 files) and "The gate" (11 files) collapsed into shared sections;
  viral-daily winners + FilmCraft sections replaced with pointers; Geolyth
  status updated to completed with §9 learnings; HISTORICAL banners on sumi's
  playbook + real-anime-video-loop. Full detail in each skill's MERGE-NOTES.md.
- Root `LICENSE` copied as-is. This note replaces the old staging
  `SYNC-NOTE.md` (not copied verbatim).

## Verification results (2026-11-14, before reporting)

- **File counts — PASS.** Merged tree holds all **725** original skill files:
  video-craft 375, youtube-agent 26, beyond-growth 179, ai-services 20,
  publish 125. Verified by `find … -type f | wc -l` per merged skill against
  the staging counts, and by a full path-by-path comparison of all 725 files
  (expected vs actual: 725/725, nothing missing, nothing extra; the one moved
  file is the herk Linear promo plan, now in `archive/`). Plus 18 new files
  (5 SKILL.md + 5 MERGE-NOTES.md + 5 CREDITS.md + root README.md +
  root MERGE-NOTE.md + herk `archive/README.md`) and the copied LICENSE:
  744 files total. No file could not be placed; nothing is missing.
- **All 19 original skill names** appear in the root README mapping table and
  have their files present under their original names.
- **Spot-checks — PASS.** Each merged SKILL.md read back: English, router up
  top, mapping table present. Links introduced by the merge resolve:
  yt sub-skill pointers (`../../../SKILL.md` → merged youtube-agent root),
  viral-daily pointers (`../../video-craft/SKILL.md` → merged video-craft
  root), in-skill relative links (`sumi/SKILL.md`, `beyond-seo/SKILL.md`,
  etc.) all point at existing files.
- **Secret scan — PASS.** Pattern scan of the merged tree for live key/token/
  password values returned no matches. Keys appear by name only
  (`LEANVOX_API_KEY`, `ELEVENLABS_API_KEY`, `TYPESAFE_API_KEY`).
- **Known discrepancies recorded (not hidden):** "Before you write" verbatim
  block is in 6 yt sub-skills, not 9 as the study reports said; beyond-artist
  version conflict (1.1.0 vs 1.8.0) — no version stamped on beyond-growth;
  beyond-words has no in-skill Beyond Tahir attribution; oh-story pre-read
  files absent; beyond-seo code absent in both staging and custom-skills;
  Graph API v18.0 stale; "Page Token never expires" unqualified. All recorded
  in the relevant MERGE-NOTES.md.

## What this merge does NOT do

- Does NOT upload anything to GitHub.
- Does NOT change the weekly skills-repo update job (Mondays 10:00) — it needs
  re-pointing separately (see root README.md).
- Does NOT re-licence any third-party work. The repo-root MIT covers only
  Usama's own contributions.

## Weekly sync — 2026-11-23 (second run under the merged layout)

- **New skill added: `zsky_motion` (2 files) → `video-craft/` (Track 6).**
  Created live 2026-11-18 after ZSky was tested 2026-11-17 as the working
  free motion route: 5-second image-to-video clips, no credits, no daily
  cap, with the "two friends" wording that gets past the people filter, trim
  to 5.0 seconds (black zsky.ai end card on the last ~1.75 s), hide every
  creation from Explore, free clips deleted after 7 days. Router
  (`video-craft/SKILL.md`), `video-craft/MERGE-NOTES.md` and root README
  mapping updated: 20 → 21 originals, 727 → 729 files. The skill is a
  managed learned skill inside its 30-day measurement window (to
  2026-12-18); its `skill.yaml` keeps its internal evidence handles and run
  ID, as the merged copy already does for
  `social_publishing_instagram_cover`.
- **Synced (live change since 2026-11-16):**
  `publish/social_publishing_instagram_cover/skill.yaml` (review metadata
  renewed 2026-11-21: base revision, rationale, review dates, run ID).
  Re-scrubbed on copy: no passwords, keys, tokens, emails, phone numbers or
  private account IDs in either synced file.
- **Held back, not published: `beyond-gtaclips`.** Third-party Beyond Tahir
  skill (GTA 6 clipping, created live 2026-11-19, `SKILL.md` updated
  2026-11-21, 49 files incl. brand assets) — held back from the public repo
  until Beyond Tahir gives written permission, per the standing flag. NOT in
  the merged tree, NOT in the weekly diff map. The hold is also recorded in
  `video-craft/MERGE-NOTES.md` so a future run does not sync it by accident.
- **Excluded (unchanged):** sumi bundled-bank `.wav` files (61 files,
  219 MB, generated media), `__pycache__/`, `.write-lock`. No other live
  changes existed: every other diff between the live skills and this tree is
  a merge-time edit (2026-11-14) or a 2026-11-16 sync adaptation — left
  untouched.

## Weekly sync — 2026-11-16 (first run under the merged layout)

- **New skill added: `viral-prediction` (2 files) → `publish/` (Track 6).**
  Created 2026-11-15 after the merge: free-only virality scorers (PreViral,
  Virality Predictor, Virality Labs, Virality AI, quso, StoryCut, Otto,
  Google Trends) plus a local on-machine scorer. Placed in `publish/` because
  it is a pre-publish check — score the idea before filming, the hook before
  posting. The local scorer code lives OUTSIDE the skill directory
  (`~/workspace/viral-prediction/scorer/`) and is NOT shipped; the skill's
  external free tools are the portable part (noted in `publish/SKILL.md`
  Track 6 and `publish/MERGE-NOTES.md`). Root README mapping updated:
  19 → 20 originals, 725 → 727 files.
- **Synced (live changes since the merge, 2026-11-15/16):**
  `video-craft/sumi/SKILL.md` (poster-hook rule, narration direction,
  Chatterbox stagger rule), `video-craft/sumi/references/green-valley-playbook.md`
  (poster-hook rule in step 1, FilmCraft Part 7 block appended),
  `video-craft/sumi/references/hooks-endings-sound.md` (Kallaway hook-check
  section), `video-craft/ai-creators-lessons/SKILL.md` (§13: five
  content-growth creators — Varun Mayya, AniThing, Kallaway, Mino Lee,
  Tatsuki), `publish/viral-daily/SKILL.md` (renamed @usamabkr85 →
  @viraldaily.official; roundup-voice rule, narration direction, hook-archetype
  rotation, reel-structure section, AI-content-label section, Edits-app rule).
- **Merge adaptations preserved, not overwritten:** "Usama" → "the user" in
  synced in-skill prose; the Kaggle account name + notebook URL that the live
  sumi `SKILL.md` re-added were re-scrubbed; the playbook's HISTORICAL banner
  was kept (wording updated to point at the appended Part 7 block); the
  viral-daily merge dedup was kept — the "What the winners taught us" and
  FilmCraft sections stay pointers to video-craft, only the genuinely new
  sections were added; repo-relative links kept (`../../video-craft/...`).
- **Excluded (noted in root README):** sumi bundled-bank `.wav` files
  (61 files, 219 MB, generated media), `__pycache__/`, `.write-lock`.
  No other live changes existed: every other diff between the live skills and
  this tree is a merge-time edit (2026-11-14) in the merged copy, not a live
  change — those were left untouched.
- **Stale `SYNC-NOTE.md`:** removed from the live GitHub repo in this run
  (it described the old 19-skill sync; this note replaces it).

## Weekly sync — 2026-11-30 (fourth run under the merged layout)

- **New skill added: `social_publishing_scheduled_browser_retry` (2 files)
  → `publish/` (Track 7).** Learned skill created live 2026-11-27 (amends
  `social_publishing`): retry a scheduled browser upload stopped on "Verify
  it is you" once, in the main in-chat browser, after a live-post check and
  a signed-in account check — never solving a verification check, never
  uploading to a wrong channel. Copied whole (`SKILL.md`, `skill.yaml`);
  `.write-lock` never synced. Router (`publish/SKILL.md`),
  `publish/MERGE-NOTES.md` and root README mapping updated: 21 → 22
  originals, 729 → 731 files. The skill is a managed learned skill inside
  its 30-day measurement window (to 2026-12-27); its `skill.yaml` keeps its
  internal evidence handles and run ID, as the merged copy already does for
  `social_publishing_instagram_cover`.
- **Synced (live changes since 2026-11-23):**
  `video-craft/sumi/SKILL.md` (low-memory Chatterbox fallback, 2026-11-24 —
  split-phase route when free RAM stays below ~2.5 GB, proven on Letters
  Part 16 + Green Valley Part 7), `video-craft/herk-edit-kit/SKILL.md`
  (FilmCraft-from-scratch section — the scheduled Anime Valley videos build
  through FilmCraft Part 7, not HyperFrames; sumi link adapted to the merged
  tree), `publish/viral-daily/SKILL.md` (ASSEMBLY RULE 2026-11-18 — never mix
  video filters and audio loudnorm in one filter_complex; GTA focus — TWO
  NEWS IN ONE VIDEO; More original content after the unoriginal-content
  flag; Reel structure rewritten — OPEN ON REAL FOOTAGE, banner is the cover
  frame only; Replying to comments + CROSS-REPLIES),
  `publish/social_publishing_instagram_cover/skill.yaml` (review metadata
  renewed 2026-11-24: reviewed_revision, evidence handles, rationale,
  review_after 2026-12-24, run ID). Re-scrubbed on copy: no passwords, keys,
  tokens, emails, phone numbers or private account IDs in any synced file.
  Routers updated: video-craft Tracks 1–2, publish Tracks 2–3 and 7.
- **Held back, not published: `anthropic-craft` + the sumi "Anthropic craft"
  section.** New live skill (created 2026-11-25, 8 files: learnings from
  Anthropic's GitHub repos, adapted in our own words). Its own `SKILL.md`
  says nothing from it goes into the public repo without a separate license
  confirmation per item — so the skill itself is NOT in this tree, and the
  "Anthropic craft — prompting and gate loops" section the live sumi
  `SKILL.md` added 2026-11-25 (which points at the `anthropic-craft`
  references) is NOT synced either; syncing it would leave dangling links to
  files that are not in the repo. Recorded in `video-craft/MERGE-NOTES.md`
  so a future run picks them up once the license confirmation lands.
- **Held back, still: `beyond-gtaclips`.** Third-party Beyond Tahir skill —
  still awaiting his written permission. NOT in the merged tree, NOT in the
  weekly diff map.
- **Excluded (unchanged):** sumi bundled-bank `.wav` files (61 files,
  219 MB, generated media), `__pycache__/`, `.write-lock`. The Kaggle
  account name + notebook URL in the live sumi `SKILL.md` and the Facebook
  Page ID in the live `facebook-instagram/SCOPE-NOTE.md` stay re-scrubbed.
  No other live changes existed: every other diff between the live skills
  and this tree is a merge-time edit (2026-11-14) or a 2026-11-16 sync
  adaptation — left untouched.

## Weekly sync — 2026-12-07 (fifth run under the merged layout)

- **Synced (live changes since 2026-11-30):**
  `video-craft/sumi/SKILL.md` + `references/v10-standard.md` (NEW, 130
  lines) + `references/dialogue-and-lip-sync.md` (wedge mouths),
  `references/living-frames.md`, `references/motion-detail.md`,
  `references/real-anime-video-loop.md` (DEMOTED),
  `references/green-valley-playbook.md` (v10 banner) — the v10 standard
  (user decision 2026-12-05) is now the default for ALL anime videos:
  from-scratch frame-by-frame drawings with drawn mouths, 10–11 frame
  holds, 30 fps; traced-master demoted to fallback; 24-drawings/s smoother
  option removed (Clip B, MAD 37.86). `video-craft/zsky_motion/SKILL.md` +
  `skill.yaml` (demoted to explicit-request-only, user decision 2026-12-01;
  review metadata renewed, review_after 2026-12-31).
  `publish/social_publishing_scheduled_browser_retry/SKILL.md` +
  `skill.yaml` (TikTok slider CAPTCHA 3-attempt rule + TikTok Studio link;
  review metadata renewed, review_after 2027-01-02).
  `publish/social_publishing_instagram_cover/skill.yaml` (review metadata
  renewed 2026-12-03, review_after 2027-01-02). Re-scrubbed on copy: the
  Kaggle account name + notebook URL in the live sumi `SKILL.md` stay
  removed; no passwords, keys, tokens, emails, phone numbers or private
  account IDs in any synced file. "Usama" → "the user" adaptation applied
  to the synced sumi prose, as in prior runs. Routers updated: video-craft
  shared-rules build default + Track 1 v10 bullet + Track 6 ZSky wording;
  publish Track 7 slider rule + Track 2/7 provenance snapshots. Root
  README mapping updated: sumi 230 → 231 files, total 731 → 732.
- **Merge adaptations replaced where the live files supersede them:** the
  merge-time HISTORICAL banners on the playbook and the loop are replaced by
  the live files' own status notes (v10 banner / DEMOTED title), which say
  the same thing more currently. Known discrepancy recorded in
  `video-craft/MERGE-NOTES.md`: the live loop file's status note still names
  traced-master as the default, while the live `SKILL.md` says v10 — the
  merged copy mirrors live as-is; the fix belongs in the live skill.
- **Held back, not published: the 14 official Remotion skills
  (`remotion-*`).** Installed live 2026-11-30 21:43 from
  `remotion-dev/skills` (router `remotion-best-practices` + 13 standalone
  skills, ~270 files, ~1.6 MB). The upstream repo carries no licence file,
  so republication terms are unconfirmed, and placing 14 skills needs a
  call on the 5-skill cap. NOT in the merged tree, NOT in the weekly diff
  map. Recorded in `video-craft/MERGE-NOTES.md` and the root README so a
  future run picks them up once the licence/placement call lands.
- **Held back, still: `beyond-gtaclips`** (awaiting Beyond Tahir's written
  permission; its live `SKILL.md` changed 2026-11-30 15:03 — not synced)
  **and `anthropic-craft` + the sumi "Anthropic craft" section** (no licence
  confirmation; the section was removed on copy again this run).
- **Excluded (unchanged):** sumi bundled-bank `.wav` files (61 files,
  219 MB, generated media), `__pycache__/`, `.write-lock`. No other live
  changes existed: every other diff between the live skills and this tree is
  a merge-time edit (2026-11-14) or a 2026-11-16 sync adaptation — left
  untouched.

## Weekly sync — 2026-12-14 (sixth run under the merged layout)

- **New skill added: `paradox-story` (1 file) → `video-craft/` (Track 7).**
  Created live 2026-12-12 from 8 Facebook AI story-explainer videos: paradox
  hook in the first 3 seconds, context second, objection voiced inside the
  story, payoff shown before explanation, numbers carrying the stakes, small
  payoffs every 10–15 seconds, narration-led with one dialogue line, mascot
  characters (often the object is the character), one shot per sentence,
  bold word captions with a yellow keyword, ending looped into the opening.
  Includes the two user corrections: richer scenes (detailed backgrounds,
  real movement, closer camera — never flat/simple, 2026-12-12) and calm
  storytelling narration pace with pauses, never rushed (2026-12-13).
  Router (`video-craft/SKILL.md`), `video-craft/MERGE-NOTES.md` and root
  README mapping updated: 22 → 23 originals, 732 → 733 files. The full watch
  report lives outside the skill directory and is NOT shipped (noted in the
  root README). Re-scrubbed on copy: "Usama" → "the user", the local watch-
  report path and the first video's TikTok ID removed; no passwords, keys,
  tokens, emails, phone numbers or private account IDs in the synced file.
- **No other live changes since 2026-12-07:** every other diff between the
  live skills and this tree is a merge-time edit (2026-11-14) or a prior sync
  adaptation ("Usama" → "the user", scrubbed Kaggle/Facebook IDs, dedup
  pointers) — left untouched.
- **Held back, still:** `beyond-gtaclips` (awaiting Beyond Tahir's written
  permission), `anthropic-craft` + the sumi "Anthropic craft" section (no
  licence confirmation), and the 14 official Remotion skills (`remotion-*`,
  no upstream licence file; 5-skill-cap placement undecided). NOT in the
  merged tree, NOT in the weekly diff map.
- **Excluded (unchanged):** sumi bundled-bank `.wav` files (61 files,
  219 MB, generated media), `__pycache__/`, `.write-lock`.

## Weekly sync — 2026-12-21 (seventh run under the merged layout)

- **Five new skills added (23 → 28 originals):** `character-creation`
  (1 file) → `video-craft/` Track 8; `social_publishing_queue_readiness`
  (2 files) → `publish/` Track 8; `social_publishing_ai_disclosure`
  (2 files) → `publish/` Track 9; `workspace_storage_cleanup` (2 files) →
  `ai-services/` Track 6; `arabic_urdu_text_rendering` (2 files) →
  `beyond-growth/` Track 3. Routers and root README mapping updated.
- **Synced (live changes since 2026-12-14, incl. the 2026-12-15 installed-
  skills refresh with local lessons preserved):** sumi Beyondsumi 2.0
  (SKILL.md, film-guide + production-flow, tools/*.mjs, install/setup/
  narration/sound references, scripts; Green Valley playbook split into
  playbook + failed-routes + original-film-record), sumi-svg Sumi Vector
  (engine + vendor p5 with licences, lantern example, scene guide),
  paradox-story (final structure: 4 s thumbnail opening, ~20 s distinct
  originals, teaser last, Ep.1 chibi format, AI disclosure, growth rules),
  beyond-seo (10 files), beyond-artist (library split into detail files,
  44 → 92 files), beyond-words (3 files), oh-story v0.13.3 (3 files),
  colibri, sumi-voicebox + sumi-elevenlabs setup/script. Total original
  skill files 733 → 822.
- **Re-scrubbed on copy:** "Usama" → "the user"; Kaggle account name +
  notebook URL removed again; the sumi "Anthropic craft" section removed
  again (held back, no licence confirmation); paradox local paths + TikTok
  video ID removed; no passwords, keys, tokens, emails, phone numbers or
  private account IDs in any synced file (secret scan clean).
- **Held back, still:** `beyond-gtaclips` (awaiting Beyond Tahir's written
  permission), `anthropic-craft` + the sumi section (no licence
  confirmation), and the 14 official Remotion skills (`remotion-*`, no
  upstream licence file; 5-skill-cap placement undecided). NOT in the
  merged tree, NOT in the weekly diff map.
- **Excluded (unchanged):** sumi bundled-bank generated audio (`.wav` and
  now `.flac`), `__pycache__/`, `.write-lock`. No file over ~50 MB.
