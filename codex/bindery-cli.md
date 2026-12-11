---
layout: codex
image: /assets/img/og-card.png
title: "bindery-cli"
seo_title: "Bindery CLI | Validate and Repair EPUBs"
description: "Check EPUBs and preview repairs from the command line. Bindery validates proposed fixes before writing, with optional Calibre library integration."
permalink: /codex/bindery/
---

<p class="codex-meta">Python (tqdm, vir-tui) <span class="stack-sep">·</span> epubcheck (default), epubveri (optional) <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>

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

A command-line surgeon for malformed EPUBs. The fixes are deterministic and cover everything from simple XML violations (self-closing void elements, numeric entity conversion, `id` colon replacements) to complex structural repairs (unwrapping illegal HTML tags, duplicate `playOrder` rewriting). The repair gate uses epubcheck by default. A persistent Java daemon lets it validate thousands of books in minutes without the JVM startup penalty. `bindery config --oracle epubveri` selects the installed Rust validator for the repair gate and the library census. The census can compare finding IDs across validators. [epubcheck](https://github.com/w3c/epubcheck) · [epubveri](https://github.com/veripublica/epubveri)

Built to operate inside a Calibre library without breaking it, using **[cquarry](/codex/cquarry/)** for database integration (the same engine powering **[CalibreQuarry](/codex/calibrequarry/)** and **[Hermitage](/codex/hermitage/)**): the `--install-to-calibre` mode installs the repaired file atomically through cquarry's write module, re-registering the format row in a single transaction so the stored size stays truthful and Calibre regenerates its sidecar on next start (no external `calibredb` call involved), with a safe in-place fallback when the database cannot confirm the book. Opt-in lossy modes (`--strip-pagination`, `--strip-watermarks`, `--unwrap-illegal-tags`) go further, systematically removing baked-in page numbers, distributor stamps, and invalid HTML tags across an entire library, guarded by safety nets; since v0.45.0 the per-book JSON records carry the structured fix breakdown (the fixes list, NCX UID syncs, watermark refusals), so downstream audits read data instead of parsing summary substrings. It also includes text auditing, replacing the former standalone `oceanstrip` and `audit_epub` tools. The `bindery observe` census watches the whole library in one pass, and its final cycle marked the 1.0 release: zero fatal books left in the archive, every finding class in the census dispositioned, and a stability contract in the spec promising the flag surface stays additive from here. The post-1.0 patches keep landing inside that contract: the delimiter-damage repair (v1.1.0), the dead-font drop for converter-ghosted `@font-face` declarations (v1.2.0), and a run of reference-and-prune fixes through v1.2.8, all additive to the flag surface.

In a 7,764-book comparison of my library I looked at where EPUBCheck and epubveri disagreed. The [upstream discussion](https://github.com/veripublica/epubveri/issues/153#issuecomment-7398162685) records the fixes and the 33 test books that came out of the work.

<p class="codex-link"><a href="https://github.com/VirInvictus/bindery-cli">github.com/VirInvictus/bindery-cli →</a></p>
