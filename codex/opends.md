---
layout: codex
image: /assets/img/og-card.png
title: "opends"
seo_title: "OpenDS | Dark Sun Reverse-Engineering Tools"
description: "Reverse-engineering tools, format documentation, and bugfix patches for SSI's Dark Sun games: Shattered Lands and Wake of the Ravager."
permalink: /codex/opends/
---

<p class="codex-meta">Rust <span class="stack-sep">·</span> Python <span class="stack-sep">·</span> Reverse engineering <span class="stack-sep">·</span> DOSBox <span class="stack-sep">·</span> <span class="status">active</span></p>

OpenDS publishes the tools and reference material for SSI's *Dark Sun: Shattered Lands* and *Wake of the Ravager*. Start with the [documentation index](https://github.com/VirInvictus/opends/blob/main/docs/README.md) for file formats, game data catalogues, and worked examples. The [toolkit](https://github.com/VirInvictus/opends/tree/main/tools) includes a GFF reader and writer, a disassembler and byte-exact reassembler for the games' GPL scripting language, a save inspector, and tools for dialogue, maps, and sprites.

{% include opends-save-map.html %}

The [GPL VM specification](https://github.com/VirInvictus/opends/blob/main/docs/reference/gpl-vm.md) is based on both games' binaries. The [generated catalogues](https://github.com/VirInvictus/opends/tree/main/docs/catalogues) put creatures, items, spells, and map placements where another developer can find them without starting over. The darkfix patches use the same tools to fix bugs in the original DOS games; players supply their own game files.

[The Dig](/2026/09/28/the-dig-five-months-of-opends.html) records the earlier work, including the Godot experiment. That spike is historical. OpenDS is putting its time into the tools and documentation, with [independent engine projects and translators](/2026/09/28/the-dig-five-months-of-opends.html#december-2026-addendum) building on and checking the findings.


<p class="codex-link"><a href="https://github.com/VirInvictus/opends">github.com/VirInvictus/opends →</a></p>
