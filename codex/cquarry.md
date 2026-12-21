---
layout: codex
image: /assets/img/og-card.png
title: "cquarry"
description: "A standard-library Python package for reading and searching Calibre libraries, with a separate, opt-in write module."
permalink: /codex/cquarry/
---

<p class="codex-meta">Python (stdlib only) <span class="stack-sep">·</span> <span class="status">active</span></p>

A standard-library Python package for reading and searching Calibre's `metadata.db`. The default API is read-only; edits use the separate `cquarry.write` module.

This library powers **[CalibreQuarry](/codex/calibrequarry/)** (CLI/TUI), **[Hermitage](/codex/hermitage/)** (GTK4 Desktop Gallery), **[bindery-cli](/codex/bindery/)** (EPUB repair tool), and **[Carrel](/codex/carrel/)** (Web Reader), so those tools can share the same parser for metadata searches and virtual libraries.

Its recursive-descent parser covers exact and substring matches, Boolean logic, relative dates, custom columns, identifiers, and nested virtual libraries without starting Calibre. It doesn't evaluate Calibre template searches; dotted tag matching and regular expressions also have deliberate differences.

The write module can restore records from Calibre's trash, edit metadata, and manage custom columns. The shared helpers also give the frontend apps the same view of identifiers, authors, tags, and virtual libraries. See the [API documentation](https://github.com/VirInvictus/cquarry#readme) before writing to a library.

Not sure this is the tool for the job? [Which Calibre tool do I need?](/calibre-tools/) compares them.

<p class="codex-link"><a href="https://github.com/VirInvictus/cquarry">github.com/VirInvictus/cquarry →</a></p>
