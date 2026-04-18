# Regular Table Language (RTL) — Introduction

**Regular Table Language (RTL)** is a declarative, case-insensitive language for describing and transforming regular tables. It is designed to recognize, normalize, and extract structured data from tabular sources using clearly defined patterns.

RTL describes how to read each part of a table — headers, values, blanks — and how to assemble the extracted pieces into flat records. A pattern specifies:

* **Component roles** — `ATTR` (header/attribute), `VAL` (value to extract), `SKIP` (ignore)
* **Schema assignment** — what category or attribute name a value carries (`SCHEMA`)
* **Record assembly** — how multiple values are linked into one output record (`RECORD`, `JOIN`)
* **Content parsing** — splitting compound cell text into multiple values (`struct`)
* **Conditional handling** — dealing with blank cells, merged headers, and repeating blocks (`cond`, `choice`, `rows`/`cells` groups)
* **Lookup and navigation** — referencing values from neighboring cells (`UP`, `DOWN`, `LEFT`, `RIGHT`, `COL`, `ROW`, ...)
* **Repetition** — matching variable numbers of rows, columns, and blocks (`?`, `*`, `+`, `{n}`)
* **Global settings** — optional table-level configuration (`<key=value>`)

RTL is used for automatic processing of tables from financial reports, scientific publications, equipment passports, ecological data, and more.

Key advantages of RTL:

* Explicit declarative model — patterns are readable and auditable
* Flexible repetition and grouping via quantifiers
* Rich lookup system for resolving headers and context from any direction
* Struct parsing for compound cell values
* Literal constants can be injected directly into extracted records

> To learn RTL, start with the grammar overview [[StructureLanguage]], study the action attributes [[AttrStructure]], and explore worked [[Example]]s.
