---
layout: post
image: /assets/img/og-card.png
title: "Repair a broken EPUB from the command line"
date: 2026-12-20
description: "Preview and validate EPUB repairs with bindery and EPUBCheck: probe a single book, write the fixed copy, and dry-run a repair sweep across a Calibre library."
permalink: /guides/repair-a-broken-epub/
---

EPUBs pick up damage in transit: a converter mangles the XHTML, the navigation table loses its targets, an importer leaves the manifest pointing at files that are not there. [EPUBCheck](https://github.com/w3c/epubcheck) names the damage. [bindery-cli](/codex/bindery/) goes one step further: it proposes fixes for what it finds, validates every candidate repair with EPUBCheck, and refuses to write a result that does not measure as an improvement. This walkthrough probes one book, accepts a repair, and sweeps a whole library, writing nothing until you say so.

## Install

Install `bindery-cli` with [uv](https://docs.astral.sh/uv/) and put [EPUBCheck](https://github.com/w3c/epubcheck) on your `PATH`; the package manager on most Linux distributions has it. Python 3.14 or newer for the full stack.

```sh
uv tool install --python 3.14 bindery-cli
bindery doctor
```

`bindery doctor` checks the installation, including whether it can find the EPUBCheck jar. It always exits 0; the report tells you what is missing.

## Probe one book

Run a repair with no output path. The gate runs, the report says what would change, and nothing is written:

```sh
bindery repair broken.epub
```

The report lists the fixes that would fire, counts validation errors before and after, and ends with the gate's verdict. If the repair would not measurably help, the report says so and stops; the original file was never touched.

## Accept the repair

Give the command an output path and the same repair writes the fixed copy:

```sh
bindery repair broken.epub fixed.epub
```

The written file is the candidate the gate accepted, so `fixed.epub` comes out no worse than `broken.epub` by EPUBCheck's count. Keep both files until your reader opens the new one. Flags that remove content, such as `--strip-pagination` for a scan with baked-in page numbers, are opt-in and documented in the [README](https://github.com/VirInvictus/bindery-cli#readme); the default repair only fixes structure.

## Sweep a Calibre library

A library full of broken books is the same job in bulk. The sweep reports what would be fixed across every book, writing nothing:

```sh
bindery library "$HOME/Calibre Library" --only fatals --sweep
```

`--only fatals` scopes the run to the books with fatal validation errors. When the preview looks right, the apply form replaces files in place, atomically, with backups:

```sh
bindery library "$HOME/Calibre Library" --only fatals --sweep --apply --backup ~/bindery-backups
```

Keep the backup directory outside the library. The first backup of each book is never overwritten, so a repeated sweep cannot destroy the originals.

Calibre itself is the right tool when a book needs human attention: a scan with the wrong OCR is not a repair, and no validator gate can make it one. The sweep finds those books and leaves them alone.

For audits that stop at counting, the companion walkthrough [Audit a Calibre virtual library from the command line](/guides/audit-calibre-virtual-library/) uses CalibreQuarry. To compare the tools first, see [Which Calibre tool do I need?](/calibre-tools/).
