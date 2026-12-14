# 011 — Reference database catalog: context

**Gathered:** 2026-12-14
**Spec:** `.specs/features/011-reference-db-catalog/spec.md`
**Status:** Ready for design

## Feature boundary

Users explore a catalog of standard marker-gene reference databases (16S, ITS, 18S, 28S, LSU,
SSU) and get one ready to use with `blu blastn`, without the manual `curl`/`md5sum`/`tar` steps of
`docs/book/01_create_blutils_database.md`.

## Decisions (user, 2026-12-14)

- **D-01 Sources** — NCBI only for now: the eight pre-formatted BLAST databases published under
  `https://ftp.ncbi.nlm.nih.gov/blast/db` plus `new_taxdump`. The catalog carries a `provider`
  field so SILVA/UNITE can be added by a later feature.
- **D-02 After the download** — one command downloads, verifies MD5, extracts and builds the
  Blutils taxonomy database. A flag skips the build.
- **D-03 Where users explore** — in the CLI and in a new page of the viewer.
- **D-04 Commands in the viewer** — once the user is looking at a database in the viewer, the page
  shows the CLI commands needed to actually get and use it (copyable).

## Decisions (agent discretion)

- **D-05** The catalog is one JSON file owned by the engine and copied to the viewer; a monorepo
  CI check fails on drift (same model as the data contract golden, feature 004).
- **D-06** Downloads shell out to `curl` and `tar` from `adapters/proc` (no HTTP/TLS crates).
  They are required only by `blu build-db download`.
- **D-07** The viewer reads live figures (sequences, size, last update) from the NCBI
  `*-nucl-metadata.json` files in the browser; NCBI serves them with
  `Access-Control-Allow-Origin: *` (checked 2026-12-14).

## Deferred ideas

- SILVA and UNITE providers (FASTA + own taxonomy; need `makeblastdb` and a taxonomy path that
  does not depend on NCBI taxids).
- Mirror selection and resumable downloads.
