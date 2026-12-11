---
layout: codex
image: /assets/img/og-card.png
title: "lattice-music"
description: "Check tags, artwork, and ReplayGain in a music library you keep on disk. Preview changes before applying them."
permalink: /codex/lattice/
---

<p class="codex-meta">Python <span class="stack-sep">·</span> mutagen <span class="stack-sep">·</span> ffmpeg <span class="stack-sep">·</span> <span class="status">active</span></p>

lattice-music is for people who keep their music library in folders. Start with a read-only health report to find incomplete tags, missing ReplayGain, and other gaps. It can also check audio integrity and cover art, find duplicates, make rule-based M3U playlists, and export the collection to SQLite.

{% include lattice-health-plate.html %}

## Reports first, edits when you ask

Reports leave audio alone. Explicit write modes cover retagging, ReplayGain, and reorganising files; they preview by default unless you pass `--apply`. Lyrics lookup is opt-in and contacts LRCLIB. See the [write-mode guide](https://github.com/VirInvictus/lattice-music#write-modes) before applying anything to the library.

Run `lattice` to browse the tools interactively, or use the [command-line examples](https://github.com/VirInvictus/lattice-music#usage) for scripts.

<p class="codex-link"><a href="https://github.com/VirInvictus/lattice-music">github.com/VirInvictus/lattice-music →</a></p>
