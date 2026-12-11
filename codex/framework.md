---
layout: codex
image: /assets/img/og-card.png
title: "Framework"
seo_title: "Framework | Linux Document Viewer"
description: "A native Linux reader for PDFs, comics, ebooks, and text, with continuous scrolling and adjustable reading layouts."
permalink: /codex/framework/
---

<p class="codex-meta">C <span class="stack-sep">·</span> Meson <span class="stack-sep">·</span> GTK4 <span class="stack-sep">·</span> MuPDF <span class="stack-sep">·</span> DjVuLibre <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>

A native document viewer for Linux in the spirit of SumatraPDF. Open PDFs, DjVu, XPS, comics, ebooks, and plain text without bringing a full library manager along. Framework is a viewer: no annotations, conversion, or catalogue.

<div class="codex-plate">
  <img src="{{ '/assets/img/framework-viewer.webp' | relative_url }}" alt="Framework rendering a 168-page PDF with the table-of-contents sidebar open and two pages visible in the scroll" loading="lazy">
</div>

Use continuous scroll and text search for PDFs, or switch between facing pages, right-to-left manga, and a continuous Webtoon strip for comics. Framework can reload a recompiled LaTeX or Typst PDF and keep your place; this only applies to fixed-layout documents.

EPUB, MOBI, AZW3, FB2, text and Markdown can reflow with adjustable typography and reading themes. EPUB and supported Kindle books can keep their publisher’s styles and fonts. The ebook view strips active content and cannot reach the network; where supported, Linux Landlock further restricts filesystem execution and creation. See the [README](https://github.com/VirInvictus/Framework#readme) for the full format list, Flatpak manifest, and credit for the borrowed rendering and reading ideas.

<p class="codex-link"><a href="https://github.com/VirInvictus/Framework">github.com/VirInvictus/Framework →</a></p>
