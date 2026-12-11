---
layout: codex
image: /assets/img/og-card.png
title: "Docket"
description: "Plain-text task lists for Linux: a native GTK4 editor, clean-room faithful to the TaskPaper format."
permalink: /codex/docket/
---

<p class="codex-meta">Rust <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> GtkSourceView <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>

<div class="codex-plate">
  <img src="{{ '/assets/img/docket-dark.png' | relative_url }}" alt="Docket's start page: a working checklist, live searches, tags, and the sidebar" loading="lazy">
</div>

Plain-text task lists for Linux. Docket is a native GTK4 editor for the TaskPaper format: projects end with a colon, tasks start with a dash, notes are everything else, and `@tags` mark things up. Your files stay plain text that any editor can open; Docket makes them look, fold, and filter like an outliner without ever taking the text away from you. It sits beside [Atrium](/codex/atrium/) on purpose: an editor, never a task system.

Docket is a clean-room implementation of the TaskPaper 3 format, not a port of its source. The [README](https://github.com/VirInvictus/Docket#readme) credits the user guide and upstream libraries.

Fold a branch without changing the file, focus on one project, or filter by tag and date. Saved searches and tags live in the sidebar, and Archive Done moves finished tasks out of your working list. Docket reloads external edits and keeps its fold state outside the text file.

A Flatpak manifest ships alongside the native build.

<p class="codex-link"><a href="https://github.com/VirInvictus/Docket">github.com/VirInvictus/Docket →</a></p>
