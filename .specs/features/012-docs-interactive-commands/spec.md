# 012 — Interactive commands in the documentation

## Problem statement

The book's commands use fixed example paths. A reader who works in another directory, or with
another sample, has to rewrite every command by hand. The viewer's Databases page already adapts
its commands to an "Output directory" input; the Docs page should do the same.

## Goals

- [x] A reader types a value once on a Docs page and every command of the page follows it.
- [x] The Markdown stays plain: it reads and runs the same on GitHub.

## Out of scope

| Feature | Reason |
|---|---|
| Parameters that derive other values (e.g. a database id that changes file names) | Independent text values only |
| Substitution in prose and inline code | No per-occurrence opt-in is possible there |
| Persisting values across reloads | Kept in memory while the reader stays in the docs |

## Convention (book ⇄ viewer)

- Declaration, one per parameter, as an HTML comment (invisible on GitHub):
  `<!-- blutils:param label="Database directory" default="blutils_db" -->`
- A fenced block opts in with the word `interactive` after the language: ` ```bash interactive `.
- The viewer replaces every occurrence of a `default` inside opted-in blocks with the typed
  value. Defaults must be distinctive strings (a path, an accession).

## Acceptance criteria

1. WHEN a page declares parameters THEN the viewer SHALL show one labeled input per parameter,
   holding its default, above the page. (DOCI-01)
2. WHEN the reader edits an input THEN every opted-in block SHALL show the typed value in place
   of the default, highlighted; other blocks SHALL not change. (DOCI-02)
3. WHEN an input is empty THEN the commands SHALL use the default. (DOCI-03)
4. WHEN a block is opted in THEN it SHALL have a copy button that copies the adapted command.
   (DOCI-04)
5. WHEN the reader moves to another page declaring the same default THEN the typed value SHALL be
   kept. (DOCI-05)
6. WHEN a page declares no parameters THEN it SHALL render as before, and the declarations SHALL
   never be printed as text. (DOCI-06)

## Implementation

- Viewer: `src/pages/docs/doc-params.ts` (parse, strip, apply), `src/pages/docs/index.tsx`
  (parameters panel, `pre` override). `REACT_APP_DOCS_BASE` points the viewer at a local copy of
  `docs/book` to preview unpublished docs.
- Book: chapter 01 declares `blutils_db`; chapter 02 declares `blutils_db`, `SRR20752596` and
  `output`. The manual path's nested `blutils_db/blutils_db` directory was renamed to
  `blutils_db/tax_db`, so a typed directory cannot leak into a sub-directory name.

## Results (2026-12-14)

- Viewer gates: `tsc` clean, 41 suites / 596 tests, `craco build` compiles.
- Checked in a headless browser against the local book (chapter 01 light, chapter 02 dark).
- The published viewer reads the book from the engine's `main` branch: the interactive blocks
  appear there only after both the viewer and the book changes are released.
