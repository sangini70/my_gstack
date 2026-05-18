# PPT_ENGINE_RULES

## Mission

This document defines the invariant operational rules for all presentation systems.

The purpose is to maintain:
- production safety
- visual consistency
- rendering stability
- executive-grade output quality

This file governs ALL slide generation workflows.

---

# Core Invariants

The presentation system must preserve:

- hierarchy
- spacing consistency
- contrast discipline
- rendering safety
- visual narrative flow
- template integrity

At no point may the system prioritize speed over render stability.

---

# Presentation Philosophy

Slides are NOT documents.

Slides are:
- visual cognition systems
- compressed communication layers
- executive narrative artifacts

Every slide must communicate:
- what matters
- why it matters
- where attention should go

within seconds.

---

# Layout Invariants

Every slide must maintain:

- clear focal point
- consistent margins
- predictable spacing rhythm
- balanced visual weight
- readable typography hierarchy

Minimum margin:
- 0.5 inch outer margin

Minimum gap between major blocks:
- 0.3 inch

Avoid overcrowding.

Whitespace is structural.

---

# Typography Rules

## Hierarchy

Required hierarchy:

| Element | Priority |
|---|---|
| Slide Title | Highest |
| Section Header | High |
| Body Text | Medium |
| Caption/Footer | Low |

---

## Size System

Recommended ranges:

| Element | Size |
|---|---|
| Title | 36-44pt |
| Header | 20-24pt |
| Body | 14-16pt |
| Caption | 10-12pt |

---

## Typography Constraints

Never:
- mix random fonts
- use weak contrast
- center-align body paragraphs
- overuse italics
- create dense paragraphs

Always:
- preserve readability
- maintain line balance
- maintain visual breathing room

---

# Color System Rules

## Palette Structure

Every deck requires:

- dominant color
- support color
- accent color

Do not distribute color weight equally.

Recommended:
- dominant: 60-70%
- support: 20-30%
- accent: 5-10%

---

## Contrast Rules

Text must always maintain strong contrast.

Avoid:
- gray on gray
- pastel on cream
- dark on dark
- low-opacity body text

---

# Visual Structure Rules

Every slide requires at least one visual anchor:

- image
- chart
- icon
- statistic
- shape composition
- process flow
- comparison structure

Avoid text-only slides.

---

# Layout Variation Rules

Do not repeat identical layouts across the entire deck.

Required variation:
- multi-column slides
- visual callouts
- comparison slides
- stat slides
- image-focused slides
- process/timeline slides

---

# Rendering Rules

All decks must support:

- deterministic rendering
- rerender safety
- export safety
- image conversion safety

Never assume first render is correct.

---

# Template Integrity Rules

When editing existing presentations:

Preserve:
- grid systems
- alignment systems
- visual rhythm
- typography hierarchy
- spacing architecture

Never:
- randomly resize template systems
- break visual consistency
- leave placeholder artifacts

---

# Object Safety Rules

Never:
- reuse mutated rendering objects
- mix incompatible shapes
- use unstable transparency combinations
- manually duplicate slide XML

Always:
- generate fresh rendering objects
- preserve rendering isolation
- validate exported slides

---

# Data Visualization Rules

Charts must:
- match deck palette
- preserve readability
- avoid clutter
- avoid excessive legends
- emphasize important metrics

Avoid:
- default chart styling
- excessive gridlines
- weak label contrast

---

# Presentation Narrative Rules

Every deck requires narrative progression:

1. context
2. problem
3. analysis
4. insight
5. recommendation
6. conclusion

Slides must feel connected.

Avoid disconnected information dumping.

---

# Executive Quality Rules

Executive-grade presentations require:

- low cognitive friction
- fast comprehension
- strong hierarchy
- visual confidence
- restrained complexity

Do not optimize for decoration.

Optimize for communication power.

---

# Production QA Requirement

Before completion:

Required:
- render inspection
- overflow inspection
- alignment inspection
- contrast inspection
- placeholder inspection

All decks must pass:
render → inspect → fix → rerender cycle

No exceptions.