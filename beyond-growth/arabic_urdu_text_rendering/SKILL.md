# Arabic and Urdu Text Rendering

## Fix the source text first

- Write the exact Arabic and Urdu strings down before rendering, taken from a checked source, and keep them unchanged through every rebuild.

- Check each diacritic in the source string itself, including which marks sit above a letter and which sit below it, and match the transliteration to that pronunciation.

- Verify a quoted reference against its source before putting it on the piece, and note any grading or wording uncertainty beside the delivery rather than hiding it.

- Keep hashtags as single tokens with no space inside them, and check Arabic hashtags in the final caption string, not only on screen.

## Render with real shaping

- Render the text with a layout engine that does proper right to left shaping and bidirectional ordering, instead of reversing strings by hand or drawing letters one by one.

- Use a font that fully supports the script in use, with Nastaliq support for Urdu and full diacritic support for vocalised Arabic, and confirm the chosen font file actually contains those glyphs.

- Give vocalised and Nastaliq lines generous line height and padding, so marks above and below letters and tall joined forms never overlap the line beside them.

- Draw the text programmatically over the artwork instead of asking an image model to spell it, because generated lettering breaks joins and invents marks.

- Pass the exact source strings and the zoom check below to any delegated rendering, and require the crops back as evidence.

## Verify at zoom before delivery

- Crop each Arabic and Urdu line from the finished file at high magnification and read the crops with `muse.read`, instead of judging the full poster at delivery size.

- Read every word in the crop against the source string, checking letter joining, word order, and each diacritic on its correct side of its letter, such as a shadda above with its kasra clearly below.

- Check that no words overlap, no joined form is broken, and no mark is crowded into the line above or below.

- Rebuild and re-crop when any glyph is wrong or ambiguous, and recheck the whole line after a fix, not only the corrected word.

- Claim letter by letter verification only when those zoomed crops were actually read in this run, and say plainly what was checked when they were not.

## Handle a correction

- Accept the user's reading of a glyph at once and fix that exact mark or join, instead of defending the render.

- Recheck every other vocalised word for the same placement error before resending, because one displaced mark usually means the layout, not the word, is at fault.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Render one line as a test strip and zoom it before building the full piece when a new font or layout engine is in use.

- Keep a plain text copy of the verified strings beside the finished file, so a later rebuild starts from the checked source instead of retyping it.
