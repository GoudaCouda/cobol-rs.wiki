# ASG and Visitors

When you call `cobol_rs::analyze_file` or `cobol_rs::analyze_str`, the crate lowers the ANTLR4 COBOL parse tree into a typed **Abstract Semantic Graph (ASG)** rooted at `ProgramAsg`. This page covers every ASG module, the `AsgVisitor` traversal API, typed expression walking (`ExprCallsAsg` and `TypedRoleExpr`), and qualification-aware symbol resolution (`SymbolTable`).

> [!TIP]
> For entry points and `ParseOptions`, see [[Rust-SDK-Guide]]. For JSON IR v3 output instead of Rust structs, see [[JSON-IR-v3-Schema]].

---

## ASG Module Map

```text
cobol_rs::ProgramAsg
├── program_id: String
├── source_map: preprocessor::SourceMap
├── environment: asg::environment::EnvironmentDivisionAsg
├── data:        asg::data::DataDivisionAsg
└── procedure:   asg::procedure::ProcedureDivisionAsg
```

Supporting modules under `cobol_rs::asg`:

| Module | Key Types / Functions | Purpose |
| :--- | :--- | :--- |
| `asg` (`mod.rs`) | `SourceLocation`, `clean_context_text` | Resolved line/column spans with optional `source_file` |
| `asg::visitor` | `AsgVisitor`, `walk_program`, `walk_environment`, `walk_data_division`, `walk_data_entry`, `walk_procedure_division`, `walk_statement` | Exhaustive, non-allocating ASG traversal |
| `asg::environment` | `EnvironmentDivisionAsg`, `FileControlEntryAsg` | `FILE-CONTROL` `SELECT ... ASSIGN` declarations |
| `asg::data` | `DataDivisionAsg`, `DataEntry`, `DataEntryId`, `DataEntryKind`, `GroupData`, `OccursData`, `RenameData`, `Condition88Data`, `ExecSqlData`, `FileDescriptionAsg` | Hierarchical Data Division arena and section metadata |
| `asg::procedure` | `ProcedureDivisionAsg`, `SectionAsg`, `ParagraphAsg`, `UsingParamAsg` | Procedure headers, sections, paragraphs, and statements |
| `asg::statement_asg` | `StatementAsg`, `StatementDetails`, `WhenBranchAsg`, `SearchWhenBranchAsg`, `CallArgAsg`, `TypedRoleExpr`, `LiteralTrimMode` | Lowered statements, nested branch arrays, and role-typed expressions |
| `asg::expr` | `ExprCallsAsg`, `DataCallAsg`, `RefModAsg`, `LiteralAsg`, `ProcedureCallAsg`, `collect_expr_calls` | Typed expression references without string re-parsing |
| `asg::symbols` | `SymbolTable`, `SymbolEntry`, `ResolvedSymbol` | Scoped, qualification-aware data & condition-88 lookup |

---

## Source Locations (`SourceLocation`)

