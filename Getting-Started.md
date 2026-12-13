# Getting Started

This guide covers building the `cobol-rs` CLI, adding `cobol_rs` as a Rust dependency, and running your first COBOL analysis.

## Prerequisites

- **Rust toolchain** (Edition 2021; `cargo` and `rustc` installed)
- **Git** (for cloning or referencing the Git dependency)

## Building and Running the CLI

Clone the repository and build the release binary:

```bash
git clone https://github.com/GoudaCouda/cobol-rs.git
cd cobol-rs
cargo build --release
```

This produces `target/release/cobol-rs` (or `target/release/cobol-rs.exe` on Windows).

### Parse a Single Program

By default, `cobol-rs` reads `FIXED` format source and writes canonical JSON IR v3 to `stdout`:

```bash
cobol-rs PROGRAM.cbl --format FIXED -I ./copybooks
```

### Batch-Parse a Manifest

Provide a newline-delimited list of source file paths via `--manifest` and an output directory via `--output-dir`:

```bash
cobol-rs --manifest files.txt FIXED --output-dir ./ir-out -I ./copybooks
```

See [[CLI-Reference]] for all flags, copybook extension defaults, and batch output naming.

## Using the Rust SDK

Add `cobol-rs` to your `Cargo.toml`:

```toml
[dependencies]
cobol-rs = { git = "https://github.com/GoudaCouda/cobol-rs" }
```

The Rust library crate name is `cobol_rs`.

### 1. Walk a Typed ASG (`analyze_str` + `AsgVisitor`)

Use `analyze_str` (or `analyze_file` for files on disk) to build a `ProgramAsg`, then walk it with `walk_program` and a custom `AsgVisitor`:

```rust
use cobol_rs::{analyze_str, walk_program, AsgVisitor, ParseOptions};
use cobol_rs::asg::{
    procedure::ParagraphAsg,
    statement_asg::StatementAsg,
};

struct PrintVisitor;

impl AsgVisitor for PrintVisitor {
    fn visit_paragraph(&mut self, para: &ParagraphAsg) {
        println!("Paragraph {} ({} statements)", para.name, para.statements.len());
    }

    fn visit_statement(&mut self, stmt: &StatementAsg) {
        println!("  [{}] {}", stmt.stmt_type, stmt.raw_text);
    }
}

fn main() -> Result<(), String> {
    let src = r#"       IDENTIFICATION DIVISION.
       PROGRAM-ID. DEMO.
       PROCEDURE DIVISION.
       MAIN-PARA.
           STOP RUN.
"#;

    let program = analyze_str(src, "DEMO.cbl", &ParseOptions::default())?;
    assert_eq!(program.program_id, "DEMO");
    walk_program(&program, &mut PrintVisitor);
    Ok(())
}
```

### 2. Parse In-Memory Source with Virtual Copybooks

Use `MemoryCopybookResolver` with `ParseOptions::copybook_resolver` to resolve `COPY` and `EXEC SQL INCLUDE` directives without reading copybooks from disk:

```rust
use cobol_rs::{parse_str, MemoryCopybookResolver, ParseOptions};
use std::sync::Arc;

fn main() -> Result<(), String> {
    let mut resolver = MemoryCopybookResolver::new();
    resolver.insert("ACCTCOPY", "ACCTCOPY.cpy", "       01 WS-ACCT-ID PIC X(8).\n");

    let options = ParseOptions {
        copybook_resolver: Some(Arc::new(resolver)),
        ..ParseOptions::default()
    };

    let src = r#"       IDENTIFICATION DIVISION.
       PROGRAM-ID. MEMTEST.
       DATA DIVISION.
       WORKING-STORAGE SECTION.
           COPY ACCTCOPY REPLACING ==WS-ACCT-ID== BY ==WS-CUST-ID==.
       PROCEDURE DIVISION.
       MAIN-PARA.
           MOVE '12345678' TO WS-CUST-ID.
           STOP RUN.
"#;

    let ir = parse_str(src, "MEMTEST.cbl", &options)?;
    assert_eq!(ir["irSchemaVersion"], 3);
    assert_eq!(ir["programId"], "MEMTEST");
    Ok(())
}
```

### 3. Emit Canonical JSON IR v3 from a File

Use `parse_file_with_config` to inspect the JSON IR (`serde_json::Value`) directly in Rust:

```rust
use cobol_rs::{parse_file_with_config, ParseOptions, SourceFormat};
use std::path::{Path, PathBuf};

fn main() -> Result<(), String> {
    let options = ParseOptions {
        format: SourceFormat::Fixed,
        copybook_dirs: vec![PathBuf::from("./copybooks")],
        ..ParseOptions::default()
    };

    let ir = parse_file_with_config(Path::new("PROGRAM.cbl"), &options)?;
    println!("Schema v{}, Program ID: {}", ir["irSchemaVersion"], ir["programId"]);
    Ok(())
}
```

> [!TIP]
> Each `analyze_*` and `parse_*` entry point automatically runs inside a 16 MiB stack thread (`PARSER_STACK_SIZE`), so deeply nested COBOL parse trees do not overflow standard OS thread stacks.

## Running the Test Suite

When developing on `cobol-rs`, verify changes with:

```bash
cargo clippy --all-targets -- -D warnings
cargo test --all-targets
cargo test --doc
```

## Next Steps

- [[CLI-Reference]] — full CLI options, manifest output format, and worker parallelism
- [[Rust-SDK-Guide]] — `ParseOptions`, `CopybookResolver`, and SDK entry points
- [[ASG-and-Visitors]] — traversing divisions, statements, expressions, and symbol tables
- [[JSON-IR-v3-Schema]] — exact JSON structure emitted by `cobol-rs`
