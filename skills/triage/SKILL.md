---
name: triage
description: Review RoadmapAI's queue of detected feature requests and bug reports one at a time and approve, reject or merge each with the user. Use when the user asks to triage, review or go through pending requests, feedback or the review queue.
argument-hint: "[project]"
---

# Triage the RoadmapAI review queue

Detected requests are suggestions RoadmapAI's AI pulled from Discord, Slack, email, Intercom and other channels. They are unverified until a person approves them.

Project: the one the user named with the request (if none, use the only project, or ask which one when `list-projects` returns several).

1. Call `get-roadmap-overview` for the project's statuses and categories, then `list-detected-requests` for pending requests, oldest first.
2. Take one request at a time. Show the original message, the author, the source channel, the AI's suggested title and type, and its confidence.
3. Search `list-roadmap-items` on the key words. If an existing item covers it, say which one.
4. Recommend one action and wait for the user's answer before acting:
   - **Approve** with a suggested title (3-8 words, starting with a verb), type, category and status → `approve-detected-request`
   - **Reject** with a short reason → `reject-detected-request`
   - **Duplicate** of the matching item, which adds the author's vote to it → `mark-detected-request-duplicate`
5. Before the user confirms, mention that the action may reply to the author in their channel, depending on the project's integration settings.
6. Only decide without asking if the user explicitly told you to.
7. Continue until the queue is empty or the user stops, then summarise what was approved, rejected and merged.
