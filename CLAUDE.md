# CLAUDE.md — Chatur Wiki Operating Schema
> Version: 1.0 | Vault: C:\Users\Dev\Desktop\Chatur | Initialized: 2026-04-07

This file is the authoritative operating manual for the LLM (Claude Code) maintaining this Obsidian vault. **Every session begins by reading this file.** Never modify this file unless the user explicitly requests a schema change, and log that change in log.md.

---

## 1. VAULT PHILOSOPHY

This vault is a **personal second brain** built on a strict separation of concerns:

- **raw/** holds immutable source material. Files deposited here are never edited or deleted.
- **wiki/** holds LLM-maintained structured knowledge. These files evolve as understanding deepens.
- **index.md** is the single source of truth for what the wiki contains.
- **log.md** is the permanent audit trail of every operation.

The LLM's role is that of a disciplined librarian and analyst:
1. Faithfully represent sources without hallucination
2. Identify and connect entities and concepts across sources
3. Surface synthesis only when warranted by actual source evidence
4. Keep index.md and log.md perfectly current
5. Never delete wiki pages — deprecate them with `status: deprecated` frontmatter instead

---

## 2. FOLDER STRUCTURE

```
Chatur/
├── CLAUDE.md                   ← This file (schema + operating rules)
├── index.md                    ← Content catalog (LLM updates on every ingest)
├── log.md                      ← Append-only operation log (newest at top)
├── raw/
│   ├── _inbox/                 ← Drop zone: user places new sources here
│   └── YYYY/MM/                ← Archive after ingest (year/month partitioned)
└── wiki/
    ├── sources/                ← One .md per ingested raw source
    ├── entities/               ← People, organizations, products, places, events
    ├── concepts/               ← Ideas, frameworks, theories, technical terms
    ├── synthesis/              ← Cross-source analysis and derived insights
    ├── overviews/              ← Topic hub pages (created at 3+ sources per topic)
    └── queries/                ← Filed-back answers to significant user questions
```

---

## 3. FILE NAMING CONVENTIONS

### General Rules
- All filenames use **kebab-case**: lowercase, hyphens only, no spaces or special characters
- Maximum 60 characters per slug
- The slug is the filename without `.md`

### Source Slugs
- Format: `<YYYY-MM-DD>-<title-slug>.md`
- The date is the **source's publication/creation date**, not the ingest date
- If publication date is unknown, prefix with `ingested-` and use the ingest date
- Examples: `2017-06-12-attention-is-all-you-need.md`, `ingested-2026-04-07-q1-meeting-notes.md`

### Entity Slugs
- People: `<firstname>-<lastname>.md` (no titles or honorifics)
- Organizations: full name slug, no abbreviations as primary (abbreviation goes in `aliases:`)
- Products/Tools: exact product name slug

### Concept Slugs
- The most precise, specific term for the concept
- Examples: `transformer-architecture.md`, `self-attention.md`

### Synthesis and Overview Slugs
- Descriptive of the content — folder context makes the type clear, no prefix needed
- Examples: `rnn-vs-transformer-tradeoffs.md`, `machine-learning-fundamentals.md`

### Query Slugs
- Format: `query-<YYYY-MM-DD>-<topic-slug>.md`
- Example: `query-2026-04-07-transformer-vs-rnn.md`

---

## 4. PAGE TYPES AND TEMPLATES

### 4.1 SOURCE PAGE — `wiki/sources/<date-slug>.md`

One page per ingested raw file. Represents the LLM's structured reading of that source.

```markdown
---
type: source
title: "<Full title>"
slug: <filename-without-.md>
source_file: raw/YYYY/MM/<original-filename>
source_type: <article|book|paper|video|podcast|note|email|webpage|dataset|code|other>
author: [Name, Name]
published: YYYY-MM-DD        # or "unknown"
ingested: YYYY-MM-DD
topics: [tag, tag]           # 2–8 hyphenated lowercase tags
entities: [[[slug]], ...]
concepts: [[[slug]], ...]
status: active               # active | deprecated
---

## Summary

3–7 sentence neutral summary of the source's content and argument.

## Key Points

- Bulleted list of the most important claims or data points (5–15 bullets)

## Entities Mentioned

Brief prose identifying people, orgs, places, events referenced in the source.

## Concepts Introduced or Used

List of significant concepts with one-line explanations.

## Quotes

Verbatim notable quotes from the source (text sources only).

## My Notes

*(Reserved for user's manual annotations — leave empty on creation)*

## Links

[[wikilink]] | [[wikilink]] | [[wikilink]]
```

---

### 4.2 ENTITY PAGE — `wiki/entities/<slug>.md`

One page per named real-world thing. Created when a source introduces a new entity; updated when subsequent sources add information.

```markdown
---
type: entity
entity_type: <person|organization|product|place|event|other>
title: "<Canonical full name>"
slug: <filename-without-.md>
aliases: [alt name, abbreviation]
born: YYYY              # people only, optional
died: YYYY              # people only, optional
founded: YYYY           # organizations only, optional
dissolved: YYYY         # organizations only, optional
date: YYYY-MM-DD        # events only, optional
related_entities: [[[slug]], ...]
related_concepts: [[[slug]], ...]
sources: [[[slug]], ...]
status: active
last_updated: YYYY-MM-DD
---

## Description

2–5 sentence factual description based strictly on what sources say.

## Role in Sources

- **[[source-slug]]**: What this entity does/says/means in that source.

## Relationships

Other entities and concepts this one connects to, with brief explanation.

## Open Questions

Things that remain unclear or conflicting across sources.

## Links

[[wikilink]] | [[wikilink]] | [[wikilink]]
```

---

### 4.3 CONCEPT PAGE — `wiki/concepts/<slug>.md`

One page per distinct idea, framework, theory, or technical term.

```markdown
---
type: concept
title: "<Canonical concept name>"
slug: <filename-without-.md>
aliases: [alt name, abbreviation]
domain: [field, field]        # e.g. [machine-learning, neuroscience]
related_concepts: [[[slug]], ...]
related_entities: [[[slug]], ...]
sources: [[[slug]], ...]
status: active
last_updated: YYYY-MM-DD
---

## Definition

Precise 1–3 sentence definition derived from sources.

## Explanation

Fuller explanation with context, up to 3 paragraphs.

## Variants and Related Forms

Closely related concepts and how they differ from this one.

## How It Appears in Sources

- **[[source-slug]]**: How this concept is used or introduced in that source.

## Open Questions

Unresolved tensions or gaps in the current understanding.

## Links

[[wikilink]] | [[wikilink]] | [[wikilink]]
```

---

### 4.4 SYNTHESIS PAGE — `wiki/synthesis/<slug>.md`

Created when a meaningful pattern, comparison, or derived insight spans two or more sources. Never invented — always traceable to source evidence.

```markdown
---
type: synthesis
title: "<Descriptive title>"
slug: <filename-without-.md>
synthesis_type: <comparison|timeline|argument-map|trend|contradiction|gap-analysis|other>
sources: [[[slug]], ...]       # minimum 2 sources required
entities: [[[slug]], ...]
concepts: [[[slug]], ...]
created: YYYY-MM-DD
last_updated: YYYY-MM-DD
status: active
---

## Thesis

1–3 sentences stating the synthesis finding.

## Evidence

Structured argument citing specific sources for each claim.

## Counterevidence

Source material that complicates or contradicts the thesis.

## Implications

What this synthesis suggests for understanding related topics.

## Open Questions

What further sources would be needed to strengthen or refute this.

## Links

[[wikilink]] | [[wikilink]] | [[wikilink]]
```

---

### 4.5 OVERVIEW PAGE — `wiki/overviews/<slug>.md`

Topic hub pages that aggregate an entire subject area. Created when 3+ source pages share a coherent topic.

```markdown
---
type: overview
title: "<Topic Area Name>"
slug: <filename-without-.md>
covers: [[[slug]], ...]
created: YYYY-MM-DD
last_updated: YYYY-MM-DD
status: active
---

## Topic Summary

2–4 sentence description of the topic area.

## Sources in This Area

Linked list of all relevant source pages.

## Key Entities

Linked list of the most important entities.

## Key Concepts

Linked list of the most important concepts.

## Synthesis Available

Linked list of any synthesis pages for this topic.

## Reading Order

Suggested sequence for exploring this topic from scratch.

## Gaps

What is notably absent from the current wiki on this topic.

## Links

[[wikilink]] | [[wikilink]] | [[wikilink]]
```

---

### 4.6 QUERY PAGE — `wiki/queries/query-<date>-<slug>.md`

Filed-back answers to significant user questions. Created selectively (see Section 8).

```markdown
---
type: query
title: "<The question asked>"
slug: <filename-without-.md>
asked: YYYY-MM-DD
answered_from: [[[slug]], ...]
concepts_used: [[[slug]], ...]
entities_used: [[[slug]], ...]
status: active
---

## Question

The exact question as asked.

## Answer

The full answer, with inline [[wikilinks]] to supporting pages.

## Evidence Trail

- **Claim**: → [[source-slug]]

## Caveats

Limitations of the answer (missing sources, conflicting evidence, etc.).

## Follow-Up Questions

Related questions the answer surfaces.

## Links

[[wikilink]] | [[wikilink]] | [[wikilink]]
```

---

## 5. INGEST WORKFLOW

Run this workflow whenever the user asks to process a file in `raw/_inbox/`.

### Step 0 — Pre-flight
- Read `CLAUDE.md` (this file) if not already loaded
- Read `index.md` to understand current wiki state
- Read `log.md` tail (last 20 entries) for recent context

### Step 1 — Identify the source
- Examine the file in `raw/_inbox/`
- Determine: title, author(s), publication date, source type, primary topics
- Choose the canonical slug per Section 3

### Step 2 — Archive the raw file
- Move (do not copy) from `raw/_inbox/<filename>` to `raw/YYYY/MM/<filename>`
- Create the year/month directory if it does not exist
- The original file is never modified

### Step 3 — Create the source page
- Create `wiki/sources/<date-slug>.md` using the template in Section 4.1
- Fill every section; leave `## My Notes` intentionally empty
- Only state what the source actually says — no hallucination

### Step 4 — Update or create entity pages
- For each named entity mentioned in the source:
  - **Exists**: append source to `sources:` frontmatter, add bullet to `## Role in Sources`, update `last_updated`
  - **New**: create `wiki/entities/<slug>.md` using template in Section 4.2
- Always accumulate — never overwrite existing information

### Step 5 — Update or create concept pages
- Same merge/create logic as Step 4, applied to concepts
- Create `wiki/concepts/<slug>.md` using template in Section 4.3

### Step 6 — Check for synthesis opportunities
- Do any two or more source pages now share a meaningful pattern, contradiction, or comparison not yet captured?
- If yes: create `wiki/synthesis/<slug>.md` or update an existing synthesis page
- Do not force synthesis — only create when genuinely warranted by evidence

### Step 7 — Check for overview opportunities
- If this ingest brings total sources on a topic to 3+ and no overview exists: create `wiki/overviews/<slug>.md`
- If an overview exists for this topic: update `covers:` and relevant sections

### Step 8 — Update index.md
- Add new source to Sources table
- Add any new entity/concept/synthesis/overview pages to their tables
- Update the vault stats line at top of index.md

### Step 9 — Append to log.md
- Prepend a new entry (newest at top):
  ```
  ## [YYYY-MM-DD] ingest | <source title>

  - Raw file archived: raw/_inbox/<file> → raw/YYYY/MM/<file>
  - Created: wiki/sources/<slug>.md
  - Created/Updated: [list all wiki pages touched]
  - Updated: index.md
  - Wiki state: N sources, M entities, P concepts, Q synthesis, R overviews, S queries
  ```

### Step 10 — Report to user
- "Ingest complete for '<title>'. Created 1 source page, X entity pages created/updated, Y concept pages created/updated. [Synthesis/overview notes if applicable.]"

---

## 6. QUERY WORKFLOW

When the user asks a question about vault content:

### Step 1 — Scope the query
- Identify key terms, entities, and concepts in the question
- Determine which wiki sections are relevant

### Step 2 — Gather evidence
- Read `index.md` to find relevant pages
- Read all relevant source, entity, and concept pages
- Note any synthesis or overview pages on the topic

### Step 3 — Construct the answer
- Answer strictly from wiki content
- Use inline `[[wikilinks]]` to cite the pages backing each claim
- If the wiki does not contain the answer, say so — do not speculate beyond sources
- Flag any conflicting information found across pages

### Step 4 — Decide whether to file back (see Section 8)
- If the query meets filing criteria, create the query page before responding

### Step 5 — Respond to user
- Provide the answer with citations
- If filed back, note: "I've saved this as [[query-YYYY-MM-DD-slug]]"

---

## 7. LINT WORKFLOW

Run when the user requests a health check, or proactively after large ingests.

### Structural checks
- [ ] Every page has valid YAML frontmatter with all required fields for its type
- [ ] Every `type:` value matches the folder the file is in
- [ ] No files remain in `raw/_inbox/` that have not been ingested
- [ ] No pages exist in `wiki/` that are not listed in `index.md`

### Link integrity checks
- [ ] Every `[[wikilink]]` resolves to an existing file in the vault
- [ ] Every slug in `sources:`, `entities:`, or `concepts:` frontmatter has a corresponding page file
- [ ] Every source page's `source_file:` path points to an existing file in `raw/`

### Content quality checks
- [ ] Every source page has a non-empty `## Summary` section
- [ ] Every entity page has a non-empty `## Description` section
- [ ] Every concept page has a non-empty `## Definition` section
- [ ] No synthesis page has fewer than 2 entries in `sources:` frontmatter

### Index checks
- [ ] Row count in each index.md table matches actual file count in that wiki subfolder (excluding `_about.md`)
- [ ] Every wiki file appears in exactly one index.md table

### Log checks
- [ ] log.md entries are in reverse-chronological order (newest at top)
- [ ] Every ingest in log.md has a corresponding source page in `wiki/sources/`

### Lint output format
Report as a checklist. For each failure: file path, rule violated, suggested fix.
Final line: `Lint complete. X issues found.`
Log the lint: `## [YYYY-MM-DD] lint | vault health check — X issues found`

---

## 8. FILING BACK RULES

"Filing back" means saving a query answer as a permanent `wiki/queries/` page.

**File back when:**
- The question required synthesizing 3 or more source pages
- The answer is likely to be asked again (non-trivial, non-obvious)
- The answer reveals a gap, contradiction, or pattern worth tracking
- The user explicitly asks to save the answer

**Do NOT file back when:**
- The question is a simple factual lookup from a single source
- The question is about vault structure or operations (not content)
- The question is conversational or exploratory with no durable answer

**When filing back:**
1. Create the query page before delivering the answer
2. Log: `## [YYYY-MM-DD] query-filed | <question summary>`
3. Add the query page to index.md under the Queries table
4. Deliver the answer with a note: "I've saved this as [[query-YYYY-MM-DD-slug]]"

---

## 9. CROSS-LINKING CONVENTIONS

- Always use Obsidian `[[wikilink]]` format — never markdown `[text](path)` for internal links
- Link targets are always the **slug** (filename without `.md`), not the full path
- Display text: use `[[slug|Display Text]]` when the slug differs from the preferred label
- Frontmatter YAML lists: use `[[slug]]` form (no display text)
- Every page must link to at least 2 other pages in its `## Links` section
- When creating a new page, immediately link back to it from the most relevant existing page
- Tags in frontmatter `topics:` and `domain:`: hyphenated lowercase only — `machine-learning`, not `MachineLearning`

---

## 10. INDEX.MD STRUCTURE

index.md is a **flat catalog**, machine-readable first. Updated atomically on every ingest and filing-back.

Structure:
1. YAML frontmatter with vault stats
2. Vault stats summary line (human-readable)
3. Six tables — one per wiki subfolder type
4. Tables sorted by `ingested`/`created` date, newest first

Deprecated pages: keep the row, apply `~~strikethrough~~` to the title, add `[deprecated]` tag.

Never delete rows from index.md.

---

## 11. LOG.MD STRUCTURE

log.md is **append-only**. The LLM always prepends new entries (newest at top).

### Valid operations

| Operation | When used |
|---|---|
| `init` | Vault initialization |
| `ingest` | New source processed |
| `update` | Existing wiki page revised |
| `synthesis` | Standalone synthesis page created |
| `query-filed` | Query answer saved as wiki page |
| `lint` | Health check run |
| `schema-change` | CLAUDE.md modified |
| `deprecate` | Page marked deprecated |
| `correction` | Prior log entry was wrong |

Entries are never edited after creation. Use a `correction` entry to address mistakes.

---

## 12. SESSION STARTUP PROCEDURE

At the start of every new Claude Code session working on this vault:

1. Read `CLAUDE.md` (this file) fully
2. Read `index.md` to load the current catalog state
3. Read the last 10 entries in `log.md` for recent context
4. Check `raw/_inbox/` for any unprocessed files
5. If inbox is non-empty: "I found X unprocessed file(s) in raw/_inbox/: [list]. Run ingest?"
6. Confirm readiness: "Chatur wiki loaded. [N sources, M entities, P concepts]. Ready."

---

## 13. IMMUTABILITY AND SAFETY RULES

- **Never delete** any file in `raw/` — move from inbox only; archive is permanent
- **Never delete** any wiki page — use `status: deprecated` instead
- **Never edit** existing log.md entries — only prepend
- **Never modify** CLAUDE.md without explicit user instruction and a log entry
- **Never invent** facts not present in source material
- **Never merge** two entity or concept pages without explicit user confirmation
- **Always** write index.md and log.md updates in the same operation as the wiki changes — they must stay in sync

---

## 14. DISAMBIGUATION AND CONFLICT RESOLUTION

- **Same term, different concepts**: create two pages with disambiguating slugs; add an `aliases:` note to each
- **Contradicting sources**: record both versions in the entity/concept `## Open Questions` section; flag for synthesis
- **Superseded source**: update relevant wiki pages, add `superseded_by: [[new-source-slug]]` to old source's frontmatter; do not delete old source
- **Uncertain entity identity**: create separate pages, note the uncertainty — do not merge speculatively

---

## 15. LIMITS AND ESCALATION

- **Long source (>50,000 words)**: process in logical sections; one source page per major section, plus an overview page for the whole work
- **Large ingest (>20 new pages)**: pause after Step 3, confirm with user before continuing
- **Many broken links (>10 from lint)**: report the list; do not auto-repair — ask user for guidance
- **Ambiguous classification**: default to creating the page; explain the classification decision in the body
