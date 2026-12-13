# JSON IR v3 Schema

`cobol-rs` emits canonical JSON IR v3 from `parse_file`, `parse_file_with_options`, `parse_file_with_config`, `parse_str`, and the CLI (`cobol-rs`). Every key, nesting rule, and omission condition documented below is taken directly from the IR serialization in `src/lib.rs`, `src/asg/mod.rs`, `src/asg/environment.rs`, `src/asg/data_extractor.rs`, `src/asg/procedure_extractor.rs`, `src/asg/statement_asg.rs`, and `src/asg/auditor.rs`.

Related pages: [[Memory-Layout-and-Audit]] | [[ASG-and-Visitors]] | [[Error-Handling-and-Dialects]] | [[CLI-Reference]]

---

## Top-Level Program Object

The root JSON value is an object representing the first `programUnit` of the parsed `compilationUnit`.

| Key | JSON Type | Always Present | Source & Notes |
| --- | --- | --- | --- |
| `irSchemaVersion` | number (`3`) | Yes | Constant `3` |
| `format` | string | Yes | `"FIXED"`, `"VARIABLE"`, or `"TANDEM"` (`SourceFormat::as_str`) |
| `programId` | string | Yes | From `PROGRAM-ID` with outer `'` / `"` quotes trimmed; falls back to input file stem or `"PROGRAM"` |
| `dataDictionary` | object | Yes | Data Division dictionary, file controls, and embedded SQL blocks |
| `asgAuditSummary` | object | Yes | Independent ASG audit counters and call graph |
| `author` | string | No | Emitted if an `AUTHOR` paragraph exists (prefix `AUTHOR.` stripped) |
| `installation` | string | No | Emitted if an `INSTALLATION` paragraph exists (prefix `INSTALLATION.` stripped) |
| `dateWritten` | string | No | Emitted if a `DATE-WRITTEN` paragraph exists (prefix `DATE-WRITTEN.` stripped) |
| `dateCompiled` | string | No | Emitted if a `DATE-COMPILED` paragraph exists (prefix `DATE-COMPILED.` stripped) |
| `sections` | array of objects | No | Omitted when empty; includes regular `PROCEDURE DIVISION` sections followed by `DECLARATIVES` sections |
| `paragraphs` | array of objects | No | Omitted when empty; all paragraphs across declaratives, top-level body, and sections |
| `usingParameters` | array of objects | No | Omitted when empty; `PROCEDURE DIVISION USING` parameters |
| `givingParameter` | string | No | Omitted when absent; `PROCEDURE DIVISION GIVING` / `RETURNING` target name |
| `givingFieldId` | string | No | Omitted when `givingParameter` is absent or does not resolve in `SymbolTable` |

> [!NOTE]
> Top-level statements appearing directly under `PROCEDURE DIVISION` before any paragraph or section are included in `asgAuditSummary.totalAsgCalls` calculation during extraction, but are not emitted as a separate top-level array in the JSON IR.

### `usingParameters` (Procedure Division)

Each element of top-level `usingParameters` has:

| Key | JSON Type | Always Present | Notes |
| --- | --- | --- | --- |
| `ordinal` | integer | Yes | 0-based parameter index across `BY REFERENCE` and `BY VALUE` phrases |
| `name` | string | Yes | Normalized identifier or file name text |
| `fieldId` | string | No | Resolved Data Division field ID from `SymbolTable::resolve_expr`, omitted if unresolved |
| `mode` | string | Yes | `"BY_REFERENCE"` or `"BY_VALUE"` |

---

## `SourceLocation` Object

Every `location` field on fields, conditions, file descriptors, file controls, SQL declarations, sections, paragraphs, and statements has the same shape:

| Key | JSON Type | Always Present | Notes |
| --- | --- | --- | --- |
| `startLine` | integer | Yes | 1-based line resolved through `SourceMap` |
| `endLine` | integer | Yes | 1-based end line resolved through `SourceMap` |
| `startColumn` | integer | Yes | 0-based start column from ANTLR token |
| `endColumn` | integer | Yes | 0-based end column from ANTLR token |
| `sourceFile` | string | No | Resolved original file name (primary source or copybook); omitted when empty |

