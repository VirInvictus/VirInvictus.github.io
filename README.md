---
layout: default
image: /assets/img/og-card.png
title: Vir Invictus
description: Brandon LaRocque. Programmer, curator, former chef. Native Linux desktop work in Rust and C, local-first by default.
permalink: /
---

<header class="masthead">
  <span class="masthead__glint" aria-hidden="true"></span>
  <h1 class="masthead__title">VIR <span class="dot">·</span> INVICTVS</h1>
  <p class="masthead__exlibris">Ex libris Brandon LaRocque</p>
</header>

<p class="sigils">
  <span class="sigils__ornament">❦</span>
  programmer
  <span class="sigils__sep">·</span> curator
  <span class="sigils__sep">·</span> former chef
  <span class="sigils__ornament">❦</span>
</p>

<p class="writing-topline"><a href="#dispatches">writing · the dispatches</a></p>

<p class="canon-topline"><a href="{{ '/canon/' | relative_url }}">the canon · the shelf of what built me</a></p>

<p class="influences-topline"><a href="{{ '/influences/' | relative_url }}">the influences · the hands behind the shelf</a></p>

<p class="stacks-topline"><a href="{{ '/stacks/' | relative_url }}">the stacks · ten thousand books, counted</a></p>

<p class="annals-topline"><a href="{{ '/patchnotes/' | relative_url }}">the annals · every release, logged nightly</a></p>

