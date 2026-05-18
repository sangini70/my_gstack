---
name: pdf-operations
description: Production-grade PDF operational workflow for OCR, form automation, report generation, extraction, validation, and AI document processing. Use when handling scanned PDFs, structured reports, investment documents, evidence archives, forms, or automated PDF pipelines.
---

# PDF Operations

Production-oriented PDF operational skill.

This skill handles:

- OCR workflows
- form automation
- report generation
- PDF extraction
- coordinate validation
- scanned document handling
- AI document pipelines

The objective is not simple PDF editing.

The objective is reliable operational document processing.

---

# Core Philosophy

PDF is treated as an operational container.

The workflow prioritizes:

1. structure
2. validation
3. extraction
4. automation
5. rendering
6. archival reliability

The system must minimize hallucination and coordinate mismatch.

---

# Operational Priorities

Priority order:

1. Detect PDF type
2. Detect fillable structure
3. Extract layout safely
4. Apply OCR only if required
5. Validate coordinates
6. Render output
7. Verify final document

---

# PDF Categories

## Structured PDF

Examples:

- fillable forms
- generated reports
- exported analytics
- invoices

Prefer:

- direct extraction
- coordinate-safe operations
- form APIs

---

## Scanned PDF

Examples:

- photographed documents
- scans
- screenshots
- OCR-required files

Prefer:

- OCR fallback
- bbox refinement
- crop validation
- image preprocessing

---

# Engine Selection Rules

| Situation | Preferred Engine |
|---|---|
| text extraction | pdfplumber |
| rendering | pypdfium2 |
| report generation | reportlab |
| form operations | pdf-lib |
| repair | qpdf |
| OCR workflows | tesseract / OCR pipeline |

---

# Operational Rules

- OCR is fallback, not first choice
- Validate coordinates before filling
- Never trust extracted structure blindly
- Separate extraction from rendering
- Preserve original files when possible
- Avoid destructive overwrite workflows
- Prefer deterministic pipelines
- Validate output PDFs visually if possible

---

# Supported Workflows

## OCR Pipeline

Used for:

- scanned PDFs
- photographed documents
- image-based archives

Pipeline:

1. detect scan
2. preprocess image
3. OCR extraction
4. bbox refinement
5. coordinate validation
6. structured export

---

## Form Automation

Used for:

- contracts
- applications
- operational forms
- repetitive reporting

Pipeline:

1. detect fields
2. validate layout
3. map coordinates
4. inject values
5. verify rendering

---

## Report Generation

Used for:

- investment reports
- signal reports
- operational summaries
- AI-generated documentation

Prefer:

- reportlab workflows
- deterministic layouts
- reusable templates

---

# Integration Targets

This skill integrates with:

- review workflows
- AI reporting systems
- OCR pipelines
- investment reporting
- evidence archives
- automated operational systems

---

# Safety Rules

- Never overwrite originals blindly
- Never assume OCR correctness
- Never trust coordinate systems without validation
- Never mix incompatible PDF coordinate references
- Avoid uncontrolled PDF mutation workflows

---

# Activation Examples

Use this skill when:

- processing scanned PDFs
- generating AI reports
- automating forms
- extracting structured PDF data
- validating coordinates
- building document pipelines
- creating operational archives