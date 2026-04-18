# RTL Pattern Examples

> Five worked examples showing how RTL patterns describe and transform different table layouts.

---

## 📌 Example 1 — Cross-table with Multi-level Headers

**📊 Source Table** — values at intersections of 3-level column and row hierarchies:

|    |    |    | a1 | a1 | a1 | a1 | a2 | a2 | a2 | a2 |
|----|----|----|----|----|----|----|----|----|----|-----|
|    |    |    | a1.1 | a1.1 | a1.2 | a1.2 | a2.1 | a2.1 | a2.2 | a2.2 |
|    |    |    | a1.1.1 | a1.1.2 | a1.2.1 | a1.2.2 | a2.1.1 | a2.1.2 | a2.2.1 | a2.2.2 |
| b1 | b1.1 | b1.1.1 | 1 | 2 | 3 | 4 | 1 | 2 | 3 | 4 |
| b1 | b1.1 | b1.1.2 | 5 | 6 | 7 | 8 | 5 | 6 | 7 | 8 |
| b1 | b1.2 | b1.2.1 | 9 | 10 | 11 | 12 | 9 | 10 | 11 | 12 |

**🧩 RTL Pattern**

```rtl
[[SKIP]{3}[VAL]+]{3}
[[VAL]{3}[VAL: RECORD=(COL{3}; ROW{3})]+]+
```

**Pattern breakdown:**
- `[[SKIP]{3}[VAL]+]{3}` — 3 header rows: each has 3 skip cells then repeated column-header values
- `[[VAL]{3}[VAL: RECORD=(COL{3}; ROW{3})]+]+` — repeated data rows: 3 row-header values, then data values whose record dimensions come from 3 levels of column headers (`COL{3}`) and 3 levels of row headers (`ROW{3}`)

**📊 Extracted Recordset** — flat records with all 6 attribute dimensions:

| ATTR0 | ATTR1 | ATTR2 | ATTR3  | ATTR4  | ATTR5   | value |
|-------|-------|-------|--------|--------|---------|-------|
| b1    | b1.1  | b1.1.1 | a1    | a1.1   | a1.1.1  | 1     |
| b1    | b1.1  | b1.1.1 | a1    | a1.1   | a1.1.2  | 2     |
| ...   | ...   | ...   | ...    | ...    | ...     | ...   |

---

## 📌 Example 2 — Vertical Key-Value Groups

**📊 Source Table** — camera specifications grouped by feature:

| CAMERA           | Unnamed: 1   |
|------------------|--------------|
| Canon EOS 700D   | Nikon D5300  |
| TYPE             |              |
| mirror           | mirror       |
| LENS             |              |
| Canon EF/EF-S    | Nikon F      |
| ZOOM             |              |
| 3x               | 3x           |
| MATRIX           |              |
| APS-C            | APS-C        |

**🧩 RTL Pattern**

```rtl
[[ATTR]+][[VAL: SCHEMA=UP; RECORD=DOWN]+]
{[[ATTR]+][[VAL: SCHEMA=UP]+]}+
```

**Pattern breakdown:**
- `[[ATTR]+]` — row of attribute/header names
- `[[VAL: SCHEMA=UP; RECORD=DOWN]+]` — row of values: schema taken from the cell above (`UP`), record linked to cells below (`DOWN`)
- `{...}+` — the attr+val pair repeats for each feature group

**📊 Extracted Recordset:**

| CAMERA         | TYPE   | LENS          | ZOOM | MATRIX |
|----------------|--------|---------------|------|--------|
| Canon EOS 700D | mirror | Canon EF/EF-S | 3x   | APS-C  |
| Nikon D5300    | mirror | Nikon F       | 3x   | APS-C  |

---

## 📌 Example 3 — Equipment Cards with Paired Key-Value Columns

**📊 Source Table** — transformer equipment passports with attributes spread across column pairs:

| Equipment       | Reference data | (value)       | Passport details    | (value) |
|-----------------|----------------|---------------|---------------------|---------|
| Transformer T-1 | Type           | DEP-1600/5    | Date of manufacture | 1940    |
|                 | Factory number | 406034        | Commissioning       | 1953    |
|                 | Manufacturer   | GARBE LAHMEYER| Full weight         | 6680    |
|                 | Power          | 1600 kVA      | Last M.R. date      | 2004    |
|                 | Defect data    | none          |                     |         |
| Transformer T-2 | Type           | DEP-2400/1    | Date of manufacture | 1942    |
|                 | ...            | ...           | ...                 | ...     |

**🧩 RTL Pattern**

```rtl
[[ATTR][SKIP]{4}]
[[VAL: SCHEMA=COL; RECORD=ROW; JOIN=(UP:@TEXT==THIS@TEXT)]
 {SCHEMA=LEFT [ATTR][@BLANK ? SKIP | VAL]}{2}]+
```

**Pattern breakdown:**
- `[[ATTR][SKIP]{4}]` — header row: first cell is attribute, next 4 are skipped
- `[[VAL: ...JOIN=(UP:@TEXT==THIS@TEXT)] {SCHEMA=LEFT [ATTR][@BLANK ? SKIP | VAL]}{2}]+` — repeated data rows:
  - `[VAL: SCHEMA=COL; RECORD=ROW; JOIN=(...)]` — equipment name cell; JOIN merges with the header above when text matches
  - `{SCHEMA=LEFT [ATTR][@BLANK ? SKIP | VAL]}{2}` — two key-value column pairs; blank cells are skipped

