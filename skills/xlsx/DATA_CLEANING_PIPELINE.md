# DATA_CLEANING_PIPELINE

## Purpose

Define operational workflows for transforming messy tabular data into structured spreadsheet systems.

---

# Core Philosophy

Messy data creates operational confusion.

Data must become:
- structured
- normalized
- validated
- reproducible

---

# Cleaning Workflow

1. Inspect source
2. Detect schema issues
3. Normalize headers
4. Repair malformed rows
5. Remove junk data
6. Standardize formats
7. Validate integrity
8. Export operational workbook

---

# Common Problems

Detect:
- shifted columns
- malformed rows
- duplicate headers
- mixed datatypes
- encoding corruption
- empty columns
- merged-cell chaos

---

# Header Rules

Headers should be:
- explicit
- stable
- unique
- readable

---

# Type Normalization

Normalize:
- dates
- currency
- percentages
- IDs
- booleans

---

# Validation Rules

Verify:
- row counts
- column consistency
- required fields
- null behavior
- duplicate integrity

---

# Output Rules

Final spreadsheets must be:
- readable
- structured
- operationally usable
- formula-safe

---

# Never

- preserve corrupted structure
- silently drop critical rows
- mix inconsistent datatypes
- export unvalidated data

---

# Final Principle

Clean data is operational infrastructure.