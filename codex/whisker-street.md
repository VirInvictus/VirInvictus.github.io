---
layout: codex
image: /assets/img/og-card.png
title: "whisker-street"
description: "A private Discord game prototype where server members are stocks and simulated prices follow activity."
permalink: /codex/whisker-street/
---

<p class="codex-meta">Python <span class="stack-sep">·</span> discord.py <span class="stack-sep">·</span> aiosqlite <span class="stack-sep">·</span> <span class="status">active</span></p>

A Discord stock market where the server members are the stocks. Every member gets a ticker and their price moves with real presence: time in voice channels and chat activity, not raw message spam. Everyone else buys and sells them, settling against a brokerage ledger that can be funded from an external economy bot's currency.

The price follows observed activity rather than rewarding raw message spam. A simulated market maker takes the other side of trades; the brokerage ledger tracks who holds what.

The market can run without Discord for local testing. The bot is the interface players use to trade; the engine keeps simulated time, prices, and settlement separate.

The trading system is a private proof of concept. Further market mechanics are planned.

<p class="codex-link">Private repository</p>
