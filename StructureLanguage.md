# Logical Structure of RTL Grammar

> A logical breakdown of the RTL (Regular Table Language) grammar with explanations to help understand the language structure.

RTL is **case-insensitive** — `VAL`, `val`, and `Val` are all equivalent.

---

## 📌 1. Basic Table Syntax

- `table` — the root element. Optionally starts with `settings`, then one or more `subtable`.

- `settings` — global table settings enclosed in `<...>`:

  ```rtl
  <key1=value1; key2=value2>
  ```

  Settings values may be integers, strings, or booleans (`true`/`false`).

- `subtable` — consists of:
  - one or more `row`, or
  - a `rows` group `{...}` with optional conditions, actions, and a quantifier.

**🔍 Example:**

```rtl
<basic-filed-index=1>
[[VAL: SCHEMA=COL]
 [VAL: SCHEMA=COL]+]
```

---

## 📌 2. Rows and Subrows

- `row` — enclosed in `[...]`, contains `subrows` or a `copy`. Has optional label before it and quantifier after.

- `subrows` — one or more `subrow`, optionally preceded by a condition and/or actions.

- `subrow` — one or more `cell` elements inline, or a `cells` group `{...}`.

- `cells` — a group of cells in `{...}` with optional condition, actions, and quantifier.

**🔍 Example:**

```rtl
[ATTR][VAL: SCHEMA='YEAR']    // subrow with two cells
{SCHEMA=LEFT [ATTR][VAL]}{2}  // cells group repeated twice
```

---

## 📌 3. Cells and Their Content

- `cell` — enclosed in `[...]`, contains `components` or a `copy`. Has optional label and quantifier.

- `components` — may include:
  - a single `component`,
  - a `struct` (structured text pattern),
  - a `structx` (extended multi-part structure),
  - a `choice` (conditional alternative).

  > May be preceded by a `cond` (condition) and followed by `actions`.

**🔍 Example:**

```rtl
[@BLANK ? SKIP | VAL: SCHEMA=LEFT]   // conditional: skip if blank, else value
```

---

## 📌 4. Components

- `component` — an element with a `componentType`, optional match expression (`= expr`), optional tags, and optional actions.

- `componentType`:
  - `ATTR` (or `ATTRIBUTE`) — marks the cell as an attribute/header
  - `VAL` (or `VALUE`) — extracts the cell's value
  - `SKIP` (or `SKIPPED`) — skips the cell without extracting

**🔍 Example:**

```rtl
[ATTR][VAL][SKIP]                     // attribute, value, skipped
[VAL #ind : SCHEMA='INDEX']           // value tagged #ind
```

---

## 📌 5. Labels, Copies, and Quantifiers

- **label** — `#name` placed before `[...]` marks a row or cell for later reuse.
- **copy** — `[#name]` inside a row or cell substitutes the labeled structure.
- **quantifier** — placed after `]` or `}`: `?`, `*`, `+`, `{n}`.

> More details: [[LabelCopyQStructure]]

**🔍 Example:**

```rtl
[SKIP]{4}       // 4 skip cells
[VAL]+          // one or more value cells
{[ATTR][VAL]}+  // repeated attr+val group
```

---

## 📌 6. Actions

- `actions` — one or more `action` separated by `;`.
- `action` — `actionType = actionBody` or `actionType = (body1; body2; ...)`.
- `actionType`: `FACTOR`, `PREFIX`, `SUFFIX`, `RECORD`, `JOIN`, `SCHEMA`.

> More details: [[AttrStructure]]

**🔍 Example:**

```rtl
[VAL: SCHEMA='VALUE'; RECORD=(COL; ROW)]
[VAL: SCHEMA=UP; JOIN=(UP:@TEXT==THIS@TEXT)]
```

---

## 📌 7. Conditions

- `cond` — one or more `expr` expressions separated by `;`.
- Used as guards: `cond ? component_if_true | component_if_false` (choice) or `cond ?` before subrows/cells.

**🔍 Example:**

