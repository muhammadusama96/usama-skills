# publish — merge notes (2026-11-14)

Merged from: facebook-instagram (3) + social_publishing_instagram_cover (2) +
viral-daily (1) + beyond-words (116) + oh-story (3) = **125 files**, all
preserved whole under their original names.

## What was deduplicated

- **viral-daily "What the winners taught us"** is a condensation of
  ai-creators-lessons. Replaced in the merged copy with a pointer to
  video-craft's creator-lessons section (Track 4). The summary lines are kept
  in the pointer so the runbook still reads standalone.
- **viral-daily's FilmCraft Part 7 process section** repeats sumi's Part 7
  process. Replaced in the merged copy with a pointer to video-craft Track 1;
  only the Viral Daily-specific adaptations (parallel split, −14 LUFS, crf 23,
  ffmpeg allowed for plain joins, light check as its gate) stay in the runbook.
- **facebook-instagram's FACEBOOK_GRAPH_API_SETUP.md** largely duplicates its
  SKILL.md install/token/code steps. Both files kept whole; a one-line pointer
  was added at the top of the setup guide saying the SKILL.md is canonical.

## Conflict decisions

| Conflict | Decision |
| --- | --- |
| Approval: facebook-instagram approval-mandatory vs viral-daily post-straight-away | Scoped by route. Approval governs the Graph API route; Viral Daily keeps post-straight-away for @usamabkr85 ONLY, browser-only. |
| Shot length (cross-skill): viral-daily 3–4 s vs herk/ai-creators 1.1–1.4 s | Scoped by format; see video-craft. Open question recorded: Nate 1.1–1.4 s tightening for Viral Daily is unanswered. |
| Geolyth deadline text stale ("by Sun 2026-11-15 ~07:00", "deep study in progress") | Updated to completed status: Roundup #1 live Sat 2026-11-14 ~08:19, full-channel watch of all 14 videos done; daily 07:00 job continues. §9 learnings folded in (longest/densest win; dates disagree, numbers drift, segments reposted — NOT copied; our edge is subtitles + date/number discipline). Pattern file lives outside the repo. |

## Fixes applied in the merged copy

- facebook-instagram SKILL.md: fixed the broken link `../FACEBOOK_GRAPH_API_SETUP.md`
  → `FACEBOOK_GRAPH_API_SETUP.md` (2 occurrences; the file is in the SAME directory).
- Noted (not silently fixed): Graph API v18.0 is stale; the "Page Token never
  expires" claim is unqualified; SCOPE-NOTE account claims (2026-11-08) need
  re-verification.

## Gaps recorded honestly (not papered over)

