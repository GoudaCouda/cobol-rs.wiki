# Rust SDK Guide

`cobol-rs` exposes a pure-Rust, `#![forbid(unsafe_code)]` library API for preprocessing, parsing, analyzing, and lowering COBOL-85/2002 source into either a typed **Abstract Semantic Graph (`ProgramAsg`)** or **canonical JSON IR v3 (`serde_json::Value`)**.

> [!TIP]
> Looking for the CLI flags instead of the Rust crate? See [[CLI-Reference]] and [[Getting-Started]].

---

## Adding `cobol-rs` as a Dependency

The workspace crate name is `cobol-rs` (imported in Rust as `cobol_rs`), targeting Rust edition `2021` with `antlr4rust = "=0.6.0"`, `serde`, and `serde_json`.

```toml
[dependencies]
cobol-rs = { path = "../cobol-rs" } # or git dependency
serde_json = "1"
```

---

## Entry-Point Matrix

All high-level entry points live at the crate root (`cobol_rs::*`). Every entry point runs preprocessing and ANTLR4 parsing on a dedicated worker thread with a **16 MiB stack** (`PARSER_STACK_SIZE`), protecting callers from stack overflows on deeply nested COBOL rule trees.

| Function | Input | Output | Configuration | Best For |
| :--- | :--- | :--- | :--- | :--- |
| `analyze_file` | `&Path` | `Result<ProgramAsg, String>` | `&ParseOptions` | Typed ASG traversal & static analysis from disk |
| `analyze_str` | `&str`, `source_name: &str` | `Result<ProgramAsg, String>` | `&ParseOptions` | In-memory ASG analysis (LSPs, tests, virtual FS) |
| `parse_file_with_config` | `&Path` | `Result<serde_json::Value, String>` | `&ParseOptions` | Canonical JSON IR v3 from disk with full config |
| `parse_str` | `&str`, `source_name: &str` | `Result<serde_json::Value, String>` | `&ParseOptions` | Canonical JSON IR v3 from in-memory source |
| `parse_file` | `&Path`, `&[PathBuf]`, `&[String]` | `Result<serde_json::Value, String>` | Fixed format, strict | Simple disk-to-IR v3 with default options |
| `parse_file_with_options` | `&Path`, `&[PathBuf]`, `&[String]`, `SourceFormat`, `bool` | `Result<serde_json::Value, String>` | Explicit format & strictness | Disk-to-IR v3 without a custom `CopybookResolver` |

```mermaid
flowchart LR
    Src["File (&Path) or String (&str)"] --> Prep["Preprocessor\n(SourceFormat + CopybookResolver)"]
    Prep -->|"code + SourceMap"| Parse["ANTLR4 COBOL Parser\n(16 MiB thread stack)"]
    Parse -->|"analyze_file / analyze_str"| ASG["ProgramAsg\n(Environment, Data, Procedure, SourceMap)"]
    Parse -->|"parse_file* / parse_str"| IR["serde_json::Value\n(JSON IR v3 + Audit Summary)"]
```

---

## Configuring Parsing with `ParseOptions`

`ParseOptions` controls source format, copybook discovery, syntax error handling, and virtual copybook resolution:

```rust
#[derive(Clone)]
pub struct ParseOptions {
    pub format: SourceFormat,
    pub copybook_dirs: Vec<PathBuf>,
    pub copybook_extensions: Vec<String>,
    pub ignore_syntax_errors: bool,
    pub copybook_resolver: Option<Arc<dyn CopybookResolver>>,
}
```

### Default Values

`ParseOptions::default()` initializes:

| Field | Default Value | Notes |
| :--- | :--- | :--- |
| `format` | `SourceFormat::Fixed` | Columns 1–6 sequence, 7 indicator, 8–72 Areas A & B |
| `copybook_dirs` | `vec![]` | Searched in order when `copybook_resolver` is `None` |
| `copybook_extensions` | `["cpy", "cbl", "cob", "copy", "inc", "txt", ""]` | Includes empty string `""` for extensionless copybooks |
| `ignore_syntax_errors` | `false` | Strict mode fails on syntax errors; `true` enables recovery |
| `copybook_resolver` | `None` | When `Some(...)`, overrides filesystem copybook lookup |

`ParseOptions` implements `Clone` and `fmt::Debug`. Its `Debug` output prints `has_copybook_resolver: bool` rather than requiring `CopybookResolver` implementations to implement `Debug`.

> [!NOTE]
> Because each entry point runs on a spawned parser thread, `options` is cloned into the worker closure (`Send + 'static`). Storing your resolver in `Arc<dyn CopybookResolver>` keeps cloning zero-copy.

---

## Analyzing COBOL to a Typed `ProgramAsg`

`analyze_file` and `analyze_str` lower the parse tree directly into `ProgramAsg` without serializing JSON:

