# Labels, Copies, and Quantifiers in RTL

> This is one of the most powerful and flexible mechanisms of the RTL language.

---

## 📌 1. Labels

A **label** in RTL allows you to mark a specific structure (a row, column, or component) so that you can later reference it by name.

```rtl
[VAL#TAG: ...]
```

**🔍 Example:**

```rtl
[VAL#HEADER: SCHEMA='HEAD']
```

Now we can use `COPY=VAL#HEADER` to refer to this label and insert a copy.

---

## 📌 2. Copies (Cloning by Label)

A copy allows you to reuse a previously defined structure multiple times. It is commonly used for reusing rows, columns, or components.

**🔍 Example:**

```rtl
[COPY=VAL#TAG]
```

📌 Example:

```rtl
[VAL#HEADER: SCHEMA='HEAD']
...
[TABLE:
  [COPY=VAL#HEADER]
  [VAL: SCHEMA='DATA']
]
```

In this example, the row with `SCHEMA='HEAD'` will be duplicated inside the table at the location of the copy.

---

## 📌 3. Quantifiers

A **quantifier** specifies **how many times** a structure should be repeated. It works **in combination with a label** to create a set of components that share the same structure but may have different values.

```rtl
[VAL#ENTRY: QUANTIFIER=3; SCHEMA='LINE']
```

**🔍 Example:**

```rtl
[VAL#ITEM: QUANTIFIER=2; SCHEMA='PRODUCT'; RECORD=(name, price)]
```

This will generate **2 rows**, each with `SCHEMA='PRODUCT'`, where different values for `name` and `price` can be inserted later through matching or filling.

---
