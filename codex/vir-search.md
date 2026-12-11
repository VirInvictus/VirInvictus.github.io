---
layout: codex
image: /assets/img/og-card.png
title: "vir-search"
description: "A shared Rust library for Calibre-style search syntax in Atrium, Conservatory and Viaduct."
permalink: /codex/vir-search/
---

<p class="codex-meta">Rust <span class="stack-sep">·</span> <span class="status status--complete">complete</span></p>

This Rust library turns a search like `tag:work AND is:overdue` into a structured query the application can run. The syntax comes from Calibre.

Extracted from `atrium-search` and `conservatory-search`, it carries the lexer, the generic recursive-descent parser, the ranking heuristics, and the date-range resolvers used by **[Atrium](/codex/atrium/)**, **[Conservatory](/codex/conservatory/)**, and **[Viaduct](/codex/viaduct/)**.

Each app supplies its own field names, states and sort keys, so they can share the syntax without sharing a database.

<p class="codex-link"><a href="https://github.com/VirInvictus/vir-search">github.com/VirInvictus/vir-search →</a></p>
