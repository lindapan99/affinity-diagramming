# Affinity Diagramming Skill

A Claude Code custom skill that transforms qualitative research data (interview transcripts, usability test notes, survey open-ends) into structured, interactive affinity diagrams using the bottom-up KJ Method.

## What It Does

Given interview scripts or transcripts, this skill walks through a structured 5-phase process:

1. **Extract** — Pulls discrete data points (quotes, behaviors, needs, frustrations) from transcripts
2. **Code** — Transforms each data point into a concise, self-contained atomic note
3. **Cluster** — Groups notes bottom-up by shared meaning (not keywords)
4. **Label** — Builds a 3-level hierarchy: Themes > Sub-Themes > Data Points
5. **Output** — Generates an interactive HTML affinity board (default), with optional CSV export for Miro

## Output Formats

- **Interactive HTML** (default) — A Miro-style board with colored theme frames, sticky notes, participant color-coding, hover-to-reveal quotes, filtering, and a stats bar
- **CSV for Miro** (optional) — A structured CSV that can be imported directly into Miro
- **React artifact** (optional) — A `.jsx` component rendering a visual board preview

## Trigger Phrases

The skill activates when you mention things like:
- "affinity diagram" / "affinity map"
- "thematic analysis" / "coding interview data"
- "grouping insights" / "synthesizing interviews"
- Uploading transcripts and asking to find patterns, themes, or insights

## Installation

To use this as a Claude Code custom skill, copy `Affinity_Diagram.md` into your project's `.claude/skills/` directory or your user-level skills folder:

```bash
# Project-level
mkdir -p .claude/skills
cp Affinity_Diagram.md .claude/skills/

# Or user-level
mkdir -p ~/.claude/skills
cp Affinity_Diagram.md ~/.claude/skills/
```

## Usage

1. Start a Claude Code session
2. Provide interview transcripts (`.docx`, `.txt`, or `.pdf`)
3. Ask Claude to create an affinity diagram
4. Receive an interactive HTML affinity board with your synthesized findings

## License

MIT
