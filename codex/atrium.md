---
layout: codex
image: /assets/img/og-card.png
title: "Atrium"
description: "A local Linux task manager with Simple and Builder modes, influenced by Things and OmniFocus and compatible with plain-text Org."
permalink: /codex/atrium/
---

<p class="codex-meta">Rust <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> tokio <span class="stack-sep">·</span> SQLite <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>

The native Linux task manager you grow into, not out of. Atrium takes cues from Things 3 and OmniFocus and can round-trip plain-text Org without asking you to open Emacs. Simple Mode keeps the day’s list in view. Builder Mode adds tools for dependencies, recurring projects, better scheduling, and review. Both show the same tasks.

{% include atrium-modes-plate.html %}

<div class="codex-plate">
  <img src="{{ '/assets/img/atrium-today.webp' | relative_url }}" alt="Atrium's Today view: six canonical lists in the sidebar, coloured tag pills, and the Area › Project chip on each row" loading="lazy">
</div>

Atrium keeps its data locally and imports Todoist CSV, Taskwarrior JSON, todo.txt and iCalendar tasks. Search supports expressions such as `tag:work AND is:overdue`. The [README](https://github.com/VirInvictus/Atrium#readme) covers commands, file formats and installation.

<p class="codex-link"><a href="https://github.com/VirInvictus/Atrium">github.com/VirInvictus/Atrium →</a></p>
