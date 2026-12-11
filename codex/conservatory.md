---
layout: codex
image: /assets/img/og-card.png
title: "Conservatory"
description: "Browse, organise, and play music, podcasts, and audiobooks on Linux from one library and one queue."
permalink: /codex/conservatory/
---

<p class="codex-meta">Rust <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> libmpv <span class="stack-sep">·</span> SQLite <span class="stack-sep">·</span> <span class="status">active</span></p>

<div class="codex-plate">
  <img src="{{ '/assets/img/conservatory-library.webp' | relative_url }}" alt="Conservatory's music library: three Columns UI facet panes over genre, album artist, and album, above a rated track list and the player bar" loading="lazy">
</div>

Conservatory owns the music, podcast, and audiobook files on disk and renders them through a foobar2000 Columns UI browse surface; playback runs on a libmpv engine that carries all three media types from one queue. The design brief is **Calibre for audio**.

## Browse and play

Browse by genre, artist, or album, save useful views as Perspectives, and queue music, podcasts and audiobooks together. The player supports gapless album playback, ReplayGain and EQ. The podcast tools came from Belfry; they now live here.

## Organise files on disk

The library database decides how files are organised. Moving an album in Conservatory moves its files to match. Tag edits can be written back into the files, and moves are journalled for undo and recovery. Search uses [vir-search](/codex/vir-search/); the CLI also checks tags, cover art and duplicates, and imports or exports M3U playlists.

Last.fm and ListenBrainz scrobbling are off by default. The [project docs](https://github.com/VirInvictus/Conservatory#readme) cover playback, file moves and configuration.

<p class="codex-link"><a href="https://github.com/VirInvictus/Conservatory">github.com/VirInvictus/Conservatory →</a></p>
