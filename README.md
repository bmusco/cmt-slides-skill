# CMT Slides Skill

A Claude Code skill that creates branded CMT presentations with live slide previews and Google Slides export, designed for the CMT Assistant portal.

## Install

Copy `SKILL.md` into your Claude Code skills directory:

```bash
cp SKILL.md ~/.claude/skills/create-slides.md
```

## Usage

In the CMT Assistant portal or Claude Code CLI:

```
/create-slides Fleet Safety Overview
```

## How It Works

1. The skill researches your topic (Google Drive, Confluence, web)
2. Outputs a `<!--GSLIDES:{...}-->` marker in the response
3. The portal frontend intercepts it during streaming and renders interactive CMT-branded slide previews on the canvas
4. Navigate slides, request edits, and click **Export to Google Slides** when ready

## Requirements

- Claude Code with MCP servers configured (Google Workspace, Atlassian)
- CMT Assistant portal (`portal.int-tools.cmtelematics.com/assistant/`) or Claud-io visual workspace for slide rendering and export

## Slide Layouts

| Layout | Use Case |
|--------|----------|
| `custom` | Default. Freeform element positioning with shapes, text, images, charts |
| `metrics` | Big number grids |
| `fact` | Single hero statistic |
| `comparison` | Before/after |
| `table` | Data tables |
| `two-cols` | Side-by-side content |
| `split` | Left gradient hero + right details |
| `section-blue` | Section divider |

## CMT Brand

- Primary blue: `#1a80d7`
- Dark blue: `#0D4A8A`
- Light gray: `#F3F4F6`
- Light blue: `#E8F2FC`
- Font: Helvetica Neue
- Canvas: 960x540 points
