---
layout: codex
image: /assets/img/og-card.png
title: "CalibreQuarry"
seo_title: "CalibreQuarry | Audit and Search a Calibre Library"
description: "Search and audit a Calibre library from the terminal. Find missing covers, gaps in series, and metadata problems without changing the library."
permalink: /codex/calibrequarry/
---

<p class="codex-meta">Python <span class="stack-sep">·</span> cquarry <span class="stack-sep">·</span> vir-tui <span class="stack-sep">·</span> <span class="status">active</span></p>

CalibreQuarry is a terminal toolkit for people who spend a lot of time in Calibre. It uses the same search engine as [Hermitage](/codex/hermitage/), [Carrel](/codex/carrel/), and [bindery-cli](/codex/bindery/). You can reuse saved virtual libraries and familiar field searches; see the [search guide](https://github.com/VirInvictus/CalibreQuarry/blob/main/docs/search-and-reporting.md) for differences from Calibre.

## Start here

[Install CalibreQuarry](https://github.com/VirInvictus/CalibreQuarry#install), then replace the path with your Calibre library directory or its `metadata.db`:

```sh
cquarry --db "$HOME/Calibre Library" --health
```

This reports library problems without editing the database or book files.

{% include calibrequarry-health-plate.html %}

<div class="codex-plate">
  <img src="{{ '/assets/img/calibrequarry-stats.webp' | relative_url }}" alt="CalibreQuarry's --stats output: hierarchical dot-taxonomy tag counts, series with book totals, publishers, languages, and recent additions" loading="lazy">
</div>

## Search, audit, export

Find books without covers or ratings, gaps in series, and possible duplicates. Build an author catalogue, compare virtual libraries, or export results to CSV or JSON. The PyPI package is called `calibrequarry`; it installs the `cquarry` command.

[Audit a Calibre virtual library from the command line](/guides/audit-calibre-virtual-library/). Not sure which tool fits the job? [Which Calibre tool do I need?](/calibre-tools/) compares them.

## When you want to make changes

Reports are read-only. Single-book edits can write immediately; bulk and schema edits preview by default. Reconciliation compares the catalogue with the metadata inside the book files and can write the catalogue values back. The [maintenance guide](https://github.com/VirInvictus/CalibreQuarry/blob/main/docs/library-maintenance.md) covers the edit and intake workflows.

## A valid ISBN can still be wrong

One audit found a copy of *Programming Clojure* carrying the ISBN for *tmux 2*. The checksum passed. The optional `audit_isbns` plugin checks what the book actually prints rather than trusting metadata that may already be wrong. It reports cases for a human to review; it does not make corrections.

The [plugin collection](/codex/cquarry-plugins/) includes ports of kiwidude68's Quality Check, Extract ISBN, and Find Duplicates, alongside library-specific tools. `cquarry plugin run` previews by default.

<p class="codex-link"><a href="https://github.com/VirInvictus/CalibreQuarry">github.com/VirInvictus/CalibreQuarry →</a></p>