## I. On the Author
{: #on-the-author}

<div markdown="1" class="dropcap">
I came to this work late. I spent nearly twenty years in restaurants and mining camps before picking up *The C Programming Language*. I read it at night between shifts because the cover looked serious and I wanted to know what serious looked like. I study computer engineering now; the paperwork is catching up to the practice.
</div>

By temperament I am an archivist. I keep a private Calibre library, a music collection sorted by hand, and an RSS spool I read every morning. Friends have called the practice *shadow librarianship*. The catalogue is my own, kept on my own disks and indexed by my own tools. Most of what I build grew out of looking after those collections.

I build for Linux, in Rust and GTK4, C with Meson, and Python where the standard library reaches. Local-first is the default. I like a plain file I can open in another editor, a database I can back up, and a dry run I can read before I let anything write. I use [dragon-agents]({{ '/codex/dragon-agents/' | relative_url }}) for research, review, and release checks in ZCode and Codex. A machine cannot argue its way past a borrow checker, and I wired my workflow so that I cannot either.

The site is named *Vir Invictus*, *the unconquered*. I picked it a long time ago and it stuck. I am open to work. I like hard, unglamorous systems maintenance and building reliable tools for other people's data. Write to [larocque.brandon+outreach@gmail.com](mailto:larocque.brandon+outreach@gmail.com).

**Start with the writing:** In [The Dig]({{ '/2026/09/28/the-dig-five-months-of-opends.html' | relative_url }}) I take apart two *Dark Sun* games. In [The Arithmetic of Enough]({{ '/2026/10/02/the-arithmetic-of-enough.html' | relative_url }}) I explain why I give the tools away.

<p class="ornament ornament--fleuron">❦</p>

## II. The Collection
{: #the-collection}

Native Linux desktop software sits at the centre, with games, KOReader companions, and small utilities at the edges. The [Annals]({{ '/patchnotes/' | relative_url }}) holds the release numbers and dates.

### Selected work

Six starting points for the engineering behind the collection:

- [CalibreQuarry]({{ '/codex/calibrequarry/' | relative_url }}) — library-scale data auditing and safe database tooling.
- [bindery-cli]({{ '/codex/bindery/' | relative_url }}) — EPUB repair with validation before replacement.
- [OpenDS]({{ '/codex/opends/' | relative_url }}) — bytecode disassembly, binary formats, and reverse engineering.
- [Framework]({{ '/codex/framework/' | relative_url }}) — native C document viewing across rendering backends.
- [Conservatory]({{ '/codex/conservatory/' | relative_url }}) — Rust desktop audio, persistence, and playback integration.
- [dragon-agents]({{ '/codex/dragon-agents/' | relative_url }}) — agent routing, bounded writes, and release review.

### Applications

<div class="codex-grid">
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 001</span>
<h3><a href="{{ '/codex/atrium/' | relative_url }}">Atrium</a></h3>
<p class="codex-meta">Rust <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> tokio <span class="stack-sep">·</span> SQLite <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>
</div>
<div class="codex-plate">
<img src="{{ '/assets/img/atrium-today.webp' | relative_url }}" alt="Atrium's Today view: six canonical lists in the sidebar, coloured tag pills, and the Area › Project chip on each row" loading="lazy">
</div>
<p class="card-desc">The native Linux task manager you grow into, not out of. An Org-mode app wearing a Things 3 / OmniFocus disguise: UUIDs on every node, plain-text round-trip, deadlines and schedules and contexts as first-class data, in a fast GTK4 surface styled by vir-gtk that never asks you to open Emacs, with search powered by vir-search.</p>
<p class="card-link-container"><a href="{{ '/codex/atrium/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 002</span>
<h3><a href="{{ '/codex/docket/' | relative_url }}">Docket</a></h3>
<p class="codex-meta">Rust <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> GtkSourceView <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>
</div>
<div class="codex-plate">
<img src="{{ '/assets/img/docket-dark.png' | relative_url }}" alt="Docket's start page: a working checklist, live searches, tags, and the sidebar" loading="lazy">
</div>
<p class="card-desc">A plain-text task editor, clean-room faithful to the TaskPaper format: projects end with a colon, tasks start with a dash, and the files stay plain text any editor can open. Folding, live queries, and the reference's structural commands in a GTK4 surface.</p>
<p class="card-link-container"><a href="{{ '/codex/docket/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 003</span>
<h3><a href="{{ '/codex/viaduct/' | relative_url }}">Viaduct</a></h3>
<p class="codex-meta">Rust <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> tokio <span class="stack-sep">·</span> WebKit <span class="stack-sep">·</span> <span class="status">active</span></p>
</div>
<div class="codex-plate">
<img src="{{ '/assets/img/viaduct-main.webp' | relative_url }}" alt="Viaduct's three-pane layout: feed sidebar with unread counts, article timeline, and the reading pane on the v3.0 flat Kanagawa design" loading="lazy">
</div>
<p class="card-desc">A Linux port of Brent Simmons\' <a href="https://netnewswire.com/">NetNewsWire</a> RSS reader: a headless core and a GTK4 front end styled by vir-gtk, smart feeds parsed by vir-search.</p>
<p class="card-link-container"><a href="{{ '/codex/viaduct/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 004</span>
<h3><a href="{{ '/codex/framework/' | relative_url }}">Framework</a></h3>
<p class="codex-meta">C <span class="stack-sep">·</span> Meson <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> MuPDF <span class="stack-sep">·</span> DjVuLibre <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>
</div>
<div class="codex-plate">
<img src="{{ '/assets/img/framework-viewer.webp' | relative_url }}" alt="Framework rendering a 168-page PDF with the table-of-contents sidebar open and two pages visible in the scroll" loading="lazy">
</div>
<p class="card-desc">A native Linux document viewer for <strong>PDF, DjVu, CBZ, CB7, CBT, CBR, XPS, EPUB, FB2, MOBI, AZW3, TXT, and Markdown</strong>: the gap between feature-heavy clients (Okular) and bare MuPDF wrappers, a SumatraPDF-shaped experience for Linux.</p>
<p class="card-link-container"><a href="{{ '/codex/framework/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 005</span>
<h3><a href="{{ '/codex/raindrop-cli/' | relative_url }}">raindrop-cli</a></h3>
<p class="codex-meta">Python (stdlib only) <span class="stack-sep">·</span> <span class="status status--complete">complete</span></p>
</div>
<div class="codex-plate">
<img src="{{ '/assets/img/raindrop-cli-list.webp' | relative_url }}" alt="raindrop-cli output showing bookmarked links" loading="lazy">
</div>
<p class="card-desc">Dependency-free CLI for raindrop.io and pinboard. Full REST API coverage over stdlib <code>urllib</code>; designed ANSI for humans and <code>--json</code> for scripts and agents, typed errors, rate-limit backoff, <code>--dry-run</code> on every write, blast-radius-gated confirmation prompts, and a two-way additive sync between the two services.</p>
<p class="card-link-container"><a href="{{ '/codex/raindrop-cli/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 006</span>
<h3><a href="{{ '/codex/vir-gtk/' | relative_url }}">vir-gtk</a></h3>
<p class="codex-meta">Rust <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> <span class="status status--complete">complete</span></p>
</div>
<p class="card-desc">A standalone Rust library extracting the shared GTK4 styling and D-Bus portal interaction layer for the VirInvictus desktop suite: the Kanagawa stylesheet and portal plumbing behind its apps, libadwaita removed.</p>
<p class="card-link-container"><a href="{{ '/codex/vir-gtk/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 007</span>
<h3><a href="{{ '/codex/vir-search/' | relative_url }}">vir-search</a></h3>
<p class="codex-meta">Rust <span class="stack-sep">·</span> <span class="status status--complete">complete</span></p>
</div>
<p class="card-desc">A domain-agnostic Rust library for parsing Calibre-style search expressions into a typed AST. It provides the lexer, generic recursive-descent parser, and date-range resolvers shared by Atrium, Conservatory, and Viaduct.</p>
<p class="card-link-container"><a href="{{ '/codex/vir-search/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 008</span>
<h3><a href="{{ '/codex/quire/' | relative_url }}">Quire</a></h3>
<p class="codex-meta">Rust <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> numbat <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>
</div>
<div class="codex-plate">
<img src="{{ '/assets/img/quire-welcome.webp' | relative_url }}" alt="Quire's welcome sheet: the tour with live answers in a right-hand results column" loading="lazy">
</div>
<p class="card-desc">A soulver-style notepad calculator: prose and math share one plain-text sheet and every expression answers in a right-hand results column, with dimension-checked units, currency, and line references that renumber themselves.</p>
<p class="card-link-container"><a href="{{ '/codex/quire/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 025</span>
<h3><a href="{{ '/codex/commonplace/' | relative_url }}">Commonplace</a></h3>
<p class="codex-meta">Rust <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>
</div>
<p class="card-desc">The notational velocity line, ported to linux: one search field finds notes and becomes them when nothing matches, over a plain folder of files. The engine speaks nvALT's exact query semantics with no inverted index by design, the cli drives it with twelve verbs, and the gtk4 shell carries the search field, the live list, and the file watching.</p>
<p class="card-link-container"><a href="{{ '/codex/commonplace/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
</div>

### Books & Calibre

<div class="codex-grid">
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 009</span>
<h3><a href="{{ '/codex/hermitage/' | relative_url }}">Hermitage</a></h3>
<p class="codex-meta">Python 3.14+ (pip) <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>
</div>
<div class="codex-plate">
<img src="{{ '/assets/img/hermitage-gallery.webp' | relative_url }}" alt="Hermitage's cover-art grid filtered to a virtual library, with the Wing sidebar open and the search bar showing the active expression" loading="lazy">
</div>
<p class="card-desc">Built for the single user who wants a modern desktop experience over a Calibre library without Docker or a web auth layer in the way, powered by cquarry.</p>
<p class="card-link-container"><a href="{{ '/codex/hermitage/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 010</span>
<h3><a href="{{ '/codex/calibrequarry/' | relative_url }}">CalibreQuarry</a></h3>
<p class="codex-meta">Python <span class="stack-sep">·</span> cquarry <span class="stack-sep">·</span> vir-tui <span class="stack-sep">·</span> <span class="status">active</span></p>
</div>
<div class="codex-plate">
<img src="{{ '/assets/img/calibrequarry-stats.webp' | relative_url }}" alt="CalibreQuarry's --stats output: hierarchical dot-taxonomy tag counts, series with book totals, publishers, languages, and recent additions" loading="lazy">
</div>
<p class="card-desc">A terminal toolkit for Calibre: search the catalogue, check for missing covers and series gaps, and review new books before importing them. Reports are read-only; editing is a separate set of commands.</p>
<p class="card-link-container"><a href="{{ '/codex/calibrequarry/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 011</span>
<h3><a href="{{ '/codex/bindery/' | relative_url }}">bindery-cli</a></h3>
<p class="codex-meta">Python (tqdm, vir-tui) <span class="stack-sep">·</span> epubcheck (default), epubveri (optional) <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>
</div>
<div class="codex-plate">
<img src="{{ '/assets/img/bindery-cli-sweep.webp' | relative_url }}" alt="bindery-cli's dry-run library sweep: per-book epubcheck results above a summary table ending in 'no files written'" loading="lazy">
</div>
<p class="card-desc">A command-line surgeon for malformed EPUBs. Evaluates thousands of books in minutes, repairing structural defects, unwrapping illegal HTML markup, and auditing for content damage (OCR, wrong-language tags) before swapping the fixed formats natively into your Calibre database via cquarry. The <code>bindery observe</code> census validates the whole library in one warm-JVM pass and writes a versioned artifact for downstream audits.</p>
<p class="card-link-container"><a href="{{ '/codex/bindery/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 012</span>
<h3><a href="{{ '/codex/cquarry/' | relative_url }}">cquarry</a></h3>
<p class="codex-meta">Python (stdlib only) <span class="stack-sep">·</span> <span class="status">active</span></p>
</div>
<p class="card-desc">A standard-library Python package for reading and searching a Calibre library. Reads are the default; the separate <code>cquarry.write</code> module provides opt-in edits.</p>
<p class="card-link-container"><a href="{{ '/codex/cquarry/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 013</span>
<h3><a href="{{ '/codex/carrel/' | relative_url }}">Carrel</a></h3>
<p class="codex-meta">CSS <span class="stack-sep">·</span> docs <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>
</div>
<p class="card-desc">A single-user reading room for a curated calibre library: ok-lab accessible typography, no login, <code>metadata.db</code> attached read-only, and a search bar that speaks Calibre's own expression language. The code rides in the companion fork.</p>
<p class="card-link-container"><a href="{{ '/codex/carrel/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
</div>
### Music & Audio

<div class="codex-grid">
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 014</span>
<h3><a href="{{ '/codex/conservatory/' | relative_url }}">Conservatory</a></h3>
<p class="codex-meta">Rust <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> libmpv <span class="stack-sep">·</span> SQLite <span class="stack-sep">·</span> <span class="status">active</span></p>
</div>
<div class="codex-plate">
<img src="{{ '/assets/img/conservatory-library.webp' | relative_url }}" alt="Conservatory's music library: three Columns UI facet panes over genre, album artist, and album, above a rated track list and the player bar" loading="lazy">
</div>
<p class="card-desc">Conservatory owns the music, podcast, and audiobook files on disk; the database is truth and the folder tree is a projection of it. Browsing is foobar2000-style facets; playback runs through libmpv from one queue. The surface is vir-gtk's flat Kanagawa on plain GTK4; vir-search drives the search expression grammar.</p>
<p class="card-link-container"><a href="{{ '/codex/conservatory/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 015</span>
<h3><a href="{{ '/codex/lattice/' | relative_url }}">lattice-music</a></h3>
<p class="codex-meta">Python <span class="stack-sep">·</span> mutagen <span class="stack-sep">·</span> ffmpeg <span class="stack-sep">·</span> <span class="status">active</span></p>
</div>
<div class="codex-plate">
<img src="{{ '/assets/img/lattice-music-tui.webp' | relative_url }}" alt="lattice-music's curses TUI: a bordered menu grouped into Library, Integrity, Artwork, Metadata, and Settings sections" loading="lazy">
</div>
<p class="card-desc">Tooling for music collectors who keep the filesystem as the source of truth. Library-tree visualisation across artist / album / track / rating / genre.</p>
<p class="card-link-container"><a href="{{ '/codex/lattice/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 016</span>
<h3><a href="{{ '/codex/deadbeef-cui/' | relative_url }}">deadbeef-cui</a></h3>
<p class="codex-meta">C <span class="stack-sep">·</span> GTK3 <span class="stack-sep">·</span> <span class="status status--complete">complete</span></p>
</div>
<div class="codex-plate">
<img src="{{ '/assets/img/deadbeef-cui-facets.webp' | relative_url }}" alt="deadbeef-cui's three facet columns narrowing genre, album artist, and album above the playlist, with cover art and a waveform seekbar" loading="lazy">
</div>
<p class="card-desc">A faceted-browser plugin for the <a href="https://deadbeef.sourceforge.io/">DeaDBeeF</a> music player, bringing foobar2000-style Columns UI / Facets to Linux.</p>
<p class="card-link-container"><a href="{{ '/codex/deadbeef-cui/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
</div>

### KOReader

<div class="codex-grid">
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 017</span>
<h3><a href="{{ '/codex/colophon/' | relative_url }}">Colophon</a></h3>
<p class="codex-meta">Rust <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> Cairo <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>
</div>
<div class="codex-plate">
<img src="{{ '/assets/img/colophon-per-book.webp' | relative_url }}" alt="Colophon rendering reading statistics with Cairo charts" loading="lazy">
</div>
<p class="card-desc">Native statistics viewer for KOReader. Imports a copy of <code>statistics.sqlite3</code>, draws its own Cairo charts, surfaces the analytics the reader itself never shows.</p>
<p class="card-link-container"><a href="{{ '/codex/colophon/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 018</span>
<h3><a href="{{ '/codex/saforums/' | relative_url }}">saforums</a></h3>
<p class="codex-meta">Lua <span class="stack-sep">·</span> KOReader <span class="stack-sep">·</span> <span class="status">active</span></p>
</div>
<p class="card-desc">Read the Something Awful Forums on your e-reader: login with persisted cookies, forum index and bookmark shelf with unread counts, and continue-at-unread, rendered as native koreader post cards. Screen-scraped by a written contract, tested against synthetic fixtures.</p>
<p class="card-link-container"><a href="{{ '/codex/saforums/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 019</span>
<h3><a href="{{ '/codex/dead-reckoning/' | relative_url }}">Dead Reckoning</a></h3>
<p class="codex-meta">Lua <span class="stack-sep">·</span> <span class="status status--complete">complete</span></p>
</div>
<p class="card-desc">Navigation-cockpit preset for KOReader's bookends plugin: session pace, chapter ETA, projected finish date, and chapter ticks on the progress bar.</p>
<p class="card-link-container"><a href="{{ '/codex/dead-reckoning/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 020</span>
<h3><a href="{{ '/codex/kobo-style-sleepscreen-banner/' | relative_url }}">Sleepscreen Banner</a></h3>
<p class="codex-meta">Lua <span class="stack-sep">·</span> <span class="status status--complete">complete</span></p>
</div>
<p class="card-desc">KOReader user patch: redraws the sleep screen as a Kobo-style floating card over your cover, with a random highlight as a pull-quote. A prettified fork of zenixlabs' patch.</p>
<p class="card-link-container"><a href="{{ '/codex/kobo-style-sleepscreen-banner/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 021</span>
<h3><a href="{{ '/codex/1-timezone/' | relative_url }}">1-timezone</a></h3>
<p class="codex-meta">Lua <span class="stack-sep">·</span> <span class="status status--complete">complete</span></p>
</div>
<p class="card-desc">KOReader user patch: forces a correct POSIX timezone inside the process (<code>setenv</code> + <code>tzset</code>), fixing the clock, time sync, and autowarmth on framework-less installs where no <code>TZ</code> is set.</p>
<p class="card-link-container"><a href="{{ '/codex/1-timezone/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
</div>

### Games & Engines

<div class="codex-grid">
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 022</span>
<h3><a href="{{ '/codex/hearthfall/' | relative_url }}">Hearthfall</a></h3>
<p class="codex-meta">Python <span class="stack-sep">·</span> Textual <span class="stack-sep">·</span> <span class="status">active</span></p>
</div>
<div class="codex-plate">
<img src="{{ '/assets/img/hearthfall-run.webp' | relative_url }}" alt="Hearthfall's terminal UI showing a map and clan statistics" loading="lazy">
</div>
<p class="card-desc">Grimdark clan-survival for the terminal. Seasonal turns, a fog-black map, and a finite clan split between foraging, exploring, and war. The engine is stdlib-only pure logic with no i/o and no rendering, driveable from a repl; every draw goes through one seeded RNG, so a seed replays a run exactly.</p>
<p class="card-link-container"><a href="{{ '/codex/hearthfall/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
</div>

### The Foundry

<div class="codex-grid">
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 023</span>
<h3><a href="{{ '/codex/dragon-agents/' | relative_url }}">dragon-agents</a></h3>
<p class="codex-meta">Markdown <span class="stack-sep">·</span> Python (stdlib) <span class="stack-sep">·</span> <span class="status">active</span></p>
</div>
<p class="card-desc">ZCode and Codex editions for mapping repositories, checking claims, and auditing releases. Each edition has its own roster and rules for what its agents may write.</p>
<p class="card-link-container"><a href="{{ '/codex/dragon-agents/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
<div class="codex-card">
<div class="card-header">
<span class="codex-num">No. 024</span>
<h3><a href="{{ '/codex/annals/' | relative_url }}">annals</a></h3>
<p class="codex-meta">Python (stdlib only) <span class="stack-sep">·</span> <span class="status">active</span></p>
</div>
<p class="card-desc">The codex's own bookkeeper: every release and commit across the collection, rendered nightly into one reproducible ledger. Its published output is the patchnotes page and the ledger line below.</p>
<p class="card-link-container"><a href="{{ '/codex/annals/' | relative_url }}" class="card-link">View Details &rarr;</a></p>
</div>
</div>

### The rest of the codex

The collection keeps twelve more volumes on the shelf, each with its own page: [AudiobookTools]({{ '/codex/audiobooktools/' | relative_url }}), [Catagotchi]({{ '/codex/catagotchi/' | relative_url }}), [crash-course]({{ '/codex/crash-course/' | relative_url }}), [Haveli]({{ '/codex/haveli/' | relative_url }}), [Hearth]({{ '/codex/hearth/' | relative_url }}), [hex]({{ '/codex/hex/' | relative_url }}), [opends]({{ '/codex/opends/' | relative_url }}), [project-void]({{ '/codex/project-void/' | relative_url }}), [project-yeschef]({{ '/codex/project-yeschef/' | relative_url }}), [Topograph]({{ '/codex/topograph/' | relative_url }}), [vir-tui]({{ '/codex/vir-tui/' | relative_url }}), and [whisker-street]({{ '/codex/whisker-street/' | relative_url }}). The [cquarry-plugins](https://github.com/VirInvictus/cquarry-plugins) collection adds ISBN checks, duplicate detection, and metadata cleanup to [CalibreQuarry]({{ '/codex/calibrequarry/' | relative_url }}).

<!-- The front-page ledger line: written nightly by the annals repo to
_includes/ledger.md. Generator-owned; never hand-edit the include. -->
{% include ledger.md %}

<p class="ornament ornament--fleuron">❦</p>

## III. Dispatches
{: #dispatches}

[Subscribe via Atom]({{ '/feed.xml' | relative_url }}).

<ul class="post-list">
  {% for post in site.posts %}
  <li>
    <time class="post-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </li>
  {% endfor %}
</ul>

<p>If any of this saved you time, the tip jar lives at <a href="https://github.com/sponsors/VirInvictus">GitHub Sponsors</a>; Liberapay (<a href="https://liberapay.com/bdkl">liberapay.com/bdkl</a>) and bitcoin (<code>bc1qkge6zr45tzqfwfmvma2ylumt6mg7wlwmhr05yv</code>) ride along in the <a href="https://github.com/VirInvictus">profile's support section</a>.</p>
