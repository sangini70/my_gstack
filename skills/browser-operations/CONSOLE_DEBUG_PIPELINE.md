# VISUAL_VALIDATION_SYSTEM

## Purpose

Define the operational workflow for validating browser-rendered visual output.

This system governs:

- UI validation
- rendering inspection
- layout verification
- visual consistency
- interaction visibility
- responsive inspection
- screenshot review
- runtime visual correctness

The objective is production-grade visual integrity.

---

# Core Philosophy

A working application can still be visually broken.

Visual correctness must be verified independently.

Successful:
- build
- deploy
- API response
- console state

does NOT guarantee:
- readable UI
- usable layout
- stable rendering
- correct visual hierarchy

Visual validation is mandatory.

---

# Validation Lifecycle

Every visual validation workflow follows:

1. Runtime Stabilization
2. Screenshot Capture
3. Layout Inspection
4. Typography Inspection
5. Interaction Visibility Check
6. Responsive Validation
7. State Transition Validation
8. Visual Consistency Review
9. Production Verification

---

# Runtime Stabilization

Before validation:

Wait for:
- rendering completion
- async UI completion
- network stabilization
- hydration completion
- animation stabilization if relevant

Never validate unstable UI.

Mandatory:
```python id="e4m7vd"
page.wait_for_load_state("networkidle")
Screenshot Capture Rules

Always capture screenshots during validation.

Recommended:

full-page screenshot
viewport screenshot
interaction-state screenshot
modal-state screenshot

Screenshots are operational evidence.

Layout Validation

Inspect:

spacing
alignment
overflow
clipping
stacking issues
hidden content
broken grids
collapsed sections

A functioning UI may still fail visually.

Typography Validation

Inspect:

readability
hierarchy
font consistency
line wrapping
clipping
scaling
contrast

Common failures:

unreadable small text
overflowed labels
inconsistent headings
clipped paragraphs
Interaction Visibility Validation

Ensure:

buttons visible
clickable areas accessible
hover states visible
focus states visible
active states clear
loading indicators understandable

Invisible interactions are operational failures.

Responsive Validation

Inspect:

desktop layout
tablet layout if relevant
mobile layout if relevant
overflow on narrow screens
navigation collapse behavior

Responsive failures often appear only at runtime.

State Transition Validation

Validate:

modal opening
navigation transitions
loading states
success states
error states
tab changes
dynamic updates

Visual continuity matters.

Console-Aware Validation

Visual validation must inspect:

console warnings
hydration mismatches
rendering exceptions
failed resources

Visual defects often correlate with runtime issues.

Production Validation

Production is authoritative.

Always inspect:

deployed rendering
asset loading
CDN behavior
production-only layout issues
environment-specific rendering differences

Local screenshots are insufficient.

Visual Consistency Rules

Inspect:

consistent spacing
consistent typography
consistent colors
coherent component rhythm
visual hierarchy continuity

The interface should feel intentional.

Common Failure Types

Detect:

hidden buttons
layout collapse
overlapping layers
z-index issues
clipped modals
unreadable contrast
stretched components
broken charts
overflowed tables
unstable animations
Validation Evidence

Collect:

screenshots
console logs
viewport data
runtime observations
interaction states

Visual QA requires evidence.

Browser Truth Principle

Rendered UI is the operational truth.

Source code intent is irrelevant if:

the UI is unreadable
interactions are broken
rendering collapses
navigation fails visually
Never
trust code alone
validate only from DOM
ignore overflow
ignore responsive breakage
ignore visual inconsistency
skip production screenshots
Always
validate rendered runtime state
inspect screenshots
verify readability
confirm interaction visibility
inspect responsive behavior
check visual hierarchy
validate production deployment
Final Principle

If the user cannot visually operate the interface correctly,
the system is not operationally correct.