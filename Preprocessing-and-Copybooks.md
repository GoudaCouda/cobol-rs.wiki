# Preprocessing and Copybooks

Before the COBOL parser runs, `cobol_rs::preprocessor` reads physical source lines according to `SourceFormat`, normalizes indicators and dialect/comment-entry constructs, expands `COPY` and `EXEC SQL INCLUDE` members, applies `REPLACE` / `REPLACING` substitutions, and builds a `SourceMap` so every AST/ASG location resolves back to its original file and line number.

> [!TIP]
> For top-level `ParseOptions` setup, see [[Rust-SDK-Guide]]. For line-format error diagnostics, see [[Error-Handling-and-Dialects]].

---

## Preprocessing Pipeline

```mermaid
flowchart LR
    Raw["Raw COBOL Text"] --> LR["line_reader::read_lines\n(Fixed | Variable | Tandem)"]
    LR -->|"Vec<CobolLine>"| RW["line_rewriter::rewrite_and_serialize\n(indicators, inline *>, dialect, *>CE)"]
    RW -->|"code + 1-indexed line_map"| Doc["document::process_lines_with_source_map"]
    Doc -->|"TRIGGERS absent"| Fast["Fast path: emit code +\nSourceMap segments"]
    Doc -->|"TRIGGERS present"| Antlr["CobolPreprocessorParser\n(SLL -> LL fallback)"]
    Antlr -->|"COPY / EXEC SQL INCLUDE"| Res["CopybookResolver or\ncopybook_dirs lookup"]
    Res -->|"recursive preprocess + splice_child"| Out["(preprocessed code, SourceMap)"]
    Fast --> Out
```

---

## Source Formats and Line Reading (`preprocessor::line_reader`)

`SourceFormat` (re-exported at `cobol_rs::SourceFormat`) defines column boundaries for `parse_line` and `read_lines` (supporting both LF and CRLF line endings):

