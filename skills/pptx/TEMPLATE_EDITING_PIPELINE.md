# TEMPLATE_EDITING_PIPELINE

## Mission

This document governs template-based presentation editing workflows.

The objective is:

- preserve template integrity
- safely modify presentations
- maintain visual consistency
- perform production-safe slide surgery

This is NOT simple slide editing.

This is controlled presentation reconstruction.

---

# Core Philosophy

Existing templates already contain:

- spacing systems
- typography systems
- visual rhythm
- hierarchy architecture
- composition logic

The editing system must preserve these structures.

Never destroy template architecture unnecessarily.

---

# Pipeline Overview

The required workflow:

1. analyze template
2. inspect layouts
3. determine slide mapping
4. unpack presentation
5. perform structural operations
6. edit slide content
7. clean orphan structures
8. repack presentation
9. render validation
10. visual QA loop

---

# Stage 1 — Template Analysis

Before editing:

Analyze:
- layout diversity
- typography system
- color system
- spacing rhythm
- visual hierarchy
- slide categories

Required tools:
- thumbnail rendering
- slide extraction
- markitdown/text extraction

---

# Stage 2 — Layout Mapping

Every content block must map to an intentional slide type.

Examples:

| Content Type | Recommended Layout |
|---|---|
| metrics | stat slide |
| process | flow/timeline |
| comparison | split columns |
| team | grid layout |
| quote | hero quote |
| strategy | layered narrative |

Avoid:
- repeating identical layouts
- converting everything into bullets
- forcing incompatible content into templates

---

# Stage 3 — Unpack Workflow

Presentation must be unpacked before surgery.

Required goals:
- readable XML
- editable structure
- relationship safety
- media traceability

Never directly edit binary pptx.

---

# Stage 4 — Structural Operations

Structural operations occur BEFORE content editing.

Allowed operations:
- duplicate slides
- remove slides
- reorder slides
- create new slide mappings

Never:
- manually duplicate XML blindly
- break relationship chains
- leave orphan slide references

---

# Stage 5 — Content Editing

Now perform content replacement.

Required actions:
- replace placeholders
- replace text blocks
- replace visuals
- replace charts
- replace captions
- replace iconography

---

# Editing Rules

## Preserve Visual Systems

Do NOT randomly:
- resize typography
- change spacing
- alter alignment systems
- change grid structures

---

## Placeholder Elimination

All placeholders must be removed.

Never leave:
- lorem ipsum
- xxxx
- sample labels
- unused icons
- empty visual frames

---

## Text Replacement Rules

Longer text must be handled carefully.

Potential issues:
- overflow
- wrapping
- layout collapse
- spacing imbalance

Always visually validate long replacements.

---

# Multi-Item Content Rules

When source content contains:
- multiple points
- multiple steps
- multiple sections

Create:
- separated blocks
- separated paragraphs
- structured hierarchy

Never:
- merge everything into one dense paragraph

---

# Template Reduction Rules

If template contains:
- more cards
- more team slots
- more visual groups

than the source requires:

Remove the ENTIRE unused group.

Do NOT:
- leave empty cards
- hide text only
- leave orphan shapes

---

# Image Replacement Rules

All images must preserve:
- composition balance
- aspect ratio
- visual rhythm

Avoid:
- stretched images
- inconsistent crops
- low-resolution assets

---

# Chart Replacement Rules

Charts must:
- match template palette
- preserve readability
- preserve spacing balance

Avoid:
- cluttered legends
- excessive axis noise
- unreadable labels

---

# Cleaning Stage

After editing:

Required cleanup:
- orphan slide cleanup
- unused media cleanup
- broken relationship cleanup
- unused XML cleanup

Never skip cleanup.

---

# Repack Stage

Presentation must be safely repacked.

Required validation:
- xml validity
- relationship integrity
- slide order integrity
- asset integrity

---

# Render Validation

Before delivery:

Required:
- render ppt
- convert to images
- inspect every slide

Do NOT trust raw XML correctness.

Visual correctness is mandatory.

---

# Visual QA Loop

Required loop:

render
→ inspect
→ identify defects
→ repair
→ rerender

Common issues:
- overflow
- alignment drift
- inconsistent spacing
- low contrast
- placeholder residue
- broken crops

Assume first render contains defects.

---

# Production Constraints

Never:
- edit blindly
- destroy template systems
- manually clone slide internals
- skip visual inspection
- skip rerender validation

Always:
- preserve structure
- preserve visual rhythm
- preserve executive readability
- preserve render safety

---

# Final Objective

The final presentation should appear as if:

- originally designed for the new content
- professionally authored
- visually intentional
- internally consistent

The editing process itself must become invisible.