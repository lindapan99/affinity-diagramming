---
name: affinity-diagramming
description: "Use this skill whenever the user wants to create an affinity diagram from qualitative research data such as interview transcripts, user interview scripts, usability test notes, survey open-ends, or any unstructured user research data. Triggers include: any mention of 'affinity diagram', 'affinity map', 'thematic analysis', 'coding interview data', 'grouping insights', 'synthesizing interviews', or requests to organize qualitative findings into themes or clusters. Also triggers when the user uploads interview transcripts (.docx, .txt, .pdf) and asks to find patterns, themes, or insights. The output is an interactive HTML affinity diagram by default, optionally with CSV for Miro import."
---

# Affinity Diagramming from Interview Scripts

Create a structured, editable affinity diagram in Miro from user interview transcripts using the bottom-up KJ Method.

**Input:** Interview scripts/transcripts (.docx, .txt, or .pdf)
**Output:** Interactive HTML affinity diagram (default) with a 3-level hierarchy (data points → sub-themes → themes). Optionally export CSV for Miro import.

```
1. EXTRACT  →  2. CODE  →  3. CLUSTER  →  4. LABEL  →  5. OUTPUT HTML
(raw quotes)   (atomic     (group by     (name the    (HTML file —
                notes)      affinity)     groups)       default output)
```

---

## Phase 1: Extract Key Data Points

Read each transcript and pull discrete data points — statements, behaviors, needs, frustrations, motivations, workarounds, mental models, emotional reactions, or surprising observations.

**Rules:**
- Preserve participant language; direct quotes are ideal
- One idea per data point — split compound quotes
- Tag every data point with participant ID (P1, P2, etc.)
- Aim for 20–60 data points per 45-min interview
- Include contradictions and outliers — do not filter for consensus
- Skip small talk, interviewer questions (unless needed for context), and same-participant duplicates

**Format:** `[P#] "Verbatim or close paraphrase" — brief context if needed`

**Example:** `[P3] "I always screenshot the confirmation page because I don't trust the email will come" — after booking a flight`

---

## Phase 2: Code into Atomic Notes

Transform each data point into a concise, self-contained note (5–15 words) that captures the insight.

**Rules:**
- Third person, present tense
- Understandable without the original transcript
- Retain participant ID
- Stay close to the data — no editorializing
- Use participant vocabulary, not research jargon

**Example:**
```
RAW:    [P3] "I always screenshot the confirmation page because I don't trust the email will come"
CODED:  [P3] Screenshots confirmation pages as backup — email confirmations feel unreliable
```

---

## Phase 3: Cluster by Affinity

Group notes bottom-up. Groups must emerge from the data, not from a pre-existing framework. This is the most important principle — violating it undermines the entire method.

- Pick any note, find another that shares an underlying concern/behavior/need (not just a keyword), and pull related notes into the cluster
- Ideal cluster size: 3–8 notes. Split 9+ clusters; flag 1–2 note clusters as potential outliers
- Group by meaning, not vocabulary (e.g., "can't find the button" and "didn't know that feature existed" may both reflect discoverability problems)
- Notes that don't fit anywhere go in an "Unsorted" group — these are often valuable
- Target 8–15 sub-theme clusters for a typical 5–10 interview study

---

## Phase 4: Label the Hierarchy

Build a 3-level structure:

**Level 3 — Themes (3–6):** Overarching insights grouping related sub-themes.
**Level 2 — Sub-Themes (8–15):** Short label (3–8 words) describing the *pattern*, not just the topic.
**Level 1 — Data Points:** The atomic notes from Phase 2.

Good sub-theme label: "Users create personal backup systems for critical info"
Weak sub-theme label: "Backups"

**Example:**
```
THEME: Trust deficit in digital communication
  ├── SUB-THEME: Users create personal backup systems for critical info
  │     ├── [P3] Screenshots confirmation pages as email backup
  │     ├── [P1] Copies tracking numbers to personal notes app
  │     └── [P5] Takes photos of physical receipts in addition to digital
  └── SUB-THEME: Users verify through redundant channels
        ├── [P2] Calls customer service to confirm online order went through
        └── [P4] Checks bank statement to verify payment processed
```

---

## Phase 5: Output as HTML (Default)

Generate an interactive HTML file that renders a Miro-style affinity board. The HTML should include:
- Theme frames with colored borders and headers
- Sub-theme labels and sticky-note clusters
- Participant color-coding and legend
- Hover-to-reveal original quotes on each sticky
- Filter by participant dropdown
- Stats bar (total notes, participants, themes)

Save as `affinity_diagram.html` by default.

---

## Phase 5b: Export CSV for Miro (Optional)

For Miro import, generate a CSV with this structure:

