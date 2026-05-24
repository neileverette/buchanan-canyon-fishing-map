# Canyon Lake Fishing Report Routine

This document captures the sources, prompt, method, and output contract used to generate a Canyon Lake fishing report focused on striped bass, white bass, and largemouth bass over the last two weeks.

## Goal

Produce a repeatable report that Claude Code can regenerate on demand for Canyon Lake, Texas, with emphasis on:
- striped bass
- white bass
- largemouth bass
- the most recent two-week window
- source-backed summary suitable for later merge into a fishing map UI

## Source Set

Use these source classes in priority order.

### 1. Primary / official
- Texas Parks & Wildlife Canyon Lake pages
- Texas Parks & Wildlife weekly freshwater report pages

### 2. Lake-specific report sources
- Captain Experiences Canyon Lake reports
- FishingBooker Canyon Lake guide/report content
- Fishbrain Canyon Lake activity pages when accessible

### 3. Community / social / local insight sources
- Canyon Lake Fishing Report Facebook group
- Local guide pages or local guide social posts
- Any lake-specific Substack, blog, or local report page clearly tied to Canyon Lake, Texas

## Sources used in this run

- TPWD Canyon Lake lake page: https://tpwd.texas.gov/fishboat/fish/recreational/lakes/canyon/
- TPWD freshwater weekly report index: https://tpwd.texas.gov/fishboat/fish/action/reptform2.php?water=Freshwater&lake=allFresh
- Captain Experiences Canyon Lake reports: https://captainexperiences.com/fishing-reports/locations/regions/canyon-lake
- Fishbrain Canyon Lake page: https://fishbrain.com/fishing-waters/4DszPQ57/canyon-lake
- FishingBooker Canyon Lake guide: https://fishingbooker.com/blog/canyon-lake-fishing/
- Canyon Lake Fishing Report Facebook group: https://www.facebook.com/groups/456393869514955/
- Example local early-summer Canyon report page found during search: https://azfishing.substack.com/p/canyon-lake-fishing-report-stable-4ca
- Canyon Lake guide page: https://www.lonestarflyfishing.com/canyon-lake-fly-fishing
- General Canyon Lake guide / fishing context: https://sanantoniofishingguides.com

## Prompt

Use this as the Claude Code routine prompt:

```text
Generate a Canyon Lake, Texas fishing report for the past two weeks.

Requirements:
1. Focus on striped bass, white bass, and largemouth bass.
2. Search for the most recent Canyon Lake, Texas fishing information from official, guide, community, and social sources.
3. Prefer Texas Parks & Wildlife and lake-specific guide reports first, then supplement with community or social sources.
4. Extract only information that is clearly about Canyon Lake, Texas.
5. Summarize the latest conditions, productive patterns, depth/structure, and effective baits or techniques.
6. Note where sources agree and where evidence is weaker or more anecdotal.
7. Produce:
   - a concise summary section
   - one subsection each for striped bass, white bass, and largemouth bass
   - an overall conditions section
   - a short source log
8. Save the result as markdown in output/canyon-fishing-report.md
9. Also create a small embeddable HTML snippet with a “Refresh report” button placeholder that does not yet fetch anything.
10. Keep the report as a separate file so it can be merged into a map UI later.

Quality bar:
- Use the last two weeks when possible.
- If a source is older or seasonal background rather than truly recent, label it as background context.
- Do not invent exact water temperatures, depths, or catch rates unless a source supports them.
- Distinguish source-backed observations from inference.
```

## Search queries used in this run

These were the core web search queries used to find source material:

```text
Canyon Lake Texas fishing report last two weeks May 2026
Canyon Lake striped bass white bass largemouth bass report May 2026
Canyon Lake fishing reports Captain Experiences May 2026
Canyon Lake Texas May 2026 weekly fishing report striped bass white bass largemouth bass
Canyon Lake Texas fishing report early summer structure May 2026
Canyon Lake Texas guide report May 2026 striped bass
Canyon Lake Texas fishing report May 2026 Canyon Dam humps
Canyon Lake Texas white bass upper river arm May 2026
Canyon Lake Texas largemouth early summer structure bite May 2026
```

