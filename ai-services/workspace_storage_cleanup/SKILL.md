# Workspace Storage Cleanup

## Audit before you offer deletion

- Count files and size by category with `muse.exec`, and separate finished work from intermediates, previews and backups inside each category.

- Name what each category actually contains, with its main folders, file count and size, instead of relying on a short label alone.

- Mark every catch-all category such as other, miscellaneous, downloads or research for specification, because its label does not tell the user what would be lost.

- Check queued, scheduled and in-progress work against the candidate paths, and exclude anything a coming job still needs.

- Verify claimed duplicates are the same content before offering to delete one copy, and name the copy that stays.

## Specify before you delete

- Specify the exact contents of a catch-all category before deleting it, even when the user picked it by number from your list.

- Restate the approved scope as folders, file types, file count and size, and get a clear go on that scope when any part of it is vague.

- Treat a numbered pick as approval of the categories the user could see clearly, not as approval of contents hidden inside a catch-all label.

- Delete one approved category at a time and verify its result before starting the next, so a stop message can still save the categories not yet started.

- Pass the exact approved paths and exclusions to any delegated deletion, and forbid it from widening the scope to similar files.

## Handle a wait or stop

- Halt the deleting work at once when the user sends a wait, stop or specify message, and do not start any further category.

- Verify what the deleting work actually did before telling the user anything is held, untouched or already gone.

- Report plainly what was deleted before the stop arrived, what remains, and what was never touched, with sizes for each.

- Ask for a fresh go on the specified contents before resuming a held category, instead of treating the earlier pick as still standing.

## Report the result

- Report freed space, remaining size and free disk space from a fresh count after deletion, not from the audit estimate.

- Confirm the protected and queued files are still present after the cleanup.

- Name anything you could not delete or chose to keep, and why.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer the safest verified win first, such as a confirmed duplicate copy, before proposing deletion of unique originals.

- Archive a category the user is unsure about instead of deleting it, when archive space exists and the user agrees.