Every lowered ASG node carries a `SourceLocation` resolved through `SourceMap` during lowering:

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
pub struct SourceLocation {
    pub start_line: usize,
    pub end_line: usize,
    pub start_column: usize,
    pub end_column: usize,
    pub source_file: Option<String>,
}
```

When a statement or data item originates from an expanded copybook, `source_file`, `start_line`, and `end_line` reflect the copybook's file and line numbers rather than the preprocessed buffer. Calling `.to_json()` produces `{"startLine", "endLine", "startColumn", "endColumn", "sourceFile"?}`.

---

## Environment Division (`asg::environment`)

`EnvironmentDivisionAsg` holds `file_controls: Vec<FileControlEntryAsg>`, extracted from `INPUT-OUTPUT SECTION` / `FILE-CONTROL`:

| Field | Type | Description / Normalized Values |
| :--- | :--- | :--- |
| `select_name` | `String` | Logical file name from `SELECT` |
| `assign_to` | `Option<String>` | Target from `ASSIGN TO`, quotes stripped |
| `organization` | `Option<String>` | `"LINE_SEQUENTIAL"`, `"SEQUENTIAL"`, `"RELATIVE"`, `"INDEXED"`, or raw fallback |
| `access_mode` | `Option<String>` | `"SEQUENTIAL"`, `"RANDOM"`, `"DYNAMIC"`, `"EXCLUSIVE"`, or raw fallback |
| `file_status_var` | `Option<String>` | Qualified data name from `FILE STATUS` |
| `record_key` | `Option<String>` | Qualified data name from `RECORD KEY` |
| `relative_key` | `Option<String>` | Qualified data name from `RELATIVE KEY` |
| `alternate_record_keys` | `Vec<String>` | All `ALTERNATE RECORD KEY` names |
| `location` | `SourceLocation` | Source span of the `FILE-CONTROL` entry |

---

## Data Division (`asg::data`)

`DataDivisionAsg` stores all data description entries in a flat arena (`entries: Vec<DataEntry>`) indexed by `DataEntryId(pub usize)`, with section root lists and auxiliary sections:

```rust
pub struct DataDivisionAsg {
    pub entries: Vec<DataEntry>,
    pub working_storage_roots: Vec<DataEntryId>,
    pub linkage_roots: Vec<DataEntryId>,
    pub local_storage_roots: Vec<DataEntryId>,
    pub communication_roots: Vec<DataEntryId>,
    pub communication_descriptions: Vec<SectionEntryAsg>,
    pub report_descriptions: Vec<ReportDescriptionAsg>,
    pub screen_entries: Vec<ScreenDescriptionAsg>,
    pub database_entries: Vec<SectionEntryAsg>,
    pub file_descriptions: Vec<FileDescriptionAsg>,
}
```

### Hierarchy & Sibling Links

Each `DataEntry` stores:
* `id: DataEntryId`
* `level: Option<u8>` (`77` for `LEVEL_NUMBER_77`, `66` for `RENAMES`, `88` for condition names, `None` for inline `EXEC SQL` blocks)
* `name: Option<String>`
* `location: SourceLocation`
* `parent: Option<DataEntryId>`
* `predecessor: Option<DataEntryId>` and `successor: Option<DataEntryId>` (doubly-linked among siblings at the same level)
* `kind: DataEntryKind`

Entries with level `77` or `66` never attach as children of a preceding group; other entries attach under the nearest preceding `Group` whose level number is strictly smaller.

### `DataEntryKind` Variants

| Variant | Struct | Key Fields |
| :--- | :--- | :--- |
| `Group(GroupData)` | `GroupData` | `is_filler`, `pic`, `usage`, `value`, `redefines`, `is_sign_separate`, `is_justified`, `is_blank_when_zero`, `is_synchronized`, `occurs: Option<OccursData>`, `children: Vec<DataEntryId>` |
| `Rename(RenameData)` | `RenameData` | `from: Option<String>`, `thru: Option<String>` (level 66) |
| `Condition88(Condition88Data)` | `Condition88Data` | `intervals: Vec<ValueIntervalData>` (`raw`, `from`, `thru`) (level 88) |
| `ExecSql(ExecSqlData)` | `ExecSqlData` | `raw_sql: String` (embedded `EXEC SQL` inside Data Division) |

`OccursData` stores `min: Option<u32>`, `max: Option<u32>`, `depending_on: Option<String>`, and `indexed_by: Vec<String>`.

---

## Procedure Division (`asg::procedure`)

`ProcedureDivisionAsg` captures the procedure header and executable hierarchy:

* `using_parameters: Vec<UsingParamAsg>` — `ordinal`, `name`, and `mode` (`"BY_REFERENCE"` or `"BY_VALUE"`).
* `giving_parameter: Option<String>` — `PROCEDURE DIVISION ... GIVING <name>`.
* `sections: Vec<SectionAsg>` — each has `name`, `location`, `statements`, `paragraph_names`, and `is_declarative: bool`. Declarative blocks are appended with `name = "DECLARATIVES-SECTION"` and `is_declarative = true`.
* `paragraphs: Vec<ParagraphAsg>` — each has `name`, `section_parent: Option<String>`, `location`, and `statements`.
* `top_level_statements: Vec<StatementAsg>` — statements appearing directly under `PROCEDURE DIVISION` before any paragraph or section header.

---

## Statements (`asg::statement_asg`)

Each `StatementAsg` has:
* `stmt_type: String` — normalized uppercase verb tag (e.g., `"MOVE"`, `"PERFORM"`, `"IF"`, `"EVALUATE"`, `"CALL"`, `"GO_TO"`, `"DISPLAY"`, `"ACCEPT"`, `"INITIALIZE"`, `"COMPUTE"`, `"ADD"`, `"SUBTRACT"`, `"MULTIPLY"`, `"DIVIDE"`, `"READ"`, `"WRITE"`, `"REWRITE"`, `"DELETE"`, `"OPEN"`, `"CLOSE"`, `"START"`, `"SET"`, `"STRING"`, `"UNSTRING"`, `"INSPECT"`, `"SEARCH"`, `"GOBACK"`, `"STOP"`, `"EXIT"`, `"CONTINUE"`, `"ENTRY"`, `"EXEC_SQL"`, `"EXEC_CICS"`, `"EXEC_SQLIMS"`, `"NEXT_SENTENCE"`, `"RECEIVE"`, etc.)
* `raw_text: String` — whitespace-normalized source text
* `location: SourceLocation`
* `details: StatementDetails`

`StatementDetails` includes scalar metadata (`operation`, `target`, `thru`, `from_expr`, `condition`, `expression`, `program`, `file`, `record`, `subsystem`, `raw_payload`, etc.), `call_args: Vec<CallArgAsg>`, `source_exprs: Vec<TypedRoleExpr>`, `target_exprs: Vec<TypedRoleExpr>`, `expr_calls: ExprCallsAsg`, and **17 nested statement containers** for control-flow and exception branches (`then_statements`, `else_statements`, `nested_statements`, `when_branches`, `search_when_branches`, `when_other_statements`, `invalid_key_statements`, `not_invalid_key_statements`, `on_exception_statements`, `not_on_exception_statements`, `at_end_statements`, `not_at_end_statements`, `on_size_error_statements`, `not_on_size_error_statements`, `on_overflow_statements`, `not_on_overflow_statements`, `aux_nested_statements`).

---

## Traversing with `AsgVisitor` and `walk_*`

`cobol_rs::AsgVisitor` and `cobol_rs::walk_program` are re-exported at the crate root; additional granular walkers live in `cobol_rs::asg::visitor`.

```rust
pub trait AsgVisitor {
    fn visit_file_control(&mut self, _fc: &FileControlEntryAsg) {}
    fn visit_file_description(&mut self, _fd: &FileDescriptionAsg) {}
    fn visit_data_entry(&mut self, _data: &DataDivisionAsg, _entry: &DataEntry) {}
    fn visit_section(&mut self, _section: &SectionAsg) {}
    fn visit_paragraph(&mut self, _paragraph: &ParagraphAsg) {}
    fn visit_statement(&mut self, _stmt: &StatementAsg) {}
}
```

### Walker Functions and Traversal Order

```mermaid
flowchart TD
    WP["walk_program(program, visitor)"] --> WE["walk_environment(&program.environment)"]
    WP --> WDD["walk_data_division(&program.data)"]
    WP --> WPD["walk_procedure_division(&program.procedure)"]

    WE -->|"for each file_controls"| VFC["visit_file_control"]

    WDD -->|"file_descriptions"| VFD["visit_file_description + walk_data_entry(roots)"]
    WDD -->|"working_storage / local_storage / linkage / communication roots"| WDE["walk_data_entry"]
    WDE --> VDE["visit_data_entry -> recurse Group.children"]

    WPD -->|"sections"| VS["visit_section -> walk_statement(section.statements)"]
    WPD -->|"paragraphs"| VP["visit_paragraph -> walk_statement(paragraph.statements)"]
    WS["walk_statement"] --> VST["visit_statement -> recurse all 17 branch lists"]
