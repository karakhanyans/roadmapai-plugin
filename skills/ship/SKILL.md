---
name: ship
description: Mark the roadmap item for the work just finished in this repository as shipped in RoadmapAI, with a note linking the pull request or commit. Use when the user says a feature or fix is done, merged, released or shipped, or asks to update the roadmap after their changes.
argument-hint: "[item title or id]"
---

# Mark work as shipped in RoadmapAI

Item: $ARGUMENTS. If it is empty, work out what shipped from the current branch: run `git log --oneline -20` and look at the branch name and recent commit messages, and the pull request if `gh` is available.

1. Call `get-roadmap-overview` for the statuses, then search `list-roadmap-items` with the key words of the change. Show the best matches with their status and vote count, and ask the user to confirm which item this is. If none matches, offer to create one with `create-roadmap-items`.
2. Add an internal note with `add-internal-note`: what changed in one or two sentences, plus the pull request or commit link. Internal notes are visible only to the team.
3. Before moving the item to Completed with `update-roadmap-item`, tell the user that this may notify everyone who asked for it (on Discord, Slack or email, per the project's settings), and wait for their yes.
4. Confirm with the item's public link and how many people were waiting for it.
