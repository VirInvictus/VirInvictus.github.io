---
layout: codex
image: /assets/img/og-card.png
title: "bindery-cli"
seo_title: "Bindery CLI | Validate and Repair EPUBs"
description: "Check EPUBs and preview repairs from the command line. Bindery validates proposed fixes before writing, with optional Calibre library integration."
permalink: /codex/bindery/
---

<p class="codex-meta">Python (tqdm, vir-tui) <span class="stack-sep">·</span> epubcheck (default), epubveri (optional) <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>

Bindery checks the structure of EPUBs and proposes repairs for things like broken XHTML, invalid links, and damaged navigation. It validates candidate repairs with [EPUBCheck](https://github.com/w3c/epubcheck) by default; [epubveri](https://github.com/veripublica/epubveri) is an optional alternative.

## Start here

[Install bindery-cli and EPUBCheck](https://github.com/VirInvictus/bindery-cli#install), then try one book:

```sh
bindery repair book.epub
```

With no output path, this previews what Bindery would repair and leaves the original EPUB untouched.

{% include bindery-repair-plate.html %}

<div class="codex-plate">
  <img src="{{ '/assets/img/bindery-cli-sweep.webp' | relative_url }}" alt="bindery-cli's dry-run library sweep: per-book epubcheck results above a summary table ending in 'no files written'" loading="lazy">
</div>

## A whole library, or just one book

Use `bindery observe` for a library-wide report. Saving a repaired file or installing it back into Calibre is opt-in. Bindery uses [cquarry](/codex/cquarry/) for Calibre integration. See the [usage guide](https://github.com/VirInvictus/bindery-cli#readme) before enabling changes that remove content, such as page numbers or watermarks.

In a 7,764-book comparison of my library I looked at where EPUBCheck and epubveri disagreed. The [upstream discussion](https://github.com/veripublica/epubveri/issues/153#issuecomment-7398162685) records the fixes and the 33 test books that came out of the work.

Not sure this is the tool for the job? [Which Calibre tool do I need?](/calibre-tools/) compares them.

<p class="codex-link"><a href="https://github.com/VirInvictus/bindery-cli">github.com/VirInvictus/bindery-cli →</a></p>
