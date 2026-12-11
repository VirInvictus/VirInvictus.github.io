---
layout: codex
image: /assets/img/og-card.png
title: "Quire"
description: "A Soulver-style notepad calculator for Linux: prose and math share one plain-text sheet, and every expression answers on its own line in a results column."
permalink: /codex/quire/
---

<p class="codex-meta">Rust <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> <span class="status">shipping</span></p>

<div class="codex-plate">
  <img src="{{ '/assets/img/quire-welcome.webp' | relative_url }}" alt="Quire's welcome sheet: the tour with live answers in a right-hand column" loading="lazy">
</div>

A [Soulver](https://soulver.app/)-style notepad calculator for Linux: prose and math share one plain-text sheet, with answers in the right column. The sheet is the file, saved as plain text.

Write `15% of 200` or `50 apples at 3 each` and get an answer beside the line. Name a value and reuse it later, or build a summary at the top that refers to the lines below. Quire checks units and underlines errors on the line that produced them. Currency conversions use cached ECB rates after the first fetch; offline rates are only as recent as the cache.

The menu ships worked templates (a mortgage walkthrough whose summary cites its own derivation, a freelance invoice with discount and VAT, a budget with variance, a portfolio, a trip planner, a scientist's lab notebook), and `quire-cli` turns any sheet into its answers column as text or JSON for terminals and agents.

`quire-eval` is the UI-free engine shared by `quire-cli` and `quire`, a plain GTK4 app with no libadwaita, styled by [vir-gtk](/codex/vir-gtk/) like the rest of the collection.

<p class="codex-link"><a href="https://github.com/VirInvictus/Quire">github.com/VirInvictus/Quire →</a></p>
