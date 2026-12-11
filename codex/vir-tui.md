---
layout: codex
image: /assets/img/og-card.png
title: "vir-tui"
description: "The shared terminal-UI primitive library under CalibreQuarry, lattice-music, and bindery-cli: menus, pagers, prompts, and progress boxes that degrade to plain text."
permalink: /codex/vir-tui/
---

<p class="codex-meta">Python <span class="stack-sep">·</span> stdlib <span class="stack-sep">·</span> <span class="status status--complete">complete</span></p>

CalibreQuarry, lattice-music and Bindery share a set of terminal manners: menus you can filter, scrollable results, prompts, and progress displays. This is the library behind them.

The same commands work without an interactive terminal: menus, output and prompts fall back to plain text. Menus become numbered lists, the pager prints, prompts read stdin, and progress goes silent, so the same tool works as a full-screen session or inside a script without forking the code. There are no dependencies: when `tqdm` is installed it is re-exported, otherwise a minimal stub stands in. Python 3.14 and up, fully type-annotated, ships a `py.typed` marker.

<p class="codex-link"><a href="https://github.com/VirInvictus/vir-tui">github.com/VirInvictus/vir-tui →</a></p>
