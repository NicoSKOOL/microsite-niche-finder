# Microsite Niche Finder

A Claude skill that tells you whether a local service niche is worth building microsites (lead-gen or rank-and-rent sites) for in a region, which towns are weak enough to win, and which local businesses could buy the leads. It finishes with one HTML report.

## What it checks

- Search demand and click costs for the service across the region
- Page one for each town: directories, network pages, real local sites, ads, map pack
- The competitors' own websites (thin pages, missing titles, no schema, stale content)
- Likely lead buyers in each town
- A seven-part niche score with a clear verdict

## Requirements

- [DataForSEO](https://app.dataforseo.com/?aff=182182) connector (required), with some credit on the account
- DataWise (optional, for keyword variants)

## Install

Claude Code:

```bash
git clone https://github.com/NicoSKOOL/microsite-niche-finder ~/.claude/skills/microsite-niche-finder
```

Claude.ai: download this repo as a zip and upload it under Settings > Capabilities > Skills.

## Use

Ask something like: "Is gutter cleaning in Staffordshire, UK worth building microsites for?"

## Files

- `SKILL.md`: the workflow
- `references/scoring.md`: the scoring rules
- `assets/report_template.html`: the report template
