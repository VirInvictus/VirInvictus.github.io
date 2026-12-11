---
layout: codex
image: /assets/img/og-card.png
title: "annals"
description: "Turn local Git history and release notes into a reproducible record of your projects."
permalink: /codex/annals/
---

<p class="codex-meta">Python (stdlib only) <span class="stack-sep">·</span> <span class="status">active</span></p>

Every release line in the codex is a claim, so the claims get an auditor of their own. annals walks the codex, reads each owned repo's patchnotes and git history, and renders one reproducible record: the totals and a per-repo dashboard, a month-by-month activity table, a newest-first timeline of exactly dated entries, and a coverage appendix that says where every date came from. Approximate dates are marked with ≈, never silently placed; entries the sources cannot date are listed in file order, not scattered across guessed months.

The generator is standard-library Python and does not change the repositories it reads. It writes its own ledger and can also emit a Jekyll page, a front-page summary, and an Atom feed. See [the Annals]({{ '/patchnotes/' | relative_url }}) for the rendered result.

<p class="codex-link"><a href="{{ '/patchnotes/' | relative_url }}">the live record →</a></p>
