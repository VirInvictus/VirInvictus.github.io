---
layout: codex
image: /assets/img/og-card.png
title: "Hearth"
description: "A native, two-player, local-network, fully offline digital build of a worker-placement and polyomino-economy Eurogame"
permalink: /codex/hearth/
---

<p class="codex-meta">Godot 4.6 <span class="stack-sep">·</span> GDScript <span class="stack-sep">·</span> <span class="status">active</span></p>

A native, two-player, local-network, fully offline digital build of a worker-placement and polyomino-economy Eurogame, riding on a content-agnostic engine built to outlive any one theme. The board, the goods, and the cards are data; the engine keeps a pure `State` / `Rules` / `Scoring` / `Loader` split so the same binary could host a different game entirely: another sheet, another turn order. The distinctive subsystems are the home-board polyomino puzzle and a pure effect vocabulary the cards reuse: every action is a non-mutating transform over game state, which keeps the rules testable away from the renderer.

For now, development uses hot-seat play on one machine. Local-network play is planned. The transcribed rules are private; a public version would use an original dataset. Sibling in shape to [Haveli](/codex/haveli/).

<p class="codex-link">private, in development</p>
