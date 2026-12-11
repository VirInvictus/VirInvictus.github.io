---
layout: codex
image: /assets/img/og-card.png
title: "raindrop-cli"
description: "Manage Raindrop.io and Pinboard bookmarks from the terminal, with JSON output and additive sync."
permalink: /codex/raindrop-cli/
---

<p class="codex-meta">Python (stdlib only) <span class="stack-sep">·</span> <span class="status status--complete">complete</span></p>

Manage [Raindrop.io](https://raindrop.io/) and [Pinboard](https://pinboard.in) bookmarks from the terminal. List bookmarks, edit tags and collections, export through `--json`, or use `rd sync` to copy missing entries between the services.

<div class="codex-plate">
  <img src="{{ '/assets/img/raindrop-cli-list.webp' | relative_url }}" alt="raindrop-cli listing a collection: bookmark ids, titles, and URLs in designed ANSI colour, followed by account stats" loading="lazy">
</div>

Sync matches on normalised URLs and does not delete bookmarks. Choose the direction and collection or tag scope before syncing.

Use `--dry-run` to see proposed writes without making them. Large scoped changes and irreversible deletions ask for confirmation; sending one bookmark to Trash is recoverable. See the [README](https://github.com/VirInvictus/raindrop-cli#readme) for the full command list and how to open an archived copy.

<p class="codex-link"><a href="https://github.com/VirInvictus/raindrop-cli">github.com/VirInvictus/raindrop-cli →</a></p>
