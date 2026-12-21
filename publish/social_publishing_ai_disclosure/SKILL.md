# AI Label Diagnosis and Disclosure

## Diagnose before you promise a fix

- Check what the platform actually labelled and what the upload disclosure setting was before you name a cause or a fix.

- Inspect the final file for AI generation metadata before you claim metadata caused the label.

- Treat a label on a file with no AI metadata as platform detection of the imagery itself, which a metadata strip or an editor pass will not remove.

- Tell the user what you checked and what it showed before you promise any change to queued or published videos.

## Disclose instead of evading

- Set the AI disclosure toggle on when uploading an AI-generated video to TikTok.

- Do not strip provenance, re-encode, or pass a TikTok video through an editor to pass AI-generated content as non-AI.

- Leave a platform-applied AI label in place and report it plainly with the live link.

- Wire the disclosure setting into every upload job for the series instead of relying on memory at upload time, and verify the job body after the change.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [TikTok Studio](https://www.tiktok.com/tiktokstudio/) for uploading TikTok videos with the AI disclosure toggle set. Carry the exact approved file and caption into `browser.browse` and verify the disclosure state and the live link after publication.

## Alternatives for better results

- Check the disclosure toggle state on the first upload of a new series and record it in the series state, so later uploads inherit a verified setting.

- When a label appears unexpectedly, compare the labelled post against the last unlabelled one before changing the build, so one platform change is not mistaken for a file problem.
