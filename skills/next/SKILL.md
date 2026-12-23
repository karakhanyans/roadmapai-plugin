---
name: next
description: Pick what to build next from the RoadmapAI roadmap, ranked by votes and status, and plan it against this codebase. Use when the user asks what to work on next, which requests are most wanted, or to start on a roadmap item.
argument-hint: "[item title or id]"
---

# Pick the next roadmap item to build

Item: whatever the user named with the request. If they named none, help them choose.

1. Call `get-roadmap-overview`, then `list-roadmap-items` for the Planned and Under Review statuses, sorted by votes.
2. Show the top five with type, votes, status and a one-line summary, and recommend one: weigh votes, bugs before features, and how much of this codebase it touches.
3. Once the user picks an item, call `get-roadmap-item` for its full description, the original requests and the internal notes.
4. Explore this repository for the code the item touches and write a short implementation plan: files to change, approach, risks and tests.
5. Offer to move the item to In Progress with `update-roadmap-item`. Do it only after the user agrees.
6. When the work is done, suggest running the `ship` skill.
