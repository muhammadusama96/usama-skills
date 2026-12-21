# Scheduled Queue Readiness

## Reconcile before you build

- Read the queue file and the coming scheduled slots first, before building anything new.

- List the finished files on disk beside the queue entries and match them one to one.

- Treat a built file with no ready queue entry as unfinished work, not as done.

- Mark a built and gate-passed file ready in the queue with its slot, caption, cover and file checksum, then build only what the coming slots still lack.

## Close the run on a verified queue

- Re-read the queue file after every change instead of trusting the edit you just made.

- Recompute each ready file checksum and compare it with the queue entry, and fix any mismatch before the slot.

- Count the ready entries against the coming slots and confirm every slot has exactly one ready entry.

- Respect hold, awaiting-approval and teaser-pending entries by stopping and reporting instead of uploading or skipping past them.

- Report a short queue at once with the missing slot and the reason, and never end a build-ahead run quietly with fewer ready entries than slots.

## Report what happened

- Report the ready count, the slot each ready entry fills, and any slot still uncovered.

- Report a missed slot as missed with its cause, and queue the makeup entry before reporting the repair done.

- Carry every caveat from a build report into the delivery message, such as a substituted or degraded scene, instead of sending previews as if the build were clean.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Build further ahead than the next slot when a series allows it, so one failed build cannot empty a slot.

- Keep one queue file per series as the single source the upload job reads, instead of scattering readiness across job bodies and chat reports.
