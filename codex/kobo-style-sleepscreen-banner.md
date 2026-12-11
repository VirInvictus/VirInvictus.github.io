---
layout: codex
image: /assets/img/og-card.png
title: "Kobo-style Sleepscreen Banner"
description: "A KOReader user patch that redraws the stock sleep screen as a Kobo-lockscreen-style floating card over your book cover."
permalink: /codex/kobo-style-sleepscreen-banner/
---

<p class="codex-meta">Lua <span class="stack-sep">·</span> KOReader <span class="stack-sep">·</span> <span class="status status--complete">complete</span></p>

This KOReader patch lays a Kobo-style floating card over the sleeping reader’s book cover. It shows the title, your configured progress line, and optionally a random highlight. The card’s rounded corners and hard shadow make it look like a tag resting on the cover.

{% include sleep-banner-preview-plate.html %}

Keep the `2-` prefix when you copy the Lua file into `koreader/patches/`. Restart KOReader and follow the [screensaver setup](https://github.com/VirInvictus/2-kobo-style-sleepscreen-banner-prettified#koreader-setup) to enable a message over the cover. The original banner and random-highlight feature are by zenixlabs; this fork adds the floating card and font controls.

<p class="codex-link"><a href="https://github.com/VirInvictus/2-kobo-style-sleepscreen-banner-prettified">github.com/VirInvictus/2-kobo-style-sleepscreen-banner-prettified →</a></p>