```rtl
[@BLANK ? SKIP | VAL: SCHEMA='DATA']   // skip if cell is blank
[!@blank ? VAL]{3}                     // 3 values only when not blank
```

---

## 📌 8. Structures and Choices

- `struct` — parses structured cell text: `("start" component "sep" component "end")`.

  > Used for cells whose content encodes multiple values (e.g. `"0.05-1.26/0.27"`).

- `structx` — an extended structure allowing multiple `struct`-like sub-patterns, each optionally with a quantifier.

- `choice` — `cond ? left | right` selects between two components or structs based on a condition.

**🔍 Example:**

```rtl
(VAL: SCHEMA='MIN' '-' VAL: SCHEMA='MAX' '/' VAL: SCHEMA='AVE')
```

Parses `"0.05-1.26/0.27"` into three separate values.

---

## 📌 9. Lookup

- `lookup` — finds related components to use as action values.
- **Simple form**: `direction` or `direction{limit}`
- **Full form**: `(direction limit? : where? cond?)`

### Directions

Standard directions (relative to the current cell):

| Token  | Meaning                              |
|--------|--------------------------------------|
| `LEFT` | left in the current row              |
| `RIGHT`| right in the current row             |
| `UP`   | upward in the current column         |
| `DOWN` | downward in the current column       |
| `ROW`  | scan left-to-right across rows       |
| `COL`  | scan top-to-bottom across columns    |
| `CELL` | the current cell itself              |

Sub-table directions (prefixed with `$`):

| Token    | Meaning                              |
|----------|--------------------------------------|
| `$LEFT`  | left within the sub-table            |
| `$RIGHT` | right within the sub-table           |
| `$UP`    | upward within the sub-table          |
| `$DOWN`  | downward within the sub-table        |
| `$ROW`   | scan rows within the sub-table       |
| `$COL`   | scan columns within the sub-table    |

**🔍 Example:**

```rtl
[VAL: RECORD=(COL; ROW)]               // dimensions from column and row
[VAL: SCHEMA=UP]                       // schema from cell above
(UP{2}: C0 #tag)                       // 2 cells up, column 0, tagged #tag
```

---

## 📌 10. Ranges and Indexes

- `range` — row (`R`) or column (`C`) ranges used in `where` clauses.

  ```rtl
  R0         // row 0 (absolute)
  C+1..+2    // columns from current+1 to current+2 (relative)
  RMIN..MAX  // all rows
  ```

- `componentIndex` — addresses a component inside a `struct` cell: `E0`, `E1`, ...

**🔍 Example:**

```rtl
RECORD=(ROW:C0)       // column 0 of the current row
RECORD=(COL:R1..R5)   // rows 1–5 of the current column
```

---

## 📌 11. Expressions (`expr`)

- Supports logical, arithmetic, string, comparison, and binary operations.
- Used in `cond`, `actionBody`, and `lookup` conditions.
- `THIS` refers to the cell from which the lookup was triggered.

**Operators:**

| Type        | Operators                              |
|-------------|----------------------------------------|
| Comparison  | `==`, `!=`, `<`, `<=`, `>`, `>=`       |
| Containment | `CONTAINS`, `MATCHES`                  |
| Logical     | `&&` / `AND`, `\|\|` / `OR`, `!` / `NOT` |
| Arithmetic  | `+`, `-`, `*`, `%`                     |

**Properties** (prefixed `@`): `@TEXT`, `@BLANK`, `@COLOR`, `@VALUE`, etc.

**🔍 Example:**

```rtl
@TEXT == THIS@TEXT     // text of found cell equals text of current cell
!@blank                // cell is not blank
@value > 0
```

---

## 📌 12. Lexicon

- Literals: `INT`, `DOUBLE`, `STRING` (`"..."` or `'...'`), `HEX` (`0x...`), `TRUE`/`FALSE`
- Symbols: `[]`, `{}`, `()`, `?`, `+`, `*`, `{n}`, `:`, `;`, `|`, `&&`, `||`, `..`
- Tags: `#name` — label or component tag
- Property references: `@name` — cell property
- `THIS` — the triggering cell
- Line comments: `// comment`
