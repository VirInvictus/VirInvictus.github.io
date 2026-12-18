---
layout: codex
image: /assets/img/og-card.png
title: "Viaduct"
description: "A native Linux RSS reader inspired by Brent Simmons’ NetNewsWire, with local feeds, Inoreader, and self-hosted Miniflux support."
permalink: /codex/viaduct/
---

<p class="codex-meta">Rust <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> tokio <span class="stack-sep">·</span> WebKit <span class="stack-sep">·</span> <span class="status">active</span></p>

A Linux port of Brent Simmons’ [NetNewsWire](https://netnewswire.com/). Pick a feed, scan the article list, and read in the third pane. Keep feeds local, sync an Inoreader account, or point viaduct at a self-hosted Miniflux server.

<div class="codex-plate">
  <img src="{{ '/assets/img/viaduct-main.webp' | relative_url }}" alt="Viaduct's three-pane layout: feed sidebar with unread counts, article timeline, and the reading pane on the v3.0 flat Kanagawa design" loading="lazy">
</div>

Viaduct keeps subscriptions in OPML and supports common feed formats including RSS, Atom and JSON Feed. Miniflux support is full-featured (changed_after article windows, category folders, read/star sync, missing-article backfill). Inoreader login and initial subscription pull are implemented; the full live sync still awaits verification with an Inoreader Pro app registration. The article pane disables scripts and fetches images through the application rather than contacting the web directly.

Build Custom Smart Feeds out of saved rules, import or export OPML, and switch to Reader View when you want less chrome. Viaduct uses plain GTK4 with [vir-gtk](/codex/vir-gtk/) for the desktop and keeps NetNewsWire’s reading themes. The [README](https://github.com/VirInvictus/Viaduct#readme) covers the native build and Flatpak manifest.

<p class="codex-link"><a href="https://github.com/VirInvictus/Viaduct">github.com/VirInvictus/Viaduct →</a></p>
