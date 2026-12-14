# 011 — Tasks

| ID | Task | Where | Depends on | Tests | Status |
|---|---|---|---|---|---|
| T1 | Catalog JSON + dto (`ReferenceDatabaseCatalog::load`) | `core/assets`, `core/src/domain/dtos/reference_database.rs` | — | unit | Done |
| T2 | `FetchRemoteArchive` port + `list_reference_databases` | `core/src/domain/entities`, `core/src/use_cases` | T1 | integration (mock) | Done |
| T3 | `download_reference_database` (MD5, reuse, extract, build, manifest) | `core/src/use_cases` | T2 | integration (mock, tempdir) | Done |
| T4 | `check_download_requirements` | `core/src/use_cases/check_host_requirements.rs` | — | e2e via T7 | Done |
| T5 | `FetchRemoteArchiveProcRepository` (curl, tar) | `adapters/proc` | T2 | real curl `file://` + tar | Done |
| T6 | CLI `build-db list` / `build-db download` | `ports/cli/src/cmds/db_builder`, `main.rs` | T3, T4, T5 | clap unit | Done |
| T7 | CLI e2e with fake `curl`/`tar` | `ports/cli/tests` | T6 | e2e | Done |
| T8 | Engine docs (book chapter 01, README) | `docs/book`, `README.md` | T6 | — | Done |
| T9 [P] | UI catalog copy, types, `buildCliCommands` | `blutils-ui/src/{constants,types,functions}` | T1 | unit | Done |
| T10 [P] | UI `/databases` page (filter, detail, live metadata, commands) | `blutils-ui/src/pages/databases` | T9 | integration | Done |
| T11 [P] | UI route + navbar link | `App.tsx`, `Shell.tsx` | T10 | integration | Done |
| T12 | Monorepo: catalog drift check, `CLAUDE.md`, `STATE.md` | `.github/workflows/contract.yml`, `.claude/CLAUDE.md`, `.specs/project` | T1, T9 | — | Done |

T9–T11 (viewer) run in parallel with T2–T8 (engine) once T1 fixes the catalog file.

Gates: engine `cargo test --workspace` + `cargo clippy --all-targets`; viewer
`CI=true npx craco test --watchAll=false` + `npx tsc --noEmit` + `CI=true npx craco build`.

## Results (2026-12-14)

- Engine: `cargo test --workspace` 404 passed / 0 failed / 3 ignored (BLAST+ smoke);
  `cargo clippy --all-targets` adds no warnings.
- Viewer: `tsc` clean; 40 suites / 566 tests pass; `craco build` compiles. The page was checked
  in a headless browser (wide and narrow) with live NCBI figures.
- Real run: `blu build-db download ncbi-its-fungi --skip-build` against NCBI took 65 s; a second
  run reused both archives and extractions in under 4 s.
- Not verified: the build step with a real BLAST+ (not installed on the development host); it is
  covered end to end with a fake `blastdbcmd` and a minimal taxdump.
- Design deviation: the taxonomy database is not built to a `.part` file. The existing build
  derives its output names from the given path and writes the JSON in one final step, so the
  previous file is removed before a rebuild instead.
