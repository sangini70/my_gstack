# PPTXGEN_WORKFLOW

## Mission

This document defines the production workflow for generating PowerPoint presentations using pptxgenjs and related automation systems.

The objective is:

- stable PPT generation
- deterministic slide construction
- reusable template systems
- production-grade export reliability

This is NOT casual slide scripting.

This is presentation engineering.

---

# Core Philosophy

A presentation generator is:

- a rendering engine
- a layout system
- a narrative system
- a production pipeline

The goal is:
predictable output.

Never rely on:
- manual correction
- random auto-layout
- unstable positioning
- trial-and-error rendering

---

# System Architecture

Recommended architecture:

presentation_data
→ layout engine
→ slide builder
→ visual validation
→ export
→ QA render
→ final package

Every stage must remain modular.

---

# Slide Generation Principle

Slides must be:
- deterministic
- composable
- reusable
- testable

Never build giant monolithic slide logic.

Instead:
- section builders
- component builders
- chart builders
- image builders
- typography builders

---

# Recommended Folder Structure

```txt
ppt/
├─ SKILL.md
├─ PPT_ENGINE_RULES.md
├─ TEMPLATE_EDITING_PIPELINE.md
├─ VISUAL_QA_PIPELINE.md
├─ PPTXGEN_WORKFLOW.md
├─ templates/
├─ layouts/
├─ assets/
├─ charts/
├─ render/
└─ exports/