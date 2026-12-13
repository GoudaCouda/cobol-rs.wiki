# cobol-rs Wiki

**cobol-rs** is a safe (`#![forbid(unsafe_code)]`) Rust COBOL-85/2002 preprocessor, ANTLR4 parser, typed Abstract Semantic Graph (ASG) builder, and canonical JSON IR v3 emitter. It ships as both a **Rust SDK** (`cobol_rs`) and a **standalone CLI** (`cobol-rs`).

> [!NOTE]
> Both `cobol-rs` and its generated grammar crate `cobol-grammar` are pure Rust with zero `unsafe` code in the SDK/CLI crate and no external runtime dependencies.

## Compilation Pipeline

```mermaid
flowchart LR
    Src["COBOL Source<br/>(FIXED / VARIABLE / TANDEM)"] --> Prep["Preprocessor<br/>line_reader · COPY / REPLACE · SourceMap"]
    Prep --> Parse["ANTLR4 Parser (cobol-grammar)<br/>SLL fast path → LL fallback"]
    Parse --> ASG["Typed ASG Builder<br/>Environment · Data · Procedure · Symbols"]
    ASG --> Visitor["Rust SDK<br/>ProgramAsg + AsgVisitor"]
    ASG --> IR["JSON IR v3 Emitter<br/>Layout · Control Flow · asgAuditSummary"]
```

## Choosing an Entry Point

| Use Case | Interface | Output | Guide |
| --- | --- | --- | --- |
| Single-file or batch corpus extraction | `cobol-rs` binary | Canonical JSON IR v3 on `stdout` or `--output-dir` | [[CLI-Reference]] |
| Static analysis in Rust | `analyze_file` / `analyze_str` | Typed `ProgramAsg` traversed via `AsgVisitor` | [[Rust-SDK-Guide]] |
| JSON IR consumption from Rust | `parse_file_with_config` / `parse_str` | `serde_json::Value` (`irSchemaVersion: 3`) | [[JSON-IR-v3-Schema]] |
| Virtual filesystems, LSPs, or in-memory copybooks | `CopybookResolver` / `MemoryCopybookResolver` | Resolved copybooks with `SourceMap` tracking | [[Preprocessing-and-Copybooks]] |

## Documentation Map

| Page | Contents |
| --- | --- |
| [[Getting-Started]] | Building the CLI, adding `cobol_rs` to `Cargo.toml`, and minimal working examples |
| [[CLI-Reference]] | Single-file and `--manifest` modes, flags, default copybook extensions, exit codes |
| [[Rust-SDK-Guide]] | `ParseOptions`, file/string analysis functions, and copybook resolver patterns |
| [[Preprocessing-and-Copybooks]] | `FIXED`/`VARIABLE`/`TANDEM` line reading, `COPY`/`REPLACE`, `EXEC SQL INCLUDE`, and `SourceMap` |
| [[ASG-and-Visitors]] | `ProgramAsg` structure, division ASGs, `StatementAsg`, typed expressions, and `AsgVisitor` |
| [[JSON-IR-v3-Schema]] | Top-level keys, `dataDictionary`, `sections`, `paragraphs`, statements, and `asgAuditSummary` |
| [[Memory-Layout-and-Audit]] | Checked byte-offset layout, `REDEFINES`, `OCCURS`, level-88/66/77 semantics, and graph auditing |
| [[Error-Handling-and-Dialects]] | Strict vs. `--ignore-syntax-errors`, SLL-to-LL recovery, parser stack sizing, and dialect notes |
| [[Architecture-and-Grammars]] | Two-crate workspace layout, `antlr4rust` runtime (`=0.6.0`), and Apache-2.0 licensing |

## Acknowledgements

The COBOL-85/2002 and preprocessor ANTLR4 grammars (`Cobol.g4`, `CobolPreprocessor.g4`) and the overall ASG architecture draw on [ProLeap COBOL Parser](https://github.com/uwol/proleap-cobol-parser) by Ulrich Wolffgang (MIT License). Parser generation and runtime execution use [ANTLR 4](https://github.com/antlr/antlr4) and [antlr4rust](https://github.com/antlr4rust/antlr4) (`=0.6.0`).
