# Changelog

All notable changes to **deduplicate.it** are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Two version numbers appear in the source and should not be confused:

- the **release version** (`1.2.2`), which this file tracks;
- the **algorithm generation** (`v6`), which names the deduplication logic — the compound
  key of (normalised DOI, normalised title) and the title-normalisation pipeline. The
  algorithm generation changes only when deduplication decisions change, and it has not
  changed in this release.

---

## [1.2.2] — 2026-12-24

Archived on Zenodo (doi:10.5281/zenodo.25585167).

A web-edition release. Files can be added to the upload one at a time, expired results
are removed on every request, the MEDLINE download works again, and the privacy notice is
corrected. The licence file now holds the verbatim Apache License text. The algorithm
generation is still v6, and the command-line edition is unchanged apart from the version string
and the wording of one warning.

### Changed

- **Files can be added one at a time.** Each drop or file selection used to replace the
  files chosen before, so files from several databases had to be dropped together. They now
  build up one list, and each file can be taken out again. A different file with the same
  name as one already in the list is refused with a message, because the server tells files
  apart by name.
- **The web edition reads files in alphabetical order of name**, as the command-line edition
  does. The file order is the tie-break between two copies of a reference that both have an
  abstract or both lack one: the copy from the file that comes first is kept. Before, the
  order was whatever the browser passed on. Counts are unchanged, but with the same files a
  run can keep a different, equally complete copy than an earlier release did. To prefer one
  database's records, give its file a name that sorts first. A line under the file list now
  says so.
- **Expired results are removed on every request.** Result files older than one hour were
  removed only when someone started a new run, so on a quiet day they could stay on the
  server well beyond the hour. Every request to the site, including page views and
  downloads, now removes them. The README describes a cron job that enforces the hour on a
  server with no traffic.
- **Privacy notice corrected.** The notice said that no cookies are set and that uploads are
  not retained after the browser session ends. It now states that one technically necessary
  session cookie is set, that uploaded files are deleted once processing ends, and that
  results are kept for download for up to one hour.
- **Licence text.** `LICENSE` held a paraphrase of the Apache License 2.0; it now holds the
  verbatim text. The copyright line moves to a new `NOTICE` file. The licence itself is
  unchanged.
- **Clearer advice for PubMed Summary files**, in both editions. The warning recommended
  "MEDLINE format … or RIS", but PubMed's menus call the tagged format "PubMed" and offer no
  RIS export. It now says to choose Save with Format "PubMed" (a .txt file), or Send to >
  Citation manager (a .nbib file).

### Fixed

- **The MEDLINE (.txt) download failed in browsers.** The host compresses plain-text
  responses but kept the length of the uncompressed file in the response, so browsers saw
  the download end early and reported a broken connection. Downloads no longer state their
  length. The files themselves are unchanged.
- **No deprecation notices on PHP 8.4 and later.** PHP 8.4 deprecates writing and reading
  CSV without naming the escape character. On a server that displays notices, they appeared
  above the results page. The escape character is now passed explicitly, unchanged from
  before, so every output file stays byte-identical.

## [1.2.1] — 2026-10-15

Archived on Zenodo (doi:10.5281/zenodo.23398641).

The web edition handles much larger searches. A 40 MB export of about 12,000 records, which
previously never produced a result, now completes: current browsers compress the upload
before sending it, and the server processes it within the 256 MB memory limit. Roughly
60 MB of exports fit in one run, and a larger upload now gets a message instead of an
endless "Processing".

No change to deduplication behaviour or to the algorithm generation (still v6). Run against
the same inputs, the web edition produces results pages and downloads byte-for-byte
identical to 1.2.0 in every output format. The command-line edition is unchanged.

### Fixed

- **Large uploads never reached the server.** The host drops any request above roughly
  25 MB without an answer, so the page showed "Processing, please wait" until the browser
  reported the site unreachable. Where the browser supports it (current Chrome, Firefox,
  Safari and Edge), each file is now gzip-compressed before upload, which shrinks exports
  three- to four-fold, and unpacked on the server before processing. Other browsers post
  the form as before.
