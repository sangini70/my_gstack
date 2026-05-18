# FORM Automation

## Purpose

Automate PDF form processing safely and reliably.

This includes:

- fillable forms
- scanned forms
- operational documents
- contracts
- repetitive reporting workflows

The goal is not simple text insertion.

The goal is:

- coordinate-safe automation
- validation-first workflows
- deterministic document filling
- operational reliability

---

# Core Principle

Always determine form type first.

A form is either:

1. fillable
2. non-fillable
3. hybrid

The workflow changes depending on the form structure.

---

# Operational Priority

Priority order:

1. detect form structure
2. detect fillable fields
3. extract coordinates
4. validate layout
5. insert values
6. verify rendering
7. validate final output

---

# Fillable Form Workflow

Use when:

- PDF contains actual form fields
- structured field metadata exists
- editable inputs are available

Pipeline:

1. detect fields
2. extract field metadata
3. map values
4. validate field types
5. fill safely
6. export final PDF

Prefer:

- direct field injection
- structured value mapping
- deterministic rendering

Avoid:

- visual overlays
- OCR-first workflows

---

# Non-Fillable Form Workflow

Use when:

- scanned PDFs
- image-based forms
- flattened documents
- printed paperwork

Pipeline:

1. render pages
2. detect labels
3. estimate entry areas
4. refine coordinates
5. insert annotations
6. validate overlap
7. verify rendering

Prefer:

- bbox validation
- coordinate refinement
- image-assisted inspection

---

# Hybrid Workflow

Use when:

- partial fillable structure exists
- some fields are scanned
- mixed coordinate systems appear

Rules:

- preserve one coordinate system
- validate conversions explicitly
- isolate OCR-based fields
- separate direct fill vs annotation injection

---

# Coordinate Rules

Never assume coordinates are correct.

Always validate:

- bbox overlap
- page boundaries
- text spacing
- rendering scale
- coordinate system

Possible coordinate systems:

- PDF coordinates
- image coordinates

Never mix them blindly.

---

# Annotation Rules

Annotations must:

- remain readable
- avoid overlap
- preserve document structure
- maintain operational clarity

Avoid:

- oversized text
- random placement
- clipped rendering
- inconsistent scaling

---

# Validation Rules

Before exporting:

- verify every page
- check field alignment
- check text visibility
- verify checkbox positions
- inspect cropped areas if necessary

Validation is mandatory.

---

# OCR Rules

OCR is fallback only.

Always attempt:

1. direct extraction
2. field detection
3. structure parsing

before OCR workflows.

---

# Operational Uses

Useful for:

- applications
- contracts
- reporting forms
- evidence documentation
- operational paperwork
- legal archives
- repetitive submissions

---

# Failure Handling

If validation fails:

1. stop export
2. isolate problematic field
3. refine coordinates
4. rerender page
5. retry insertion

Never continue with broken placement.

---

# Safety Rules

Never:

- overwrite originals blindly
- trust OCR without validation
- inject text without bbox verification
- ignore coordinate mismatches

Always preserve recoverability.

---

# Final Principle

Form automation is coordinate engineering.

Reliable automation requires:

- structure awareness
- validation discipline
- deterministic rendering
- operational verification