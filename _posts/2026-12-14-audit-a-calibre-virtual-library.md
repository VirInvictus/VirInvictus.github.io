---
layout: post
image: /assets/img/og-card.png
title: "Audit a Calibre virtual library from the command line"
date: 2026-12-14
description: Find missing covers and gaps in a Calibre series, then export a read-only audit of a virtual library to CSV with CalibreQuarry.
permalink: /guides/audit-calibre-virtual-library/
---

A virtual library is a search saved as a view of your Calibre collection. If you keep one for fiction, working papers, or books waiting to be reviewed, you can use that same view from the terminal. This walkthrough checks one virtual library for missing covers, unrated books, and gaps in series, then saves the findings to a CSV you can work through at your own pace.

CalibreQuarry reads the library's `metadata.db` directly. The commands below leave the catalogue and book files alone. Run them from a folder outside your Calibre library, where you can save the CSV.

## Find the virtual library

Install `calibrequarry` with [uv](https://docs.astral.sh/uv/). The package requires Python 3.14 or newer and installs the `cquarry` command. The separate `cquarry` PyPI package is the Python library underneath it.

```sh
uv tool install --python 3.14 calibrequarry
```

Replace the path with your Calibre library folder, the one that contains `metadata.db`. Use `--wings` to get the exact name of the virtual library you want to check.

```sh
db="$HOME/Calibre Library"
cquarry --db "$db" --wings
```

## Check covers, ratings, and series gaps

Replace `Fiction to Review` with the name from `--wings`. Keep the single quotes around the query and the double quotes around the name. `--health` gives you the counts. `--series` names each series and the missing volume numbers.

```sh
view='vl:"Fiction to Review"'
cquarry --db "$db" --restrict "$view" --health
cquarry --db "$db" --restrict "$view" --series
```

In a three-book sample library, the virtual library contains volumes 1 and 3 of *North Road*. The scoped series report shows `missing: 2`. A complete-library report shows `3 of 3 (complete)` because volume 2 has a tag that puts it outside the view. If a gap surprises you, run `cquarry --db "$db" --series` and compare before you go looking for a copy.

## Save the audit to CSV

```sh
cquarry --db "$db" --restrict "$view" --audit --output fiction-audit.csv
```

In the CSV, look for `no_cover` in the `issues` column and `series_gap` in `issue_type`. A series finding has a blank book ID because it belongs to the series. The restriction scopes the book and series findings. Orphan folders and other filesystem layout findings cover the whole library, so you may see those in the same report.

Calibre's own [`calibredb check_library`](https://manual.calibre-ebook.com/generated/en/calibredb.html#check-library) is useful for checking the on-disk library layout and looking for missing files. Use the CalibreQuarry workflow when the job starts with a saved Calibre view and you want a spreadsheet of metadata and series findings.

See the [CalibreQuarry command reference](https://github.com/VirInvictus/CalibreQuarry/blob/main/docs/cli-reference.md) for other reports, or [choose a Calibre tool](/calibre-tools/) for EPUB repair, browsing, and scripting.
