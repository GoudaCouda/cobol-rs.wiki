# Memory Layout and Audit

This page documents how `cobol-rs` computes deterministic field IDs, PIC geometry, byte lengths, offsets, `REDEFINES` overlays, level-66 `RENAMES` spans, and the `asgAuditSummary` counters. All rules correspond directly to `src/asg/data.rs`, `src/asg/data_extractor.rs`, `src/asg/procedure_extractor.rs`, `src/asg/symbols.rs`, `src/asg/auditor.rs`, and `src/lib.rs`.

Related pages: [[JSON-IR-v3-Schema]] | [[ASG-and-Visitors]] | [[Preprocessing-and-Copybooks]]

---

## Field IDs, Qualified Names, and Copybook Provenance

During `extract_data_division`, each Data Division section is assigned a prefix and walked depth-first:

| Data Division Section | `section_prefix` | `sequential_roots` |
| --- | --- | --- |
| `WORKING-STORAGE SECTION` | `WS` | `true` |
| `LINKAGE SECTION` | `LK` | `false` |
| `LOCAL-STORAGE SECTION` | `LS` | `true` |
| `FILE SECTION` (`FD <name>`) | `FD_{sanitized_fd_name}` | `false` |

### ID Allocation (`id`, `qualifiedName`, `copybookFieldId`)

1. **`qualifiedName`**: Dot-joined hierarchy from the root data item down to the field (`parent_path.field_name`). Unnamed entries use `"FILLER"`.
2. **`id`**:
   - Characters in `field.name` (and `FD` name) other than ASCII alphanumeric, `_`, or `-` are replaced with `_`.
   - Base ID is `{section_prefix}_L{startLine}_{clean_name}`.
   - If `base_id` has already been allocated in that section, a numeric suffix is appended starting at `_2` (`_2`, `_3`, ...).
   - Level-88 conditions receive `{parent_id}_88_{sanitized_cond_name}` (using `"COND"` if unnamed).
3. **`copybookFieldId`**:
   - If `location.source_file` is present and its filename does not case-insensitively match the primary source filename (or if the primary filename is empty), `copybookFieldId` is set to `{COPY_STEM}:L{startLine}` where `COPY_STEM` is the uppercased file stem of `location.source_file`.
4. **Symbol Table & `name_to_id` Registration**:
   - Non-`FILLER` fields are registered in `name_to_id` (first-wins for unqualified uppercase name; overwrite for full uppercase `qualifiedName`) and in `SymbolTable`.
   - `INDEXED BY` names are registered in `SymbolTable` pointing to the owning table's `id`.
   - Level-88 condition names are registered in `name_to_id` (pointing to `parent_field_id`) and in `SymbolTable` as scoped `cond88` entries.

---

## `USAGE` Inheritance and `PICTURE` Geometry

### `USAGE` Inheritance

If a data item specifies a `USAGE` clause, `data.rs` normalizes it to one of:
`BINARY`, `BIT`, `COMP`, `COMP_1`, `COMP_2`, `COMP_3`, `COMP_4`, `COMP_5`, `CONTROL_POINT`, `DATE`, `DISPLAY`, `DISPLAY_1`, `DOUBLE`, `EVENT`, `FUNCTION_POINTER`, `INDEX`, `KANJI`, `LOCK`, `NATIONAL`, `PACKED_DECIMAL`, `POINTER`, `PROCEDURE_POINTER`, `REAL`, `SQL`, `TASK`.

If omitted, a field inherits its parent's normalized `usage`; root entries without `USAGE` default to `"DISPLAY"`.

### PIC Repetition Expansion & Digit Counting

`expand_pic_repetitions` expands parenthesized counts such as `X(8)` -> `XXXXXXXX` and `9(4)V9(2)` -> `9999V99`. Two counters are computed on the uppercased, expanded string:

- **`count_digits`**: Counts characters in `{'9', 'Z', '*', '+', '-', '$'}`.
- **`count_display_characters`**: Skips `'V'` and `'S'`, counts `'CR'` and `'DB'` as `2` characters each, and counts every other character as `1`.

### `populate_pic_geometry`

When `pic` is present, trimmed, uppercased, non-empty, and does **not** contain `'X'` or `'A'`:
- Splits on `'V'` (or `'.'` if no `'V'`) to compute `integerDigits` and `scaleDigits` via `count_digits`.
- If `integerDigits + scaleDigits > 0`, populates `integerDigits`, `scaleDigits`, and sets `isSigned` to `true` when `pic` contains `'S'`, `'+'`, `'-'`, `"CR"`, or `"DB"`.

---

## Byte Length and `logicalType` Calculation

