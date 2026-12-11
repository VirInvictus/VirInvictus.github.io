---
layout: codex
image: /assets/img/og-card.png
title: "CalibreQuarry"
seo_title: "CalibreQuarry | Audit and Search a Calibre Library"
description: "Search and audit a Calibre library from the terminal. Find missing covers, gaps in series, and metadata problems without changing the library."
permalink: /codex/calibrequarry/
---

<p class="codex-meta">Python <span class="stack-sep">·</span> cquarry <span class="stack-sep">·</span> vir-tui <span class="stack-sep">·</span> <span class="status">active</span></p>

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

Calibre power-user tooling built on **[cquarry](/codex/cquarry/)**, the same core powering **[Hermitage](/codex/hermitage/)** and **[bindery-cli](/codex/bindery/)**. The same parser powers `--search` and resolves Calibre's saved virtual libraries. It supports familiar field prefixes, Boolean queries, and exact matches. There are differences: dotted tags match from the start, regular expressions use Python's `re`, and Calibre template searches aren't evaluated.

Author-grouped catalogues, with `--all-wings` emitting one per virtual library. Library statistics across format, rating, tag taxonomy, and top authors / tags. **Audit** modes for untagged, unrated, coverless, series-gap, duplicate, and low-resolution covers (parsing on-disk JPEGs with no external libraries); **analytics** modes for per-author breakdowns, added-per-month pace, hierarchical tag trees, and wing overlap. JSON / CSV / AI exports, custom-column extraction, and a read-only snapshot fallback if the database is locked. Install the PyPI package `calibrequarry` on Python 3.14 or newer; it provides the `cquarry` command. Reports are read-only. Single-book edits can write immediately; bulk and schema edits preview by default. The [user guide](https://github.com/VirInvictus/CalibreQuarry#readme) walks through both paths.

The package includes the intake tools. `cquarry audit drm` scans for encryption a metadata sweep would wave through, `cquarry reconcile` compares database values with the metadata embedded in each file and can write those values back into the files, and `cquarry validate` lints `metadata.db` itself. The optional curation plugins include `spot_check`, which samples books for patterns the sweeps miss, and `compress_pdf`, which shrinks the occasional 1 GB sourcebook with Ghostscript.

The `audit_isbns` plugin asks the question Calibre never returns to: not *is this ISBN well-formed* but *does it identify this book*. Calibre downloads metadata and never re-examines what it stored, so a wrong identifier stays invisible behind a passing checksum. A four-source sweep of a validator-clean 6,786-ISBN library found 51 pointing at a different book, the dominant shape being a same-publisher sibling; *Programming Clojure* carried *tmux 2*'s number, and *A Book on C* carried `9782147483649`, the 2147483649 integer-overflow constant dressed as an ISBN. The plugin verifies against the ISBN each book prints on its own copyright page, reading body text only and never the embedded metadata, because `cquarry reconcile` writes the database's values into those blocks and comparing against them would confirm every error the tool exists to find. Most of the work is not crying wolf: a bibliography printing 49 other ISBNs is classified as a citing work, a bundle reports `AMBIGUOUS` for a human, and a print-versus-ebook variant sharing the registrant prefix reports `VARIANT` rather than `SUSPECT`. There is deliberately no `--apply` and there will not be one, because single-source verdicts proved wrong often enough that an auto-fixer would have "corrected" four books that were already right.

The stamp pair handles the write half of the pre-import ritual. `cquarry stamp pdf` and `cquarry stamp epub` push the library's curated title, authors, publisher, and ISBN into the files themselves before import, so embedded metadata stops contradicting a database that is already right. Both are dry-run by default with `--apply` behind a mandatory backup directory outside every target's path, and both refuse an `--isbn` that fails its check digit at the tool boundary. The EPUB side verifies by reading the OPF's `dc:identifier` entries directly, because `ebook-meta`'s read-back never displays the ISBN; the PDF side recovers exactly once from the exiftool parse-crash class by rebuilding through `qpdf`, page count preserved or the backup restored.

v3.94.0 shipped the plugin system host (Phase 21): the `cquarry plugin` verb family (add, list, install, remove, update, verify, run) over git-sourced plugins, each judged against a `cquarry-plugin.toml` manifest whose declared version floors are checked against the engine the host actually imported, never the one the manifest hoped for. Verification runs scratch-library probes against a sha256-pinned approvals ledger, so any payload change re-gates; plugin writes pass through the same write gate as the package's own verbs, and `plugin run` is dry-run by default. The first plugins are one-to-one GPL-3 ports of kiwidude68's Quality Check, Extract ISBN, and Find Duplicates, available in [cquarry-plugins](https://github.com/VirInvictus/cquarry-plugins).

<p class="codex-link"><a href="https://github.com/VirInvictus/CalibreQuarry">github.com/VirInvictus/CalibreQuarry →</a></p>