| Variant | CLI / `from_arg` | Sequence Area | Indicator Column | Area A | Area B | Comment Area (73+) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SourceFormat::Fixed` | `"FIXED"` | Cols 1–6 | Col 7 | Cols 8–11 | Cols 12–72 | Cols 73+ |
| `SourceFormat::Variable` | `"VARIABLE"` | Cols 1–6 | Col 7 | Cols 8–11 | Cols 12+ | *(none)* |
| `SourceFormat::Tandem` | `"TANDEM"` | *(none)* | Col 1 | Cols 2–5 | Cols 6+ | *(none)* |

### Indicator Characters & `LineType`

Valid indicator characters are `' '`, `'*'`, `'/'`, `'-'`, `'$'`, `'D'`, and `'d'`. Any other character in the indicator column returns an error from `read_lines`.

| Indicator | `LineType` Variant | Rewriter Behavior |
| :--- | :--- | :--- |
| `' '` | `LineType::Normal` | Right-trimmed (preserving trailing space after `,` or `;`) |
| `'*'` or `'/'` | `LineType::Comment` | Rewritten to `*> <content>` |
| `'-'` | `LineType::Continuation` | Joined onto the preceding line without a newline; handles open string literal continuation |
| `'D'` or `'d'` | `LineType::Debug` | Indicator cleared to `' '` |
| `'$'` | `LineType::CompilerDirective` | Content cleared to empty |

### Line Rewriting (`line_rewriter::rewrite_and_serialize`)

After `read_lines`, `rewrite_and_serialize` runs four passes before building a 1-indexed `line_map`:
1. **`process_indicators`**: normalizes debug/comment/continuation/directive lines and handles multi-line string literal continuations.
2. **`normalize_inline_comments`**: ensures `*>` has a trailing space (`*> `).
3. **`normalize_dialect_clauses`**: case-insensitively normalizes `DATA RECORDS IS` → `DATA RECORDS ARE` and `DATA RECORD ARE` → `DATA RECORD IS`.
4. **`mark_comment_entries`**: marks `IDENTIFICATION DIVISION` comment entries (`AUTHOR.`, `INSTALLATION.`, `DATE-WRITTEN.`, `DATE-COMPILED.`, `SECURITY.`, `REMARKS.`) with `*>CE` (and continues marking subsequent lines in `Fixed`/`Variable` formats while Area A is blank or the line is a comment).

---

## Document Expansion & Directives (`preprocessor::document`)

`process_lines_with_source_map` inspects the serialized code for any of 12 case-insensitive trigger substrings (`TRIGGERS`):
`cbl`, `copy`, `exec sql`, `exec sqlims`, `exec cics`, `process`, `replace`, `eject`, `skip1`, `skip2`, `skip3`, `title`.

* **Fast path:** If none of those triggers appear anywhere in the text, the ANTLR preprocessor lexer/parser is skipped completely and `SourceMap::add_code_segments` records the line mapping directly.
* **Parser path:** Runs `CobolPreprocessorLexer` + `CobolPreprocessorParser` in `PredictionMode::SLL` with `BailErrorStrategy`, automatically falling back to `PredictionMode::LL` with `DefaultErrorStrategy` if SLL fails.

### Supported Directives

| Construct | Preprocessor Action |
| :--- | :--- |
| `CBL` / `PROCESS`, `EJECT`, `SKIP1`–`SKIP3`, `TITLE` | Stripped from parser output (line numbers preserved via `SourceMap`) |
| `REPLACE ... BY ...` / `REPLACE OFF` | Evaluates replacement clauses sorted by descending replaceable length; matches whitespace-separated tokens across arbitrary ASCII whitespace |
| `COPY <name> [REPLACING ...]` | Resolves copybook via `CopybookResolver` or `copybook_dirs`, preprocesses it recursively, applies `REPLACING` clauses, and splices its `SourceMap` |
| `EXEC SQL INCLUDE <member> END-EXEC` | Leaves `SQLCA` and `SQLDA` as `*>EXECSQL` comments; otherwise resolves via `CopybookResolver` or filesystem search |
| `EXEC SQL ... END-EXEC` / `EXEC CICS ... END-EXEC` / `EXEC SQLIMS ... END-EXEC` | Rewritten to `*>EXECSQL ... }`, `*>EXECCICS ... }`, and `*>EXECSQLIMS ... }` line comments for the main COBOL parser |

---

## Copybook Resolution Rules

### 1. Custom `CopybookResolver` (`ParseOptions::copybook_resolver = Some(...)`)

When `copybook_resolver` is set, **all** `COPY` and non-builtin `EXEC SQL INCLUDE` directives are routed to `resolver.resolve(name)`:

* For `COPY`:
  * `Ok(Some(cb))` → preprocessed recursively and spliced into `SourceMap` under `cb.source_name`.
  * `Ok(None)` → fails with `"{source_file}:{line}: copybook {name} not found"`.
  * `Err(msg)` → fails with `"{source_file}:{line}: {msg}"`.
* For `EXEC SQL INCLUDE <member> END-EXEC` (other than `SQLCA` / `SQLDA`):
  * `Ok(Some(cb))` → expanded and spliced just like a copybook.
  * `Ok(None)` → treated as an inline `*>EXECSQL` block instead of failing.
  * `Err(msg)` → fails with `"{source_file}:{line}: {msg}"`.

### 2. Filesystem Lookup (`ParseOptions::copybook_resolver = None`)

* **`COPY <name>`** searches every directory in `ParseOptions::copybook_dirs`:
  * If `copybook_extensions` is **non-empty** (default: `["cpy", "cbl", "cob", "copy", "inc", "txt", ""]`), checks `<dir>/<name>.<ext>` (or `<dir>/<name>` when `ext == ""`). Leading dots on extensions are trimmed automatically.
  * If `copybook_extensions` is **empty**, reads each directory and matches files whose `file_stem` matches `<name>` case-insensitively.
  * Returns `Err("copybook {name} not found")` on 0 matches and `Err("ambiguous copybook {name}")` if more than 1 candidate exists across directories/extensions.
* **`EXEC SQL INCLUDE <member> END-EXEC`** searches `copybook_dirs` using `copybook_extensions` plus `DEFAULT_SQL_INCLUDE_EXTS` (`""`, `cpy`, `CPY`, `dcl`, `DCL`, `dclgen`, `DCLGEN`, `sql`, `SQL`, `inc`, `INC`, `cbl`, `cob`), skipping files whose basename matches the current `primary_source_file`, and falling back to stem/filename matching via `fs::read_dir`. If nothing matches, the statement stays an inline `*>EXECSQL` block.

### Cycle Detection

The preprocessor maintains an `active_files: Vec<PathBuf>` stack:
* Root file: `fs::canonicalize(path)` (for disk files) or `PathBuf::from(format!("memory://{source_name}"))` (for `analyze_str` / `parse_str`).
* Disk copybooks: `fs::canonicalize(&path)`.
* Resolver copybooks: `cb.key.clone()`.

If a copybook's key is already in `active_files`, preprocessing aborts with:
`"{source_file}:{line}: cyclic COPY {name}"` (or `cyclic EXEC SQL INCLUDE {name}`).

---

## `MemoryCopybookResolver` and Custom `CopybookResolver` Implementations

```rust
#[derive(Clone, Debug)]
pub struct ResolvedCopybook {
    pub key: PathBuf,
    pub source_name: String,
    pub content: String,
}