- **Large uploads ran out of memory.** Each upload was read whole and split into lines at
  once, which alone needed several times the file's size. The line-based formats (RIS,
  MEDLINE, Web of Science) are now parsed straight from the upload as they are read. BibTeX
  and CSV/TSV are still read whole.
- **Results were kept in the PHP session.** All six record outputs were built in memory and
  stored in the session, so a large search produced a session of about 100 MB. Every later
  request, including each download, had to load it before the page could respond, and on
  a host with a lower default memory limit the download itself failed. Outputs are now
  written to files, record by record, and the session keeps only the download token and the
  two PRISMA flowcharts.

### Added

- **Size checks with a clear message.** Before sending, the page checks the upload against
  the host's limit. The server checks the total against what one run can process (60 MB of
  exports) before parsing anything. Both point to the command-line edition, which has no
  size limit. A connection that drops during upload now shows a message instead of an
  endless spinner.

### Changed

- **Result files are kept for one hour.** They are written to a per-run folder in PHP's
  temporary directory, removed when the same browser session runs again, and removed by
  the next run once they are an hour old. A download after that shows a message asking
  for a new run instead of the page. Sessions created by earlier releases drop their
  stored outputs on their next run.

---

## [1.2.0] — 2026-09-23

Archived on Zenodo (doi:10.5281/zenodo.22918233).

The command-line edition becomes an installable package: `pip install deduplicate-it`, then
`deduplicate-it --source my-exports --outdir results` from any folder.

No change to deduplication behaviour or to the algorithm generation (still v6). Run against
the same inputs, 1.2.0 produces output files byte-for-byte identical to 1.1.1 — the
deduplicated records, the excluded-duplicates audit trail, the DOI collision log and both
PRISMA flowcharts.

### Added

- **`deduplicate-it` console command**, installed from PyPI as the `deduplicate-it`
  package. The code moves into a `deduplicate_it/` package (`core.py` plus the two draw.io
  PRISMA templates as package data); `cli/literature_deduplication.py` stays as a thin shim
  for people running from a checkout.
- **Command-line options.** Previously the input folder and output location were fixed
  constants at the top of the script:
  - `-s` / `--source` — folder holding the export files (default: `./source`)
  - `-o` / `--outdir` — where to write the outputs, created if missing (default: the
    current directory)
  - `-f` / `--format` — output format, repeatable: `ris`, `csv`, `medline`, `xml`
    (default: `ris`). It **replaces** the default rather than adding to it, so name every
    format you want: `--format csv` on its own writes no RIS file. The run prints a notice at
    the start, and again beside the file list at the end, whenever RIS is not among the
    chosen formats.
  - `--version`, `--help`
- **`pyproject.toml`** declaring the package. Still standard library only — the dependency
  list is empty. `requires-python` is **`>=3.11`**, which has been verified rather than assumed
  (see Notes).

### Changed

- **`SOURCE_DIR` now resolves against the current working directory**, not against the
  location of the script file. Under a `pip` install the script lives in `site-packages`,
  where a `source/` folder would be invisible to the user and probably unwritable.
- **PRISMA templates are located as package data first**, via `importlib.resources`, before
  falling back to the previous script-relative and current-directory lookups, so a plain
  checkout still finds them.
- **`main()` accepts an argument vector** (`main(argv=None)`) so it can be called from
  Python as well as from the shell.
- **Failures print a message instead of a traceback.** An unreadable export, an
  unwritable or non-existent `--outdir`, an `--outdir` that is actually a file, and
  Ctrl-C now end with one line naming the problem and a non-zero exit status.
- **A source folder whose files yield no records** is reported as an error before
  anything is written. Previously it wrote empty output files and then raised
  `ZeroDivisionError` while computing the duplicate percentage — a defect that dates
  back to 1.0.0 and that `--source` makes much easier to hit.
- **Producing no output is now a non-zero exit status.** A missing source folder, a
  folder with no supported files, and a folder whose files yield no records all exited
  0 before, so a script could not tell a successful run from one that did nothing. They
  exit 1. A successful run still exits 0, and the messages themselves are unchanged.
