---
name: sync-group-website
description: Sync this personal site's team page (_pages/students.md) and publications (_bibliography/papers.bib) with the RoMA group website (https://christopherlu.github.io/group_website/). Use when asked to make students/team or papers consistent with the group website.
---

# Sync with the RoMA group website

The group website is the source of truth. Its source is checked out locally at
`/Users/chris/group_website` (repo with `_members/` and `_data/`). Run
`git -C /Users/chris/group_website pull` first so it matches the live site; fall
back to fetching https://christopherlu.github.io/group_website/ only if the
checkout is missing.

## 1. Team page → `_pages/students.md`

- Source: `group_website/_members/*.md` (current) and `_members/alumni/*.md`.
  The filename prefix `YYYY-MM-` is the start date (e.g. `2026-10-` → "Fall 2026";
  `-03-` → "Spring").
- `students.md` lists **PhD students only** (`role: phd`). Visiting PhDs and
  undergrads are not listed unless the user asks.
- Anyone moved to `_members/alumni/` is removed from the list (no alumni section here).
- **Co-supervised (second-supervisor) students are NOT on the group website**
  (e.g. Luchen Li, Lingfan Bao). Keep them, with their "(Co-supervised with …)" note.
- Keep the existing `<li>` HTML format; add a homepage link only if the member
  file has `home-page`.

## 2. Publications → `_bibliography/papers.bib`

- Source: `group_website/_data/citations.yaml` (all papers; title overrides live
  in `_data/sources.yaml`) and `_data/highlights.yaml`. Dump them with Ruby
  (python has no yaml module here):
  `ruby -ryaml -e 'YAML.load_file("_data/citations.yaml").each{|e| puts [e["date"],e["publisher"],e["title"]].join(" | ") if e["date"].to_s>="2025"}'`
- Only reconcile **2025 onward** (older entries are not aligned on the group site).
  Compare titles and author lists; the group site's published title wins.
- Write new entries in the style of the newest entries at the top of the file:
  - `booktitle` = bare conference name, no year/location (see memory
    feedback_bib_booktitle_format); `year` and `abbr` as separate fields.
  - Conference abbr like `ICRA'26`; journals like `T-ITS`, `TNNLS`.
  - arXiv preprints: `@article`, `journal = {CoRR}`, `arxiv = {<id>}`,
    `preprint = {true}`, `abbr = {Preprint}`, `year = {<year>}`, placed under
    `% preprints` at the top of the year block. When one gets published, replace
    it with the venue entry (keep arxiv/website/code links).
  - Strip DBLP disambiguation suffixes from names (`Yizhuo Yang 0001` → `Yizhuo Yang`).
  - Preserve existing `selected`, `website`, `code`, `video` fields.
- Validate: `ruby -rbibtex -e 'b=BibTeX.open("_bibliography/papers.bib"); puts b.entries.size'`.

## 3. Report

Summarise what was added/removed/changed, and flag anything ambiguous (dates,
abbr choices). Don't commit unless asked.