```rust
pub struct ProgramAsg {
    pub program_id: String,
    pub source_map: SourceMap,
    pub environment: EnvironmentDivisionAsg,
    pub data: DataDivisionAsg,
    pub procedure: ProcedureDivisionAsg,
}
```

* **`program_id`** is extracted from `IDENTIFICATION DIVISION` (`PROGRAM-ID`), stripped of surrounding quotes. If absent or empty, it falls back to the file stem of `path` / `source_name`, or `"PROGRAM"`.
* **`source_map`** maps preprocessed lines back to original files and lines (including expanded `COPY` and `EXEC SQL INCLUDE` members).

### Example: `analyze_str` + `walk_program`

```rust
use cobol_rs::{analyze_str, walk_program, AsgVisitor, ParseOptions};
use cobol_rs::asg::{data::{DataDivisionAsg, DataEntry}, procedure::ParagraphAsg, statement_asg::StatementAsg};

struct SummaryVisitor {
    data_items: usize,
    paragraphs: Vec<String>,
    statements: usize,
}

impl AsgVisitor for SummaryVisitor {
    fn visit_data_entry(&mut self, _data: &DataDivisionAsg, entry: &DataEntry) {
        if entry.name.is_some() {
            self.data_items += 1;
        }
    }

    fn visit_paragraph(&mut self, paragraph: &ParagraphAsg) {
        self.paragraphs.push(paragraph.name.clone());
    }

    fn visit_statement(&mut self, _stmt: &StatementAsg) {
        self.statements += 1;
    }
}

fn main() -> Result<(), String> {
    let src = "\
       IDENTIFICATION DIVISION.
       PROGRAM-ID. PAYCALC.
       DATA DIVISION.
       WORKING-STORAGE SECTION.
       01 WS-GROSS-PAY PIC 9(7)V99 VALUE 0.
       PROCEDURE DIVISION.
       CALC-PARA.
           COMPUTE WS-GROSS-PAY = 40 * 25.
           STOP RUN.
";

    let program = analyze_str(src, "PAYCALC.cbl", &ParseOptions::default())?;
    assert_eq!(program.program_id, "PAYCALC");

    let mut visitor = SummaryVisitor {
        data_items: 0,
        paragraphs: Vec::new(),
        statements: 0,
    };
    walk_program(&program, &mut visitor);

    println!(
        "{}: {} data items, paragraphs={:?}, {} statements",
        program.program_id, visitor.data_items, visitor.paragraphs, visitor.statements
    );
    Ok(())
}
```

### Example: `analyze_file` with Copybook Directories

```rust
use cobol_rs::{analyze_file, ParseOptions, SourceFormat};
use std::path::{Path, PathBuf};

fn inspect_program(path: &Path) -> Result<(), String> {
    let options = ParseOptions {
        format: SourceFormat::Variable,
        copybook_dirs: vec![PathBuf::from("./copybooks"), PathBuf::from("./includes")],
        ignore_syntax_errors: false,
        ..ParseOptions::default()
    };

    let program = analyze_file(path, &options)?;
    println!("Program ID: {}", program.program_id);
    println!("FILE-CONTROL entries: {}", program.environment.file_controls.len());
    println!("Data entries: {}", program.data.entries.len());
    println!("Paragraphs: {}", program.procedure.paragraphs.len());
    Ok(())
}
```

For full coverage of the ASG types, `AsgVisitor` traversal order, `TypedRoleExpr`, `ExprCallsAsg`, and `SymbolTable`, read [[ASG-and-Visitors]].

---

## Emitting Canonical JSON IR v3

When downstream tooling consumes JSON IR v3 (see [[JSON-IR-v3-Schema]] and [[Memory-Layout-and-Audit]]), use `parse_file_with_config` or `parse_str`:

```rust
use cobol_rs::{parse_file_with_config, ParseOptions, SourceFormat};
use std::path::{Path, PathBuf};

fn emit_ir(path: &Path) -> Result<serde_json::Value, String> {
    let options = ParseOptions {
        format: SourceFormat::Fixed,
        copybook_dirs: vec![PathBuf::from("./copybooks")],
        ..ParseOptions::default()
    };
    let ir = parse_file_with_config(path, &options)?;
    assert_eq!(ir["irSchemaVersion"], 3);
    Ok(ir)
}
```

### `parse_str` for In-Memory JSON IR

`parse_str(content, source_name, &options)` runs the exact same pipeline as `parse_file_with_config`, using `source_name` as:
1. The primary filename in `SourceMap` and emitted `"location.sourceFile"` fields.
2. The cycle-detection root key `memory://{source_name}`.
3. The fallback `"programId"` stem if `PROGRAM-ID` is omitted.

