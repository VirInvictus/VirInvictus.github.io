---
layout: codex
image: /assets/img/og-card.png
title: "Haveli"
description: "Two players, one LAN, no internet at any point: a digital build of a fast set-collection card game on a content-agnostic, deterministic engine."
permalink: /codex/haveli/
---

<p class="codex-meta">Godot 4.6 <span class="stack-sep">·</span> GDScript <span class="stack-sep">·</span> <span class="status status--shipping">shipping</span></p>

Two players, one LAN, no internet at any point: a digital build of a fast set-collection card game on a content-agnostic, deterministic engine. Sibling in shape to [Hearth](/codex/hearth/), but where Hearth's puzzle is the board, Haveli's is hidden information and reproducible randomness. It is a shuffled-deck game, so determinism comes first: an `rng_seed` plus a draw cursor make every shuffle and every market refill replayable from the state alone, which is what lets the network layer stay honest.

One player hosts. The host verifies moves and sends each player only the information their seat should see. A game can resume after a disconnect; the engine keeps enough state to reproduce shuffles and market refills.

The rules engine and a functional interface exist; the game is not publicly available. The original dataset stays private. A public release would need an original theme and dataset.

<p class="codex-link">private, shipped v1.2.0</p>