```

1. **`walk_program`**: calls `walk_environment`, then `walk_data_division`, then `walk_procedure_division`.
2. **`walk_environment`**: calls `visit_file_control` for each entry in `env.file_controls`.
3. **`walk_data_division`**:
   * Visits each `FileDescriptionAsg` via `visit_file_description` and walks its `fd.roots` with `walk_data_entry`.
   * Walks `working_storage_roots`, `local_storage_roots`, `linkage_roots`, and `communication_roots` in that order via `walk_data_entry`.
   * *Note:* `communication_descriptions`, `report_descriptions`, `screen_entries`, and `database_entries` are non-`DataEntry` slices on `DataDivisionAsg` and are inspected directly if needed.
4. **`walk_data_entry`**: looks up `data.entries.get(id.0)`, calls `visit_data_entry(data, entry)`, and if `entry.kind` is `DataEntryKind::Group(group)`, recurses into `group.children` (including level-88 conditions).
5. **`walk_procedure_division`**:
   * Walks `proc.sections`: calls `visit_section(section)`, then `walk_statement` on each statement in `section.statements`.
   * Walks `proc.paragraphs`: calls `visit_paragraph(para)`, then `walk_statement` on each statement in `para.statements`.
   * *Note:* `proc.top_level_statements` (statements before the first section/paragraph) are not part of `walk_procedure_division`; iterate `&program.procedure.top_level_statements` with `walk_statement` if your target programs place statements outside paragraphs.
6. **`walk_statement`**: calls `visit_statement(stmt)`, then recursively calls `walk_statement` on every child statement across all nested branches (`then_statements`, `else_statements`, `nested_statements`, `when_branches`, `search_when_branches`, `when_other_statements`, `invalid_key_statements`, `not_invalid_key_statements`, `on_exception_statements`, `not_on_exception_statements`, `at_end_statements`, `not_at_end_statements`, `on_size_error_statements`, `not_on_size_error_statements`, `on_overflow_statements`, `not_on_overflow_statements`, and `aux_nested_statements`).

### Example: Collecting Every `CALL` Target and Nested Arithmetic Statement

```rust
use cobol_rs::{analyze_str, walk_program, AsgVisitor, ParseOptions};
use cobol_rs::asg::statement_asg::StatementAsg;

