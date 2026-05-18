# OCR Pipeline

## Purpose

Process scanned PDFs and image-based documents using reliable OCR workflows.

OCR is used only when direct extraction fails or when documents contain image-based text.

The objective is:

- readable extraction
- coordinate stability
- structured interpretation
- operational reliability

---

# Core Principle

OCR is fallback.

Always attempt:

1. fillable field detection
2. direct text extraction
3. structure extraction

before OCR.

---

# OCR Workflow

## Step 1 — Detect Document Type

Determine whether the PDF is:

- structured PDF
- scanned PDF
- photographed document
- mixed-content document

Prefer direct extraction whenever possible.

---

## Step 2 — Render Pages

Convert PDF pages into images.

Prefer:

- pypdfium2
- high readability rendering
- deterministic page output

Rules:

- low DPI for previews
- high DPI for OCR
- avoid excessive resolution

---

# Step 3 — Image Preprocessing

Improve OCR quality before extraction.

Possible operations:

- grayscale conversion
- contrast enhancement
- denoise
- thresholding
- sharpening
- crop refinement

Goal:

maximize text readability.

---

# Step 4 — OCR Extraction

Use OCR only after preprocessing.

Prefer:

- deterministic OCR output
- page-by-page extraction
- structured text grouping

Avoid:

- uncontrolled full-document OCR dumps
- mixed coordinate systems
- noisy extraction pipelines

---

# Step 5 — Coordinate Refinement

After OCR:

- validate bbox alignment
- refine entry coordinates
- verify text placement
- detect overlap issues

Use crop refinement when necessary.

---

# Step 6 — Validation

Always validate:

- extracted text
- coordinates
- page consistency
- bbox collisions
- rendering quality

Never trust OCR blindly.

---

# OCR Failure Rules

If OCR quality is poor:

1. increase render quality
2. preprocess image again
3. crop problematic areas
4. retry extraction
5. fallback to manual inspection

Do not continue with corrupted extraction.

---

# Coordinate Rules

Never mix:

- image coordinates
- PDF coordinates

without explicit conversion.

Always track:

- page dimensions
- coordinate system
- rendering scale

---

# Performance Rules

For large documents:

- process incrementally
- avoid loading all pages simultaneously
- cache rendered images if needed
- separate OCR from rendering

---

# Operational Uses

OCR pipelines are useful for:

- scanned contracts
- photographed forms
- archived documents
- screenshots
- evidence extraction
- operational archives
- historical paperwork

---

# OCR Safety Rules

Avoid:

- silent OCR failure
- invisible extraction corruption
- coordinate drift
- uncontrolled annotation placement

Always verify output visually if possible.

---

# Final Principle

OCR is not intelligence.

OCR is probabilistic text recovery.

Operational systems must validate OCR results before relying on them.