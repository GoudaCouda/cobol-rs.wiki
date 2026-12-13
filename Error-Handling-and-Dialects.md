# Error Handling and Dialects

This page documents COBOL source line formats (`FIXED`, `VARIABLE`, `TANDEM`), indicator-area and dialect normalization during preprocessing, copybook resolution errors, and the two-stage SLL -> LL parsing and `ignore_syntax_errors` behavior. Every rule and error string comes directly from `src/preprocessor/line_reader.rs`, `src/preprocessor/line_rewriter.rs`, `src/preprocessor/document.rs`, `src/preprocessor/mod.rs`, `src/cobol_runner.rs`, and `src/lib.rs`.

Related pages: [[Preprocessing-and-Copybooks]] | [[CLI-Reference]] | [[Rust-SDK-Guide]] | [[JSON-IR-v3-Schema]]

---

## Source Formats (`FIXED`, `VARIABLE`, `TANDEM`)

`SourceFormat` has three variants, parsed case-insensitively by `SourceFormat::from_arg`:

| Format | CLI / IR String | Sequence Area | Indicator Area | Area A | Area B | Comment Area | Multiline Comment Entries |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `SourceFormat::Fixed` | `"FIXED"` (default) | Cols 1–6 (chars `0..6`) | Col 7 (char `6`) | Cols 8–11 (chars `7..11`) | Cols 12–72 (chars `11..72`) | Cols 73+ (chars `72..`) | Yes |
| `SourceFormat::Variable` | `"VARIABLE"` | Cols 1–6 (chars `0..6`) | Col 7 (char `6`) | Cols 8–11 (chars `7..11`) | Cols 12+ (chars `11..`) | None (`""`) | Yes |
| `SourceFormat::Tandem` | `"TANDEM"` | None (`""`) | Col 1 (char `0`) | Cols 2–5 (chars `1..5`) | Cols 6+ (chars `5..`) | None (`""`) | No |

If an unknown format string is passed to `SourceFormat::from_arg` (or `--format`), `cobol-rs` returns:
```text
Unknown format '<value>'. Valid: FIXED, TANDEM, VARIABLE
```

### Line Splitting and Short Lines

`read_lines` splits input on `\r\n`, `\r`, or `\n`. All slicing uses Unicode scalar (character) indices rather than byte offsets.

- **Short `FIXED` or `VARIABLE` lines** (`char_len <= 6`): treated as blank indicator `" "` with empty Areas A, B, and comment area, and `sequence_area = line`.
- **Empty `TANDEM` lines** (`char_len == 0`): treated as blank indicator `" "` with empty sequence, Area A, Area B, and comment area.

### Valid Indicator Characters

The indicator column must be one of seven characters:

| Indicator | `LineType` | Preprocessing Rewrite (`line_rewriter.rs`) |
| --- | --- | --- |
| `' '` (space) | `LineType::Normal` | Indicator `" "`; content right-trimmed (retaining one space after trailing `,` or `;`) |
| `'*'` or `'/'` | `LineType::Comment` | Rewritten as floating comment `*> ` followed by right-trimmed content |
| `'-'` | `LineType::Continuation` | Joined directly onto the previous line in `serialize_with_line_map` (no `\n` emitted); handles open string literals and strips a leading opening quote when continuing a literal |
| `'$'` | `LineType::CompilerDirective` | Indicator `" "` and empty content (stripped) |
| `'D'` or `'d'` | `LineType::Debug` | Indicator `" "` with right-trimmed content |

Any other character in the indicator column fails immediately in `parse_line` with a format-specific hint and 1-based line number:
```text
Is FIXED the correct line format (Columns 1-6 sequence number, column 7 indicator area, columns 8-72 for areas A and B)? Could not parse line <N>: <line>
```
(with corresponding column descriptions for `VARIABLE` and `TANDEM`).

---

## Dialect & Preprocessor Normalization

Before running the ANTLR COBOL grammar, `line_rewriter::rewrite_and_serialize` and `document::process_lines_with_source_map` apply several deterministic rewrites while maintaining a 1-based `SourceMap`:

1. **Inline Comment Normalization**: Any `*>` not immediately followed by a space (e.g. `*>comment`) is rewritten to `*> ` so the lexer recognizes it as an inline comment.
2. **Dialect Clause Normalization** (non-comment lines containing `DATA` / `data`):
   - `DATA RECORDS IS` -> `DATA RECORDS ARE` (case-insensitive word-triple match, preserving intervening whitespace)
   - `DATA RECORD ARE` -> `DATA RECORD IS `
3. **Identification Division Comment-Entry Escaping**:
   - Triggers: `AUTHOR.`, `INSTALLATION.`, `DATE-WRITTEN.`, `DATE-COMPILED.`, `SECURITY.`, `REMARKS.`.
   - Text following the trigger on the same line is prefixed with `*>CE`.
   - For `FIXED` and `VARIABLE` (`is_comment_entry_multiline() == true`), subsequent lines whose Area A is blank or whose `LineType` is `Comment` are prefixed with `*>CE `. For `TANDEM`, multiline comment-entry continuation is disabled.
