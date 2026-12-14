# 011 — Reference database catalog: specification

## Problem statement

Blutils cannot download anything. To get a marker database a user follows a manual guide: `curl`
the BLAST archive and the taxdump, check both MD5 files, extract them and run `blu build-db blu`.
Users also have no way to see which standard marker databases exist.

## Goals

- [ ] A user lists the supported marker databases from the CLI and from the viewer.
- [ ] One CLI command turns a catalog id into a BLAST database plus a Blutils taxonomy database.
- [ ] The viewer shows, for the database the user is looking at, the exact commands to run.

## Out of scope

| Feature | Reason |
|---|---|
| SILVA, UNITE, GTDB providers | D-01: NCBI now; the catalog only reserves the `provider` field |
| Downloading from the browser | The viewer is static; BLAST+ and the build run on the user's host |
| Custom/arbitrary NCBI databases (`nt`, `core_nt`, multi-volume) | Not marker databases; single-archive download only |
| Mirrors, resume of partial downloads, proxies beyond what `curl` reads from the environment | Deferred |
| Changes to `blu check linux` | `curl`/`tar` are needed by the download command only |

## User stories

### P1: List the catalog in the CLI ⭐ MVP

As a Blutils user, I want to list the available marker databases so that I know which id to
download.

1. WHEN the user runs `blu build-db list` THEN the CLI SHALL print one row per catalog entry with
   id, marker, taxonomic group, suggested `--taxon` and description, without network access.
   (CAT-01)
2. WHEN `--marker <TEXT>` is given THEN the CLI SHALL keep only entries whose marker matches,
   case-insensitive. (CAT-02)
3. WHEN `--remote` is given THEN the CLI SHALL add sequences, compressed size and last update read
   from the provider metadata; an entry whose metadata cannot be read SHALL still be listed, with
   empty figures and a warning in the log. (CAT-03)
4. WHEN `--format json` is given THEN the CLI SHALL print the listing as JSON on stdout. (CAT-04)

**Independent test**: `blu build-db list --marker its` prints the two ITS entries.

### P1: Download and build a database ⭐ MVP

As a Blutils user, I want one command that leaves a database ready for `blu blastn`.

1. WHEN the user runs `blu build-db download <ID> -o <DIR>` THEN the CLI SHALL download the BLAST
   archive and the taxdump archive, verify each against the provider MD5, extract them and build
   the Blutils taxonomy database in `<DIR>`. (DL-01)
2. WHEN `<ID>` is not in the catalog THEN the CLI SHALL fail with exit code 1 and list the valid
   ids, before any network access. (DL-02)
3. WHEN a downloaded archive does not match its MD5 THEN the CLI SHALL delete the partial file,
   fail with exit code 1, and leave no archive under its final name. (DL-03)
4. WHEN an archive already in `<DIR>` matches the provider MD5 THEN the CLI SHALL not download it
   again; WHEN nothing was downloaded and the outputs exist THEN extraction and build SHALL be
   skipped. `--force` SHALL redo every step. (DL-04)
5. WHEN `--skip-build` is given THEN the CLI SHALL stop after extraction and SHALL not require
   BLAST+. (DL-05)
6. WHEN the build runs THEN `--drop-non-linnaean-taxonomies`, `--skip-taxid` and `--replace-rank`
   SHALL behave as in `blu build-db blu`. (DL-06)
7. WHEN `curl` or `tar` is missing, or BLAST+ is missing and the build is requested, THEN the CLI
   SHALL fail before downloading. (DL-07)
8. WHEN the command succeeds THEN the CLI SHALL print the paths produced and the
   `blu blastn run-with-consensus` command that uses them, and SHALL write a manifest JSON with
   the source URLs, MD5 sums, provider last-update date and Blutils version. (DL-08)

**Independent test**: with fake `curl`/`tar`/`blastdbcmd` on `PATH`,
`blu build-db download ncbi-16s -o out` produces the layout of design §4 and exits 0.

### P1: Explore the catalog in the viewer ⭐ MVP

As a Blutils user, I want to browse the databases in the viewer and see what to run.

1. WHEN the user opens `/databases` THEN the viewer SHALL list every catalog entry with marker,
   group and description, and the navbar SHALL link to the page. (UI-01)
2. WHEN the user types in the filter or picks a marker THEN the list SHALL narrow accordingly; an
   empty result SHALL show an empty state. (UI-02)
3. WHEN the user selects a database THEN the viewer SHALL show its details with live sequences,
   size and last update from the provider metadata; while loading it SHALL show a placeholder and
   on failure a short notice, keeping the rest of the page usable. (UI-03)
4. WHEN a database is selected THEN the viewer SHALL show the ordered CLI commands to install the
   CLI, check the host, download/build the database and run `blu blastn run-with-consensus`
   against it, each with a copy button; the paths in the commands SHALL follow the output
   directory the user types. (UI-04)
5. WHEN `/databases?db=<id>` is opened THEN that database SHALL be selected. (UI-05)

**Independent test**: open `/databases?db=ncbi-its-fungi`, copy the download command.

### P2: Documentation

1. The engine book and README SHALL document `list` and `download` and keep the manual path.
   (DOC-01)
2. The monorepo `CLAUDE.md` SHALL describe the catalog as a second cross-module contract and CI
   SHALL fail when the two copies differ. (DOC-02)

## Edge cases

- Output directory does not exist → created.
- Provider `.md5` file unreachable → fail before downloading the archive.
- `--skip-build` followed by a run without it → build runs without downloading again.
- Metadata `last-updated` missing → manifest stores `null`.

## Requirement traceability

| ID | Story | Task | Status |
|---|---|---|---|
| CAT-01..04 | List in CLI | T1, T2, T6 | Implemented |
| DL-01..08 | Download and build | T3, T4, T5, T6, T7 | Implemented |
| UI-01..05 | Viewer page | T9, T10, T11 | Implemented |
| DOC-01 | Docs | T8 | Implemented |
| DOC-02 | Contract + CI | T12 | Implemented |

## Success criteria

- [ ] `cargo test --workspace` and `cargo clippy --all-targets` pass with the new tests.
- [ ] `CI=true yarn test --watchAll=false`, `tsc` and `yarn build` pass.
- [ ] A real `blu build-db download ncbi-16s --skip-build` against NCBI produces a valid BLAST
      database directory and taxdump.
