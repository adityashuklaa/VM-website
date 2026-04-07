---
type: meta
title: raw/_inbox — Source Drop Zone
---

# raw/_inbox

Drop new sources here. Supported formats: `.md`, `.pdf`, `.txt`, `.html`, and any text-readable file.

When you're ready to process a file, tell Claude: **"Ingest"** (or "Ingest [filename]" for a specific file).

The LLM will read the file, create structured wiki pages from it, archive the raw file to `raw/YYYY/MM/`, and update `index.md` and `log.md`.

**Do not** put files anywhere else in `raw/` directly — always drop into `_inbox/` first.
