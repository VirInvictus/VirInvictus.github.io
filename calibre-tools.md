---
layout: default
image: /assets/img/og-card.png
title: "Which Calibre tool do I need?"
description: Choose a tool for auditing a Calibre library, repairing EPUBs, browsing covers on Linux, reading on the web, or scripting against the Calibre database.
permalink: /calibre-tools/
---

# Which Calibre tool do I need?

I built these tools for different jobs in the same library. Start with the job in front of you. An audit of the catalogue and a repair to the EPUB file use different tools.

| If you want to… | Start with |
| --- | --- |
| Search a Calibre library, find missing covers or series gaps, or export a report from the terminal | [CalibreQuarry](/codex/calibrequarry/). Install `calibrequarry` from PyPI and run `cquarry`. Try the [virtual library audit guide](/guides/audit-calibre-virtual-library/). |
| Repair a broken EPUB or check a batch of books | [Bindery](/codex/bindery/). Install `bindery-cli` and use `bindery repair book.epub` to preview a repair. It uses EPUBCheck by default and can work on a standalone EPUB. |
| Browse covers and virtual libraries in a Linux desktop app | [Hermitage](/codex/hermitage/). It opens the Calibre catalogue read-only and offers a cover gallery with Calibre search. |
| Browse and read the collection in a browser | [Carrel](/codex/carrel/), a single-user web reading room with a read-only Calibre catalogue. [Carrel-calibre-web](https://github.com/VirInvictus/Carrel-calibre-web) is the fork that runs it. |
| Read or search a Calibre library from a Python script | [cquarry](/codex/cquarry/). Install this package for the Python API. Its default database interface is read-only, and write support lives in a separate module. |
| Add ISBN extraction, duplicate finding, or quality checks to CalibreQuarry | [cquarry-plugins](https://github.com/VirInvictus/cquarry-plugins). These extensions run in CalibreQuarry. For EPUB repairs on import inside Calibre itself, see [the Bindery Repair plugin](https://github.com/VirInvictus/bindery-cli#the-calibre-plugin-bindery-repair). |

[Browse the full software catalogue](/codex/).
