# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal database of one author's publications ("MyOwn"), the citations of them, reviews, and grants. It is used to produce Slovak-language academic reports: the yearly VOC report ("kvočka"), grant reports, and the h-index. There is no build and no test suite. The "code" is a set of shell pipelines around the external `yadata` CLI (`~/bin/yadata`, installed in the venv `~/venvs/yadata`), plus the record type definitions in `_yadata_types/`.

Run everything from the repo root. `yadata` loads `_yadata_types` from the current directory, and it looks for templates in `./templates` by default.

## Data model

- `pubcit/` is the live datadir. `data` is a symlink to it. `pubcit.b/` is an old backup copy: don't edit or read from it unless asked.
- There is one YAML file per record, and the first line is a type tag (`!MyOwn`, `!Citation`, `!Review`, `!Grant`, `!GrantRok`, `!Tag`, `!Year`). The file path comes from each type's `subdir` plus `_key`, for example `pubcit/citation/2024/avallone2024decomposition.yaml` or `pubcit/myown/2022/jenca2022orthomodular.yaml`.
- `_yadata_types/__init__.py` defines the record classes, which subclass `yadata.record.Record`:
  - `BibRecord` (the base of `MyOwn` and `Citation`) builds keys as `<first-author-surname><year><first title word(s), at least 4 alnum chars>`, ASCII-normalized. Its fuzzy `__eq__` (same authors+title+year, or same volume/startpage/article number+source) is what `yadata merge` uses to spot duplicates when importing.
  - The relations are declared with decorators. `AddManyToMany` / `AddOneToMany` create inverse fields that are computed at load time and are not stored in the files: `Citation.cites` → `MyOwn.citedby`, `tags` → `Tag.citations`/`Tag.myowns`, `year` → `Year.*`, `MyOwn.grants` → `Grant.myowns`, `GrantRok.grant` → `Grant.grantyears`. Every referenced tag, year or grant key needs its own record file in `pubcit/tags`, `pubcit/years` or `pubcit/grants`. Otherwise rendering fails unless `-s` (soft references) is passed.
- Tag conventions used by the report filters: `vocYYYY` (counts in that year's VOC report), `wos`, `scopus`, `sci`, `cc` (Current Contents), `dautor`/`zautor` (domestic/foreign author), `dpub`/`zpub` (domestic/foreign publication).
- `keys.txt` lists the `_key`s of the author's own papers.

## yadata pipelines

The subcommands are chained with `!` inside a single `yadata` invocation, or connected with ordinary shell pipes as YAML streams:

```sh
yadata read pubcit ! type Citation ! filter '"voc2025" in tags' ! sort -k year ! render -s template.md
yadata filter -t MyOwn '"cc" in tags' < file.yaml | yadata render -s -p '%%' kvocka_moje.md
```

- `filter`/`exec` evaluate Python expressions in the record namespace. `-t Type` limits them to one type and passes other records through unchanged.
- `render` uses Jinja2 templates from `templates/`. For `*.md` templates the line-statement prefix is `%%`. `templates/macros.jinja` holds the shared publication formatting.
- `yadata merge pubcit` writes an incoming YAML stream into the datadir (`-n`/`-o` preview new/existing records without writing, `-u FIELD` takes the union of list fields such as `tags`). This is how new citations get added.

## Scripts

- `./kvocka.sh YEAR` produces the VOC report for YEAR in Markdown on stdout. As a side effect it writes `vocYEAR.myown.yaml` and `vocYEAR.yaml` to the repo root.
- `./grant.sh GRANT_ID YEAR` produces a report of the papers and citations for a grant since YEAR. It overwrites the tracked files `grant.myown.yaml` and `grant.yaml`.
- `./hindex.sh [FILTER]` and `./count_cit.sh [FILTER]` print the h-index and the citation count, optionally restricted by a yadata filter expression.
- `./edit KEY` opens the record file with that `_key` in `$EDITOR`.
- `add_snips.py` / `add_quartiles.py` are stdin→stdout YAML filters that add `snip`/`snip_year` and `quartile`/`quartile_year` (trying the publication year and the 2 years before it). SNIP values come from the shelve `citescore_db/snip.db`, which is built by the `citescore_db/snip_*.py` loaders from the Scopus source lists. `add_quartiles.py` imports a `quartile` module that is not in this repo. `find_journal.py`/`sjr.py` scrape scimagojr.com.

## Notes

- The content (report titles, template text, commit messages) is in Slovak. Keep generated report text in Slovak.
- Commits are usually just data updates named after the reporting year (for example "voc 2025").
