# Ideas

This workspace is a place to collect thoughts, notes, and concepts in Markdown.

## Index

| Idea | Status | What it is |
|------|--------|------------|
| [Fitbit Bridge](ideas/fitbit-bridge.md) | building | Fitbit data read by Claude through a self-hosted, read-only MCP connector on Cloudflare's free plan, so Claude (not Google's coach) plans the day each morning from sleep, recovery and the calendar. |
| [Hive Mind](ideas/hive-mind.md) | built: [hive](https://github.com/achyuta0001/hive) | Knowledge compiler: git, Notion and Confluence docs compiled into a linted markdown wiki that agents query instead of raw sources. Near-$0 local stack. |
| [Intel](ideas/intel.md) | built: [tripwyre](https://github.com/achyuta0001/tripwyre) | Project intelligence CLI: dependencies, config drift and logs in one prioritized report. Offline by default, optional LLM synthesis. |
| [Pocket Agent](ideas/pocket-agent.md) | designed | CLI agent that lives on the SanDisk SSD with its own models, memory and vault. Works offline, escalates to Claude online, uses the Windows box as an optional remote node. |
| [Recall](ideas/recall.md) | designed | Local search over Claude Code transcripts, Claude memory, the Obsidian vault and git commits. Keeps its own archive, so nothing is lost when Claude Code deletes old sessions. |
| [Syska Bulb CLI](ideas/syska-bulb-cli.md) | paused | Get a Tuya WiFi bulb under command-line control. Diagnosed 2026-08-29; fix route not picked. |

**Status:** seed (rough thought) · designed (architecture and build order written, no code) ·
building · built (code lives in its own repo; the note is the original design) · paused ·
dropped

## Lists

- [System / infra design ideas](ideas/system-design-ideas.md) — fintech and infra project ideas
  for interview and portfolio conversations, each tagged Buildable or Talking-point.
- [Backlog](ideas/backlog.md) — brainstormed ideas not yet written up as notes.

## Using this space

Use it to capture:
- ideas for projects or products
- personal notes and reflections
- experiments, sketches, and future plans
- anything worth saving before it fades away

A few simple habits can make this space more useful:
- keep each note focused on one topic
- use clear headings and short sections
- update entries as ideas evolve
- add a new file under `ideas/` whenever a new thought starts to grow: start from
  [`ideas/_template.md`](ideas/_template.md) and add a row to the index above
