# 013 — One code block for the viewer, and a documentation refresh

## Problem statement

The Databases page and the Docs page drew code in two different ways (a neutral field with a
copy button versus the dark typography `pre`). The book also lagged behind the CLI, and the
viewer screenshots predate the Databases page, the interactive commands and the new palette.

## Goals

- [x] Code looks the same on both pages, with the Databases page as the reference.
- [x] The book and the README describe the CLI as it is at 9.0.0.
- [x] The screenshots of the viewer chapter show the current UI.

## Acceptance criteria

1. WHEN code is shown on the Databases page or in any fenced block of the Docs page THEN it SHALL
   be rendered by the same component (`src/components/CodeBlock.tsx`), with a copy button.
   (CB-01)
2. WHEN a Docs block is `interactive` THEN it SHALL keep following the page parameters, with the
   typed values highlighted. (CB-02)
3. WHEN the book prints a `--help` output THEN it SHALL equal the output of the current binary.
   (DOC-01)
4. WHEN the book shows a command THEN the file names it mentions SHALL be the ones the CLI
   writes. (DOC-02)
5. WHEN the viewer chapter shows a screenshot THEN it SHALL be taken from the current UI, and the
   Databases page and the interactive commands SHALL be documented. (DOC-03)

## Findings while checking the book against the binary

- `--blast-out-file` and `--blutils-out-file` replace everything after the last dot of the given
  name (`PathBuf::set_extension`). The book's `--blast-out-file output/blast.out.tsv` really
  writes `output/blast.out.out`. The examples now use dot-free names and the chapter says so.
  The engine behavior was left as is.
- `blu blastn build-consensus` was not documented; chapter 02 now has a section on it. The
  example was run against the test fixtures.

## Results (2026-12-14)

- Viewer gates: `tsc` clean, 42 suites / 600 tests.
- Help blocks of README, chapter 01 and chapter 02 regenerated from `blu 9.0.0`.
- Chapter 03: 13 screenshots retaken (1440x860, same states) and two added (`blutils-ui-14`
  Databases page, `blutils-ui-15` Docs parameters); new sections "The Databases page" and "The
  Docs page". All 15 images load in the viewer's Docs page served from the local book.
- Not verified: the "NCBI cannot be reached" state described in chapter 03 (taken from the source).