### Elementary Items (`children.is_empty()`)

| `usage` (uppercased, `-` -> `_`) | With `PIC` | Without `PIC` |
| --- | --- | --- |
| `COMP`, `COMP_4`, `COMP_5`, `BINARY` | `2` bytes if `total_digits <= 4`; `4` if `<= 9`; else `8` | `0` |
| `COMP_3`, `PACKED_DECIMAL` | `(total_digits / 2) + 1` | `0` |
| `COMP_1` | `4` | `4` |
| `COMP_2` | `8` | `8` |
| `POINTER`, `INDEX`, `PROCEDURE_POINTER` | `4` | `4` |
| All others (e.g. `DISPLAY`) | `display_chars` if `> 0`, else `total_digits` if `> 0`, else `1` | `0` |

### `OCCURS` Multiplier and Group Items

- **`occursMax` / `occursMin`**: `OCCURS n` sets both `occursMin` and `occursMax` to `n`. `OCCURS m TO n` sets `occursMin = m` and `occursMax = n`.
- **Multiplier**: `occursMax` when `> 0`, otherwise `1`.
- **Elementary item**: `elementByteLength = elem_bytes`; `byteLength = elem_bytes * multiplier`.
- **Group item**: `elementByteLength` is the sum of `child.byteLength` for all children that do **not** have `redefines` and are **not** level-66 `RENAMES`. `byteLength = elementByteLength * multiplier`.

### `logicalType` Inference

| Condition | Emitted `logicalType` |
| --- | --- |
| Level 66 `RENAMES` | `"Renames Alias ({byteLength} bytes)"` (or `"Renames Alias"` before resolution) |
| Group with `occursMax > 1` | `"Group Array [{max}]"` |
| Group otherwise | `"Group"` |
| No `PIC` and `POINTER` / `PROCEDURE_POINTER` | `"Memory Pointer (4 bytes)"` |
| No `PIC` and `INDEX` | `"Table Index (4 bytes)"` |
| No `PIC` and `COMP_1` | `"Float (Single Precision, 4 bytes)"` |
| No `PIC` and `COMP_2` | `"Double (Double Precision, 8 bytes)"` |
| No `PIC` (other) | `"Elementary"` |
| `PIC` contains `'X'` or `'A'` | `"Alphanumeric ({expanded_len} chars)"` |
| `COMP_3` / `PACKED_DECIMAL` | `"[Signed ]Decimal(total, dec) Packed"` or `"[Signed ]Integer(total) Packed"` |
| `COMP` / `COMP_4` / `COMP_5` / `BINARY` | `"{Signed\|Unsigned} SmallInt (16-bit Binary)"` (`<=4`), `Integer (32-bit Binary)` (`<=9`), `BigInt (64-bit Binary)` (`>9`) |
| `COMP_1` / `COMP_2` | `"Float (Single Precision, 4 bytes)"` / `"Double (Double Precision, 8 bytes)"` |
| Other numeric `PIC` (e.g. `DISPLAY`) | `"[Signed ]Decimal Display (total, dec)"` or `"[Signed ]Numeric Display (total digits)"` |

---

## Offsets, `REDEFINES`, `RENAMES`, and Size Limits

```
compute_memory_layout(roots, sequential_roots)
 ├── Pass 1: build_paths_and_lengths
 │     ├── Assign qualifiedName, id, copybookFieldId
 │     ├── Register SymbolTable & name_to_id
 │     └── Compute PIC geometry, elementByteLength, byteLength, logicalType
 ├── Pass 2: calculate_offsets (skips level-66 RENAMES)
 │     ├── Root with REDEFINES -> offset = target's byteOffset
 │     │     (if sequential_roots: section cursor advances only if overlay_end > cursor)
 │     ├── Root without REDEFINES -> offset = running_section_offset (if sequential_roots) else 0
 │     └── Children:
 │           ├── Child with REDEFINES -> inherits target's (byteOffset, relativeOffset);
 │           │     does not advance child_running_rel
 │           └── Normal child -> byteOffset = parent_abs + child_running_rel,
 │                 relativeOffset = child_running_rel
 └── Pass 3: resolve_renames_in_subtree (level-66 RENAMES)
       └── Resolve renamesFrom / renamesThru -> copy byteOffset, relativeOffset, compute span byteLength
```

### Section-Specific Offset Rules