> [!IMPORTANT]
> When emitting JSON IR v3, if total computed `workingStorageBytes` exceeds `i32::MAX`, `parse_file_with_config`, `parse_str`, `parse_file`, and `parse_file_with_options` return `Err("working storage exceeds size limit")`.

---

## Copybook Resolution in `ParseOptions`

By default (`copybook_resolver: None`), `COPY` and `EXEC SQL INCLUDE` directives look up files on disk inside `copybook_dirs`. For tests, LSP servers, or database/archive-backed source trees, attach a `CopybookResolver` to `ParseOptions::copybook_resolver`.

### Using `MemoryCopybookResolver`

`MemoryCopybookResolver` stores copybooks in a case-insensitive map keyed by member name:

```rust
use cobol_rs::{parse_str, MemoryCopybookResolver, ParseOptions};
use std::sync::Arc;

fn parse_with_virtual_copybook() -> Result<(), String> {
    let mut resolver = MemoryCopybookResolver::new();
    resolver.insert(
        "ACCTREC",
        "ACCTREC.cpy",
        "       01 WS-ACCT-NO PIC X(10).\n",
    );

    let options = ParseOptions {
        copybook_resolver: Some(Arc::new(resolver)),
        ..ParseOptions::default()
    };

    let src = "\
       IDENTIFICATION DIVISION.
       PROGRAM-ID. LEDGER.
       DATA DIVISION.
       WORKING-STORAGE SECTION.
           COPY ACCTREC REPLACING ==WS-ACCT-NO== BY ==WS-ACCOUNT-ID==.
       PROCEDURE DIVISION.
       MAIN-PARA.
           MOVE '0000000042' TO WS-ACCOUNT-ID.
           STOP RUN.
";

    let ir = parse_str(src, "LEDGER.cbl", &options)?;
    let ws = ir["dataDictionary"]["workingStorageSection"]
        .as_array()
        .expect("working storage entries");
    assert_eq!(ws[0]["name"], "WS-ACCOUNT-ID");
    assert_eq!(ws[0]["location"]["sourceFile"], "ACCTREC.cpy");
    Ok(())
}
```

### Implementing a Custom `CopybookResolver`

Any thread-safe type (`Send + Sync`) can implement `cobol_rs::CopybookResolver`:

```rust
use cobol_rs::{CopybookResolver, ResolvedCopybook};
use std::path::PathBuf;

struct PrefixedResolver {
    prefix: String,
}

impl CopybookResolver for PrefixedResolver {
    fn resolve(&self, name: &str) -> Result<Option<ResolvedCopybook>, String> {
        // Return Ok(Some(ResolvedCopybook)) when found,
        // Ok(None) when absent, or Err(msg) on I/O or ambiguity errors.
        let normalized = name.trim().to_ascii_uppercase();
        if normalized == "COMMONHDR" {
            let source_name = format!("{}/{normalized}.cpy", self.prefix);
            Ok(Some(ResolvedCopybook {
                key: PathBuf::from(format!("vfs://{source_name}")),
                source_name,
                content: "       01 WS-HDR-VER PIC 9(2) VALUE 1.\n".to_owned(),
            }))
        } else {
            Ok(None)
        }
    }
}
```

See [[Preprocessing-and-Copybooks]] for cycle-detection rules, `EXEC SQL INCLUDE` fallback semantics, `REPLACE`/`REPLACING` behavior, and `SourceMap` resolution.

---

## Error Handling

All public functions return `Result<T, String>`. Failures include:
* Source file I/O errors (`"<path>: <io error>"`)
* Unknown `SourceFormat` or invalid fixed/variable/tandem line indicator characters (see [[Error-Handling-and-Dialects]])
* Missing copybooks (`"<file>:<line>: copybook <name> not found"`) or ambiguous copybooks (`"<file>:<line>: ambiguous copybook <name>"`)
* Cyclic `COPY` / `EXEC SQL INCLUDE` chains (`"<file>:<line>: cyclic <kind> <name>"`)
* Preprocessor or parser syntax errors when `ignore_syntax_errors` is `false`
* Working storage overflow (`"working storage exceeds size limit"`) during IR v3 generation

---

## Related Pages

* [[ASG-and-Visitors]] — Typed ASG structures, `AsgVisitor`, `walk_*` helpers, `ExprCallsAsg`, and `SymbolTable`
* [[Preprocessing-and-Copybooks]] — `SourceFormat`, line rewriting, `COPY`/`REPLACE`, `CopybookResolver`, and `SourceMap`
* [[JSON-IR-v3-Schema]] — Complete JSON IR v3 specification
* [[Memory-Layout-and-Audit]] — Byte-offset calculation and `asgAuditSummary`
* [[Error-Handling-and-Dialects]] — Strict vs. `ignore_syntax_errors` parsing and line format rules
