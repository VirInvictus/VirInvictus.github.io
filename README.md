---
layout: default
image: /assets/img/og-card.png
title: Vir Invictus
seo_title: "Vir Invictus · Brandon LaRocque | Linux & Calibre Tools"
description: "Brandon LaRocque builds Calibre library tools, EPUB repair software, and native Linux apps, and writes about reverse-engineering Dark Sun."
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

<p class="writing-topline"><a href="#the-collection">selected work</a> · <a href="{{ '/codex/' | relative_url }}">software catalogue</a></p>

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

### Tools for a Calibre library

[Which Calibre tool do I need?]({{ '/calibre-tools/' | relative_url }})

[CalibreQuarry]({{ '/codex/calibrequarry/' | relative_url }}) is where I start when I want to know what needs attention in my library. Check for missing covers or gaps in a series, search the catalogue, and review new books before importing them. Reports don't change the library.

- [bindery-cli]({{ '/codex/bindery/' | relative_url }}): check EPUBs and validate proposed repairs before replacing files.
- [Carrel]({{ '/codex/carrel/' | relative_url }}): browse and read a Calibre library in a browser, with the catalogue opened read-only. [Source and setup](https://github.com/VirInvictus/Carrel-calibre-web).
- [cquarry]({{ '/codex/cquarry/' | relative_url }}): the Python library underneath, for reading and searching Calibre catalogues with writes kept separate.

[CalibreQuarry plugins]({{ '/codex/cquarry-plugins/' | relative_url }}) add ISBN extraction, duplicate detection, and quality checks. [Hermitage]({{ '/codex/hermitage/' | relative_url }}) is the desktop option if you'd rather browse your covers than use the terminal.

<figure class="codex-plate calibre-plate">
  <a href="{{ '/assets/img/calibrequarry-stats.webp' | relative_url }}"><img src="{{ '/assets/img/calibrequarry-stats.webp' | relative_url }}" width="1010" height="1105" alt="Full-size CalibreQuarry screenshot: library statistics grouped by tag, series, publisher, and language" loading="lazy"></a>
</figure>

### Selected work

[**Framework**]({{ '/codex/framework/' | relative_url }}) is a native Linux viewer for PDFs, DjVu files, comics, and ebooks. I wanted something closer to SumatraPDF than an office suite.

[**OpenDS**]({{ '/codex/opends/' | relative_url }}) takes apart SSI's two *Dark Sun* games. The tools can read game assets, inspect saves, and disassemble and reassemble scripts without waiting for a replacement engine. [The Dig]({{ '/2026/09/28/the-dig-five-months-of-opends.html' | relative_url }}) is the story of the first five months.

**From the Mac to Linux:** [Viaduct]({{ '/codex/viaduct/' | relative_url }}) brings NetNewsWire to Linux. [Quire]({{ '/codex/quire/' | relative_url }}) takes after Soulver, [Docket]({{ '/codex/docket/' | relative_url }}) follows TaskPaper 3, and [Commonplace]({{ '/codex/commonplace/' | relative_url }}) draws on nvALT and nvUltra. [Atrium]({{ '/codex/atrium/' | relative_url }}) pairs the simplicity of Things with OmniFocus-style reviews and perspectives.

**Music and bookmarks:** [lattice-music]({{ '/codex/lattice/' | relative_url }}) for checking tags and organising music files, [deadbeef-cui]({{ '/codex/deadbeef-cui/' | relative_url }}) for browsing music by genre, artist, and album in DeaDBeeF, and [raindrop-cli]({{ '/codex/raindrop-cli/' | relative_url }}) for bookmarks at the terminal.

[Browse the full software catalogue]({{ '/codex/' | relative_url }}).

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