struct CallAndSizeErrorAudit {
    external_calls: Vec<String>,
    size_error_handlers: usize,
}

impl AsgVisitor for CallAndSizeErrorAudit {
    fn visit_statement(&mut self, stmt: &StatementAsg) {
        if stmt.stmt_type == "CALL" {
            if let Some(prog) = &stmt.details.program {
                self.external_calls.push(prog.clone());
            }
        }
        if !stmt.details.on_size_error_statements.is_empty() {
            self.size_error_handlers += 1;
        }
    }
}

fn main() -> Result<(), String> {
    let cobol = "\
       IDENTIFICATION DIVISION.
       PROGRAM-ID. AUDDEMO.
       DATA DIVISION.
       WORKING-STORAGE SECTION.
       01 WS-AMT PIC 9(4) VALUE 10.
       PROCEDURE DIVISION.
       MAIN-PARA.
           IF WS-AMT > 0
               ADD 5000 TO WS-AMT
                   ON SIZE ERROR
                       CALL 'ERRHNDL' USING WS-AMT
               END-ADD
           END-IF.
           STOP RUN.
";
    let program = analyze_str(cobol, "AUDDEMO.cbl", &ParseOptions::default())?;
    let mut audit = CallAndSizeErrorAudit {
        external_calls: Vec::new(),
        size_error_handlers: 0,
    };
    walk_program(&program, &mut audit);

    // `walk_statement` reaches ADD inside IF, and CALL inside ON SIZE ERROR:
    assert_eq!(audit.size_error_handlers, 1);
    assert_eq!(audit.external_calls, vec!["'ERRHNDL'"]);
    Ok(())
}
```

---

## Typed Expression Walking (`asg::expr` and `TypedRoleExpr`)

Rather than regex-scanning statement strings, `cobol_rs::asg::expr::collect_expr_calls` walks the ANTLR4 subtree of a statement or expression and produces an `ExprCallsAsg`:

```rust
pub struct ExprCallsAsg {
    pub data_calls: Vec<DataCallAsg>,
    pub ref_mods: Vec<RefModAsg>,
    pub literals: Vec<LiteralAsg>,
    pub procedure_calls: Vec<ProcedureCallAsg>,
    pub length_of_targets: Vec<String>,
}
```

### What `collect_expr_calls` Extracts

| Struct | Fields | Origin in COBOL |
| :--- | :--- | :--- |
| `DataCallAsg` | `base_name`, `qualifiers`, `raw_field_name`, `in_function`, `in_subscript`, `has_ref_mod` | `qualifiedDataName` (Formats 1–4), `tableCall`, and `conditionNameReference` |
| `RefModAsg` | `field_name`, `base_name`, `qualifiers`, `offset_expr`, `length_expr` | Reference modifications such as `WS-BUF(1:4)` |
| `LiteralAsg` | `raw`, `unquoted`, `is_quoted`, `in_function`, `in_subscript` | String/numeric literals, figurative constants, `DFHRESP(...)`, `DFHVALUE(...)` |
| `ProcedureCallAsg` | `name`, `section` | `procedureName` (e.g., `PARA-A IN SEC-1`) |
| `length_of_targets` | `Vec<String>` | Base names inside `LENGTH OF <identifier>` special registers |

Key behavioral guarantees of `collect_expr_calls`:
* **Statement boundary isolation:** When called on a parent statement (such as `IF` or `PERFORM`), the walker stops whenever it encounters a nested `RULE_statement` node. Consequently, `stmt.details.expr_calls` only contains references belonging to that statement's own condition/clauses, never leaking references from nested child statements.
* **Context flags:** Arguments inside `FUNCTION ...(...)` set `in_function = true`; expressions inside table subscripts `(i)` or reference modifiers `(off:len)` set `in_subscript = true`.
* **CICS symbolic values:** `DFHRESP(...)` and `DFHVALUE(...)` table calls are classified as unquoted `LiteralAsg` entries rather than `DataCallAsg` field references.

### Role-Separated Expressions (`TypedRoleExpr`)

Every `StatementDetails` separates expression roles into:
* `source_exprs: Vec<TypedRoleExpr>` — read inputs, conditions, and operands
* `target_exprs: Vec<TypedRoleExpr>` — written destinations (or read-modify-write targets such as `ADD X TO Y`)

```rust
pub struct TypedRoleExpr {
    pub calls: ExprCallsAsg,
    pub extract_literals: bool,
    pub include_function_literals: bool,
    pub include_function_calls: bool,
    pub include_subscript_literals: bool,
    pub literal_trim: LiteralTrimMode, // Trim | KeepRaw | KeepBoth
    pub is_also_source: bool,
    pub include_cond88: bool,
}
```

| Constructor | `extract_literals` | `include_function_*` / `include_subscript_literals` | `literal_trim` | `is_also_source` | Used For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TypedRoleExpr::source` | `true` | `false` | `Trim` | `false` | `MOVE` sender, `COMPUTE` RHS, `DISPLAY` operands |
| `TypedRoleExpr::source_no_lits` | `false` | `false` | `Trim` | `false` | Dynamic `CALL id`, `GO TO ... DEPENDING ON`, `READ ... KEY` |
| `TypedRoleExpr::condition` | `true` | `true` | `KeepBoth` | `false` | `IF` condition, `EVALUATE WHEN`, `SEARCH WHEN` |
| `TypedRoleExpr::target` | `false` | `false` | `Trim` | `false` | `MOVE` target, `COMPUTE` store, `INTO`, `GIVING` |
| `TypedRoleExpr::target_also_source` | `false` | `false` | `Trim` | `true` | Read-modify-write targets (`ADD X TO Y`, `SUBTRACT`, `INSPECT ... REPLACING`) |

