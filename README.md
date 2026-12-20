# RoadmapAI plugin for Claude, Grok and Cursor

Connects Claude, Grok Bot, Grok Build and Cursor to your [RoadmapAI](https://theroadmapai.com) roadmap through the RoadmapAI MCP server and adds skills for the everyday roadmap work.

## Install

- **claude.ai, Claude Desktop and Cowork:** add RoadmapAI from the plugin directory, then sign in to RoadmapAI when Claude asks.
- **Claude Code:**

  ```
  /plugin marketplace add karakhanyans/roadmapai-plugin
  /plugin install roadmapai@roadmapai
  ```

  Then run `/mcp`, pick **roadmapai** and sign in to RoadmapAI in the browser window that opens.
- **Grok Bot, Grok Build and Cursor:** install RoadmapAI from the plugin marketplace, then sign in to RoadmapAI when asked. The plugin manifest for these lives in `.cursor-plugin/`.
- **grok.com (any MCP client):** add a custom connector with the URL `https://theroadmapai.com/mcp` and sign in to RoadmapAI when asked.

You need a RoadmapAI account (the free trial works).

## Skills

| Skill | What it does |
| --- | --- |
| `/roadmapai:triage` | Walks through detected requests from Discord, Slack, email and other channels one at a time: approve, reject or merge as a duplicate |
| `/roadmapai:import` | Turns a changelog, notes, a CSV or a list of suggestions into roadmap items or review-queue entries |
| `/roadmapai:next` | Ranks what to build next by votes and status and plans it against the current codebase |
| `/roadmapai:ship` | Finds the roadmap item for the work just finished, adds a note with the PR link and moves it to Completed |
| `/roadmapai:release-notes` | Writes release notes from recently completed items |

Claude also picks these up on its own when you ask things like "what should I build next?" or "this is merged, update the roadmap".

## Tools

The MCP server at `https://theroadmapai.com/mcp` lets Claude list projects, read and search roadmap items, create and update items, categories and statuses, review detected requests, add internal notes and check plan usage. Anything that may notify the people who asked for an item is confirmed with you first.

## Data and privacy

The plugin runs no local code. Its only network connection is the RoadmapAI MCP server at `https://theroadmapai.com/mcp`, which you authorize with OAuth on a RoadmapAI consent screen. Claude sends that server the tool calls you make (for example a search term, or a new item's title and description) and receives roadmap data from your own projects. You can disconnect at any time from the MCP Server page in your RoadmapAI dashboard. See the [privacy policy](https://theroadmapai.com/privacy) and [terms](https://theroadmapai.com/terms).

## Support

Email support@theroadmapai.com or visit https://theroadmapai.com.