- **`cli/literature_deduplication.py` runs the checkout's own code.** It puts the
  repository root ahead of `sys.path`, so a copy installed from PyPI cannot shadow the
  source being read. Independent verification has to run the file in front of you.

### Fixed

- The final summary no longer raises `KeyError` on an unrecognised entry in
  `OUTPUT_FORMATS`. The loop that writes the files skipped unknown formats with a
  warning, but the loop that listed them afterwards did not, so a caller setting the
  module global directly — the documented way to choose formats before 1.2.0 — crashed
  after a successful run. Unreachable through the command line, where `--format`
  validates its argument.
- **Errors name their cause.** A failure that the user has to fix — unreadable input,
  unwritable output, a full disk — prints the message, the file, the exception class and the
  errno, then exits non-zero. No traceback, but enough to tell a mistyped path from a genuine
  bug.

### Removed

- **The single-file download is no longer self-contained.** Until 1.1.1,
  `literature_deduplication.py` could be downloaded on its own, dropped next to a `source/`
  folder and run. It is now a thin shim that needs the `deduplicate_it/` package beside it,
  and it exits with an instruction rather than a traceback if the package is missing.

  **What to do instead:** `pip install deduplicate-it`, or download the repository or a
  release archive rather than the single file. Both routes run the same code.

  **Why:** the two cannot both be true. A file that works standalone must carry its own
  constants and templates; a file that installs cleanly must not. Keeping the standalone
  copy in sync with the package would mean two editions of the same 1,100 lines drifting
  apart — which is the defect 1.1.0 was released to fix, between the Python and PHP
  editions. The code itself is still one readable file (`deduplicate_it/core.py`), so
  independent verification is unaffected.

### Notes

- **The supported Python range does not change results.** Title normalisation strips characters
  by Unicode category, and the Unicode database ships with the interpreter, so in principle the
  same title could normalise differently on different Python versions. It does not here. Output is
  byte-for-byte identical on Python 3.11 (Unicode 14.0.0) and 3.14 (Unicode 16.0.0) across both
  evaluation sets and all five output files. An exhaustive walk of all 1,114,112 code points on
  both interpreters found the two databases disagree on **84** of the ~15,200 that title
  normalisation can treat specially — and every one of the 84 lies in the Supplementary
  Multilingual Plane (Brahmic, Egyptian Hieroglyph controls, Gurung Khema, Kirat Rai, Ahom, and
  one code point each of Arabic Extended-B and Lao). Every character actually present in the two
  evaluation sets — 363 distinct non-ASCII ones, spanning Latin, Cyrillic, Greek, Arabic including
  its combining harakat, CJK, and punctuation — lies in the Basic Multilingual Plane, in blocks
  that have been assigned and category-stable since Unicode 1.x. 3.9 and 3.10 are excluded because
  no such interpreter was available to test.
- **All editions now share one release version.** The web application's `DEDUP_VERSION` and
  the header comment in `index.php` move to 1.2.0 alongside the package, even though the web
  edition is functionally unchanged in this release. One version number, one algorithm
  generation, no per-edition drift.
- Running with no options is unchanged from 1.1.1: input is read from `./source`, output is
  written to the current directory. Existing workflows need no edits.
- Files are still processed in alphabetical order, which still sets tie-break priority
  within a duplicate cluster.

---

## [1.1.1] — 2026-08-25

Archived on Zenodo (doi:10.5281/zenodo.22093548).

Documentation only. No change to deduplication behaviour, output files, or the algorithm
generation (still v6); results are byte-for-byte identical to 1.1.0.

The accompanying methodology paper has been accepted, so every place that carried a
"submitted for peer review" placeholder now carries the published citation:

> Purkarthofer, D., Labenbacher, S., Bornemann-Cimenti, H., & Landoni, G. (2026).
> *deduplicate.it: A simple open-source tool to remove duplicates from literature searches.*
> Campbell Systematic Reviews, 22(3). https://doi.org/10.1177/18911803261484937

### Changed

- **Web app methods text**: the paste-ready methods sentence now cites
  `(Purkarthofer et al., 2026)` and is followed by the full reference. Shown on both the
  landing page and the results page.
