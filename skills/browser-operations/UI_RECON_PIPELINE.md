# UI_RECON_PIPELINE

## Purpose

Define the reconnaissance workflow for understanding browser-rendered UI systems before automation or debugging.

This pipeline governs:

- DOM inspection
- selector discovery
- runtime UI observation
- interaction mapping
- state discovery
- layout inspection
- navigation understanding
- runtime structure analysis

The objective is operational understanding before execution.

---

# Core Philosophy

Never automate blindly.

Modern web applications are:
- dynamic
- asynchronous
- stateful
- runtime-generated
- hydration-dependent

Static assumptions are unreliable.

Reconnaissance must precede interaction.

---

# Recon Lifecycle

Every UI reconnaissance workflow follows:

1. Environment Identification
2. Runtime Stabilization
3. Initial Visual Inspection
4. DOM Inspection
5. Selector Discovery
6. Interaction Mapping
7. State Analysis
8. Evidence Collection
9. Execution Planning

---

# Environment Identification

Before inspection:

Identify:
- local development
- staging
- production
- static HTML
- SPA
- SSR
- hybrid rendering

Different environments expose different runtime behavior.

---

# Runtime Stabilization

Always stabilize runtime before inspection.

Required:
- page load complete
- async rendering complete
- hydration complete
- network idle reached
- critical UI visible

Mandatory:
```python id="ev7m3p"
page.wait_for_load_state("networkidle")

Never inspect prematurely.

Initial Visual Inspection

Before DOM inspection:

Observe:

page layout
navigation structure
visible components
modal states
loading indicators
overlays
interaction affordances

Screenshots are recommended.

Screenshot Rules

Capture:

full-page screenshot
viewport screenshot
modal states if relevant
failure states when debugging

Screenshots provide:

visual evidence
layout understanding
interaction context
DOM Inspection Rules

After stabilization:

Inspect:

rendered DOM
runtime-generated nodes
visible components
hidden overlays
dynamic containers
interaction elements

Never trust source HTML alone.

Rendered DOM is authoritative.

Selector Discovery Rules

Preferred selector hierarchy:

role selectors
text selectors
semantic attributes
stable IDs
CSS selectors

Avoid:

brittle nested selectors
unstable classnames
framework-generated hashes
Interaction Mapping

Map:

buttons
links
forms
modals
dropdowns
tabs
navigation flows
runtime-triggered state changes

Understand interaction graph before execution.

Dynamic Rendering Analysis

Modern applications may:

hydrate late
mutate DOM after load
lazy-load components
virtualize lists
stream UI updates

Recon must identify:

delayed rendering
unstable selectors
dynamic containers
runtime timing issues
State Analysis

Inspect:

loading states
authenticated states
modal states
disabled controls
hidden sections
error states
navigation context

UI state determines interaction validity.

Console Reconnaissance

Inspect browser console during recon.

Check:

runtime errors
warnings
hydration failures
missing assets
API failures

Operational issues often appear before visual failure.

Layout Reconnaissance

Inspect:

spacing
responsive behavior
overflow
clipping
hidden UI
z-index issues
interaction blockers

Visual layout affects automation reliability.

Navigation Reconnaissance

Map:

route changes
SPA transitions
modal flows
async redirects
authentication redirects

Understand runtime navigation before scripting actions.

Recon Evidence Collection

Collect:

screenshots
selector notes
DOM observations
runtime behavior
console logs
interaction findings

Recon data improves reproducibility.

Execution Planning

Only after recon:

define selectors
define interaction order
define validation strategy
define failure handling
define runtime waits

Recon informs execution.

Failure Conditions

Recon fails if:

runtime not stabilized
selectors assumed blindly
overlays ignored
console errors ignored
dynamic rendering missed
interaction graph misunderstood

Blind automation creates unstable systems.

Browser Cognition Principle

Reconnaissance is browser cognition.

The objective is:
understanding runtime reality.

Not merely locating buttons.

Never
inspect before stabilization
trust static DOM alone
assume selectors remain stable
ignore overlays
skip screenshots
automate before understanding runtime state
Always
stabilize runtime first
inspect rendered UI
discover selectors intentionally
map interactions
inspect console state
collect visual evidence
understand navigation flow
Final Principle

Reconnaissance transforms browser automation
from guessing into operational understanding.