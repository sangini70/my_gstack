# XLSX_ENGINE_RULES

## Purpose

Define operational spreadsheet construction rules.

---

# Core Principle

Spreadsheets must remain:
- dynamic
- recalculatable
- inspectable
- maintainable

---

# Tool Selection

Use:

- pandas → data analysis
- openpyxl → formulas/formatting
- LibreOffice recalc → runtime validation

---

# Formula Rule

Always prefer formulas over hardcoded calculations.

Correct:
=SUM(B2:B10)

Wrong:
hardcoded total value

---

# Assumption Rule

All assumptions must live in dedicated cells.

Never bury assumptions inside formulas.

---

# Workbook Structure

Preferred structure:

- Inputs
- Assumptions
- Calculations
- Outputs
- Dashboard

Separate logic clearly.

---

# Formatting Rule

Formatting should support readability:
- hierarchy
- grouping
- interpretation
- navigation

---

# Runtime Recalculation

After formula changes:
always recalculate workbook.

Validation is mandatory.

---

# Operational Integrity

Spreadsheet modifications must preserve:
- formulas
- references
- dependencies
- workbook stability