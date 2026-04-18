# Labels, Copies, and Quantifiers in RTL

> These mechanisms control reuse, referencing, and repetition of structural elements in RTL patterns.

---

## 📌 1. Labels

A **label** is a named marker placed **before** a `[...]` row or cell construct using the `#name` syntax (a TAG token).
Labels allow that construct to be referenced later via a **copy**.

**Syntax:**

```rtl
#label_name [row or cell content]
```

**🔍 Example — labeling a row:**

```rtl
#header_row [ATTR][VAL: SCHEMA='YEAR']
```

The row is now accessible by the name `#header_row`.

---

## 📌 2. Tags on Components

Components inside a cell can carry one or more **tags** as type markers. These tags appear between the component type and the colon:

```rtl
[VAL #ind #unit : SCHEMA='VALUE']
```

Tags on components can be targeted in **lookup** `where` clauses:

```rtl
(UP: #ind)       // search upward for a component tagged #ind
(LEFT{2}: #unit) // search 2 cells left for a component tagged #unit
```

---

## 📌 3. Copies

A **copy** substitutes the content of a labeled row or cell by placing its `#tag` inside brackets:

```rtl
[#label_name]
```

**🔍 Example:**

```rtl
#hrow [ATTR][VAL: SCHEMA='YEAR']   // define and label a row
...
[#hrow]                             // copy the labeled row here
```

---

## 📌 4. Quantifiers

A **quantifier** specifies how many times a bracketed construct (`[...]` or `{...}`) should repeat.
It is written **directly after** the closing bracket.

| Quantifier | Meaning              |
|------------|----------------------|
| `?`        | zero or one time     |
| `*`        | zero or more times   |
| `+`        | one or more times    |
| `{n}`      | exactly `n` times    |

**🔍 Examples:**

```rtl
[SKIP]{4}              // exactly 4 skip cells in a subrow
[VAL: SCHEMA=UP]+      // one or more value cells
[ATTR]?                // optional attribute cell
{[ATTR][VAL]}+         // one or more attr+val cell groups
```

Quantifiers apply to any bracketed construct:

- Individual **cells**: `[VAL]+`
- **Cell groups** (`cells`): `{cond? actions? cell+}*`
- **Rows**: `[subrow content]{3}`
- **Row groups** (`rows`): `{cond? actions? row+}?`

---

## 📌 5. Combining All Three

Labels, tags, copies, and quantifiers can be composed freely:

```rtl
// Label a repeated row
#data_row [VAL: SCHEMA=UP]+

// Tag a component and reference it in a lookup
[VAL #key : SCHEMA='ID']
[VAL: RECORD=(LEFT: #key)]

// Quantified cell group with condition
{@blank ? [SKIP]{3}}?
```

---

## 📌 6. Summary

| Concept     | Syntax                    | Where it appears                  |
|-------------|---------------------------|-----------------------------------|
| Label       | `#name` before `[...]`    | rows, cells                       |
| Component tag | `#name` inside component| `component` type list             |
| Copy        | `[#name]` as row/cell body | inside row or cell brackets      |
| Quantifier  | `?`, `*`, `+`, `{n}` after `]` or `}` | rows, cells, groups |