- **`WORKING-STORAGE` and `LOCAL-STORAGE`** (`sequential_roots = true`): Top-level `01` / `77` items are laid out sequentially starting at `byteOffset = 0`. A top-level `REDEFINES` overlays the target's `byteOffset` and extends `running_section_offset` only when `root_base_offset + byteLength > running_section_offset`.
- **`LINKAGE` and `FILE SECTION`** (`sequential_roots = false`): Each non-`REDEFINES` `01` / `77` root begins at `byteOffset = 0` (`running_section_offset` stays `0`). Subordinate children inside each `01` record still receive cumulative `byteOffset` and `relativeOffset` values.
- **Size Limit Check**: `build_ir_from_preprocessed` rejects programs where `working_storage_bytes > i32::MAX as i64`, returning `"working storage exceeds size limit"`.

### `REDEFINES` Lookup Order

1. Search preceding sibling entries in the same parent/section (case-insensitive match on `name`).
2. Fall back to `name_info` using `{parent_qualified_name}.{target_name}` (uppercased), then `{target_name}` (uppercased).

### Level-66 `RENAMES` Span Resolution

Level-66 `RENAMES` entries do not contribute to parent group sizes or section running offsets. In Pass 3:
1. `renamesFrom` and optional `renamesThru` are resolved by searching left and right siblings (including their descendants) and falling back to `name_info`.
2. When `from` resolves:
   - `renamesFromFieldId = from.id`, `byteOffset = from.byteOffset`, `relativeOffset = from.relativeOffset`.
   - If `thru` also resolves, `renamesThruFieldId = thru.id` and `span_end = thru.byteOffset + thru.byteLength`. `byteLength` is `span_end - from.byteOffset` (if `span_end >= from.byteOffset`, otherwise `from.byteLength`).
   - Without `thru`, `byteLength = from.byteLength`.
   - `elementByteLength = byteLength`, and `logicalType` is updated to `"Renames Alias ({byteLength} bytes)"`.

---

## Independent ASG Audit (`asgAuditSummary`)

`audit_program_unit` in `src/asg/auditor.rs` walks `DataDivisionAsg`, `ProcedureDivisionAsg`, and `file_controls` independently of the Data Division IR serializer:

1. **Data Entries & Level-88 Audit**:
   - Iterates `file_descriptions`, `working_storage_roots`, `linkage_roots`, and `local_storage_roots`, tracking visited `DataEntryId`s in a `HashSet` to avoid double-counting.
   - `ExecSql` entries are ignored.
   - `Condition88` increments `totalAsgLevel88Entries` and pushes the trimmed, uppercased name to `asgLevel88Names`.
   - `Group` and `Rename` increment `totalAsgDataEntries` and push trimmed, uppercased `entry.name` values (when `Some(...)`; `FILLER`/unnamed items have `entry.name == None` in `DataDivisionAsg`) to `asgVariableNames`.
2. **Paragraph & Statement Counts**:
   - `totalAsgParagraphs = proc_asg.paragraphs.len()`.
   - `totalAsgStatements` = sum of `statements.len()` across all `proc_asg.sections` and `proc_asg.paragraphs`.
3. **`totalAsgCalls` Attribution**:
   - **Data Division**: `+1` for each `REDEFINES`, `+1` for each `OCCURS ... DEPENDING ON`, `+1` for `Rename.from`, and `+1` for `Rename.thru`.
   - **File Controls**: `+1` for each of `file_status_var`, `record_key`, `relative_key`, and `alternate_record_keys` whose uppercased name exists in `known_data_names` (`name_to_id`).
   - **Procedure Division (`procedure_calls`)**:
     - `+1` for each `PROCEDURE DIVISION USING` parameter that resolves in `SymbolTable`.
     - `+stmt.details.using_parameters.len()` for each `ENTRY` statement.
     - `+1` for each `LENGTH OF <name>` target present in `SymbolTable`.
     - `+1` for each resolved `DataCallAsg` in `source_exprs` / `target_exprs` / `call_args` where `resolved.is_asg_resolved` is `true` and `(!dc.has_ref_mod || dc.qualifiers.is_empty())` (or `+1` per matching qualifier on a level-88 condition). Note: `is_asg_resolved` is `true` for unqualified references to non-88 items or single-qualifier references naming the immediate parent.
4. **`asgParagraphCalls` Map**:
   - Built per paragraph in source order across nested statements:
     - `PERFORM <target>`: appends `<target>` to `<target>`'s entry.
     - `PERFORM <target> THRU <thru>`: appends `<target>` to `<target>`, `<thru>` to `<thru>`, and `performCallText` (or `"{target}THRU{thru}"`) to every intermediate paragraph between `<target>` and `<thru>`.
     - `GO_TO` (including `GO TO ... DEPENDING ON` targets that match known paragraphs): appends each resolved paragraph name to its own entry.
     - `ALTER`: appends each procedure target in `alter_targets` that matches a known paragraph to its own entry.
