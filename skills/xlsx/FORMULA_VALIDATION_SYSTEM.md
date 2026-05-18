# FORMULA_VALIDATION_SYSTEM

## Purpose

Define operational formula validation workflows.

---

# Core Philosophy

A spreadsheet with formula errors is operationally unsafe.

---

# Validation Targets

Inspect:
- #REF!
- #DIV/0!
- #VALUE!
- #NAME?
- circular references
- broken dependencies
- invalid ranges

---

# Validation Workflow

1. Build formulas
2. Recalculate workbook
3. Scan for errors
4. Verify references
5. Test edge cases
6. Confirm output integrity

---

# Edge Case Testing

Always test:
- zero values
- empty cells
- negative values
- missing data

---

# Dependency Validation

Verify:
- cross-sheet references
- named ranges
- lookup integrity
- dynamic ranges

---

# Formula Stability

Formulas must:
- scale correctly
- survive row insertion
- survive column insertion
- preserve references

---

# Never

- trust formulas without recalculation
- ignore hidden formula errors
- hardcode dynamic outputs

---

# Final Principle

Formula correctness is operational truth.