<p align="center">
  <img src="artwork/cover.jpg" alt="Cover of the Anamnesis Edition: The Function of Reason, by Alfred North Whitehead, 1929" width="260">
</p>

<h1 align="center">The Function of Reason</h1>

<p align="center">
  <em>Louis Clark Vanuxem Foundation Lectures, 1929, by Alfred North Whitehead · Princeton University Press, 1929</em><br>
  An Anamnesis Edition for phones, e-readers and print
</p>

<p align="center">
  <a href="https://github.com/djstout/function-of-reason/releases/latest/download/The.Function.of.Reason.epub"><b>Anamnesis Edition EPUB</b></a> ·
  <a href="https://github.com/djstout/function-of-reason/releases/latest/download/The.Function.of.Reason.pdf"><b>Anamnesis Edition PDF</b></a> ·
  <a href="https://github.com/djstout/function-of-reason/releases/latest/download/The.Function.of.Reason.mobi"><b>Kindle MOBI</b></a><br>
  <a href="https://archive.org/download/functionofreason00whit/functionofreason00whit.pdf">Original book (PDF)</a> ·
  <a href="https://github.com/djstout/function-of-reason/releases">All releases</a>
</p>

---

*The Function of Reason* is the three Vanuxem Lectures Alfred North Whitehead gave at Princeton in March 1929, the
year of *Process and Reality*. Against the slow decay of physical nature he sets an "upward trend" in life, the urge "to
live, to live well, to live better", and finds in Reason its discipline: "The function of Reason is to promote the art
of life." He contrasts the practical Reason of Ulysses, which serves the immediate purpose, with the speculative Reason
of Plato, which seeks understanding for its own sake, and closes on the method of speculative philosophy. This
Anamnesis Edition rebuilds the first edition from a scan, so you can read it comfortably on a phone or e-reader, or
print it. It is a companion to the series' *Process and Reality* and *Religion in the Making*.

## Downloads

### The Anamnesis Edition

