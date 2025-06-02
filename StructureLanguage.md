# Logical Structure of RTL Grammar

> This page provides a logical breakdown of the RTL (Regular Table Language) grammar into blocks with brief explanations to facilitate understanding of the language structure:

---

## 📌 1. Basic Table Syntax

* `table` — the root element. Consists of one or more `subtable`.

* `subtable` — a subtable consists of:

  * one or more `row`, or

  * a group of rows `rows`.

* `rows` — a group of rows, may be accompanied by conditions, actions, and quantifiers (`+, *, ?`).

```rtl
Brackets used: [], (), {}
```

**🔍 Example:**

```rtl
[[(VAL: SCHEMA=COl ',' VAL: SCHEMA='UNIT')]
[VAL: SCHEMA=COL]+
```

---

## 📌 2. Rows and Subrows

* `row` — a row with an optional label, includes `subrows` or `copy`.

* `subrows` — one or more `subrow` — substrings with optional conditions and actions.

* `subrow` — includes one or more `cell`, or `cells`.

* `cells` — a group of cells, possibly with conditions and actions.

**🔍 Example:**

```rtl
[[ATTR]{2}[VAL: SCHEMA='YEAR']{2}[ATTR: PREFIX=UP]{2}]
```

---

## 📌 3. Cells and Their Content

* `cell` — a basic cell containing `components` or a `copy`.

* `components` — may include:

  * a single `component`,

  * `struct` (structure),

  * `choice` (alternative).

  > May be supplemented with `cond` (conditions) and `actions`.

**🔍 Example:**

```rtl
[@TEXT MATCHES '\s*–\s*' ? SKIP | 
(VAL: SCHEMA='MIN' '–' VAL: SCHEMA='MAX' '\n' 
VAL: SCHEMA='AVE'; RECORD=(CELL;(ROW:C0);(ROW:C1);(COL:R0);(COL:R2);(ROW:C5)))]
```

---

## 📌 4. Components

* `component` — an element containing a `componentType`, actions, and tags.

* `componentType` — defines the role of the component: `ATTRIBUTE, VALUE, SKIPPED.` One of the types: `ATTR, VAL, SKIP, !VAL, !ATTR`, etc.

**🔍 Example:**

```rtl
[ATTR][VAL][SKIP]
```

---

## 📌 5. Labels, Copies, and Quantifiers

* `label` — a marker: #name.

* `copy` — a reference to another element via tag: `@name, THIS`, etc.

* `quantifier` — quantity modifiers:

  * `?, *, +, {n}` — define exact or repeated counts (as in [RegExp](https://learn.microsoft.com/en-us/dotnet/standard/base-types/quantifiers-in-regular-expressions)).

> More details here: \[\[LabelCopyQStructure]]

**🔍 Example:**

```rtl
[SKIP]{4}
```

---

## 📌 6. Actions

* `actions` — a group of `action`.

* `action` — includes `actionType` and `actionBody` or a block of multiple bodies.

* `actionType`: `FACTOR, PREFIX, SUFFIX, RECORD, JOIN, SCHEMA.` More: \[\[AttrStructure]]

**🔍 Example:**

```rtl
[VAL: SCHEMA='VAL'; RECORD=((ROW:C0);(ROW:C4..5);(COL:R1);(UP{1}:C0#IND);(UP{1}:C1#UNIT))]
```

---

## 📌 7. Conditions

* `cond` — one or more `expr` expressions separated by `;`.

> Uses expressions like: `@TEXT == 'abc'`, `@COLOR MATCHES 'red'`, etc.

**🔍 Example:**

```rtl
[@TEXT MATCHES '\s*–\s*' ? SKIP | VAL: SCHEMA='MIN']
```

---

## 📌 8. Structures and Choices

* `struct` — a structured component (e.g., a text string with delimiters).

  > In RTL, a **structure** means any valid RTL component.

* `choice` — a conditional alternative between two structures.

  > `condition ? structure | alternative`

**🔍 Example:**

```rtl
[@BLANK ? SKIP | VAL: SCHEMA=LEFT]
```

---

## 📌 9. Lookup

* `lookup` — searches for other components with:

  * `direction`,

  * `limit`,

  * `where` conditions.

* `direction` — search direction (`LEFT, RIGHT, UP, DOWN, ROW, COL, CELL`).

* `where` — filtering by `range`, index, and tags.

**🔍 Example:**

```rtl
[VAL: SCHEMA=COL; RECORD=ROW; JOIN=(UP:@TEXT==THIS@TEXT)]
```

---

## 📌 10. Ranges and Indexes

* `range` — row (`ROW`) or column (`COL`) ranges.

* `componentIndex` — addressing elements inside a `struct`.

**🔍 Example:**

```rtl
[VAL: RECORD=(COL:R1..R5)]
```

---

## 📌 11. Expressions (`expr`)

* Supports logical, arithmetic, string, binary operations, and literals.

* Used within `cond` (conditions), `actionBody` (actions), and `lookup`.

**🔍 Example:**

```rtl
(UP:@TEXT==THIS@TEXT)
```

---

## 📌 12. Lexicon (Lexemes and Tokens)

* Literals: `INT, DOUBLE, STRING, HEX.`

* Symbols: `()[]{}, ->, =, ?, :, ;, |, &&, ||`, etc.

* Keywords: `LEFT, RIGHT, ROW, FACTOR, THIS, TRUE, FALSE`, etc.

* Identifiers:

  * `Tags — #name,`

  * `References — @name.`

**🔍 Example:**

```rtl
VAL#IND, @COLORED, THIS@TEXT
```
