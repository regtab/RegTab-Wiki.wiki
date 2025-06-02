# RTL Attributes

> A detailed breakdown of attributes (`RECORD=`, `JOIN=`, `PREFIX=`, `SUFFIX=`, `SCHEMA=`)

---

## 📌 1. `SCHEMA=...`

`SCHEMA` is a tag or category for a cell or component. It helps structure and indicate what kind of data the cell contains.

**🔍 Example:**

```rtl
[VAL: SCHEMA='YEAR']
```

**Visualization:**

| Cell        | Description       |
| ----------- | ----------------- |
| VAL         | The value         |
| SCHEMA=YEAR | Value type — year |

---

## 📌 2. `RECORD=(...)`

`RECORD` describes how a value is mapped or linked to a specific location in the table. It can point to a position (cell) or a range of cells from which to take the value.

**Format:**
`RECORD=(cell_addressing)`

**🔍 Example:**

```rtl
[VAL: SCHEMA='TEMP'; RECORD=(ROW; COL)]
```

**What it means:**
The value is taken from the current row (`ROW`) and column (`COL`).

**Visualization:**

```
+--------------------+
|     Table          |
|--------------------|
|        | COL       |
|  ROW   | value     |
|        |           |
+--------------------+
```

`RECORD=(ROW; COL)` — instructs to take the value from the specific cell at the current row and column.

**🔍 Example 2:**

```rtl
[VAL: RECORD=(CELL=A1)]
[VAL: RECORD=(RANGE=A1:B3)]
```

---

## 📌 3. `JOIN=(...)`

`JOIN` describes the logic of merging values from other cells or components, for example, to concatenate text, links, or additional data.

**Format:**
`JOIN=(direction:condition)`

**🔍 Example:**

```rtl
[VAL; JOIN=(UP:@TEXT==THIS@TEXT)]
```

**What it means:**
It searches for a cell above (`UP`) whose text matches the current cell’s text (`THIS@TEXT`), and their values are joined.

**Visualization:**

```
Current cell  
   ↓  
+------------+  
| VAL        |  <-- join with  
+------------+  
| Cell ↑     |  <-- UP: @TEXT == THIS@TEXT  
+------------+
```

**🔍 Example 2:**

```rtl
[VAL: JOIN=(LEFT:@SCHEMA==‘YEAR’)]
```

---

## 📌 4. `PREFIX=...`

`PREFIX` is a prefix (value, symbol, or text) added before the cell’s content.

**🔍 Example:**

```rtl
[VAL: PREFIX='UP']
```

**Visualization:**

| Prefix | Cell Value |
| ------ | ---------- |
| UP     | 123        |

Output: `"UP123"`

---

## 📌 5. `SUFFIX=...`

`SUFFIX` is a suffix added after the cell’s content.

**🔍 Example:**

```rtl
[VAL: SUFFIX='°C']
```

**Visualization:**

| Cell Value | Suffix |
| ---------- | ------ |
| 23         | °C     |

Output: `"23°C"`

---

# Summary Table

| Attribute | Value                     | Description                              | Conceptual Visualization              |
| --------- | ------------------------- | ---------------------------------------- | ------------------------------------- |
| `SCHEMA`  | `'YEAR'`, `'TEMP'`, etc.  | Category or type of the cell’s data      | Cell marked with a data type          |
| `RECORD`  | `(ROW; COL)`, `(CELL...)` | Link to a cell or table range            | Cell ↔ specific position in the table |
| `JOIN`    | `(UP:@TEXT==THIS@TEXT)`   | Merge with values from neighboring cells | Cell + cell above with the same text  |
| `PREFIX`  | `'UP'`, `'+'`, etc.       | Text or symbol added before the value    | UP + value                            |
| `SUFFIX`  | `'°C'`, `'%'`, etc.       | Text or symbol added after the value     | Value + °C                            |

---

# Where Attributes Are Used

Attributes can be used for:

* Defining the meaning of data (`SCHEMA`)
* Binding to table structure (`RECORD`)
* Merging logically related cells (`JOIN`)
* Display formatting (`PREFIX`, `SUFFIX`)
