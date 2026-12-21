---
name: paradox-story
description: Paradox Story Reel — the Facebook AI story-explainer formula learned 2026-12-12 from 8 videos the user sent (PixalZoo, Rocket Nine, Lazy.Motion, Dodie Films, lockstate, And Then It Doubled, Green Thumb Feed, Prime Mode). Use when the user asks for a video "in that Facebook story style", a paradox-hook story reel, or a story-explainer Short/Reel/TikTok. Full watch report lives outside the skill directory and is not shipped.
---

# Paradox Story Reel

One hero, one paradox, one minute. Vertical 1080×1920, 55–75 s, narration-led.

## Order of operations (never break this order)
**Paradox first, context second, objection voiced, payoff shown, explanation last, ending looped into the beginning.**

1. **Hook (first 3 s):** a paradoxical act in one sentence. "He set a perfect barrel on fire." "He cut a mountain in half with a hammer." No context, no intro. If the first sentence could be the title, it is the hook. Title/caption repeats the hook as a question or promise.
2. **Context second:** time, place, stakes — only after curiosity is secured. A date/place plaque on screen fakes documentary authority.
3. **One hero, one want, one opposing force.** Even explainers are cast as stories. The rival/mocker voices the viewer's own objection inside the story ("You're ruining it!", laughing neighbour, sliding boss). Vindication then feels earned.
4. **Numbers carry the stakes** in almost every beat (£50 vs £22; 200 vs 6,000; $200 vs $0; altitude counts). A figure in nearly every sentence.
5. **Small payoffs every 10–15 s**, never one big one: a named invention, a reveal, an escalation. Each solution creates the next problem.
6. **Payoff shown before explanation.** Golden whiskey first, chemistry after. Pivot signalled with "You see…" or the direct question ("Wait — how does burning it make it better?"). Teach after satisfying.
7. **Ending reframes the hook and loops:** last line repeats/completes the first so a replay seam is invisible. No CTA in the source formula — BUT the user's standing LIKE/COMMENT/FOLLOW/SUBSCRIBE overlay rule still applies to his videos (four stacked lines, blinking 2.5 s per 10 s).

## Storytelling rules
- Narration does everything. Dialogue rationed to **ONE line** — shouted, whispered, or radio. It is always the most memorable moment; place it at the protest or the reveal.
- Withhold the mechanism/motive; reveal in stages (cat → coin slot → pipe → paw). Ask the central question out loud at the exact moment the viewer would ask it.
- Sensory verbs for static things (walls bow, weep, groan, creep). Concrete processes over abstractions.
- Second person ("so you drive tall poles…") casts the viewer as the hero — use for process/how-to stories.
- Name every invention/fix ("the baby catcher", "the crab guard") — naming beats are payoffs.
- Verify every fact and number before scripting (top-articles-first). Never invent game/history facts. Nothing bad about Saudi Arabia, ever.

## Characters (mascots, not people)
- Round white head, dot eyes, simple line mouth, stick/thin limbs, **one identifying costume item** (tricorn, straw hat, red beanie, green hoodie, plume helmet). Fixed outfit = consistency.
- Emotion through posture, not facial detail. Readable at phone size.
- The object is often the real character (painted cat, barrel, lawn chair, milk jug) — design it to be the most memorable thing on screen.
- Lock the character description in every image/clip prompt; check hands, props, proportions between shots (the AI tells in the source videos).