| File | Description |
|---|---|
| [**EPUB**](https://github.com/djstout/function-of-reason/releases/latest/download/The.Function.of.Reason.epub) | For a phone, tablet or e-reader: Apple Books, KOReader, Kobo, Moon+ Reader, ReadEra, Thorium and others. This is the edition at its best: the Contents is linked and the page numbers work with your reader's "go to page". |
| [**PDF**](https://github.com/djstout/function-of-reason/releases/latest/download/The.Function.of.Reason.pdf) | For a computer, or for printing: 58 pages at 6 × 9 inches, with every link working. |
| [**MOBI**](https://github.com/djstout/function-of-reason/releases/latest/download/The.Function.of.Reason.mobi) | For a Kindle: its web browser downloads this file straight to the Kindle (a Kindle's browser will not download an EPUB). It reads like the EPUB, with the same links. |

### The original book

| File | Description |
|---|---|
| [**PDF**](https://archive.org/download/functionofreason00whit/functionofreason00whit.pdf) | The book as scanned, page by page. Use it to check anything in this edition. |

It comes from the [Internet Archive's copy](https://archive.org/details/functionofreason00whit), from the Princeton
Theological Seminary.

## Why this edition

The book is in the public domain, but it is not on Project Gutenberg, Standard Ebooks or Faded Page. There are only
scans, their raw OCR, and a Wikisource transcription of which most pages are still the unproofread OCR.

## What the edition adds

- **The 1929 page numbers.** Each original page is marked, so "go to page" in your reader uses the printed numbers.
- **A Contents, linked.** The book has none.
- **The italics.** None of the readings keeps them. They were recovered by measuring the slant of every word on the
  scan and checked by eye.
- **The list of tests in Chapter III and the line of Milton** set out as printed.
- **A clean text.** A reader marked the scanned copy in pencil; the marks are left out.
- **A layout that adapts.** Your reader's font, size and day, sepia and dark modes are respected.

## How accurate is it?

No paid OCR was used. The text was read from the scan three times: the Internet Archive's OCR of this copy, and Apple
Vision's reading of this copy and of a second copy of the same printing (the Digital Library of India's scan). Where
they differ, the reading two of them share was taken, and every place where that did not settle it was checked on the
scan.

- The corrections live in [`scripts/proofreading.py`](scripts/proofreading.py), each checked against the scan. They
  cover misreadings that all the readings shared, the pencil marks, and the book's two obvious misprints, which are listed in
  [`proofreading/book-errors.md`](proofreading/book-errors.md) with the words as printed.
- Paragraphs, headings, the list and the verse line were laid out from the position of every printed line.

A misreading that all the readings share can still slip through. Before you quote the book, check the scan: every
page is marked.

### Found a mistake?

[Open an issue](https://github.com/djstout/function-of-reason/issues) with the page number, what the edition says,
and what the scan says. Corrections confirmed against the scan go into the next release.

## Building it yourself

Everything is built from the readings of the scan in `proofreading/readings/` and `original/`, which are never
edited. All corrections live in the scripts and the lists in `proofreading/`, so every change to the text can be
traced.

You'll need Python 3 and Pillow. The PDF needs [WeasyPrint](https://weasyprint.org), and checking needs
[EPUBCheck](https://www.w3.org/publishing/epubcheck/). Remaking the readings of the scan needs macOS (for Apple
Vision), OpenJPEG, and the page images and OCR of the two copies from the Internet Archive (see `scripts/read_scan.py`,
`scripts/read_witnesses.py` and `docs/plan.md`). Their readings and the settled text are already in `proofreading/`, so
the steps from `layout.py` on need none of them.

```sh
python3 scripts/reconcile.py     # the readings compared and settled
python3 scripts/layout.py        # the text laid out from the settled readings and the line geometry
python3 scripts/notes.py         # the notes pass (the book has none; it checks there are none)
python3 scripts/find_italics.py  # the italics, from the slant of each word
python3 scripts/build_epub.py    # the EPUB, in a few seconds
python3 scripts/check_epub.py    # XML errors, broken links and leftovers
python3 scripts/build_pdf.py     # the PDF (brew install weasyprint)
epubcheck "build/The Function of Reason.epub"   # the official validator (brew install epubcheck)
```

### What's where

```
original/        the scan, its OCR (the Internet Archive's hOCR) and its page numbers
artwork/         the cover
scripts/
  read_scan.py         the Apple Vision reading of every page
  read_witnesses.py    Apple Vision's reading of the second copy
  reconcile.py         the readings compared and settled, word by word (settled.py: the places decided by eye)
  proofreading.py      every correction, checked against the scan
  text.py              the settled text with those corrections, which the other scripts read
  layout.py            paragraphs, headings, the list and the verse, from the position of each line
  notes.py             the notes pass (the book has none)
  read_slant.py        measures how much every word on the scan leans
  find_italics.py      turns that into the italics
  build_epub.py        turns all that into the EPUB
  build_pdf.py         typesets the EPUB as a PDF
  check_epub.py        checks a build and counts known problems
  make_release.py      builds, checks and publishes a GitHub release
  tools/               the Apple Vision helpers the scripts compile
proofreading/    the readings, the settled text, the italics, the book's own mistakes, and the note on the text
docs/            the plan
build/           the EPUB (the PDF is attached to releases instead)
```

## Copyright and sources

**This edition is in the public domain.** The book was published in 1929, and works published in the United States in
1929 entered the public domain there in 2025. Whitehead died in 1947, so it is in the public domain too in the UK, the
EU and other countries that count seventy years from the author's death.

The scan comes from the [Internet Archive](https://archive.org/details/functionofreason00whit), and the second copy
from the [Digital Library of India](https://archive.org/details/in.ernet.dli.2015.201583) collection there.
