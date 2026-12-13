# Architecture and Grammars

`cobol-rs` is structured as a two-crate Cargo workspace that cleanly isolates ANTLR4-generated parser code from the safe Rust preprocessor, Abstract Semantic Graph (ASG), JSON IR emitter, and CLI.

## Two-Crate Workspace Architecture

| Crate | Path | Role | Key Dependencies |
| --- | --- | --- | --- |
| `cobol-rs` | [`Cargo.toml`](../Cargo.toml) | Public Rust SDK, preprocessor, SLL/LL runner, typed ASG, auditor, JSON IR v3 emitter, and CLI binary | `antlr4rust = "=0.6.0"`, `cobol-grammar`, `serde = "1"`, `serde_json = "1"` |
| `cobol-grammar` | [`crates/cobol-grammar/Cargo.toml`](../crates/cobol-grammar/Cargo.toml) | Checked-in ANTLR4 Rust lexers, parsers, and listeners for COBOL and the COBOL preprocessor | `antlr4rust = "=0.6.0"` |

Both crates target Rust 2021 edition and are licensed under `Apache-2.0`. The `[profile.release]` configuration enables ThinLTO (`lto = "thin"`) and symbol stripping (`strip = "symbols"`).

### Why `cobol-grammar` Is Isolated

- **Zero `unsafe` boundary**: `cobol-rs` enforces `#![forbid(unsafe_code)]` in both `src/lib.rs` and `src/main.rs`. Isolating the generated parser code into `cobol-grammar` keeps generated code separate from hand-written safe Rust logic.
- **Lint isolation**: `crates/cobol-grammar/src/lib.rs` sets `#![allow(clippy::all)]` at the crate root, allowing the main `cobol-rs` crate to pass strict checks (`cargo clippy --all-targets -- -D warnings`) without suppressing lints across hand-written modules.
- **Build caching**: Because `cobolparser.rs` (~91,800 lines) and `cobolpreprocessorparser.rs` (~11,700 lines) rarely change, Cargo caches `cobol-grammar` across edits to `src/`.
- **Internal visibility**: `src/lib.rs` binds `pub(crate) use cobol_grammar as grammar;`, keeping raw ANTLR parse-tree types internal while exposing stable ASG types (`ProgramAsg`, `AsgVisitor`) and JSON IR functions publicly.

### Module Map

```text
cobol-rs/
├── Cargo.toml
├── LICENSE / NOTICE
├── crates/cobol-grammar/
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs                        # #![allow(clippy::all)] and pub mod exports
│       ├── cobollexer.rs                 # CobolLexer (+ .interp / .tokens)
│       ├── cobolparser.rs                # CobolParser (+ .interp / .tokens)
│       ├── cobollistener.rs              # CobolListener (+ cobolbaselistener.rs)
│       ├── cobolpreprocessorlexer.rs     # CobolPreprocessorLexer (+ .interp / .tokens)
│       ├── cobolpreprocessorparser.rs    # CobolPreprocessorParser (+ .interp / .tokens)
│       └── cobolpreprocessorlistener.rs  # CobolPreprocessorListener (+ cobolpreprocessorbaselistener.rs)
└── src/
    ├── lib.rs                            # Public SDK: analyze_file, analyze_str, parse_file_with_config, parse_str, ...
    ├── main.rs                           # Standalone CLI (single-file and --manifest batch mode)
    ├── cobol_runner.rs                   # Two-stage SLL -> LL parser driver (parse_cobol)
    ├── preprocessor/                     # Format reader, COPY/REPLACE/EXEC expansion, SourceMap
    └── asg/                              # Environment, Data, Procedure, Expr, Symbols, Visitor, Auditor, IR extractors
```

## Parsing and Lowering Pipeline

```mermaid
flowchart LR
    A["Raw COBOL Source<br/>(FIXED / VARIABLE / TANDEM)"] --> B["Preprocessor<br/>(line_reader + CobolPreprocessorParser)"]
    B --> C["Preprocessed Code<br/>+ SourceMap"]
    C --> D["run_with_parser_stack<br/>(16 MiB thread stack)"]
    D --> E["Stage 1: CobolParser<br/>SLL + BailErrorStrategy"]
    E -- "Clean parse" --> G["Retained StartRuleContextAll"]
    E -- "Ambiguity / error" --> F["Stage 2: Re-lex + CobolParser<br/>LL + DefaultErrorStrategy"]
    F --> G
    G --> H["Division ASG Builders<br/>(Environment / Data / Procedure)"]
    H --> I["ProgramAsg (Rust SDK)<br/>or JSON IR v3 + asgAuditSummary"]
```

### Dedicated 16 MiB Parser Stack

Deeply nested COBOL expressions, `IF`/`EVALUATE` chains, and large `DATA DIVISION` hierarchies can exceed default thread stack limits on some platforms during ANTLR4 recursive descent. Every public entry point (`analyze_file`, `analyze_str`, `parse_file_with_config`, `parse_str`, `parse_file`, `parse_file_with_options`) executes inside `run_with_parser_stack`, which spawns a worker thread configured with `PARSER_STACK_SIZE = 16 * 1024 * 1024` (16 MiB).

### Two-Stage SLL-to-LL Prediction

