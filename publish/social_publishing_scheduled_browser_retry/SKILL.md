# Scheduled Browser Verification Retry

## Check before you retry

- Check the live channel or schedule first to see whether the first attempt already published.

- Retry only when the post is not live and no duplicate would result.

- Confirm the signed-in account or channel in the browser matches the intended account or channel before you upload anything.

- Stop and report the mismatch when the signed-in account is a different channel, and do not switch accounts through a verification step.

- Never enter a verification code, phone number, or password, and never clear a verification check yourself.

## Retry in the main browser

- Retry the upload once in the main in-chat browser instead of retrying again in the scheduled job browser that stopped.

- Carry the exact approved file, caption, title, description, tags, and publication time into the retry, with no change to the approved version.

- Use the browser in the latest chat, and close previous browsers for the same account first.

- Watch the upload through to publication, and read the live post back before you call it done.

## Report what happened

- Report the live link when the retry publishes, and name the destination and the time it went live.

- Report the failure plainly when the main browser also stops on verification, and name the exact step that stopped it.

- Report a missed scheduled slot as missed, and keep the ready file and caption for the next approved attempt.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [YouTube Studio](https://studio.youtube.com/) for uploading and scheduling videos. Carry the exact approved file and metadata into the browser task and verify the live link after publication.

## Alternatives for better results

- If the main browser also asks for verification, stop and tell the user first instead of trying another browser or another account.

- If the signed-in channel is wrong, wait for the user to sign in with the intended channel instead of uploading to the wrong channel.