**📊 Extracted Recordset:**

| Equipment       | Type       | Date of manufacture | Factory number | ... | Defect data |
|-----------------|------------|---------------------|----------------|-----|-------------|
| Transformer T-1 | DEP-1600/5 | 1940                | 406034         | ... | none        |
| Transformer T-2 | DEP-2400/1 | 1942                | 555879         | ... | none        |

---

## 📌 Example 4 — Structured Cells with Min/Max/Average

**📊 Source Table** — ecological indicators; each data cell encodes three values in the format `MIN-MAX/AVE`:

|                       | Mar               | Aug               |
|-----------------------|-------------------|-------------------|
| Organic nitrogen, %   | 0.05-1.26/0.27    | 0.04-0.32/0.18    |
| Organic carbon, %     | 0.18-2.69/1.39    | 0.40-3.40/1.73    |
| Sulfide sulfur, mg/kg | 0.86-513.10/66.76 | 1.03-313.21/22.08 |

**Context:** Bottom sediment samples, 2022, location "Solzan".

**🧩 RTL Pattern**

```rtl
[[SKIP][VAL: SCHEMA='MON']+]
[[(VAL: SCHEMA='INDICATOR' ',' VAL: SCHEMA='UNIT')]
 [(VAL: SCHEMA='MIN' '-' VAL: SCHEMA='MAX' '/' VAL: SCHEMA='AVE';
   RECORD=(CELL; (ROW:C0); (COL:R0); 'YEAR:2022'; 'LOC:Solzan'; 'SMPL:BS'))]+]+
```

**Pattern breakdown:**
- `[[SKIP][VAL: SCHEMA='MON']+]` — header row: skip the first cell, then month names
- The data rows contain two subrows per logical row:
  - `[(VAL: SCHEMA='INDICATOR' ',' VAL: SCHEMA='UNIT')]` — `struct` that splits "Organic nitrogen, %" into indicator name and unit
  - `[(VAL: SCHEMA='MIN' '-' VAL: SCHEMA='MAX' '/' VAL: SCHEMA='AVE'; RECORD=(...))]` — `struct` that splits "0.05-1.26/0.27"; `RECORD` assembles each value with 6 dimensions: cell location, row indicator, column month, plus 3 literal constants

**📊 Extracted Recordset:**

| MIN  | MAX    | AVE   | INDICATOR        | UNIT  | MON | YEAR | LOC    | SMPL |
|------|--------|-------|------------------|-------|-----|------|--------|------|
| 0.05 | 1.26   | 0.27  | Organic nitrogen | %     | Mar | 2022 | Solzan | BS   |
| 0.04 | 0.32   | 0.18  | Organic nitrogen | %     | Aug | 2022 | Solzan | BS   |
| 0.18 | 2.69   | 1.39  | Organic carbon   | %     | Mar | 2022 | Solzan | BS   |
| 0.40 | 3.40   | 1.73  | Organic carbon   | %     | Aug | 2022 | Solzan | BS   |
| 0.86 | 513.10 | 66.76 | Sulfide sulfur   | mg/kg | Mar | 2022 | Solzan | BS   |
| 1.03 | 313.21 | 22.08 | Sulfide sulfur   | mg/kg | Aug | 2022 | Solzan | BS   |

---

## 📌 Example 5 — Tiled Repeating Blocks

**📊 Source Table** — multiple identical 3-column blocks arranged in a grid (separated by blank columns/rows):

| A  | B  | C  |    | A  | B  | C  |    | A   | B   | C   |
|----|----|----|----|----|----|----|----|-----|-----|-----|
| a1 | b1 | c1 |    | a3 | b3 | c3 |    | a5  | b5  | c5  |
| a2 | b2 | c2 |    | a4 | b4 | c4 |    | a6  | b6  | c6  |
|    |    |    |    |    |    |    |    |     |     |     |
| A  | B  | C  |    | A  | B  | C  |    | A   | B   | C   |
| a7 | b7 | c7 |    | a9 | b9 | c9 |    | a11 | b11 | c11 |
| a8 | b8 | c8 |    | a10| b10| c10|    | a12 | b12 | c12 |

**🧩 RTL Pattern**

```rtl
{
 [{[!@blank ? ATTR]{3}[@blank ? SKIP]?}+]
 [{SCHEMA=UP [!@blank ? VAL: RECORD=(ROW:C+1..+2)][!@blank ? VAL]{2}
   [@blank ? SKIP]?}+]+
 [@blank ? [SKIP]+]?
}+
```

**Pattern breakdown:**
- The outer `{...}+` is a `rows` group that repeats for each horizontal band of blocks
- `[{[!@blank ? ATTR]{3}[@blank ? SKIP]?}+]` — header row: 3 non-blank ATTRs per block tile, optional blank-separator skip
- `[{SCHEMA=UP [!@blank ? VAL: RECORD=(ROW:C+1..+2)][!@blank ? VAL]{2} [@blank ? SKIP]?}+]+` — data rows: schema inherited from above; `RECORD=(ROW:C+1..+2)` links B and C values to the same record as A; optional blank-separator skip
- `[@blank ? [SKIP]+]?` — optional blank separator row between bands

**📊 Extracted Recordset:**

| A   | B   | C   |
|-----|-----|-----|
| a1  | b1  | c1  |
| a3  | b3  | c3  |
| a5  | b5  | c5  |
| a2  | b2  | c2  |
| ... | ... | ... |
| a12 | b12 | c12 |
