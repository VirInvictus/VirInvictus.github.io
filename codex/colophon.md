---
layout: codex
image: /assets/img/og-card.png
title: "Colophon"
description: "A native Linux statistics viewer for KOReader: imports a copy of the device's statistics database and draws its own Cairo charts, locally."
permalink: /codex/colophon/
---

<p class="codex-meta">Rust <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> Cairo <span class="stack-sep">·</span> SQLite <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>

Colophon is a native Linux viewer for [KOReader](https://koreader.rocks/) reading statistics. It imports a copy of `statistics.sqlite3`, never the live file. See when you read, compare pace across books, or use the per-page view to see where a book slowed you down.

<div class="codex-plate">
  <img src="{{ '/assets/img/colophon-per-book.webp' | relative_url }}" alt="Colophon's per-book view: a reading-stats table above the pace-through-the-book and reading-speed charts, all drawn in Cairo" loading="lazy">
</div>

You can supply individual book sidecars to place highlights and use KOReader’s own finished status. Colophon does not scan the device for them. A colophon is the note printers put at the end of a book, the book’s own record of its production; this turns that idea toward the reading.

<p class="codex-link"><a href="https://github.com/VirInvictus/Colophon">github.com/VirInvictus/Colophon →</a></p>