- **Web app FAQ** ("Where can I learn more?"): points at the published article instead of
  "citation to be added upon publication".
- **`CITATION.cff`**: `preferred-citation` moves from `status: submitted` to a complete
  journal reference with volume, issue and DOI. The article title also drops a stray
  "online" that was never in the published title.
- **`README.md`**: "Citing the method" gives the full reference.
- **CLI docstring**: gains a Citation block.

### Removed

- The pre-publication notice ("This tool has been submitted for peer review and is not yet
  formally published") from both pages of the web app.

---

## [1.1.0] — 2026-08-07

Archived on Zenodo (doi:10.5281/zenodo.21906819).

Adds native support for ERIC exports, recovers DOIs that databases publish only inside link
fields, and reconciles the command-line and web editions, which until now normalised titles
differently. The ERIC and DOI-recovery work changes no deduplication decision for any
previously supported format; the parity work can change results, as noted below.

### Added

- **`extract_doi_from_text()`** (Python and PHP): recovers a DOI embedded anywhere in a
  link or free-text field. Values are percent-decoded first, so both plain
  `http://dx.doi.org/10.1000/182` and a percent-encoded redirect target such as
  `?redir=http%3a%2f%2fdx.doi.org%2f10.1000%2f182` are found. Candidates must still pass
  full DOI structural validation, so non-DOI links — record pages, PDFs, publisher
  landing pages — yield nothing.
- **DOI recovery from link fields in every parser** where no DOI field is present:
  - RIS — `L3`, `UR`, `LK`, `M3`
  - MEDLINE — `AID`, `LID`, `UR`, `SO`
  - CSV/TSV — `url`, `link`, `links`, `doi url`, `fulltext url`, `article url`,
    `permalink`, `source url`
  - BibTeX — `url`, `howpublished`, `note`
  - Web of Science — `D2`, `OI`, `UR`
- **ERIC format detection.** ERIC exports MEDLINE-style `.nbib` but carries no `PMID`, so
  detection previously returned `unknown` and the file was parsed only by virtue of its
  file extension. `OWN - ERIC` and `OID - EJ…`/`OID - ED…` are now recognised, so ERIC
  files are identified from content regardless of how they are named.
- **ERIC field mapping**: `OT` → keywords, `OID` → accession number, `ISSN` → `SN`
  (with the `ISSN-`/`EISSN-` prefix stripped).
- Release version is now recorded in the source: `__version__` in the Python CLI,
  `DEDUP_VERSION` in the web application, and displayed in the web footer.

### Fixed — title normalisation parity between the two editions

Until this release the command-line edition and the web application normalised titles
differently, so the same input could yield slightly different results depending on which
was used. Both now produce **identical** normalised keys.

Five separate causes, three in the web application and two in the CLI:

- *(web)* **Non-breaking spaces survived normalisation.** Step 6 collapsed whitespace with
  `/\s+/`, which without the `u` modifier matches ASCII whitespace only. A title containing
  U+00A0 — common in Embase and CINAHL exports — therefore never matched the same title
  written with an ordinary space.
- *(web)* **Written-out trademark markers were not removed.** The symbol `™` was stripped
  but the literal forms `(TM)` and a trailing `TM` were not, so a product name marked
  `&trade;` in one database and `TM` in another did not match.
- *(web)* **Transliteration table was missing characters** that Unicode decomposition
  cannot reduce to an ASCII base: dotless `ı`, stroked `đ`/`Đ`, and subscript digits.
  Each was replaced with a space instead of its ASCII equivalent, so the letter was lost.
- *(CLI)* **Punctuation was deleted rather than replaced with a space**, contrary to step 5
  as documented in Supplement A: a hyphenated compound collapsed into a single word in the
  CLI but became two words in the web application.
- *(CLI)* **The line-break hyphen rule was too broad**, rejoining across any hyphen followed
  by whitespace rather than only across a real line break.

**Effect on results.** These fixes can detect additional genuine duplicates — pairs sharing
a DOI whose titles differed only by a non-breaking space or a trademark marker — so a set
deduplicated with an earlier version may yield a slightly smaller result when re-run. No
false merges are introduced: the compound key still requires the DOI to match, and these
fixes affect only the title side of pairs that already share one.

### Fixed

- **ERIC DOIs were discarded entirely.** ERIC writes an unmarked DOI URL into `AID`, but
  `_medline_to_rec` required the standard `[doi]` marker, and separately checked `LID`,
  which in ERIC records holds an unrelated `eric.ed.gov` record URL. Every ERIC DOI was
  therefore lost. `AID` is now tried first.
- **MEDLINE tags longer than two characters were skipped.** The parser tested for `'- '` at
  a fixed offset, which standard MEDLINE satisfies (`TI  - `, `PMID- `) but ERIC's
  `ISSN - ` does not, so ISSNs were silently dropped. Tags are now matched by pattern.
- **DOIs embedded mid-URL were missed.** The RIS fallback required the value to begin with
  `10.` or contain `doi.org/`; a full-text link of the form
  `example.org/doi/pdf/10.1000/182` satisfies neither. Such links are now searched, which
  mainly recovers conference-abstract DOIs.
- **ERIC publication years were malformed.** ERIC's `DP` can mix an article number into the
  date; the year is now extracted from it.
- CSV column aliases added for ERIC's own naming: `description` → abstract,
  `publicationdateyear` → year.

### Verification

The two editions were run over a common corpus of database exports and produce identical
normalised titles and identical output. `extract_doi_from_text()` passes the same unit
cases in both implementations, including negative cases that must not yield a DOI. Tested
on PHP 8.2.33 and 8.5.9.

### Note for maintainers

`index.php` uses **CRLF** line endings on the production server. Edit it with a tool that
preserves them, or the entire file appears changed in a diff. The bundled `.gitattributes`
pins this.

### Operational note — diagnostics

The web application contains an optional diagnostic mode, disabled by default and inert
unless a request carries an exact secret token (`DIAG_TOKEN`). **The token ships empty.**
An operator debugging a live installation sets it on the server, reproduces the problem,
reads the log at `?diag=<token>&showlog=1`, then clears the token and deletes the generated
log. The log is written to the system temporary directory, never inside the document root,
so it cannot be fetched as a static file; uploaded file names are stripped of line breaks
before being logged; and the token is reduced to `[A-Za-z0-9_-]` when forming the path.

Never commit a live token to a public repository: anyone reading the source could then
enable logging on the running site and read the log, which records uploaded file names and
sizes. Only file names, sizes and record counts are ever logged — no titles, DOIs or
abstracts.

### Known issues

- PubMed *Summary (text)* exports parse to zero records. This is correct behaviour — the
  format is an unstructured citation list carrying no field tags — but it is easy to
  select by mistake. Re-export in PubMed (MEDLINE) format.

---

## [1.0.0] — 2026-03-02

First public release, archived on Zenodo (doi:10.5281/zenodo.18835298).

### Added

- Deduplication on a compound key of (normalised DOI, normalised title).
- DOI normalisation per DOI Handbook §3.4–3.8 / ISO 26324: percent-decoding, prefix
  removal, trailing-punctuation trimming, Basic Latin case folding only, structural
  validation.
- Title normalisation pipeline v6: HTML entity decoding, trademark/copyright symbol
  removal, line-break hyphen rejoining, Unicode NFC, extended-Latin transliteration, NFD
  decomposition with combining-mark removal, Greek letter expansion, Unicode-aware
  lowercasing, punctuation replacement, whitespace collapsing.
- DOI collision detection: a DOI mapping to two or more distinct normalised titles is never
  merged; affected records are retained, logged to `doi_collisions.csv`, and sorted to the
  top of the output.
- Format auto-detection from file content for MEDLINE/NBIB, RIS, Web of Science tagged,
  BibTeX and CSV/TSV.
- Deterministic retention rule within a duplicate cluster: abstract present, then source
  file upload order, then abstract length.
- Outputs: deduplicated records (RIS, CSV, MEDLINE, XML), `excluded_duplicates.csv`,
  `doi_collisions.csv`, and prefilled PRISMA-style flowcharts (simple and extended).
- Command-line edition (Python, standard library only) and web application (PHP).