pub trait CopybookResolver: Send + Sync {
    fn resolve(&self, name: &str) -> Result<Option<ResolvedCopybook>, String>;
}
```

### `MemoryCopybookResolver`

`MemoryCopybookResolver` (re-exported at `cobol_rs::MemoryCopybookResolver`) provides an in-memory map:
* `MemoryCopybookResolver::new()` creates an empty resolver.
* `.insert(name, source_name, content) -> &mut Self` registers a copybook. `name` is trimmed and uppercased for case-insensitive lookup.
* When resolving `name`, `MemoryCopybookResolver` looks up the uppercased `name` and also falls back to `Path::new(&key).file_stem()`, setting `key` to `PathBuf::from(format!("memory://{source_name}"))`.

```rust
use cobol_rs::{analyze_str, MemoryCopybookResolver, ParseOptions};
use std::sync::Arc;

let mut resolver = MemoryCopybookResolver::new();
resolver
    .insert("CUSTCOPY", "CUSTCOPY.cpy", "       01 WS-CUST-NAME PIC X(30).\n")
    .insert("ERRCOPY", "ERRCOPY.cpy", "       01 WS-ERR-CODE PIC 9(4).\n");

let options = ParseOptions {
    copybook_resolver: Some(Arc::new(resolver)),
    ..ParseOptions::default()
};

let src = "\
       IDENTIFICATION DIVISION.
       PROGRAM-ID. CUSTPGM.
       DATA DIVISION.
       WORKING-STORAGE SECTION.
           COPY CUSTCOPY.
           COPY ERRCOPY.
       PROCEDURE DIVISION.
       MAIN-PARA.
           STOP RUN.
";

let program = analyze_str(src, "CUSTPGM.cbl", &options)?;
assert_eq!(program.data.entries.len(), 2);
```

### Custom `CopybookResolver` Example (Layered Libraries with Ambiguity Check)

```rust
use cobol_rs::{analyze_str, CopybookResolver, ParseOptions, ResolvedCopybook};
use std::{collections::HashMap, path::PathBuf, sync::Arc};

struct LayeredLibraryResolver {
    libraries: Vec<(String, HashMap<String, String>)>,
}

impl CopybookResolver for LayeredLibraryResolver {
    fn resolve(&self, name: &str) -> Result<Option<ResolvedCopybook>, String> {
        let needle = name.trim().to_ascii_uppercase();
        let mut hits = Vec::new();
        for (lib_name, members) in &self.libraries {
            if let Some(content) = members.get(&needle) {
                let source_name = format!("{lib_name}/{needle}.cpy");
                hits.push(ResolvedCopybook {
                    key: PathBuf::from(format!("lib://{source_name}")),
                    source_name,
                    content: content.clone(),
                });
            }
        }
        match hits.len() {
            0 => Ok(None),
            1 => Ok(Some(hits.remove(0))),
            _ => Err(format!("ambiguous copybook {name}")),
        }
    }
}
```

> [!IMPORTANT]
> Make sure `ResolvedCopybook::key` uniquely identifies each distinct copybook (e.g., `vfs://lib/MEMBER.cpy`). Reusing the same `key` for two different copybooks would trigger a false-positive cycle error if one includes the other.

