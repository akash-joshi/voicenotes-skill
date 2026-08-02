# voicenotes-skill

> **This repo has moved.** The Voicenotes skill now lives in [`akash-joshi/agent-skills`](https://github.com/akash-joshi/agent-skills/tree/main/skills/voicenotes-skill) alongside the rest of my AI agent skills. This repo is archived - all future updates happen there.

A skill that connects AI agents to the [Voicenotes](https://voicenotes.com) API - search semantically, retrieve transcripts, filter by tags or date range, and create text notes through natural conversation.

Works with any AI agent that can read markdown and execute curl commands (Claude Code, OpenClaw, custom agents, etc.).

## Install

```bash
npx skills add akash-joshi/agent-skills --skill voicenotes-skill
```

Or manually copy [`SKILL.md`](https://github.com/akash-joshi/agent-skills/blob/main/skills/voicenotes-skill/SKILL.md) into your agent's skills directory.

## Setup

1. Create an integration at https://voicenotes.com/app?open-claw=true#settings
2. Copy the API key
3. Set the `VOICENOTES_API_KEY` environment variable:

```bash
export VOICENOTES_API_KEY="your_key_here"
```

## What it can do

- Semantic search across your notes
- Retrieve full transcripts for any note
- Filter notes by tags and/or date range
- Create new text notes

See [SKILL.md in agent-skills](https://github.com/akash-joshi/agent-skills/blob/main/skills/voicenotes-skill/SKILL.md) for full API details and response formats.
