# 011 — Reference database catalog: design

## 1. Overview

```
core/assets/reference-databases.json  ──copy──▶  blutils-ui/src/constants/reference-databases.json
        │ include_str!                                   │ import
        ▼                                                ▼
core  dtos::reference_database (catalog types)     pages/databases (list, detail, commands)
core  entities::fetch_remote_archive (port)              │ fetch(metadataUrl)  ── NCBI (CORS *)
core  use_cases::list_reference_databases
core  use_cases::download_reference_database ──▶ build_ref_db_from_ncbi_files (existing)
        ▲ trait object
adapters/proc  fetch_remote_archive (curl, tar)
ports/cli      build-db list | build-db download
```

Dependency direction is unchanged: `ports/cli → core`, `ports/cli → adapters/proc`.

## 2. Catalog file (the cross-module contract)

`modules/blutils/core/assets/reference-databases.json`, camelCase, copied byte-for-byte to
`modules/blutils-ui/src/constants/reference-databases.json`.

```
{ "version": 1,
  "taxonomy":  { "provider", "name", "archiveUrl", "md5Url" },
  "databases": [ { "id", "provider", "marker", "group", "description",
                   "blastDatabaseName", "taxon", "archiveUrl", "md5Url", "metadataUrl" } ] }
```

- `id` is provider-prefixed and lowercase (`ncbi-16s`, `ncbi-its-fungi`, …) so future providers
  cannot collide.
- `taxon` is the suggested `--taxon` value (`bacteria`, `fungi`, `eukaryotes`).
- Rust: `ReferenceDatabaseCatalog`, `ReferenceDatabase`, `TaxonomySource`, `Provider` (enum, only
  `Ncbi`) in `core/src/domain/dtos/reference_database.rs`; `ReferenceDatabaseCatalog::load()`
  parses the embedded file. TypeScript mirror: `src/types/ReferenceDatabase.ts`.

## 3. Engine

**Port** — `core/src/domain/entities/fetch_remote_archive.rs`:

```rust
pub trait FetchRemoteArchive: Sync + Send + Debug {
    fn fetch_text(&self, url: &str) -> Result<String, MappedErrors>;
    fn download(&self, url: &str, destination: &Path) -> Result<(), MappedErrors>;
    fn extract(&self, archive: &Path, destination: &Path) -> Result<(), MappedErrors>;
}
```

**Adapter** — `adapters/proc/src/fetch_remote_archive.rs`, `FetchRemoteArchiveProcRepository`:
`curl --fail --location --silent --show-error [-o <dest>] <url>` and
`tar -xzf <archive> -C <destination>`. A non-zero exit becomes an `execution_err` carrying stderr.

**Use cases** (`core/src/use_cases`):

- `list_reference_databases(marker, fetcher: Option<&dyn FetchRemoteArchive>)` →
  `Vec<ReferenceDatabaseListing>` (catalog entry + optional `RemoteMetadata { sequences,
  compressedBytes, lastUpdated }` parsed from the provider metadata JSON).
- `download_reference_database(config, fetcher)` → `DownloadedReferenceDatabase`. For the BLAST
  archive and the taxdump: fetch the MD5, reuse the local archive when it matches, otherwise
  download to `<name>.part`, verify (streamed `md5`), rename. Extract when downloaded, forced, or
  the target is missing. Build via `build_ref_db_from_ncbi_files` unless skipped or already
  current. Write the manifest.
- `check_download_requirements()` next to `check_host_requirements`, sharing the `which` loop,
  for `curl` and `tar`.

**CLI** — `ports/cli/src/cmds/db_builder`: `List { marker, remote, format }` and
`Download { id, output_directory, force, skip_build, + the three build options }`. `list` prints
a plain aligned table (or JSON) on stdout; `download` prints the summary and the next command.

## 4. Output layout of `download`

```
<DIR>/archives/<blastDatabaseName>.tar.gz
<DIR>/archives/new_taxdump.tar.gz
<DIR>/<blastDatabaseName>/<blastDatabaseName>.n*     # -d <DIR>/<name>/<name>
<DIR>/new_taxdump/*.dmp
<DIR>/<blastDatabaseName>.blutils.json               # -t
<DIR>/<blastDatabaseName>.non-mapped.tsv             # written by the existing build
<DIR>/<id>.manifest.json
```

The viewer builds its commands from the same layout (`src/functions/reference-database-commands.ts`).
The layout is therefore part of the contract: changing it means changing both sides.

## 5. Viewer

- Route `${HOME}/databases`, lazy-loaded like Docs; navbar link "Databases".
- `pages/databases/index.tsx`: filter input + marker chips, list of entries, detail panel for the
  selected entry (`?db=<id>`), live metadata via `fetch(metadataUrl)`.
- `functions/reference-database-commands.ts`: pure `buildCliCommands(database, outputDir)` →
  ordered `{ title, description, command }[]`.
- A visible copy button component for command blocks (the existing `CopyToClipboard` icon only
  appears on group hover).

## 6. Testing

| Layer | Type | Where |
|---|---|---|
| catalog dto | unit | in-file `mod tests` |
| use cases (mock fetcher, tempdir) | integration | `core/tests/reference_databases.rs` |
| proc adapter | real `curl file://` + `tar` in a tempdir | `adapters/proc/tests/fetch_remote_archive.rs` |
| clap parsing | unit | `ports/cli/src/main.rs` `mod tests` |
| `blu build-db list/download` | e2e, fake `curl`/`tar` on the child `PATH` | `ports/cli/tests/reference_databases.rs` |
| UI functions / page | unit / integration (MemoryRouter, `fetch` spy) | co-located |

## 7. Risks

- NCBI renames or drops an archive → catalog entry breaks; `--remote` listing and the MD5 fetch
  surface it early. The catalog version is bumped with the engine release.
- The commands shown by the viewer and printed by the CLI are written twice (TS and Rust); both
  derive from the §4 layout and are covered by tests on each side.
