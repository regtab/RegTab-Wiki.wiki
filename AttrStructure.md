# RTL Actions (Attributes)

> A detailed breakdown of RTL actions: `SCHEMA=`, `RECORD=`, `JOIN=`, `PREFIX=`, `SUFFIX=`, `FACTOR=`

Actions are attached to components or groups using the colon syntax:

```rtl
[VAL: SCHEMA='YEAR'; RECORD=(COL; ROW)]
```

Multiple actions are separated by `;`.

---

## 📌 1. `SCHEMA=...`

`SCHEMA` assigns a **category or attribute name** to a value component. The schema can be a string literal or a **direction lookup** (inheriting the schema from a neighboring cell).

**String literal:**

```rtl
[VAL: SCHEMA='YEAR']       // value is categorized as 'YEAR'
[VAL: SCHEMA='MIN']        // value is categorized as 'MIN'
```

**Direction lookup** (schema inherited from another cell):

```rtl
[VAL: SCHEMA=UP]           // schema = content of the cell directly above
[VAL: SCHEMA=LEFT]         // schema = content of the cell to the left
[VAL: SCHEMA=COL]          // schema = column header (upward in the column)
```

**Visualization (SCHEMA=UP):**

```
+------------------+
|  "Temperature"   |  ← SCHEMA is read from here (UP)
+------------------+
|  23.5            |  ← VAL: SCHEMA=UP → schema = "Temperature"
+------------------+
```

---

## 📌 2. `RECORD=(...)`

`RECORD` specifies **how the extracted value is linked into a record** — which other cells contribute dimensions (keys) to the same record row.

Each argument is either a **lookup** (direction + optional range/condition) or a **string literal** (constant field).

**Format:**

```rtl
RECORD=(arg1; arg2; ...)
```

Single argument (no parentheses needed):

```rtl
[VAL: RECORD=COL]          // one dimension: value from column header
```

Multiple arguments:

```rtl
[VAL: RECORD=(CELL; (ROW:C0); (COL:R0); 'YEAR:2022'; 'LOC:City')]
```

| Argument        | Meaning                                           |
|-----------------|---------------------------------------------------|
| `CELL`          | the cell itself                                   |
| `(ROW:C0)`      | look in the current row at column 0               |
| `(COL:R0)`      | look in the current column at row 0               |
| `(UP{1}:C0#tag)`| look 1 cell up, column 0, component tagged `#tag` |
| `'YEAR:2022'`   | inject a literal constant field                   |

**🔍 Example:**

```rtl
[VAL: SCHEMA='AVE';
 RECORD=(CELL; (ROW:C0); (COL:R0); 'YEAR:2022'; 'LOC:Solzan'; 'SMPL:BS')]
```

Produces a record with: the average value + indicator (from row start) + month (from column header) + 3 literal constants.

---

## 📌 3. `JOIN=(...)`

`JOIN` describes **merging of values from neighboring cells** into the current component's value — typically used for repeated or split header cells.

**Format:**

```rtl
JOIN=(direction : condition)
```

**🔍 Example:**

```rtl
[VAL: SCHEMA=COL; RECORD=ROW; JOIN=(UP:@TEXT==THIS@TEXT)]
```

Searches upward (`UP`) for a cell whose text matches the current cell's text, and joins their values. This handles tables where column headers span multiple rows.

**Visualization:**

```
+------------------+
| "Reference data" |  ← JOIN finds this cell (UP, same text)
+------------------+
| "Reference data" |  ← current VAL cell
+------------------+
```

---

## 📌 4. `FACTOR=...`

`FACTOR` **borrows** a value from another component or literal and uses it as the value of this component — instead of reading it from the current cell.

```rtl
[VAL: FACTOR=UP]           // value is taken from the cell above
[VAL: FACTOR='constant']   // value is the literal string 'constant'
```

This is used to propagate or copy a value from a reference cell without reading the actual cell content.

---

## 📌 5. `PREFIX=...`

`PREFIX` prepends a string (literal or lookup result) **before** the component's value.

```rtl
[VAL: PREFIX='EUR ']       // output: "EUR 42.50"
[VAL: PREFIX=UP]           // prefix is read from the cell above
```

---

## 📌 6. `SUFFIX=...`

`SUFFIX` appends a string **after** the component's value.

```rtl
[VAL: SUFFIX='°C']         // output: "23°C"
[VAL: SUFFIX=RIGHT]        // suffix is read from the cell to the right
```

---

## Summary Table

| Action   | Value types              | Description                                          |
|----------|--------------------------|------------------------------------------------------|
| `SCHEMA` | `'string'`, direction    | Category/attribute name of the value                 |
| `RECORD` | direction, `(direction:range)`, `'literal'` | Links the value into a record via multiple dimensions |
| `JOIN`   | `(direction:condition)`  | Merges with matching neighboring cell                |
| `FACTOR` | `'string'`, direction    | Borrows value from another cell or literal           |
| `PREFIX` | `'string'`, direction    | Prepends text before the value                       |
| `SUFFIX` | `'string'`, direction    | Appends text after the value                         |

---

## Where Actions Are Used

Actions can appear on:

- **components**: `[VAL: SCHEMA='YEAR'; RECORD=COL]`
- **cell groups** (`cells`): `{SCHEMA=LEFT [ATTR][VAL]}{2}` — applies to all cells in the group
- **row groups** (`rows`): `{SCHEMA=UP [row]+}+`
