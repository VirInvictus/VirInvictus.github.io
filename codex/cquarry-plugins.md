---
layout: codex
image: /assets/img/og-card.png
title: "cquarry-plugins"
seo_title: "cquarry-plugins | The CalibreQuarry Plugin Collection"
description: "The plugin collection for CalibreQuarry: ports of kiwidude68's Calibre plugins alongside library-specific curation tools, verified before they run."
permalink: /codex/cquarry-plugins/
---

<p class="codex-meta">Python (stdlib) <span class="stack-sep">·</span> GPL-3 <span class="stack-sep">·</span> <span class="status">active</span></p>

CalibreQuarry's plugin system loads git-sourced tools from a manifest, and this repository is its collection: ports of kiwidude68's Calibre plugins (Quality Check, Extract ISBN, Find Duplicates, Count Pages, Modify EPUB, Manage Series, Resize Cover, Import List) alongside library-specific curation tools that started life as CalibreQuarry companion scripts, plus Tag Mapper, which was written here. Everything here is GPL-3, one plugin per directory, with upstream attribution carried per plugin.

## Start here

The host does the work. Install [CalibreQuarry](https://github.com/VirInvictus/CalibreQuarry#install), then list what the collection offers and preview before anything runs:

```sh
cquarry plugin list
cquarry plugin run extract_isbn --help
```

`plugin run` previews by default; writes need the same confirmation the host's own verbs need.

## Verified before trusted

A plugin declares its capabilities and the host and engine versions it needs in `cquarry-plugin.toml`. Verification runs the plugin against a scratch library and pins the result by content hash, so an approved plugin that changes underneath re-gates before it runs again. Reports stay read-only until a write plugin asks for the same backup and closed-Calibre guards every host write goes through.

## The ports

The kiwidude68 ports are one-to-one by intent: the same checks and the same options, rebuilt against cquarry instead of Calibre's own database layer, and tested against the upstream behaviour they replace. Where upstream and this collection disagree, the port records which one it follows.

<p class="codex-link"><a href="https://github.com/VirInvictus/cquarry-plugins">github.com/VirInvictus/cquarry-plugins →</a></p>