## Method

### 1. Search and collect
Search for Canyon Lake, Texas recent reports using a mix of official, guide, and community queries.

### 2. Filter for relevance
Keep only sources that are actually about Canyon Lake, Texas. Discard false positives for other Canyon Lakes.

### 3. Prioritize recency
Use the newest reports first. If a source is not within the last two weeks, use it only as background context.

### 4. Extract structured notes
For each usable source, pull out:
- source name
- URL
- source type: official, guide, community, social, background
- date if visible
- species covered
- relevant observations
- confidence level: high, medium, low

### 5. Synthesize by species
Group extracted notes into:
- striped bass
- white bass
- largemouth bass
- overall conditions

### 6. Separate fact from inference
Only state exact conditions when explicitly supported. Use phrasing like “reports indicate” or “guide notes suggest” when evidence is mixed.

### 7. Write output files
Create:
- `output/canyon-fishing-report.md`
- embeddable HTML block or integration snippet for the map page with a placeholder refresh button

## Suggested output schema

If you want Claude Code to emit machine-readable output before rendering markdown, use this JSON shape:

```json
{
  "lake": "Canyon Lake, Texas",
  "report_window": "past_two_weeks",
  "generated_at": "ISO-8601 timestamp",
  "summary": "string",
  "species": {
    "striped_bass": {
      "activity": "string",
      "locations": ["string"],
      "depths": ["string"],
      "techniques": ["string"],
      "confidence": "high|medium|low"
    },
    "white_bass": {
      "activity": "string",
      "locations": ["string"],
      "depths": ["string"],
      "techniques": ["string"],
      "confidence": "high|medium|low"
    },
    "largemouth_bass": {
      "activity": "string",
      "locations": ["string"],
      "depths": ["string"],
      "techniques": ["string"],
      "confidence": "high|medium|low"
    }
  },
  "overall_conditions": ["string"],
  "sources": [
    {
      "name": "string",
      "url": "string",
      "type": "official|guide|community|social|background",
      "date": "string or null",
      "notes": ["string"],
      "confidence": "high|medium|low"
    }
  ]
}
```

## Why the results looked the way they did

The report leaned most heavily on guide/report aggregators and lake-specific fishing pages because those surfaced the most usable current Canyon Lake signals during the search window.

The official TPWD lake page and weekly report pages were useful as baseline context and validation, but the most specific recent pattern language came from guide-style and community-style sources.

The resulting report emphasized:
- striped bass on lower-basin humps and points near the dam
- white bass mixed with stripers on the same structure, with some upper-arm relevance
- largemouth on early-summer structure, rock transitions, and secondary points

That pattern appeared because those were the themes repeated most consistently across the recent Canyon-specific sources collected in this run.

## Caveats

- Community and social sources can be timely but less structured.
- Some report pages are seasonal summaries rather than true weekly reports.
- When a recent source could not be fully fetched, it was treated as a directional signal, not sole evidence.
- Any later automation should log which sources were successfully fetched versus only discovered in search results.

## Recommended folder layout

```text
canyon-lake-report/
  prompts/
    canyon-report-prompt.md
  output/
    canyon-fishing-report.md
    canyon-fishing-report.json
    canyon-report-snippet.html
  logs/
    source-log.json
    run-notes.md
  README.md
```

## Claude Code routine idea

A simple repeatable flow:
1. Run the search queries.
2. Save raw search hits to `logs/source-log.json`.
3. Fetch the top candidate pages.
4. Extract structured notes.
5. Write `output/canyon-fishing-report.json`.
6. Render markdown to `output/canyon-fishing-report.md`.
7. Render embeddable HTML snippet with a placeholder refresh button.

## Deliverables from this run

- `output/canyon-fishing-report.md`
- Updated `output/canyon-striper-map.html` with a placeholder report block and refresh button
- This documentation file