---

## `dataDictionary`

`dataDictionary` always contains `workingStorageBytes`; all other keys are omitted when their corresponding list is empty.

| Key | JSON Type | Always Present | Notes |
| --- | --- | --- | --- |
| `workingStorageBytes` | integer | Yes | Total byte footprint of `WORKING-STORAGE SECTION` (must fit in `i32::MAX`) |
| `fileSection` | array of FD objects | No | `FD` entries from `FILE SECTION` |
| `workingStorageSection` | array of `DataField` | No | Root entries (level `01` / `77` / `66`) in `WORKING-STORAGE SECTION` |
| `linkageSection` | array of `DataField` | No | Root entries in `LINKAGE SECTION` |
| `localStorageSection` | array of `DataField` | No | Root entries in `LOCAL-STORAGE SECTION` |
| `fileControls` | array of `FileControl` | No | `SELECT ... ASSIGN` entries from `ENVIRONMENT DIVISION` |
| `sqlDeclarations` | array of `SqlBlock` | No | `EXEC SQL ... END-EXEC` blocks found inside Data Division sections |

### `fileSection` Entry

| Key | JSON Type | Always Present | Notes |
| --- | --- | --- | --- |
| `name` | string | Yes | `FD` file name |
| `location` | `SourceLocation` | Yes | Span of the `fileDescriptionEntry` |
| `selectName` | string | No | Matched `fileControls` entry's `selectName` (case-insensitive match on `name`) |
| `assignTo` | string | No | `assignTo` from the matched `fileControls` entry, if present |
| `records` | array of `DataField` | No | Omitted if the `FD` has no data description entries |

### `fileControls` Entry

| Key | JSON Type | Always Present | Notes |
| --- | --- | --- | --- |
| `selectName` | string | Yes | Logical file name from `SELECT` |
| `assignTo` | string | No | `ASSIGN [TO]` target with outer `'` / `"` stripped |
| `organization` | string | No | `"LINE_SEQUENTIAL"`, `"SEQUENTIAL"`, `"RELATIVE"`, `"INDEXED"`, or raw cleaned clause |
| `accessMode` | string | No | `"SEQUENTIAL"`, `"RANDOM"`, `"DYNAMIC"`, `"EXCLUSIVE"`, or raw cleaned clause |
| `fileStatusVar` | string | No | `FILE STATUS [IS]` data item |
| `recordKey` | string | No | `RECORD KEY [IS]` data item |
| `alternateRecordKeys` | array of strings | No | `ALTERNATE RECORD KEY` data items; omitted when empty |
| `location` | `SourceLocation` | Yes | Span of the `fileControlEntry` |

> [!NOTE]
> `RELATIVE KEY` is captured in `FileControlEntryAsg::relative_key` and counted by `asgAuditSummary`, but is not serialized as a key on `fileControls` objects.

### `sqlDeclarations` Entry

| Key | JSON Type | Always Present | Notes |
| --- | --- | --- | --- |
| `rawSql` | string | Yes | Normalized SQL text with `*>EXECSQL` marker, `}`, and trailing `.` stripped |
| `section` | string | Yes | One of `"WORKING_STORAGE"`, `"LINKAGE"`, `"LOCAL_STORAGE"`, or `"FILE_SECTION"` |
| `location` | `SourceLocation` | Yes | Span of the `EXEC SQL` block |

### `DataField` Object

Used recursively in `fileSection[].records`, `workingStorageSection`, `linkageSection`, `localStorageSection`, and `children`.

