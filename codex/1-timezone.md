---
layout: codex
image: /assets/img/og-card.png
title: "1-timezone"
description: "A KOReader patch that sets a real POSIX timezone on a jailbroken Kindle, so every clock in the app agrees."
permalink: /codex/1-timezone/
---

<p class="codex-meta">Lua <span class="stack-sep">·</span> KOReader <span class="stack-sep">·</span> <span class="status status--complete">complete</span></p>

On a jailbroken Kindle that starts in KOReader, the clock can show the wrong local time. Time sync corrects the clock; it doesn’t choose the timezone. This patch sets the timezone for KOReader so its clocks and AutoWarmth agree.

The default is Eastern Time with daylight saving. Change the labelled line for your zone, then drop the Lua file into `koreader/patches/` and keep the `1-` prefix so it runs early.

<p class="codex-link"><a href="https://github.com/VirInvictus/1-timezone">github.com/VirInvictus/1-timezone →</a></p>