- **beyond-words has NO in-skill attribution to Beyond Tahir.** None invented.
  Carried verbatim: repo-root README credit + `LICENSE.txt` (MIT, "Copyright
  (c) 2026 Beyondwords contributors") + `modules/beyondwords/CREDITS.md`.
- **oh-story is not runnable as staged.** Its mandatory pre-read table demands
  ~20 reference files absent from staging (they live in
  `~/workspace/oh-story-claudecode`, outside the repo). The 5 writing
  principles are the usable part; the merged SKILL.md says so plainly.
- **social_publishing_instagram_cover amends a base skill (`social_publishing`)
  that is not in this repo.** Its `skill.yaml` provenance is preserved verbatim.

## Weekly sync — 2026-11-16

- **New original added: `viral-prediction` (2 files) → Track 6.** Free-only
  virality scorers; placed in `publish/` as a pre-publish check. The local
  scorer code is NOT shipped (lives outside the skill directory at
  `~/workspace/viral-prediction/scorer/`); the skill's external free tools are
  the portable part. Router (`SKILL.md`) and root README mapping updated;
  publish total 125 → 127 files.
- **viral-daily synced:** renamed @usamabkr85 → @viraldaily.official
  (renamed by the user 2026-11-15; old name no longer exists). New standing
  rules added: same roundup voice in ALL videos, narration direction (one real
  listener, FaceTime energy), hook-archetype rotation, reel-structure section,
  AI-content-label section, Edits-app final-pass rule. Router Track 3 updated
  to the new username.
- **Merge dedup kept:** the "What the winners taught us" and FilmCraft Part 7
  sections stay pointers to video-craft — the live file's re-expanded versions
  were NOT copied back; only the genuinely new sections were added.

## Weekly sync — 2026-11-30

- **New skill added: `social_publishing_scheduled_browser_retry` (2 files)
  → Track 7.** Learned skill created live 2026-11-27 (amends
  `social_publishing`): retry a scheduled browser upload stopped on "Verify
  it is you" once, in the main in-chat browser, after a live-post check and
  a signed-in account check — never solving a verification check, never
  uploading to a wrong channel. Copied whole (`SKILL.md`, `skill.yaml`); the
  editor lock file (`.write-lock`) is never synced. Router updated:
  front-matter description, intro line, job table, new Track 7 section,
  "What came from where" table (127 → 129 files). The skill is a managed
  learned skill inside its 30-day measurement window (to 2026-12-27); its
  `skill.yaml` keeps its internal evidence handles and run ID, as the merged
  copy already does for `social_publishing_instagram_cover`.
- **viral-daily synced (live additions 2026-11-17/18):** ASSEMBLY RULE (never
  mix video filters and audio loudnorm in one filter_complex — encode
  video-only first, then loudnorm separately; always run the audio
  packet-gap check), GTA focus — TWO NEWS IN ONE VIDEO (every regular reel
  gathers one GTA 6 story + one other viral story), More original content
  (after Instagram's unoriginal-content flag — clearly transformed original
  content only), Reel structure rewritten (OPEN ON REAL FOOTAGE — first
  visual is a real video clip, never the banner or an AI image; banner is
  the cover frame only), Replying to comments + CROSS-REPLIES (reply to every
  new comment; one genuine comment per new brand reel from this account).
  Run steps renumbered so the ASSEMBLY RULE is step 3 and REA-FIRST is step
  4 (the live file numbers both "3."). Router Track 3 updated.
- **`social_publishing_instagram_cover` synced:** `skill.yaml` review
  metadata renewed 2026-11-24 (reviewed_revision, evidence handles,
  rationale, review_after 2026-12-24, run ID). Copied whole. Router Track 2
  provenance snapshot updated to the new values.
- **Merge dedup kept:** the "What the winners taught us" and FilmCraft Part 7
  sections stay pointers to video-craft, and the Geolyth pattern stays the
  condensed merged version — the live file's re-expanded versions were NOT
  copied back; only the genuinely new sections were added. The Facebook Page
  ID in `facebook-instagram/SCOPE-NOTE.md` stays scrubbed
  (`00000000000000000` in the merged copy).

## Weekly sync — 2026-12-07

- **`social_publishing_scheduled_browser_retry` synced:** TikTok slider
  CAPTCHA rule added to `SKILL.md` (the only verification exception —
  look at the picture first, one slow smooth continuous drag, watch the
  piece not the track, max 3 attempts on the same upload, then stop and
  tell the user; any other verification stop → stop, tell the user first,
  hand the browser over, resume the same upload after the user solves it
  without a duplicate) plus the TikTok Studio link. `skill.yaml` review
  metadata renewed 2026-12-03 (reviewed_revision, review_after
  2027-01-02, run ID). No secrets in either file. Router Track 7 updated:
  intro, verification bullet, new slider bullet, provenance snapshot.
- **`social_publishing_instagram_cover` synced:** `skill.yaml` review
  metadata renewed 2026-12-03 (reviewed_revision
  402987ca7d0be1b2dda784307ed8840883236c6039ed1eef283fa2cb9b404cb7,
  review_after 2027-01-02, run ID). `SKILL.md` unchanged. Router Track 2
  provenance snapshot updated to the new values.
- **Excluded (unchanged):** `__pycache__/`, `.write-lock`. No other live
  changes existed: every other diff is a merge-time edit (2026-11-14) or a
  2026-11-16 sync adaptation — left untouched.

## Weekly sync 2026-12-21

2026-12-21 sync: beyond-words and oh-story updates synced; social_publishing_queue_readiness (Track 8) and social_publishing_ai_disclosure (Track 9) added.