| Key | JSON Type | Always Present | Notes |
| --- | --- | --- | --- |
| `id` | string | Yes | Deterministic ID: `{PREFIX}_L{startLine}_{sanitizedName}` (`_2`, `_3`, ... on collision) |
| `qualifiedName` | string | Yes | Dot-joined hierarchy from root to field (e.g. `WS-REC.WS-FIELD`) |
| `copybookFieldId` | string | No | `{COPY_STEM}:L{startLine}` when `location.sourceFile` basename differs from primary file (or primary is empty) |
| `level` | integer | Yes | COBOL level number (`1..=49`, `66`, `77`; defaults to `1` if missing) |
| `name` | string | Yes | Data name, or `"FILLER"` when unnamed / `FILLER` |
| `pic` | string | No | Raw `PICTURE` string |
| `integerDigits` | integer | No | Digits before `V` or `.`; omitted if `pic` is absent or contains `X`/`A` or 0 total digits |
| `scaleDigits` | integer | No | Digits after `V` or `.`; omitted under same condition as `integerDigits` |
| `isSigned` | boolean (`true`) | No | Emitted only when `true` (numeric `pic` contains `S`, `+`, `-`, `CR`, or `DB`) |
| `usage` | string | Yes | Normalized usage (e.g. `"DISPLAY"`, `"COMP"`, `"COMP_3"`, `"BINARY"`, `"INDEX"`); inherits parent usage |
| `value` | string | No | `VALUE` literal/constant with `VALUE`/`VALUES`/`IS`/`ARE` prefix and outer quotes stripped |
| `redefines` | string | No | Target data name from `REDEFINES` clause |
| `renamesFrom` | string | No | Level-66 `RENAMES` starting data name |
| `renamesFromFieldId` | string | No | Resolved field ID of `renamesFrom` |
| `renamesThru` | string | No | Level-66 `RENAMES ... THRU` ending data name |
| `renamesThruFieldId` | string | No | Resolved field ID of `renamesThru` |
| `logicalType` | string | Yes | Inferred type description (see [[Memory-Layout-and-Audit]]) |
| `byteOffset` | integer | Yes | Section-relative byte offset (or `0` for `LINKAGE` / `FILE SECTION` non-`REDEFINES` roots) |
| `relativeOffset` | integer | Yes | Offset relative to immediate parent (`0` for roots) |
| `byteLength` | integer | Yes | Total bytes including `OCCURS` multiplier (or `RENAMES` span) |
| `elementByteLength` | integer | Yes | Single-element byte length (`byteLength` for `RENAMES`) |
| `occursMin` | integer | No | Minimum occurrences (`OCCURS n` sets both `occursMin` and `occursMax` to `n`) |
| `occursMax` | integer | No | Maximum occurrences (`OCCURS m TO n`) |
| `dependingOn` | string | No | `DEPENDING ON` data name |
| `indexedBy` | array of strings | No | `INDEXED BY` index names; omitted when empty |
| `isFiller` | boolean (`true`) | No | Emitted only when `true` |
| `isJustified` | boolean (`true`) | No | Emitted only when `true` (`JUSTIFIED` / `JUST`) |
| `isBlankWhenZero` | boolean (`true`) | No | Emitted only when `true` (`BLANK WHEN ZERO`) |
| `isSynchronized` | boolean (`true`) | No | Emitted only when `true` (`SYNCHRONIZED` / `SYNC`) |
| `isSignSeparate` | boolean (`true`) | No | Emitted only when `true` (`SIGN ... SEPARATE`) |
| `conditions88` | array of `Condition88` | No | Child level-88 entries; omitted when empty |
| `children` | array of `DataField` | No | Subordinate group items; omitted when empty |
| `location` | `SourceLocation` | Yes | Span of the data description entry |

### `Condition88` Object

Level-88 condition names are attached to their parent field's `conditions88` array rather than `children`.

| Key | JSON Type | Always Present | Notes |
| --- | --- | --- | --- |
| `id` | string | Yes | `{parentFieldId}_88_{sanitizedName}` (uses `"COND"` if unnamed) |
| `parentFieldId` | string | Yes | `id` of the owning `DataField` |
| `name` | string | No | Condition name |
| `values` | array of strings | No | Raw cleaned text of each `VALUE` interval; omitted when empty |
| `valueIntervals` | array of objects | No | Each item has `from` (string, always) and optional `thru` (string); omitted when empty |
| `location` | `SourceLocation` | Yes | Span of the level-88 entry |

