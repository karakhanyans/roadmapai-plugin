---
name: release-notes
description: Write release notes or a changelog entry from RoadmapAI items completed recently. Use when the user asks what shipped, for release notes, a changelog, a product update or a "what's new" post.
argument-hint: "[since YYYY-MM-DD]"
---

# Write release notes from RoadmapAI

Period: since the date the user gave (default: 30 days ago).

1. Call `get-roadmap-overview` to find the status that means done (usually Completed).
2. Call `list-roadmap-items` with that status, `completed_since` set to the start date and sort `recently_completed`. Page until `has_more` is false.
3. Group the items under **New**, **Improved** and **Fixed** (bugs), most-voted first, one line each in plain user-facing language, linking each item's public URL.
4. Open with a one-sentence summary and the total number of community votes behind what shipped.
5. If the repository has a `CHANGELOG.md` and the user wants the notes there, add them as a new entry at the top in the file's existing format.
