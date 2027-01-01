---
layout: codex
image: /assets/img/og-card.png
title: "dragon-agents"
description: "Research, review, and release agents in three editions: ZCode, Codex, and Claude Code. Separate rosters, with explicit limits on writes."
permalink: /codex/dragon-agents/
---

<p class="codex-meta">Markdown <span class="stack-sep">·</span> Python (stdlib) <span class="stack-sep">·</span> <span class="status">active</span></p>

Dragon-agents ships three editions: [ZCode](https://github.com/VirInvictus/dragon-agents/tree/main/zcode), [Codex](https://github.com/VirInvictus/dragon-agents/tree/main/codex), and [Claude Code](https://github.com/VirInvictus/dragon-agents/tree/main/claude). Each has its own roster, installation guide, and release line. I use them to map a repo before working on it and to put evidence behind a finding before it blocks a release.

Some roles only report findings; others can make narrowly scoped changes. The individual agent charters explain what each role is allowed to do.

- **Map before changing:** use the repository cartographer to find the code, tests, conventions and risk areas.
- **Investigate a finding:** use a CI or documentation reviewer for evidence, then a separate verifier if the finding will block a release.
- **Prepare a release:** use release checks to verify the version, checks and notes before deciding whether to ship.

Follow the [ZCode marketplace instructions](https://github.com/VirInvictus/dragon-agents/tree/main/zcode), the [Codex setup guide](https://github.com/VirInvictus/dragon-agents/tree/main/codex), or the [Claude Code instructions](https://github.com/VirInvictus/dragon-agents/tree/main/claude). The full role lists, history, and validators live in those directories.

<p class="codex-link"><a href="https://github.com/VirInvictus/dragon-agents">github.com/VirInvictus/dragon-agents →</a></p>
