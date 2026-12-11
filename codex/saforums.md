---
layout: codex
image: /assets/img/og-card.png
title: "saforums.koplugin"
description: "Read the Something Awful Forums on an e-ink reader: a KOReader plugin for lurkers, built on a screen-scraping contract and native widgets."
permalink: /codex/saforums/
---

<p class="codex-meta">Lua <span class="stack-sep">·</span> KOReader <span class="stack-sep">·</span> <span class="status">active</span></p>

Read the Something Awful Forums on an e-ink reader. A KOReader plugin built for the lurker's loop: log in once with persisted session cookies (or import a desktop browser's), browse the forum index and a bookmark shelf with unread counts, and continue any bookmarked thread at the first unseen post. Holding a bookmark marks the thread unread again. Posting stays in Awful on the phone by design; this is a reading client, and nothing it does clutters the reading history.

KOReader’s own widgets render each post as a grayscale card, with unread counts and the end-of-thread frog. There’s no separate browser or generated file to manage.

The plugin reads the forum’s pages rather than using an API. Continuing a thread can mark posts read; it does not post replies. The README explains installation and the scraper tests use synthetic fixtures.

<p class="codex-link"><a href="https://github.com/VirInvictus/saforums.koplugin">github.com/VirInvictus/saforums.koplugin →</a></p>