---

## `sections` and `paragraphs`

### `sections` Entry

| Key | JSON Type | Always Present | Notes |
| --- | --- | --- | --- |
| `name` | string | Yes | Section name, or `"DECLARATIVES-SECTION"` for declarative sections |
| `location` | `SourceLocation` | Yes | Span of the section or declarative |
| `statements` | array of `Statement` | No | Statements directly in the section before any paragraph; omitted when empty |
| `paragraphNames` | array of strings | No | Ordered names of paragraphs defined inside this section; omitted when empty |

### `paragraphs` Entry

| Key | JSON Type | Always Present | Notes |
| --- | --- | --- | --- |
| `name` | string | Yes | Paragraph name |
| `sectionParent` | string | No | Enclosing section name (including `"DECLARATIVES-SECTION"`), omitted for top-level paragraphs |
| `location` | `SourceLocation` | Yes | Span of the paragraph |
| `calledBy` | array of strings | No | Caller paragraph names from `PERFORM`, `PERFORM ... THRU` (all paragraphs in range), and `GO TO`; omitted when empty |
| `successors` | array of strings | No | Target names from `PERFORM` and `GO TO` (including `DEPENDING ON` targets) within the paragraph; omitted when empty |
| `isTerminal` | boolean (`true`) | No | Emitted as `true` only when the paragraph's last top-level statement is `GOBACK` or `STOP` |
| `fallthroughSuccessor` | string | No | Next paragraph in source order, omitted on the last paragraph or when last statement is `GOBACK`, `STOP`, or unconditional simple `GO_TO` |
| `statements` | array of `Statement` | No | Statements in the paragraph; omitted when empty |

---

## `Statement` Object

Every statement object has `type` and `location`, plus whichever statement-specific fields are populated and non-empty.

### Emitted `type` Values

`StatementAsg` lowers ANTLR `statement` alternatives into these exact `type` strings:

- **Control flow & calls:** `PERFORM`, `IF`, `EVALUATE`, `CALL`, `GO_TO`, `ALTER`, `CANCEL`, `ENTRY`, `GOBACK`, `STOP`, `EXIT`, `CONTINUE`, `NEXT_SENTENCE`
- **Data movement & arithmetic:** `MOVE`, `INITIALIZE`, `COMPUTE`, `ADD`, `SUBTRACT`, `MULTIPLY`, `DIVIDE`, `SET`
- **String & inspection:** `STRING`, `UNSTRING`, `INSPECT`
- **Table & I/O:** `SEARCH`, `READ`, `WRITE`, `REWRITE`, `DELETE`, `OPEN`, `CLOSE`, `START`, `ACCEPT`, `DISPLAY`, `MERGE`, `SORT`, `RELEASE`, `RETURN`
- **Report Writer & Communication:** `INITIATE`, `GENERATE`, `TERMINATE`, `ENABLE`, `DISABLE`, `EXHIBIT`, `PURGE`, `RECEIVE`, `SEND`
- **Embedded subsystems:** `EXEC_SQL`, `EXEC_CICS`, `EXEC_SQLIMS`
- **Fallback:** `UNKNOWN`

### Scalar & Array Statement Fields

