# DuckDB extensions, served from this site's own origin

A DuckDB extension repository. DuckDB-WASM builds the URL it fetches an extension from
itself — `<repository>/v<revision>/<platform>/<name>.duckdb_extension.wasm` — so the layout
here is DuckDB's, not ours.

| | |
|---|---|
| file | `v1.4.4/wasm_eh/parquet.duckdb_extension.wasm` |
| source URL | `https://extensions.duckdb.org/v1.4.4/wasm_eh/parquet.duckdb_extension.wasm` |
| fetched | 2026-12-26, a plain `GET` with a generic client |
| size | 3,045,016 bytes; 698,772 bytes gzipped |
| sha256 | `01e6739388a4eeb11912efd19097bf664d805398b4976c28fef172d90bffaae3` |
| licence | MIT — see `LICENSE` in this directory |

## Licence

`parquet` is an in-tree extension of [`duckdb/duckdb`](https://github.com/duckdb/duckdb),
which is MIT, as is `@duckdb/duckdb-wasm`. MIT permits redistribution **on the condition that
"the above copyright notice and this permission notice shall be included in all copies"** — so
the notice travels with the bytes rather than being described near them. `LICENSE` beside this
file is `duckdb/duckdb`'s own, taken from tag `v1.4.4`
(`https://raw.githubusercontent.com/duckdb/duckdb/v1.4.4/LICENSE`, plain `GET`, generic
client, 2026-12-26, sha256
`7e17fd31249fa875cb3b1c5e05c6c3e99b75509f6a2804ca176c217834de1dcb`). It is under `public/`, so
it ships in `dist/` and is served from the same directory as the extension it covers:
`/duckdb-extensions/LICENSE`.

**Byte-identical to upstream, deliberately.** A DuckDB extension carries a signature footer
after the WASM module and DuckDB verifies it on load, so these bytes may not be
re-compressed, stripped or rebuilt.

Why it is served from here rather than fetched from `extensions.duckdb.org`, how the
revision is pinned, and how to update it on a dependency bump:
`docs/architecture/duckdb-extensions.md` in the source tree, next to
`src/services/duckdbExtensionRepo.ts`.
