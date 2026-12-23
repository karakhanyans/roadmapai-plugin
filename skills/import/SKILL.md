---
name: import
description: Import a changelog, release notes, meeting notes, a CSV or a list of feature suggestions into RoadmapAI as roadmap items. Use when the user pastes or points to text or a file and wants it on their roadmap or in the review queue.
argument-hint: "[file or text]"
---

# Import into RoadmapAI

Source: whatever the user gave with the request. If it names a file, read the file (for example `CHANGELOG.md`). If it is empty, ask the user to paste the text or name a file.

1. Call `get-roadmap-overview` for the project's statuses and categories.
2. Split the source into distinct items and merge lines that describe the same thing. Skip housekeeping such as version bumps and dependency updates.
3. For each item write a short title (3-8 words, starting with a verb such as Add, Support, Improve or Fix) and a 1-3 sentence description of what changes for users.
4. Choose where each item goes:
   - Shipped work (a changelog): destination `roadmap`, the project's "done" status (usually Completed). Fixes are type `bug`, the rest `feature`.
   - Committed or in-progress work: destination `roadmap` with a fitting status.
   - Unverified ideas from users: destination `review_queue`, keeping the original wording in `original_text` and the person's name in `author` when known.
5. Use an existing category when one clearly fits. Create one with `create-category` only when several items need it.
6. Show the user the list you are about to create and get a yes, then send everything in one `create-roadmap-items` call. It skips titles that already exist.
7. Summarise what was created and what was skipped.