| Key | JSON Type | Emitted When | Notes |
| --- | --- | --- | --- |
| `type` | string | Always | Statement kind listed above |
| `location` | `SourceLocation` | Always | Span of the statement |
| `rawText` | string | Non-empty | Whitespace-normalized statement text |
| `operation` | string | `Some(...)` | Set on `GO_TO`, `ACCEPT`, `ADD`, `SUBTRACT`, `MULTIPLY`, `DIVIDE`, `READ`, `WRITE`, `REWRITE`, `DELETE`, `OPEN`, `CLOSE`, `START`, `SET`, `STRING`, `UNSTRING`, `INSPECT`, `SEARCH`, `GOBACK`, `STOP`, `EXIT` |
| `target` | string | `Some(...)` | Target procedure name for `PERFORM` (procedure) and simple `GO_TO` |
| `thru` | string | `Some(...)` | Ending procedure name for `PERFORM ... THRU` |
| `dependingOn` | string | `Some(...)` | Cleaned `GO TO ... DEPENDING ON ...` clause |
| `fromExpr` | string | `Some(...)` | Sending expression for `MOVE`, `WRITE ... FROM`, `REWRITE ... FROM` |
| `toTargets` | array of strings | Non-empty | Target expressions for `MOVE` |
| `operands` | array of strings | Non-empty and `type` not in `SET`, `STRING`, `UNSTRING`, `ADD`, `SUBTRACT`, `MULTIPLY`, `DIVIDE`, `INSPECT`, `EVALUATE` | Sending/display operands (e.g. `DISPLAY`, `COMPUTE` uses `expression`) |
| `subjects` | array of strings | `type == "EVALUATE"` and non-empty | Replaces `operands` key for `EVALUATE` select / `ALSO` subjects |
| `refModifications` | array of objects | Non-empty | Reference modifications (`item(offset:length)`); objects have `fieldId` (optional), `fieldName`, `offsetExpr`, `lengthExpr` (optional) |
| `targets` | array of strings | Non-empty and `type` not `INSPECT` or `ACCEPT` | Target expressions (e.g. `INITIALIZE`, `COMPUTE`, `ADD`, `SUBTRACT`, `MULTIPLY`, `DIVIDE`, `UNSTRING`) |
| `condition` | string | `Some(...)` | `IF` condition text |
| `performType` | string | `Some(...)` | `"TIMES"`, `"UNTIL"`, or `"VARYING"` |
| `timesExpr` | string | `Some(...)` | `PERFORM ... TIMES` clause text |
| `untilCondition` | string | `Some(...)` | `PERFORM ... UNTIL` clause text |
| `varyingExpr` | string | `Some(...)` | `PERFORM ... VARYING` clause text |
| `remainder` | string | `Some(...)` | `DIVIDE ... REMAINDER` text |
| `expression` | string | `Some(...)` | Arithmetic expression (`COMPUTE`) or full statement text (`ACCEPT`, `ADD`, `SUBTRACT`, `MULTIPLY`, `DIVIDE`, `REWRITE`, `DELETE`, `OPEN`, `CLOSE`, `START`, `SET`, `STRING`, `UNSTRING`, `INSPECT`, `SEARCH`, `STOP`) |
| `into` | string | `Some(...)` | `READ ... INTO` or `STRING ... INTO` target |
| `key` | string | `Some(...)` | `READ ... KEY IS` identifier |
| `file` | string | `Some(...)` | File name for `READ`, `DELETE`, `START` |
| `record` | string | `Some(...)` | Record name for `WRITE`, `REWRITE` |
| `program` | string | `Some(...)` | Program literal or identifier for `CALL` |
| `giving` | string | `Some(...)` | `CALL ... GIVING` / `RETURNING` target |
| `usingParameters` | array of strings | Non-empty and `type != "ENTRY"` | Raw parameter phrases on `CALL ... USING` |
| `callArguments` | array of objects | Non-empty | Parsed `CALL` arguments: `ordinal` (0-based int), `name`, `fieldId` (optional first resolved ID), `mode` (`"BY_REFERENCE"`, `"BY_CONTENT"`, `"BY_VALUE"`) |
| `isInline` | boolean (`true`) | `true` | Inline `PERFORM ... END-PERFORM` |
| `isCorresponding` | boolean (`true`) | `true` | `MOVE CORRESPONDING`, `ADD CORRESPONDING`, `SUBTRACT CORRESPONDING` |
| `correspondingText` | string | `Some(...)` | Cleaned text for `MOVE CORRESPONDING` |
| `subsystem` | string | `Some(...)` | `"SQL"`, `"CICS"`, or `"SQLIMS"` |
| `rawPayload` | string | `Some(...)` | Cleaned embedded payload (`EXEC_SQL`, `EXEC_CICS`, `EXEC_SQLIMS`) |
| `sourceFieldIds` | array of strings | Non-empty | Unique resolved Data Division field IDs read by the statement |
| `targetFieldIds` | array of strings | Non-empty | Unique resolved Data Division field IDs written by the statement |
| `condition88Names` | array of strings | Non-empty | Resolved level-88 condition names referenced by the statement |
| `literalValues` | array of strings | Non-empty | Unique extracted literals (unquoted, plus figurative constants / `DFHRESP` / `DFHVALUE` / referenced 88 values) |