---

## `SourceMap` Resolution (`preprocessor::source_map`)

`SourceMap` translates `(prep_line, prep_column)` coordinates from preprocessed output back into original `(source_file, line, column)` coordinates:

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct SourceMapEntry {
    pub prep_start_line: usize,
    pub prep_end_line: usize,
    pub source_file: String,
    pub orig_start_line: usize,
    pub orig_end_line: usize,
}

#[derive(Clone, Debug, PartialEq, Eq)]
pub struct ResolvedLocation {
    pub source_file: String,
    pub line: usize,
    pub column: usize,
}

#[derive(Clone, Debug, Default)]
pub struct SourceMap {
    pub primary_source_file: String,
    pub entries: Vec<SourceMapEntry>,
}
```

### Key Methods on `SourceMap`

* **`SourceMap::new(primary_source_file)`** — initializes an empty map with `primary_source_file`.
* **`add_entry(prep_start_line, prep_end_line, source_file, orig_start_line, orig_end_line)`** — appends a contiguous line range (substituting `primary_source_file` if `source_file` is empty).
* **`splice_child(parent_prep_start_line, child_map)`** — shifts every entry in an expanded copybook's `SourceMap` by `parent_prep_start_line - 1` and appends them into the parent map.
* **`add_code_segments(prep_start, prep_end, code_start, code_end, source_file, line_map)`** — splits contiguous regions whenever `line_map` jumps across physical lines (e.g., due to `-` continuation lines).
* **`resolve(prep_line, prep_column) -> ResolvedLocation`**:
  * If `entries` is empty, returns `primary_source_file` at `(prep_line, prep_column)`.
  * Otherwise, binary-searches `entries` for `prep_line in prep_start_line..=prep_end_line` and computes `orig_start_line + (prep_line - prep_start_line)`.
  * If `prep_line` falls outside recorded ranges, clamps to the start of the first entry or relative to the end of the last entry (`>= 1`).

### Using `program.source_map` Directly

Every `SourceLocation` on `ProgramAsg` nodes is already resolved through `SourceMap` via `SourceLocation::from_ctx`. If you also want to resolve arbitrary preprocessed coordinates (for instance, from custom diagnostics or line-level tooling):

```rust
use cobol_rs::{analyze_str, MemoryCopybookResolver, ParseOptions};
use std::sync::Arc;

let mut resolver = MemoryCopybookResolver::new();
resolver.insert(
    "SHARED",
    "SHARED.cpy",
    "       01 WS-SHARED-A PIC X(4).\n       01 WS-SHARED-B PIC X(4).\n",
);

let options = ParseOptions {
    copybook_resolver: Some(Arc::new(resolver)),
    ..ParseOptions::default()
};

let src = "\
       IDENTIFICATION DIVISION.
       PROGRAM-ID. MAPDEMO.
       DATA DIVISION.
       WORKING-STORAGE SECTION.
           COPY SHARED.
       PROCEDURE DIVISION.
       MAIN-PARA.
           STOP RUN.
";

let program = analyze_str(src, "MAPDEMO.cbl", &options)?;
for entry in &program.data.entries {
    println!(
        "{:?} -> {:?}:L{}",
        entry.name, entry.location.source_file, entry.location.start_line
    );
}
// Manual lookup using SourceMap::resolve:
let loc = program.source_map.resolve(5, 8);
println!("Preprocessed line 5 -> {}:{}", loc.source_file, loc.line);
```

---

## Related Pages

* [[Rust-SDK-Guide]] — High-level `analyze_*` and `parse_*` APIs
* [[ASG-and-Visitors]] — Inspecting `SourceLocation` on ASG nodes
* [[Error-Handling-and-Dialects]] — Format errors, SLL→LL fallback, and `ignore_syntax_errors`
* [[Architecture-and-Grammars]] — Preprocessor and main COBOL ANTLR4 grammars