### Example: Walking Read vs. Write Data References

```rust
use cobol_rs::{analyze_str, walk_program, AsgVisitor, ParseOptions};
use cobol_rs::asg::statement_asg::StatementAsg;

struct ReadWriteTracker {
    reads: Vec<String>,
    writes: Vec<String>,
}

impl AsgVisitor for ReadWriteTracker {
    fn visit_statement(&mut self, stmt: &StatementAsg) {
        for src in &stmt.details.source_exprs {
            for dc in &src.calls.data_calls {
                self.reads.push(dc.base_name.clone());
            }
        }
        for tgt in &stmt.details.target_exprs {
            for dc in &tgt.calls.data_calls {
                self.writes.push(dc.base_name.clone());
                if tgt.is_also_source {
                    self.reads.push(dc.base_name.clone());
                }
            }
        }
    }
}
```

---

## Qualification-Aware Symbol Lookup (`asg::symbols`)

`cobol_rs::asg::symbols::SymbolTable` resolves qualified COBOL references (`FIELD IN SUB IN REC`, or `DataCallAsg::base_name` + `DataCallAsg::qualifiers`) against Data Division entries, level-88 conditions, and `INDEXED BY` index names:

```rust
use cobol_rs::asg::symbols::SymbolTable;

let mut table = SymbolTable::new();
table.insert_field("WS_L1_CODE".into(), "CODE", &["LEFT-REC".into(), "SUB".into()], "LEFT-REC.SUB.CODE");
table.insert_field("WS_L2_CODE".into(), "CODE", &["RIGHT-REC".into()], "RIGHT-REC.CODE");

// Matches using [target, qual1, qual2, ...]
let direct = table.resolve(&["CODE", "RIGHT-REC"]).unwrap();
assert_eq!(direct.field_id, "WS_L2_CODE");
assert!(direct.is_asg_resolved); // Immediate parent match

// Or resolve a textual `OF` / `IN` expression directly:
let by_expr = table.resolve_expr("CODE OF SUB IN LEFT-REC").unwrap();
assert_eq!(by_expr.field_id, "WS_L1_CODE");
```

`ResolvedSymbol` contains:
* `field_id: String` — canonical field ID (or parent field ID for level-88 conditions)
* `is_asg_resolved: bool` — `true` for unambiguous non-88 references that are either unqualified (`chain.len() == 1`) or match an immediate parent (`quals.len() == 1`); `false` for level-88 conditions, skipped-ancestor qualifications, or ambiguous fallbacks
* `cond88_name: Option<String>` and `cond88_values: Vec<String>` — populated for level-88 entries inserted via `insert_cond88`

---

## Related Pages

* [[Rust-SDK-Guide]] — Crate entry points and `ParseOptions`
* [[Preprocessing-and-Copybooks]] — `SourceMap` mechanics and copybook resolution
* [[Memory-Layout-and-Audit]] — How `DataDivisionAsg` and `SymbolTable` feed layout and audit counts
* [[JSON-IR-v3-Schema]] — JSON serialization of `DataDivisionAsg`, `ProcedureDivisionAsg`, and `StatementAsg`
