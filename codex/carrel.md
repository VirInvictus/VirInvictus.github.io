---
layout: codex
image: /assets/img/og-card.png
title: "Carrel"
description: "A private web reading room for one Calibre library, with Calibre search and virtual libraries."
permalink: /codex/carrel/
---

<p class="codex-meta">CSS <span class="stack-sep">·</span> docs <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>

A carrel is a private desk in a library, and that is the whole design brief: no accounts, no sharing, no dashboard. One reader, ten thousand books, and an interface that stays out of the book's way. Built on [calibre-web](https://github.com/janeczku/calibre-web), it has since become a different program.

{% include carrel-library-plate.html %}

Carrel attaches Calibre's database read-only. There is no sign-in prompt: this is for one reader on a trusted setup, not a public library server. See the [deployment notes](https://github.com/VirInvictus/Carrel-calibre-web#running-it) before exposing it beyond your own machine or network.

**The search bar speaks Calibre.** Try `author:"King"` or a hierarchical tag like `tags:Fic.Fantasy`. Search uses [cquarry](/codex/cquarry/) for field names, Boolean queries and virtual libraries.

**Wings** are Calibre's virtual libraries, shown in the sidebar. Browse a nested category tree or press Ctrl+K to jump to a section. If nothing matches, the palette runs a search.

The theme stopped being a theme. Carrel owns its stylesheet now: ledger hairlines instead of cards, serif for prose, mono for labels and counts. Charts use a single colour ramp for magnitude and labels for identity.

Not sure this is the tool for the job? [Which Calibre tool do I need?](/calibre-tools/) compares them.

<p class="codex-link"><a href="https://github.com/VirInvictus/Carrel">github.com/VirInvictus/Carrel →</a></p>
<p class="codex-link"><a href="https://github.com/VirInvictus/Carrel-calibre-web">github.com/VirInvictus/Carrel-calibre-web →</a></p>