`src/cobol_runner.rs` (`parse_cobol`) uses ANTLR4's standard two-stage prediction strategy:

1. **Stage 1 (Fast SLL)**: Constructs a `CobolLexer` and `CobolParser` with `PredictionMode::SLL` and `BailErrorStrategy`. Most valid programs succeed on this fast path.
2. **Stage 2 (Full LL Fallback)**: If Stage 1 fails or records syntax errors, `parse_cobol` clears the error buffer, re-creates the `CobolLexer` and `CommonTokenStream`, and parses with `PredictionMode::LL` and `DefaultErrorStrategy`.

In strict mode (`ignore_syntax_errors = false`), `ErrorCollector` captures syntax errors and returns `Err("COBOL syntax error: line <line>:<column> <msg>")`. In tolerant mode (`ignore_syntax_errors = true`), `ErrorCollector` is omitted and the recovered parse tree is returned. See [[Error-Handling-and-Dialects]] for details.

## ANTLR4 v0.6.0 Grammar Regeneration Workflow

The generated modules in `crates/cobol-grammar/src/` are checked directly into the repository so downstream builds do not require an external ANTLR4 code-generation toolchain.

### Toolchain Pins

- **ANTLR4 generator**: `4.13.2` (with the `antlr4rust` Rust target support)
- **Rust runtime crate**: `antlr4rust = "=0.6.0"` (exact version pin in both `Cargo.toml` and `crates/cobol-grammar/Cargo.toml`)
- **Source grammars**: `Cobol.g4` and `CobolPreprocessor.g4` from the grammar fork recorded in `NOTICE`:
  - `https://github.com/GoudaCouda/proleap-cobol-parser` (commit `16cfafcb44d07b66e253fab5da47da9cd303d98f`)

### Exposed Grammar Modules

`crates/cobol-grammar/src/lib.rs` exports six modules:

- `cobollexer`
- `cobollistener`
- `cobolparser`
- `cobolpreprocessorlexer`
- `cobolpreprocessorlistener`
- `cobolpreprocessorparser`

> [!IMPORTANT]
> The `antlr4rust` dependency is pinned with `=0.6.0` because ANTLR4-generated Rust code depends on exact runtime trait signatures, token types, and `ATNDeserializer` layouts. Always match the ANTLR4 generator release to `antlr4rust = "=0.6.0"` when regenerating.

### Regenerating `crates/cobol-grammar`

When modifying `Cobol.g4` or `CobolPreprocessor.g4`:

1. Generate the Rust lexers, parsers, listeners, `.tokens`, and `.interp` files using ANTLR `4.13.2` (`antlr4rust` v0.6.0 target, `-Dlanguage=Rust`) into `crates/cobol-grammar/src/`.
2. Preserve `crates/cobol-grammar/src/lib.rs` (`#![allow(clippy::all)]` and the six `pub mod` declarations).
3. Verify the workspace builds cleanly with no warnings or regressions:

```bash
cargo clippy --all-targets -- -D warnings
cargo test --all-targets
cargo test --doc
```

## Attribution and Licensing

`cobol-rs` and `cobol-grammar` are licensed under the **Apache License, Version 2.0** (`Copyright 2026 Austin (GoudaCouda)`). See [`LICENSE`](../LICENSE) and [`NOTICE`](../NOTICE) for complete legal text.

| Component | Upstream / Reference | License | Role in `cobol-rs` |
| --- | --- | --- | --- |
| **ProLeap COBOL Parser** | [uwol/proleap-cobol-parser](https://github.com/uwol/proleap-cobol-parser) (fork: [GoudaCouda/proleap-cobol-parser](https://github.com/GoudaCouda/proleap-cobol-parser) @ `16cfafcb44d07b66e253fab5da47da9cd303d98f`) | MIT | Original ANTLR4 COBOL-85/2002 and preprocessor grammars (`Cobol.g4`, `CobolPreprocessor.g4`), preprocessor design, and ASG semantic architecture (Copyright (c) 2017 Ulrich Wolffgang) |
| **ANTLR 4 & antlr4rust** | [antlr/antlr4](https://github.com/antlr/antlr4) & [antlr4rust/antlr4](https://github.com/antlr4rust/antlr4) (v0.6.0) | BSD-3-Clause | Rust lexer/parser code generation and runtime library |
| **Serde & serde_json** | [serde-rs/serde](https://github.com/serde-rs/serde) & [serde-rs/json](https://github.com/serde-rs/json) | MIT OR Apache-2.0 | Canonical JSON IR v3 serialization |

`NOTICE` also records external verification corpora used during validation (not bundled in the repository):
- IBM CICS Banking Sample Application ("Bank of Z", `EPL-2.0`)
- NIST COBOL 85 Compiler Validation System (`CCVS` / `nistcobol85`, Public Domain)

## See Also

- [[Home]] — Wiki overview and documentation map
- [[Getting-Started]] — Building the CLI and running your first parse
- [[Rust-SDK-Guide]] — Embedding `cobol_rs` in Rust applications
- [[Preprocessing-and-Copybooks]] — Format normalization, copybooks, and `SourceMap`
- [[ASG-and-Visitors]] — Traversing `ProgramAsg` with `AsgVisitor`
- [[Error-Handling-and-Dialects]] — Strict vs. tolerant parsing and format rules