4. **Preprocessor Trigger Fast-Path & Directives** (`document.rs`):
   - Only invokes the preprocessor ANTLR parser if the serialized text contains (case-insensitively) one of: `cbl`, `copy`, `exec sql`, `exec sqlims`, `exec cics`, `process`, `replace`, `eject`, `skip1`, `skip2`, `skip3`, `title`.
   - Strips `CBL`/`PROCESS`, `EJECT`, `SKIP1`/`SKIP2`/`SKIP3`, and `TITLE` lines.
   - Applies `REPLACE ... BY ...` / `REPLACE OFF` and `COPY ... REPLACING ...` mappings (longest `replaceable` first, matching arbitrary whitespace between tokens).
   - Rewrites `EXEC SQL`, `EXEC CICS`, and `EXEC SQLIMS` blocks into `*>EXECSQL`, `*>EXECCICS`, and `*>EXECSQLIMS` lines with `} ` appended after `END-EXEC`.
   - Resolves `EXEC SQL INCLUDE <member> END-EXEC` against `CopybookResolver` or search directories (`DEFAULT_SQL_INCLUDE_EXTS` + configured extensions); built-in `SQLCA` and `SQLDA` (or unresolved SQL includes when using filesystem search) remain as `*>EXECSQL` blocks.

---

## Two-Stage SLL -> LL Parsing & `ignore_syntax_errors`

Both the preprocessor parser (`CobolPreprocessorParser`) and the main COBOL parser (`CobolParser` in `src/cobol_runner.rs`) use the same two-stage prediction pipeline on a dedicated `16 MiB` (`16 * 1024 * 1024` bytes) parser thread stack (`run_with_parser_stack`):

```
Preprocessed COBOL / Preprocessor Input
   │
   ▼
Stage 1: PredictionMode::SLL + BailErrorStrategy
   │  (lexer has ErrorCollector only if !ignore_syntax_errors; parser has no listeners)
   ├─ Ok(tree) & errors.is_empty() ──► Use Stage 1 parse tree
   │
   ▼ (on BailError / syntax error)
Stage 2: Re-lex + PredictionMode::LL + DefaultErrorStrategy
   │  (clears Stage 1 errors; attaches ErrorCollector to lexer & parser if !ignore_syntax_errors)
   └─► startRule()
         ├─ Err(e) ──► Return "COBOL syntax error / unsupported COBOL syntax"
         └─ Ok(tree)
               ├─ !ignore_syntax_errors && !errors.is_empty() ──► Return first error
               └─ ignore_syntax_errors || errors.is_empty() ──► Return tree
```

### Strict Mode (`ignore_syntax_errors: false`, default)

- Lexer (both stages) and Stage 2 parser record syntax errors via `ErrorCollector` as `line {line}:{column} {msg}`.
- If Stage 2 completes with any recorded error, `parse_cobol` fails with:
  ```text
  COBOL syntax error: line <line>:<column> <msg>
  ```
  and the preprocessor fails with:
  ```text
  preprocessor syntax error: line <line>:<column> <msg>
  ```
- If Stage 2 `startRule()` itself returns `Err`, `parse_cobol` returns `unsupported COBOL syntax: ...` and the preprocessor returns `preprocessor syntax error: ...`.

### Tolerant Mode (`ignore_syntax_errors: true` / `--ignore-syntax-errors`)

- `ErrorCollector` is not attached to the lexer or parser, and the recorded-errors check is skipped.
- When Stage 1 `BailErrorStrategy` bails on ambiguity or a syntax error, Stage 2 runs with `DefaultErrorStrategy` in `PredictionMode::LL` to recover and produce a partial parse tree for downstream ASG and IR extraction.

---

## Non-Recoverable Diagnostics

Setting `ignore_syntax_errors: true` (`--ignore-syntax-errors`) only suppresses ANTLR lexer/parser syntax diagnostics. The following errors always fail parsing and return `Err(String)`:

| Category | Example Error Message | Where Checked |
| --- | --- | --- |
| Unknown format | `Unknown format '<val>'. Valid: FIXED, TANDEM, VARIABLE` | `SourceFormat::from_arg` (`line_reader.rs`) |
| Invalid line indicator | `Is <FORMAT> the correct line format (...)? Could not parse line <N>: ...` | `parse_line` (`line_reader.rs`) |
| Source or copybook I/O | `<path>: <io error>` | `preprocess_file`, `include_file` (`mod.rs`, `document.rs`) |
| Missing `COPY` target | `<file>:<line>: missing COPY source` | `exit_copyStatement` (`document.rs`) |
| Copybook not found | `<file>:<line>: copybook <name> not found` | `resolve_copybook` / `exit_copyStatement` (`document.rs`) |
| Ambiguous copybook | `<file>:<line>: ambiguous copybook <name>` | `resolve_copybook` (`document.rs`) |
| Cyclic include | `<file>:<line>: cyclic COPY <name>` or `cyclic EXEC SQL INCLUDE <name>` | `include_file` / `include_resolved` (`document.rs`) |
| Working storage overflow | `working storage exceeds size limit` (`working_storage_bytes > i32::MAX`) | `build_ir_from_preprocessed` (`lib.rs`) |
| CLI / manifest errors | `missing SOURCE or --manifest`, `--output-dir is required with --manifest`, `--jobs must be at least 1` | `run` (`main.rs`) |
