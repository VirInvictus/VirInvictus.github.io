---
layout: default
image: /assets/img/og-card.png
title: "Which Calibre tool do I need?"
seo_title: "Which Calibre Tool Do I Need? CalibreQuarry, bindery-cli, cquarry"
description: "Calibre command-line tools compared: audit a library with CalibreQuarry, repair broken EPUBs with bindery-cli, read metadata.db from Python with cquarry, or browse covers with Hermitage. Read-only by default, local-first."
permalink: /calibre-tools/
---

# Which Calibre tool do I need?

I built these tools for different jobs in the same library. Start with the job in front of you.

| If you want to… | Start with |
| --- | --- |
| Search a Calibre library, find missing covers or series gaps, or export a report from the terminal | [CalibreQuarry](/codex/calibrequarry/). Install `calibrequarry` from PyPI and run `cquarry`. Try the [virtual library audit guide](/guides/audit-calibre-virtual-library/). |
| Repair a broken EPUB or check a batch of books | [Bindery](/codex/bindery/). Install `bindery-cli` and use `bindery repair book.epub` to preview a repair. It uses EPUBCheck by default and can work on a standalone EPUB. |
| Browse covers and virtual libraries in a Linux desktop app | [Hermitage](/codex/hermitage/). It opens the Calibre catalogue read-only and offers a cover gallery with Calibre search. |
| Browse and read the collection in a browser | [Carrel](/codex/carrel/), a single-user web reading room with a read-only Calibre catalogue. [Carrel-calibre-web](https://github.com/VirInvictus/Carrel-calibre-web) is the fork that runs it. |
| Read or search a Calibre library from a Python script | [cquarry](/codex/cquarry/). Install this package for the Python API. Its default database interface is read-only, and write support lives in a separate module. |
| Add ISBN extraction, duplicate finding, or quality checks to CalibreQuarry | [cquarry-plugins](https://github.com/VirInvictus/cquarry-plugins). These extensions run in CalibreQuarry. For EPUB repairs on import inside Calibre itself, see [the Bindery Repair plugin](https://github.com/VirInvictus/bindery-cli#the-calibre-plugin-bindery-repair). |

## Audit a Calibre library from the command line

[CalibreQuarry](/codex/calibrequarry/) searches and audits a Calibre library from the terminal. It reads the library's `metadata.db` directly, so Calibre does not need to be running, and its reports never change the library.

```sh
uv tool install --python 3.14 calibrequarry
cquarry --db "$HOME/Calibre Library" --health
```

`--health` gives you the counts. `--series` names every series and the volumes missing from it. `--audit` writes the findings to CSV or JSON. Saved Calibre views work as filters, so a virtual library scopes the report the way it scopes the GUI:

```sh
cquarry --db "$db" --restrict 'vl:"Fiction to Review"' --audit --output fiction-audit.csv
```

The full walkthrough is [Audit a Calibre virtual library from the command line](/guides/audit-calibre-virtual-library/). For the other reports, see the [command reference](https://github.com/VirInvictus/CalibreQuarry/blob/main/docs/cli-reference.md).

## Repair a broken EPUB

[bindery-cli](/codex/bindery/) checks EPUB structure and repairs what it can prove: broken XHTML, dangling links, and damaged navigation tables. EPUBCheck validates every candidate repair, and the original file stays untouched until you accept the result.

```sh
uv tool install --python 3.14 bindery-cli   # epubcheck must be on PATH
bindery repair book.epub                    # probe: reports the fix, writes nothing
bindery doctor                              # checks the installation
bindery observe "$HOME/Calibre Library" --oracle epubcheck -o census.observe
```

Adding an output path writes the repaired copy instead. `bindery observe` counts error codes across a whole library in one pass. Repairs that remove content, such as watermark strips, are opt-in and documented in the [README](https://github.com/VirInvictus/bindery-cli#readme).

## Read the library outside Calibre

[Hermitage](/codex/hermitage/) is a native Linux cover gallery. It opens `metadata.db` read-only, follows your virtual libraries, and makes no network calls. [Carrel](/codex/carrel/) is a web reading room for one reader, with the catalogue attached read-only. It runs on [Carrel-calibre-web](https://github.com/VirInvictus/Carrel-calibre-web), a fork of calibre-web that reads through cquarry.

## Search a Calibre library from Python

[cquarry](/codex/cquarry/) is the standard-library package underneath the other tools. Its parser covers Calibre's search grammar: exact and substring matches, boolean logic, relative dates, custom columns, identifiers, and nested virtual libraries. Reads are the default; writes live in a separate `cquarry.write` module.

```python
from cquarry.db import CalibreDB

with CalibreDB("~/Calibre Library/metadata.db") as db:
    books = db.search("tags:Fic.SciFi and rating:>=4")
```

## Extend the toolkit

[cquarry-plugins](https://github.com/VirInvictus/cquarry-plugins) adds ISBN extraction, duplicate finding, quality checks, page counts, series management, and EPUB editing as installable plugins. `cquarry plugin run` previews before it changes anything. To repair EPUBs from inside Calibre's own interface, install the [Bindery Repair plugin](https://github.com/VirInvictus/bindery-cli#the-calibre-plugin-bindery-repair) that ships with bindery-cli.

## cquarry or calibredb?

Both talk to the same library, and they are not rivals. `calibredb` ships with Calibre and stays the native way to add books, set metadata, export files, and check the library's layout on disk. cquarry reads `metadata.db` directly: it runs without Calibre installed or running, resolves saved virtual libraries, and adds audit reports, including missing covers and series gaps, with CSV and JSON output. The search grammar tracks Calibre's closely enough to reuse saved searches. The docs name the deliberate differences.

A fair rule: when a job starts or changes the library, reach for `calibredb`. When a job starts with a question and ends with a report or a script, reach for cquarry.

## What these tools will not do

Nothing in a report changes your catalogue or your book files. Writes in CalibreQuarry are opt-in, previewed by default, and refuse to run while Calibre has the database open. There are no accounts, no telemetry, and no cloud services: the tools work against files on your own disk.

[Browse the full software catalogue](/codex/).

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "How do I audit a Calibre library from the command line?",
      "acceptedAnswer": {"@type": "Answer", "text": "Install calibrequarry (uv tool install --python 3.14 calibrequarry) and run cquarry --db \"path to library\" --health. It reads metadata.db directly, works without Calibre running, and writes nothing. --series lists missing volumes; --audit exports the findings to CSV or JSON."}
    },
    {
      "@type": "Question",
      "name": "How do I repair a broken EPUB file?",
      "acceptedAnswer": {"@type": "Answer", "text": "Install bindery-cli (uv tool install --python 3.14 bindery-cli, with EPUBCheck on PATH) and run bindery repair book.epub. With no output path it previews and validates the repair without writing; add an output path to save the repaired copy."}
    },
    {
      "@type": "Question",
      "name": "Can I search a Calibre library from Python?",
      "acceptedAnswer": {"@type": "Answer", "text": "Yes. cquarry is a standard-library Python package that reads metadata.db and parses Calibre's search grammar, including saved virtual libraries. Reads are the default; writes live in a separate cquarry.write module."}
    },
    {
      "@type": "Question",
      "name": "What is the difference between cquarry and calibredb?",
      "acceptedAnswer": {"@type": "Answer", "text": "calibredb ships with Calibre and manages the library natively (add books, set metadata, export, check_library). cquarry reads metadata.db directly, works without Calibre running, resolves saved virtual libraries, and adds audit reports with CSV and JSON output."}
    },
    {
      "@type": "Question",
      "name": "Is there a Calibre tool to browse covers on Linux?",
      "acceptedAnswer": {"@type": "Answer", "text": "Hermitage is a native GTK4 cover gallery that opens a Calibre catalogue read-only and follows virtual libraries. Carrel is a browser reading room for one reader, also read-only."}
    }
  ]
}
</script>