```csv
Theme,Sub-Theme,Note,Participant,Original Quote
```

| Column | Miro Usage |
|--------|------------|
| Theme | Frame / section header |
| Sub-Theme | Sticky note group label |
| Note | Individual sticky note text |
| Participant | Color-coding key |
| Original Quote | Reference detail |

### CSV Generation

```python
import csv

def export_affinity_diagram(themes_data, output_path):
    """themes_data: list of {theme, sub_themes: [{label, notes: [{participant, note, quote}]}]}"""
    with open(output_path, 'w', newline='', encoding='utf-8') as f:
        writer = csv.writer(f)
        writer.writerow(["Theme", "Sub-Theme", "Note", "Participant", "Original Quote"])
        for theme in themes_data:
            for sub in theme["sub_themes"]:
                for note in sub["notes"]:
                    writer.writerow([theme["theme"], sub["label"], note["note"], note["participant"], note.get("quote", "")])

export_affinity_diagram(themes_data, "/mnt/user-data/outputs/affinity_diagram.csv")
```

### Miro Import Instructions (include with delivery)

```
1. Open Miro board → click "+" → "Upload" or drag-and-drop the CSV
2. Miro creates sticky notes from each row
3. Arrange notes into theme/sub-theme clusters using Frames (themes) and Groups (sub-themes)
4. Color-code by participant: search each P# → assign a consistent color
```

---

## Phase 6: Alternative Artifacts (Optional)

If a React artifact is requested, create a React (.jsx) file that renders a Miro-style board preview.

### Design Requirements

The preview should look and feel like a real Miro board:
- **Canvas:** Light gray background (#F5F5F5) with subtle dot grid pattern
- **Theme frames:** Large rounded containers with a colored left border and semi-transparent background, labeled with the theme name in a bold header
- **Sub-theme labels:** Medium-weight label above each cluster of stickies within a frame
- **Sticky notes:** Realistic sticky-note cards (slight shadow, slight rotation for organic feel — vary ±1–2deg). Display the atomic note text and a small participant tag in the corner
- **Participant color-coding:** Assign each unique participant a distinct sticky-note color (use warm pastels: yellow, pink, blue, green, orange, lavender). Show a color legend
- **Layout:** Themes flow top-to-bottom or in a responsive grid. Sub-themes are horizontal clusters within each theme frame. Notes wrap inside sub-theme clusters
- **Interactivity:** Clicking a sticky note reveals the original quote in a tooltip or popover. Include a filter dropdown to highlight a single participant's notes

### Data Injection

Embed the `themes_data` structure (the same JSON used for CSV export) directly into the React component as a const. Do not fetch from an external source.

```jsx
// Example data shape embedded in the artifact
const themesData = [
  {
    theme: "Trust deficit in digital communication",
    subThemes: [
      {
        label: "Users create personal backup systems",
        notes: [
          { participant: "P3", note: "Screenshots confirmation pages as email backup", quote: "I always screenshot..." },
        ]
      }
    ]
  }
];
```

### Component Structure

Build as a single .jsx file with these sections:
1. `AffinityBoard` — top-level layout, participant legend, filter controls
2. `ThemeFrame` — container for one theme with header
3. `SubThemeCluster` — labeled group of stickies
4. `StickyNote` — individual note card with click-to-reveal quote
5. Use only Tailwind core utility classes + inline styles for the dot grid and rotations

### Key UX Details
- Show a stats bar at the top: total notes, total participants, total themes
- Sticky note text should truncate at 3 lines with full text on click/hover
- Ensure the board is scrollable if content exceeds viewport
- Use `lucide-react` icons sparingly (e.g., MessageSquareQuote for the quote popover, Filter for the dropdown)

---

## Execution Sequence

1. Read transcripts (pandoc or python-docx; tag each file with participant ID)
2. Extract → Code → Cluster → Label (Phases 1–4)
3. **Output HTML** → Save `affinity_diagram.html` (default, primary deliverable)
4. Optionally: Export CSV for Miro import; optionally: React artifact if requested
5. Present: HTML diagram + theme summary + (if applicable) CSV + Miro import instructions

---

## Quality Checks & Pitfalls

Before delivering, verify:
- Every note traces to a participant (P#)
- Clusters have 2–10 notes (flag exceptions)
- Sub-theme labels describe patterns, not topics
- 3–6 themes total; contradictions and outliers preserved
- CSV is valid UTF-8

Avoid these common mistakes:
- **Top-down theming** — never start with categories and sort into them
- **Keyword grouping** — shared words ≠ shared meaning; group by underlying need
- **Losing participant voice** — atomic notes should still sound like a real person
- **Over-consolidation** — five specific themes beat three vague ones
- **Ignoring outliers** — a single unexpected finding is often the most valuable
