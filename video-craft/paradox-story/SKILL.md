---
name: paradox-story
description: Paradox Story Reel — the Facebook AI story-explainer formula learned 2026-12-12 from 8 source videos (PixalZoo, Rocket Nine, Lazy.Motion, Dodie Films, lockstate, And Then It Doubled, Green Thumb Feed, Prime Mode). Use when the user asks for a video "in that Facebook story style", a paradox-hook story reel, or a story-explainer Short/Reel/TikTok.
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
- Verify every fact and number before scripting (top-articles-first). Never invent game/history facts. Never say anything bad about Saudi Arabia in any video, caption, description, or comment.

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
- Continuous energetic narrator (the user's Chatterbox cloned voice for their channels), Whisper-check every sentence, audit for repeated/trailing words.
- Captions are design: bold white, black outline, few words at a time, lower-centre, **yellow keyword highlight**. Word-timing authority; captions never cover faces/key props.
- Loudness ≈ −14 LUFS, true peak ≤ −1.5 dBTP, AAC stereo 192k.

## Pipeline
Hook-first script 150–220 words (~60 s) → voice → word timings → one still/clip per sentence around the locked character description → assemble beat-by-beat under the voice (Ken Burns / animated stills acceptable; real motion preferred) → captions → overlay → loudnorm → gate.
Gate: story retellable from pictures + narration; hook in first 3 s; numbers verified; character lock every shot; no frozen/black frames; loop seam clean. Smaller gate for smaller jobs; full ten-agent + jury for uploads per standing rules.

## Anti-pattern (the flat control case)
Prime Mode ancient-humans video: listicle, no hero, no rival, no paradox, nothing withheld = least engaging. If the script is a list of facts with a hook glued on, recast it as a person vs a problem or drop it.

## Visual richness standard (user correction, Sat 2026-12-12)
First video (Manjhi mountain) judged "too simple" by the user. Keep it live; every next Paradox video must be RICHER, closer to the source videos:
- Detailed, textured backgrounds — never flat empty colour fields.
- More movement inside every shot (characters act, environment moves: dust, rain, crowd, tools), not static poses with camera drift.
- Closer, more varied camera: close-ups on hands/face/mechanism, wides for scale, cross-sections for explanation.
- Richer colour and light (time of day, shadows, glow) while keeping the mascot lock readable.
- Gate check added: "richness" — if a shot could be described as simple/flat, it fails and gets rebuilt before upload.

## Narration delivery standard (user correction, Sun 2026-12-13)
The user: "Do it like a story telling, it look like you speaking like running, if you check how others tell story and copy that style."
- Narration must sound like STORYTELLING, not fast reading. Never rushed/"running" delivery.
- Copy the source creators' delivery: calm, measured pace (~130–140 wpm), a real pause between sentences, slight pause before numbers and before the payoff line, emphasis on the key word of each sentence, pitch drops at sentence ends.
- Generate voice sentence by sentence with deliberate silence gaps (0.35–0.6 s) between sentences; longer beat (0.7–1.0 s) before the payoff and before the final loop line.
- Gate check added: listen at normal speed — if it feels like running/reading fast, it FAILS; regenerate slower. Captions follow the slower word timings.
