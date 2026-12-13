# CLI Reference

The `cobol-rs` binary provides two modes: **single-file mode** (prints canonical JSON IR v3 to `stdout`) and **batch manifest mode** (parses a list of files in parallel into `--output-dir`).

## Synopsis

```text
cobol-rs SOURCE [--format FIXED|VARIABLE|TANDEM] [-I DIR]... [--copybook-ext EXT,...] [--ignore-syntax-errors]
cobol-rs --manifest FILE --output-dir DIR [--format FIXED|VARIABLE|TANDEM | FIXED|VARIABLE|TANDEM] [-I DIR]... [--copybook-ext EXT,...] [--ignore-syntax-errors] [-j N|--jobs N]
```

Running `cobol-rs` with no arguments prints the usage summary to `stderr` and exits with code `1`.

## Options and Arguments

| Argument / Flag | Value | Default | Description |
| --- | --- | --- | --- |
| `SOURCE` | `<PATH>` | — | Positional input COBOL file (required unless `--manifest` is set) |
| `--format` | `FIXED \| VARIABLE \| TANDEM` | `FIXED` | Input line layout format (case-insensitive) |
| `-I` | `<DIR>` | none | Add a copybook search directory; repeat `-I` for multiple directories |
| `--copybook-ext` | `<EXT,...>` | `cpy,cbl,cob,copy,inc,txt,` | Comma-separated copybook extensions tried in order |
| `--ignore-syntax-errors` | flag | `false` | Enable tolerant LL error recovery instead of failing on syntax errors |
| `--manifest` | `<FILE>` | — | Path to a newline-delimited list of COBOL source files |
| `--output-dir` | `<DIR>` | — | Output directory for batch IR files (required with `--manifest`) |
| `-j`, `--jobs` | `<N>` | CPU count | Number of worker threads in `--manifest` mode (`N >= 1`) |

> [!NOTE]
> In `--manifest` mode, you may also pass `FIXED`, `VARIABLE`, or `TANDEM` as a positional argument (case-insensitive) instead of `--format`:
> ```bash
> cobol-rs --manifest files.txt FIXED --output-dir ./ir-out -I ./copybooks
> ```

### Copybook Extension Handling (`--copybook-ext`)

- The default extension list is `["cpy", "cbl", "cob", "copy", "inc", "txt", ""]`.
- The trailing empty element `""` allows matching **extensionless** copybook files (for example, `COPY ACCTREC.` matching `ACCTREC`).
- When passing `--copybook-ext`, entries are split on `,`, trimmed of whitespace, and stripped of any leading `.` (e.g., `--copybook-ext .cpy,.cbl,` matches `.cpy`, `.cbl`, and extensionless names).

### Source Formats (`--format`)

| Format | Description |
| --- | --- |
| `FIXED` | Standard 80-column fixed format (columns 1–6 sequence area, column 7 indicator, columns 8–72 Program Text, columns 73–80 identification area) |
| `VARIABLE` | Variable-length lines without the 80-column right margin truncation |
| `TANDEM` | Free-start Tandem format with no leading 6-column sequence area |

See [[Preprocessing-and-Copybooks]] and [[Error-Handling-and-Dialects]] for exact column rules and line rewriting details.

## Execution Modes

```mermaid
flowchart TD
    Start["cobol-rs args"] --> Check{"--manifest set?"}
    Check -- No --> Single["Require SOURCE<br/>parse_file_with_options(...)"]
    Single --> SingleOk{"Ok(ir)?"}
    SingleOk -- Yes --> StdoutIR["Print JSON IR to stdout<br/>Exit 0"]
    SingleOk -- No --> StderrErr["Print error to stderr<br/>Exit 1"]

    Check -- Yes --> RequireOut["Require --output-dir<br/>Create dir if missing"]
    RequireOut --> ReadMan["Read non-empty trimmed lines<br/>with 0-based line indices"]
    ReadMan --> Workers["Run across min(jobs, entries.len()) threads"]
    Workers --> Entry{"Per-file parse"}
    Entry -- Ok --> WriteFile["Write {line_idx:04}_{stem}.json<br/>stdout: PARSED: src\\tdest"]
    Entry -- "Parse Err" --> LogErr["stderr: ERROR: src: err<br/>(batch continues)"]
    Entry -- "Fatal (serialize/write)" --> Fatal["stderr: err<br/>Exit 1"]
```

### Single-File Mode

Parses `SOURCE`, resolves `COPY` and `EXEC SQL INCLUDE` directives across `-I` directories, and prints the canonical JSON IR v3 object on `stdout`:

```bash
cobol-rs PROGRAM.cbl --format FIXED -I ./copybooks -I ./shared-copybooks > program.ir.json
```

- **Success**: writes serialized JSON to `stdout` and exits with `0` (`ExitCode::SUCCESS`).
- **Failure**: writes the diagnostic string to `stderr` and exits with `1` (`ExitCode::FAILURE`).

### Batch Manifest Mode

Reads `--manifest <FILE>` line by line (skipping blank or whitespace-only lines), parses each path across a scoped thread pool, and writes compact JSON into `--output-dir`:

```bash
cobol-rs --manifest corpus.txt --format FIXED --output-dir ./ir-out -I ./copybooks -j 8
```

- **Output file naming**: Each parsed entry is written to `{line_idx:04}_{stem}.json` inside `--output-dir`, where `line_idx` is the zero-padded 0-based line index from the manifest and `stem` is the file stem (defaulting to `"program"` if absent). This guarantees collision-free output even when different directories contain identically named COBOL files.
- **Worker count (`-j` / `--jobs`)**: Defaults to `std::thread::available_parallelism()` (falling back to `1`), clamped to `entries.len().max(1)`. Passing `0` or a non-integer fails with an argument error.
- **Output reporting**:
  - Parsed files print `PARSED: <source>\t<dest>` to `stdout` in manifest order.
  - Per-file parse errors print `ERROR: <source>: <err>` to `stderr` without aborting the remaining entries.
  - Unreadable manifests, directory creation failures, JSON serialization failures, or file write errors are fatal and exit with `1`.

> [!WARNING]
> Because per-file parse failures in `--manifest` mode are logged as `ERROR: ...` on `stderr` rather than aborting the batch, automated pipelines should check `stderr` or count `PARSED:` lines on `stdout` to verify full batch coverage.

## Related Pages

- [[Getting-Started]] — building `cobol-rs` and minimal examples
- [[JSON-IR-v3-Schema]] — structure of the emitted JSON IR files
- [[Error-Handling-and-Dialects]] — how `--ignore-syntax-errors` changes parser recovery