## Camera and picture
- One shot = one sentence, 2–5 s. Static medium shots, slow push-ins, hard cuts on narration beats.
- Wide shot to compare two things (round vs square, tiny chair vs huge sky). Close-up for the mechanism reveal. Cross-section/diagram shot to explain a process.
- In-scene labels/plaques (date + place, "SOFT GREY MUD") as teaching aids.
- Style options seen: warm painterly 3D diorama; flat 2.5D isometric diorama; soft clay 3D; low-poly flat 3D; flat 2D cartoon thick outlines; stick figure. Pick ONE per video and hold it.
- No black/empty frames mid-video (the user's standing rule). Real movement in every shot — pixel-audit for frozen frames.

## Sound and captions
- Continuous energetic narrator (the user's Chatterbox cloned voice for his channels), Whisper-check every sentence, audit for repeated/trailing words.
- Captions are design: bold white, black outline, few words at a time, lower-centre, **yellow keyword highlight**. Word-timing authority; captions never cover faces/key props.
- Loudness ≈ −14 LUFS, true peak ≤ −1.5 dBTP, AAC stereo 192k.

## Pipeline
Hook-first script 150–220 words (~60 s) → voice → word timings → one still/clip per sentence around the locked character description → assemble beat-by-beat under the voice (Ken Burns / animated stills acceptable; real motion preferred) → captions → overlay → loudnorm → gate.
Gate: story retellable from pictures + narration; hook in first 3 s; numbers verified; character lock every shot; no frozen/black frames; loop seam clean. Smaller gate for smaller jobs; full ten-agent + jury for uploads per standing rules.

## Anti-pattern (the flat control case)
Prime Mode ancient-humans video: listicle, no hero, no rival, no paradox, nothing withheld = least engaging. If the script is a list of facts with a hook glued on, recast it as a person vs a problem or drop it.

## Visual richness standard (the user, Sat 2026-12-12 19:06)
First video (Manjhi mountain) judged "too simple" by the user. Keep it live; every next Paradox video must be RICHER, closer to the source videos:
- Detailed, textured backgrounds — never flat empty colour fields.
- More movement inside every shot (characters act, environment moves: dust, rain, crowd, tools), not static poses with camera drift.
- Closer, more varied camera: close-ups on hands/face/mechanism, wides for scale, cross-sections for explanation.
- Richer colour and light (time of day, shadows, glow) while keeping the mascot lock readable.
- Gate check added: "richness" — if a shot could be described as simple/flat, it fails and gets rebuilt before upload.

## Narration delivery standard (the user, Sun 2026-12-13 04:29)
the user: "Do it like a story telling, it look like you speaking like running, if you check how others tell story and copy that style."
- Narration must sound like STORYTELLING, not fast reading. Never rushed/"running" delivery.
- Copy the source creators' delivery: calm, measured pace (~130–140 wpm), a real pause between sentences, slight pause before numbers and before the payoff line, emphasis on the key word of each sentence, pitch drops at sentence ends.
- Generate voice sentence by sentence with deliberate silence gaps (0.35–0.6 s) between sentences; longer beat (0.7–1.0 s) before the payoff and before the final loop line.
- Gate check added: listen at normal speed — if it feels like running/reading fast, it FAILS; regenerate slower. Captions follow the slower word timings.

## TikTok upload trending rule (the user, Wed 2026-12-16 18:14)
Applies to ALL TikTok videos (Paradox, Stickman, any future TikTok series):
- Add trending hashtags: check TikTok's trending/suggested hashtags in the upload editor, append 3–5 currently trending ones relevant to the video after the caption's own hashtags.
- Add trending music at volume 1.7 (the user, Thu 2026-12-17 06:42; was 3, before that zero): attach a currently trending TikTok sound, set added-music volume to 1.7, original sound/narration at full volume unchanged. If the editor's scale differs, use the nearest equivalent to 1.7 and report the actual value set.

## End teaser rule (the user, Wed 2026-12-16 19:07-19:35, corrected)
At the END of every Paradox video, both segments, in this order:
1. ~20 s ORIGINAL real video/photos of the CURRENT story being told (real footage/photos of that story itself — videos or photos, whichever is best/cleanest; not mascot animation, not the next story).
2. ~10 s mascot teaser of the NEXT video AFTER it — mascot teaser is the last 10 s.
Gate check: original segment clearly shows the current story's real material (~20 s), mascot teaser present last (~10 s), no watermarks.

## Clickbait thumbnail rule (the user, Wed 2026-12-16 19:44)
Every Paradox video onwards: cover/thumbnail is a clickbait thumbnail created from the original photos/collection of that story (real photos), bold hook text 3-5 words, shocking/real face or moment, readable at small size. Use it as TikTok custom cover.
- Thumbnail at start (the user, Wed 2026-12-16 19:55): the clickbait thumbnail is also attached at the START of every Paradox video for 4 s, then story begins.
- Original-segment music (the user, Wed 2026-12-16 19:58): the 20 s original segment carries music matching the video's essence/mood, generated/royalty-free only, faded in/out.

### Thumbnail opening + original-segment music (the user, Wed 2026-12-16 19:55-19:58)
- Attach the clickbait thumbnail at the START of every Paradox video for 4 s (same cover.jpg, overlay blink, brief music sting/pad, narration starts after).
- Music under the 20 s original segment, matching story essence/mood, generated/royalty-free instrumental only, tasteful level, fade in/out, overall ~-14 LUFS.
Full structure: 4s thumbnail → story → 20s original current-story videos/photos + mood music → 10s mascot next-video teaser last.
- STRICT original segment (the user, Wed 2026-12-16 20:58): the 20 s original segment must show MULTIPLE distinct original videos/photos of the story changing every ~3-4 s — never one picture held/repeated for the segment. Gate check: count distinct original shots in the 20 s, minimum 5.
- STRICT original segment final wording (the user, Wed 2026-12-16 21:00-21:01): 20 s original = original video clip(s) and/or at least 5-6 different real photos of the story, both preferred, changing every ~3-4 s. One pic held = gate FAIL, recreate.
- Original segment priority (the user, Wed 2026-12-16 21:59): if original video footage of the story exists, prioritise it FIRST for the 20 s, then images. Images (5-6 different) only when no usable original video, or to fill remaining seconds.

## Character sheet lock (the user, 2026-12-17 — mandatory)
Proper character creation for every series (method: the local workspace).
Paradox mascot sheets live in the local workspace `mascot-base-sheet.webp`
(turnaround front/side/back + 5 expressions + 8 poses: standing, walking, running, sitting, pointing,
surprised/hands-up, sad/head-down, happy/celebrating + palette), `mascot-costume-variants-sheet.webp`
(12 story costumes), `CHARACTER-LOCK.md` (identity block verbatim, costume table, palette hex, negatives).
- MANDATORY: attach the mascot sheet as reference image EVERY scene + paste the CHARACTER-LOCK identity
  block verbatim; change only pose/expression/scene/camera. Never generate mascot scenes from text alone.
- Any drift (head size, dot eyes, line mouth, limbs, costume item/colours) = regenerate the scene, gate FAIL until fixed.
- New story costume = new costume sheet + CHARACTER-LOCK entry BEFORE first scene, never mid-build.


## Basic model reference (the user, Thu 2026-12-17 03:01)
Basic model for all character/item creation: the local workspace (24 characters faces-changed/clothing-ditto, items, environments; `ASSET-CATALOGUE.md`). Check it first for any new character/item in this series, match its proportions/face detail/expressions/poses/item style, then apply this series' own locks (style, colours, character sheets). New character/item must be created with this basic model in mind.

## TikTok AI disclosure ON (the user, Fri 2026-12-18 19:27)
TikTok auto-labelled Hidden Identity Ep.2 "Contains AI-generated media" despite AI label OFF at upload (visual auto-detection; final MP4 had no AI metadata). the user: "As your wish" — set AI disclosure/label ON at upload for Paradox + Hidden Identity onwards. Accurate for these AI-generated videos; do not strip provenance/metadata to evade the label.

## Ep.1 character format from now on (the user, Fri 2026-12-18 23:33)
Shackleton test approved "Good use this from now on": Paradox characters = Hidden Identity Ep.1 format — basic-model cute 3D chibi clay-render, huge round head, big glossy eyes, pink cheeks, detailed faces/clothing, rich detailed backgrounds (reference the local workspace the local workspace). Supersedes flat mascot/dot-eye style for story scenes + teaser. Character lock per story (same face/outfit every scene), sheet/reference attached, drift = regenerate. Structure/captions/overlay/originals/teaser rules unchanged.
Flat-vector recreation cancelled Sat 2026-12-19 21:10 ("Don't change") — Paradox stays Ep.1 chibi; Shackleton/Callahan chibi finals kept.

## Free TikTok growth rules (research Sat 2026-12-19, the user's order)
- Search-first caption: first line = searchable phrase a viewer would type, e.g. "True survival story: Ernest Shackleton survived 800 miles in an open boat" + series tag "Impossible Survivors" + episode/story number. Name + topic spoken in first 3s, on cover, and in caption (TikTok Search reads caption/on-screen text/voiceover; relevance beats follower count).
- Hashtags: 3-5 own relevant only (story/survival/history + name), plus trending rule at upload; add 2 Arabic search tags for Saudi reach (#قصة_حقيقية #قصص) — narration stays English. No hashtag walls, no irrelevant trending tags.
- First comment = easy either/or question ("Could you survive 1 night in that boat — yes or no?"), never generic. Reply to every genuine comment; good questions get a video reply / next-topic vote.
- Retention gate: hook result first, payoff teased, small payoff every 10-15s, ending loops to opening (rewatch). Watch-time/completion is the main ranking signal; likes weakest.
- Series promise everywhere: same cover style, series name + number in caption, teaser names next story + slot time ("Tomorrow 7 PM: ...") so follow = catching next part.
- No bots, bought followers, follow-for-follow, or fake engagement — TikTok removes fake followers and they never watch, hurting completion.

## Schedule test — evening slots (the user, Sun 2026-12-20 02:49 AST)
- Former 04:02 morning slot moved to 21:30 as a 2-week test from 2026-12-20, review/end 2027-01-03 (2026-12-20 + 14 days). Former 04:02 slot retired during the test — no Paradox upload at 04:02.
- Paradox now runs two evening slots daily Asia/Riyadh: 19:02 evening slot 1 (job paradox-story-night, upload window 7–8 PM) + 21:30 evening-2 slot 2 (job paradox-story-morning, id kept, publish 21:30–22:15). Build-ahead stays 08:35, building tomorrow 19:02 + 21:30, queue verified for tonight both slots + tomorrow both slots, oldest READY first.
- Teaser/end line names next story + its correct slot time (19:02 evening or 21:30 evening-2; 19:02 video teases tonight 21:30, 21:30 video teases tomorrow 19:02).
- All other rules unchanged: trending hashtags + trending music volume 1.7, free growth, hold guard, final structure/originals guards, AI label ON, slider CAPTCHA max 3, verification stop, never parallel uploads / never block other jobs. Hidden Identity and other schedules unaffected.

## YouTube Shorts cross-post — OLD channel only (the user, Sun 2026-12-20 02:50 AST)
Paradox cross-posts to YouTube Shorts on OLD/backup @animevalleystories ONLY, never main @animevalleystory; sole exception to old-channel no-uploads, Paradox only. After TikTok live; switch via youtube.com, verify handle exactly @animevalleystories, verification/phone/password = stop/report, never fall back to main. SEO title "True survival story: <name> <result> #Shorts", description with TikTok link, Public, not for kids, English, AI disclosure YES, first comment with TikTok link, record Shorts URL in QUEUE.md. Wired into both upload jobs (19:02 Shorts after Green Valley 19:30 browser upload; 21:30 after TikTok). Backfill Frane+Vesna spec: the local workspace
