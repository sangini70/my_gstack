# PDF Engine Rules

## Purpose

Define which PDF engine should be used for each operational situation.

Do not use engines randomly.

Each engine has a specific role.

---

# Core Principle

Choose the engine based on:

- document type
- operational goal
- rendering requirements
- extraction complexity
- reliability
- performance

---

# Engine Selection Table

| Situation | Preferred Engine |
|---|---|
| text extraction | pdfplumber |
| table extraction | pdfplumber |
| rendering pages to images | pypdfium2 |
| report generation | reportlab |
| fillable form handling | pdf-lib |
| pdf repair | qpdf |
| pdf merging/splitting | pypdf |
| OCR fallback | tesseract |
| browser rendering | pdfjs |
| embedded image extraction | pdfimages |

---

# pdfplumber

Use for:

- structured text extraction
- table extraction
- coordinate-aware extraction
- layout-sensitive analysis

Avoid for:

- rendering
- visual generation
- OCR

Priority:

- readability
- structured extraction
- operational parsing

---

# pypdfium2

Use for:

- rendering PDFs to images
- high-speed page conversion
- preview generation
- image workflows

Prefer for:

- OCR preprocessing
- scanned document handling
- visual inspection

Avoid for:

- complex form workflows
- report generation

---

# reportlab

Use for:

- deterministic PDF generation
- investment reports
- operational summaries
- AI-generated documents
- structured layouts

Prefer when:

- layout consistency matters
- reusable templates are required
- production exports are needed

Avoid for:

- extraction workflows
- editing existing PDFs

---

# pdf-lib

Use for:

- form filling
- annotation injection
- structured field updates
- existing PDF modification

Prefer for:

- fillable forms
- operational automation

Avoid for:

- OCR
- large-scale rendering

---

# qpdf

Use for:

- repair
- optimization
- encryption
- decryption
- page manipulation

Prefer for:

- damaged PDFs
- operational recovery
- preprocessing

Avoid for:

- visual workflows
- extraction logic

---

# OCR Rules

OCR is fallback.

Always attempt:

1. structure extraction
2. fillable field detection
3. direct text extraction

before OCR.

Use OCR only when:

- scanned PDF
- image-only document
- unreadable extraction
- broken encoding

---

# Rendering Rules

For image conversion:

- use low resolution for preview
- use high resolution for OCR
- avoid excessive DPI unless necessary

Balance:

- quality
- memory
- speed

---

# Validation Rules

Always validate:

- coordinates
- extracted fields
- rendered output
- bbox alignment
- page consistency

Never trust extraction blindly.

---

# Performance Rules

For large PDFs:

- process in chunks
- avoid loading entire document into memory
- split large operations
- stream where possible

---

# Operational Priority

Priority order:

1. reliability
2. structure
3. validation
4. readability
5. performance
6. rendering quality

---

# Final Principle

PDF workflows must be:

- deterministic
- verifiable
- recoverable
- operationally stable

Do not optimize for cleverness.

Optimize for reliability.