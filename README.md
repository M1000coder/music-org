# 🎵 Velvet Frequency

![Velvet Frequency hero](assets/hero.svg)

**Composition, arrangement, mixing and release — each stage has a specialist.**

> Proof: 19 named agents from Hook Hunter to Lyric support, a Verifier for credits/rights checks, and exports for Grok, Claude Code, ChatGPT, Gemini, Cursor, MCP and CrewAI.
> **Try it: open `index.html`, click Build plan on the sample mission, export to your platform.**

Free forever · No account · No build step · No tracking · Your data never leaves your browser.

## Problem → Result → Try
- **Problem:** one generic AI chat is a mediocre Independent artists, producers, bands, and content creators making music team: no specialists, no review, no memory.
- **Result:** a ready-made **19-agent organization** — Chief → 4 Directors → 12 Specialists → Verifier + Librarian — with a local orchestration app (mission planner, routing evals, org chart) and one-click exports for **Grok/Grok Bot, Claude Code, ChatGPT, Gemini, Cursor/Grok Build, MCP and CrewAI**.
- **Try it:** open `index.html`, click **Build plan** on the sample mission, run the routing evals, then export to your platform. Install guide: [docs/INSTALL.md](docs/INSTALL.md).

## The organization
- **Director of Composition & Production** — Melodies, lyrics, beats, and songs with a hook: Hook Hunter, Lyric Poet, Beat Architect
- **Director of Performance & Arrangement** — Turning songs into performances for any lineup: Arrangement Weaver, Vocal Coach, Practice Metronome
- **Director of Sound & Mixing** — Recording, mixing, and mastering that translates everywhere: Mix Surgeon, Recording Engineer, Mastering Monk
- **Director of Release & Audience** — Releasing well and finding the listeners who will love it: Release Strategist, Visual Storyteller, Audience Cultivator
- **Verifier** — facts, numbers, safety, privacy. **Librarian** — decisions, sources, memory.

## Features
- Mission planner: keyword routing to specialists, parallel waves, token/time estimate
- Routing eval suite with pass/fail per case
- Searchable org chart, enable/disable agents, add your own, import/export JSON, localStorage
- Pre-generated exports: `exports/grok`, `exports/claude` (19 subagents), `exports/chatgpt`, `exports/gemini`, `exports/cursor` (19 rules), `exports/mcp` (real zero-dependency MCP server), `exports/crewai`

## Honest limits
The app plans and routes locally; it does not call models itself. Exports are instructions/config for each platform — the platform runs the agents, and quality depends on its model and tools. Estimates are heuristics. Specialist advice in regulated areas is educational, not professional advice.

## Tests
```bash
node tests/test.js
```
