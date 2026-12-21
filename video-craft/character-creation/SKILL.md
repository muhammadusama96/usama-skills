---
name: character-creation
description: Proper AI character creation and consistency — character bible, continuity sheet (turnaround + expressions + palette), reference-locked scene generation, QA gate. Use before any series/video with recurring characters.
---

# Character Creation (learned 2026-12-17, the user's order)

Never generate recurring-character scenes from text description alone. Sheet first, scenes second.

## Workflow
1. **Character bible**: fixed identity block per character — age, height, face, hair/beard, outfit pieces in fixed order, exact hex colours, distinguishing marks, negative prompts. Stored in CHARACTER-LOCK.md beside sheets.
2. **Canonical reference**: generate candidates, pick ONE master face, stop exploring.
3. **Continuity sheet** (one board per character per outfit): full-body front / three-quarter / side / back aligned on height line + 5 expression close-ups (neutral, sad, angry, surprised, happy) + 5 colour palette swatches, plain white background, no text. Audit visually: same face/outfit every panel; regenerate failures — flawed sheet poisons every video.
4. **Scene generation**: attach sheet as reference image EVERY scene + paste identity block verbatim + fixed style string; change only pose/expression/scene/camera. Seeds repeat a picture, not identity — don't rely on seed alone.
5. **Relative heights locked** across cast; lead character large centre-frame unless story says otherwise.
6. **QA gate**: contact sheet vs character sheets — face, hair, outfit, colours, heights. Any drift = regenerate scene, gate FAIL until fixed.
7. New character or outfit change = new sheet + lock entry BEFORE first use.

## Sources
videotoprompt.org consistent-character guide; getzavod.com consistent AI character; domer.io consistent characters animated shorts; cv.cm consistent AI characters; back2life.app character sheet tutorial; Sirio Berati reference-image-first (5-image sheet).

First use: Hidden Identity cast — the local workspace (old man, waitress, manager, son).
- POSES (the user, Thu 2026-12-17 01:55): every character sheet includes pose set — standing, walking, running, sitting, pointing, surprised/hands-up, sad/head-down, happy/celebrating (adapt per character/animal/mascot), same lock every pose, visually verified.

## Basic model rule (the user, Thu 2026-12-17 03:01, corrected 03:03 — Stickman + Paradox ONLY)
The @dhandha_tales-derived cast in the local workspace (24 characters, faces changed, clothing ditto; items + environments) is the BASIC MODEL / base reference for character and item creation in STICKMAN and PARADOX ONLY. Leave Green Valley, Letters, Buster & Pip (and other series) out of this rule. For Stickman/Paradox new characters or items: check the basic model first, match its proportions, face detail, expressions, poses, item/environment style, then apply series locks (Stickman rig/colours, Paradox mascot).
