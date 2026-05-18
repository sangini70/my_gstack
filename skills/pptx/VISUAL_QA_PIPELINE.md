# VISUAL_QA_PIPELINE

## Mission

This document governs presentation visual quality assurance workflows.

The objective is:

- detect visual defects
- validate render integrity
- ensure production-grade presentation quality
- prevent silent slide corruption

This is NOT simple proofreading.

This is visual system validation.

---

# Core Philosophy

A presentation can be:

- XML-valid
- structurally valid
- exportable

and STILL visually broken.

Therefore:

visual inspection is mandatory.

Never trust:
- raw XML
- successful exports
- successful repackaging
- absence of runtime errors

---

# Required QA Workflow

The mandatory pipeline:

1. render slides
2. inspect thumbnails
3. inspect full-resolution images
4. inspect typography
5. inspect layout alignment
6. inspect charts
7. inspect images
8. inspect overflow
9. inspect slide consistency
10. rerender after fixes

---

# Render Requirements

Every slide must be rendered to images before approval.

Required outputs:
- PNG
- JPG
- slide thumbnails

Never QA directly from XML.

---

# Multi-Scale Inspection

Inspection must occur at multiple scales.

## Thumbnail Inspection

Purpose:
- detect layout rhythm problems
- detect visual inconsistency
- detect color imbalance
- detect slide duplication patterns

Thumbnail review catches:
- pacing issues
- narrative repetition
- composition imbalance

---

## Full Resolution Inspection

Purpose:
- inspect typography
- inspect spacing
- inspect readability
- inspect image quality

---

# Typography QA

Inspect:
- font consistency
- hierarchy consistency
- title sizing
- paragraph spacing
- line wrapping
- text clipping

Common failures:
- overflow
- compressed spacing
- inconsistent title scale
- broken bullet indentation

Never assume auto-fit is acceptable.

---

# Overflow Detection

Critical QA category.

Inspect:
- text outside boundaries
- clipped words
- cropped paragraphs
- hidden bullets
- hidden chart labels

Overflow is a production failure.

---

# Alignment QA

Inspect:
- horizontal alignment
- vertical rhythm
- object distribution
- spacing consistency

Common failures:
- drifted icons
- misaligned charts
- uneven margins
- inconsistent card spacing

---

# Image QA

Inspect:
- crop quality
- resolution
- aspect ratio
- composition balance

Reject:
- stretched images
- blurry images
- pixelated visuals
- inconsistent framing

---

# Chart QA

Inspect:
- label readability
- legend clarity
- axis visibility
- visual clutter

Reject:
- unreadable legends
- compressed charts
- tiny labels
- overlapping elements

---

# Color QA

Inspect:
- contrast
- palette consistency
- dark/light balance
- readability

Reject:
- low contrast text
- inaccessible color combinations
- accidental palette drift

---

# Slide Consistency QA

Inspect:
- title placement
- section rhythm
- spacing systems
- visual hierarchy

The deck must feel unified.

Avoid:
- random slide styles
- inconsistent pacing
- broken visual identity

---

# Narrative Rhythm QA

Inspect the deck as a sequence.

Questions:
- does pacing feel intentional?
- are dense slides clustered?
- is there visual breathing room?
- are transitions coherent?

Presentation quality is not slide-only.

Sequence matters.

---

# Placeholder QA

All placeholders must be removed.

Reject:
- lorem ipsum
- sample charts
- dummy labels
- empty image frames
- unused icons

---

# Asset Integrity QA

Inspect:
- missing assets
- broken links
- corrupted media
- missing fonts

Never assume asset integrity after repackaging.

---

# Export QA

Required export checks:
- pptx openability
- PDF export integrity
- image export integrity

Test:
- PowerPoint
- alternative viewers if possible

---

# Regression QA

After fixes:
- rerender entire deck
- reinspect affected slides
- verify new defects were not introduced

Every repair can create new defects.

---

# Human Perception Rule

Visual QA must simulate executive viewing behavior.

Questions:
- can this be understood quickly?
- does it feel premium?
- does it feel coherent?
- does anything feel broken instantly?

If something "feels off,"
investigate it.

---

# QA Severity Levels

## Critical

Must fix:
- broken layout
- unreadable text
- overflow
- missing assets
- corrupted slides

---

## Major

Should fix:
- spacing imbalance
- inconsistent typography
- chart clutter
- alignment drift

---

## Minor

Optional:
- tiny spacing inconsistencies
- minor aesthetic improvements

---

# Final Approval Criteria

Presentation is approved only when:

- visually coherent
- structurally stable
- readable
- export-safe
- sequence-balanced
- professionally polished

---

# Final Principle

Rendering is NOT the finish line.

Inspection is the finish line.