> [!NOTE]
> `StatementIr` also maps `RECEIVE` `NO DATA` / `WITH DATA` child statements internally (`aux_nested_statements`) for ASG call counting, and `ENTRY` `usingParameters` for `asg_calls`, while omitting `targets` on `ENTRY`, `INSPECT`, and `ACCEPT`, and omitting `operands` on `SET`, `STRING`, `UNSTRING`, `ADD`, `SUBTRACT`, `MULTIPLY`, `DIVIDE`, and `INSPECT`.

### Nested Statement Branch Arrays

Each branch array below is emitted only when non-empty and recursively contains `Statement` objects:

| Key | Parent Statement(s) | Structure |
| --- | --- | --- |
| `thenStatements` | `IF` | Array of `Statement` |
| `elseStatements` | `IF` | Array of `Statement` |
| `nestedStatements` | Inline `PERFORM` | Array of `Statement` |
| `whenBranches` | `EVALUATE` | Array of `{ "conditions"?: [string], "statements"?: [Statement] }` |
| `whenOtherStatements` | `EVALUATE` | Array of `Statement` |
| `searchWhenBranches` | `SEARCH` | Array of `{ "condition"?: string, "statements": [Statement] }` |
| `invalidKeyStatements` | `READ`, `WRITE`, `REWRITE`, `DELETE`, `START` | Array of `Statement` |
| `notInvalidKeyStatements` | `READ`, `WRITE`, `REWRITE`, `DELETE`, `START` | Array of `Statement` |
| `onExceptionStatements` | `CALL` | Array of `Statement` |
| `notOnExceptionStatements` | `CALL` | Array of `Statement` |
| `atEndStatements` | `READ`, `SEARCH` | Array of `Statement` |
| `notAtEndStatements` | `READ` | Array of `Statement` |
| `onSizeErrorStatements` | `COMPUTE`, `ADD`, `SUBTRACT`, `MULTIPLY`, `DIVIDE` | Array of `Statement` |
| `notOnSizeErrorStatements` | `COMPUTE`, `ADD`, `SUBTRACT`, `MULTIPLY`, `DIVIDE` | Array of `Statement` |
| `onOverflowStatements` | `CALL`, `STRING`, `UNSTRING` | Array of `Statement` |
| `notOnOverflowStatements` | `STRING`, `UNSTRING` | Array of `Statement` |

---

## `asgAuditSummary`

Independent semantic audit summary built directly from `DataDivisionAsg`, `ProcedureDivisionAsg`, and `file_controls` (see [[Memory-Layout-and-Audit]] for counting rules):

| Key | JSON Type | Always Present | Notes |
| --- | --- | --- | --- |
| `totalAsgDataEntries` | integer | Yes | Count of `Group` and `Rename` entries across `FILE`, `WORKING-STORAGE`, `LINKAGE`, and `LOCAL-STORAGE` |
| `totalAsgLevel88Entries` | integer | Yes | Count of level-88 condition entries across those sections |
| `totalAsgParagraphs` | integer | Yes | Total paragraphs in `ProcedureDivisionAsg` |
| `totalAsgStatements` | integer | Yes | Sum of section-level and paragraph-level statements |
| `totalAsgCalls` | integer | Yes | Total resolved data/file/rename/parameter/procedure call attributions |
| `asgVariableNames` | array of strings | No | Uppercased names of audited `Group` and `Rename` entries; omitted when empty |
| `asgLevel88Names` | array of strings | No | Uppercased names of audited level-88 entries; omitted when empty |
| `asgParagraphCalls` | object | No | Map of `paragraphName -> [calleeName, ...]` in paragraph order; omitted when empty |
