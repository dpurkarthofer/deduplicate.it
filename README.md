# deduplicate.it

Free, open-source tool for automated deduplication of literature search exports for systematic reviews, scoping reviews, and meta-analyses.

**Web interface:** [deduplicate.it](https://deduplicate.it)

[![Paper](https://img.shields.io/badge/Campbell%20Syst%20Rev-10.1177%2F18911803261484937-1a7f37)](https://doi.org/10.1177/18911803261484937)
[![Software archive](https://img.shields.io/badge/Zenodo-10.5281%2Fzenodo.18835297-1682d4)](https://doi.org/10.5281/zenodo.18835297)
[![License](https://img.shields.io/badge/license-Apache--2.0-lightgrey)](LICENSE)

**Peer-reviewed and published.** The matching rule, the evaluation and the limitations are described in full in the methods paper:

> Purkarthofer D, Labenbacher S, Bornemann-Cimenti H, Landoni G. deduplicate.it: A simple open-source tool to remove duplicates from literature searches. *Campbell Systematic Reviews*. 2026;22(3). doi:[10.1177/18911803261484937](https://doi.org/10.1177/18911803261484937)

Across five real-world searches (958–2,408 records) it removed **76.6–89.6%** of the duplicates found by Rayyan-assisted manual deduplication and cut deduplication time by **68.4–86.7%**. Records without a valid DOI, and records whose DOIs collide, are never silently merged: they are retained, exported separately and sorted to the top of the output for manual review.

See [Citation](#citation) for when to cite the software archive instead.

## Contents

### `web/` — PHP web application
Deploy to any PHP 8.x server. Place `index.php`, `legal.php`, and both `.drawio.html` flowchart templates in the same directory.

`.user.ini` raises the upload and memory limits the tool needs — PHP's default
`upload_max_filesize` of 2 MB is smaller than a typical database export. On shared hosting
running PHP-FPM, keep it beside `index.php`; on other setups apply the equivalent
directives in `php.ini`. With `memory_limit = 256M`, one run takes roughly 60 MB of exports.

Two constants in the "Compressed uploads" section of `index.php` describe the server.
`UPLOAD_LIMIT_BYTES` is the largest request the host accepts (24 MB on deduplicate.it); set
it to your host's limit, or to 0 if there is none. `MAX_INPUT_BYTES` is the most one run can
process within `memory_limit` (60 MB at 256M). Current browsers gzip-compress uploads before
sending them, which needs PHP's zlib extension; without it, files are uploaded uncompressed.

Results are written to PHP's temporary directory (`sys_get_temp_dir()`), which must be
writable. Each run gets its own folder, removed when the same browser session runs again
or, once it is an hour old, by the next request to the site. A server that receives no
requests sweeps nothing; to enforce the hour there as well, add an hourly cron job that
deletes `ddi-*` entries older than 60 minutes from that directory.

### `deduplicate_it/` — Python command-line tool
No external dependencies (Python standard library only). Requires Python 3.11 or newer.

**Install:**

```bash
pip install deduplicate-it
```

**Usage:**

```bash
deduplicate-it --source path/to/exports --outdir path/to/results
```

With no arguments it reads `./source` and writes to the current directory. Other options:
`--format` (repeatable: `ris`, `csv`, `medline`, `xml`; default `ris`), `--version`, `--help`.

Files are auto-detected by format; processed in alphabetical order (sets tie-break priority).

**Running from a clone instead of installing:** `python3 cli/literature_deduplication.py` still
works from a checkout — it is a thin wrapper around the same code. It needs the `deduplicate_it/`
package beside it, so download the repository (or a release archive), not that one file on its own.
Before 1.2.0 the script was self-contained; see the note in [CHANGELOG.md](CHANGELOG.md).

## Supported input formats

| Format | Extensions |
|--------|-----------|
| MEDLINE / PubMed NBIB | `.txt`, `.nbib` |
| RIS (Embase, Cochrane databases, CINAHL, Scopus, Web of Science) | `.ris`, `.enw` |
| Web of Science ISI-tagged | `.ciw` |
| BibTeX | `.bib` |
| CSV / TSV | `.csv`, `.tsv` |

Format is inferred from file content, not file extension. ERIC's MEDLINE-style `.nbib`
export is recognised from its own tags, so it is handled correctly whatever the file is
named.

## Output files

| File | Description |
|------|-------------|
| `deduplicated.ris` | Deduplicated references — import into Rayyan, Covidence, or EndNote |
| `deduplicated.csv` | Deduplicated references — tabular |
| `deduplicated.txt` | Deduplicated references — MEDLINE tagged text |
| `deduplicated.xml` | Deduplicated references — XML |
| `excluded_duplicates.csv` | Full audit trail: one row per excluded duplicate paired with the retained record |
| `doi_collisions.csv` | Records with the same DOI but different titles — retained in output, flagged for manual review |
| `deduplicated_prisma_flowchart.html` | Editable PRISMA-style flowchart, pre-filled with record counts |
| `deduplicated_prisma_flowchart_extended.html` | As above, with the per-database breakdown |

The web application offers all four deduplicated-reference formats for download. The
command-line tool writes RIS only by default. `--format` **replaces** that default rather than
adding to it, so name every format you want, RIS included: `--format ris --format csv` writes
both, while `--format csv` on its own writes no RIS file.

## Algorithm

Deduplication uses a compound key of **normalised DOI** and **normalised title**. Records are excluded only when both fields agree after normalisation. Records without a valid DOI, or without a normalised title, pass through unchanged. DOI collisions (same DOI, different titles — common in conference supplement publications) are kept in the output and exported to a separate log for manual review.

Where a database publishes no DOI field but stores the DOI inside a link field — ERIC is the
common case — the DOI is recovered from that link. Candidates must still pass full
structural validation, so record pages, PDFs and other non-DOI URLs are ignored.

See the accompanying manuscript and Supplement A for a full step-by-step technical description.

## Version history

See [CHANGELOG.md](CHANGELOG.md). The **release version** (currently 1.2.2) and the
**algorithm generation** (`v6`) are tracked separately: the algorithm generation changes
only when deduplication decisions change. The web application and the Python package share
the release version, so 1.2.2 means the same algorithm in both.

## License

Copyright 2025 David Purkarthofer and Sebastian Labenbacher.
Apache License 2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).

## Citation

**Please cite the methods paper.** This is the citation to use when deduplicate.it
contributed to a review:

> Purkarthofer, D., Labenbacher, S., Bornemann-Cimenti, H., & Landoni, G. (2026).
> *deduplicate.it: A simple open-source tool to remove duplicates from literature searches.*
> Campbell Systematic Reviews, 22(3). https://doi.org/10.1177/18911803261484937

A `CITATION.cff` file is included, so GitHub's "Cite this repository" button returns the
reference above.

**Citing the software itself** is only needed when you have to point at a specific version
of the code — for a reproducibility statement, say:

> Purkarthofer D, Labenbacher S. *deduplicate.it: Automated deduplication of literature searches* [Software]. Zenodo. https://doi.org/10.5281/zenodo.18835297

That DOI covers all versions and always resolves to the most recent one. To pin the exact
version you used, take its version-specific DOI from the Zenodo record.
