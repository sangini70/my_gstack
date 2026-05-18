# PLAYWRIGHT_EXECUTION_RULES

## Purpose

Define operational execution rules for browser automation using Playwright.

This system governs:

- browser automation
- runtime interaction
- selector usage
- synchronization
- navigation
- execution stability
- automation reproducibility
- operational validation

The objective is reliable browser execution.

---

# Core Philosophy

Playwright is not merely a testing tool.

It is:

- browser execution infrastructure
- runtime interaction engine
- operational automation layer
- deployment validation mechanism

Automation must reflect real runtime behavior.

---

# Execution Lifecycle

Every Playwright workflow follows:

1. Environment Preparation
2. Browser Launch
3. Runtime Stabilization
4. Reconnaissance
5. Interaction Execution
6. Validation
7. Evidence Collection
8. Cleanup

---

# Browser Launch Rules

Always:

- use Chromium unless specific reason exists
- launch headless by default
- isolate sessions when possible
- use fresh contexts for reproducibility

Avoid:
- stale session reuse
- uncontrolled persistent state
- unnecessary browser variance

---

# Runtime Stabilization Rules

Before any interaction:

Wait for:
- page load
- JS execution
- network stabilization
- critical rendering completion

Required:
```python id="rb6c2k"
page.wait_for_load_state("networkidle")

Never interact immediately after navigation.

Navigation Rules

After every major navigation:

restabilize runtime
inspect rendered state
verify expected UI exists

Modern webapps often:

hydrate late
render asynchronously
mutate DOM after load
Selector Philosophy

Selectors must be:

stable
readable
intentional
resilient

Preferred order:

role selectors
text selectors
semantic attributes
stable IDs
CSS selectors

Avoid brittle selectors.

Avoid Fragile Selectors

Avoid:

nth-child chains
deep nested CSS paths
auto-generated classnames
unstable framework hashes

Fragile selectors create unstable automation.

Reconnaissance Requirement

Before complex interaction:

Inspect:

rendered DOM
visible UI
interactive elements
modal states
navigation structure

Recon precedes execution.

Interaction Rules

Every interaction must be:

observable
validated
deterministic

After actions:

confirm expected UI state
verify runtime effect
inspect visual outcome if relevant
Wait Strategy Rules

Prefer:

event-driven waits
selector waits
networkidle
state-based synchronization

Avoid:

time.sleep()

except for rare debugging situations.

Screenshot Rules

Capture screenshots when:

debugging
validating layouts
confirming state transitions
reporting failures
inspecting runtime state

Screenshots are runtime evidence.

Console Inspection Rules

Always inspect:

browser console
warnings
runtime exceptions
hydration errors
failed requests

A visually working UI may still be operationally broken.

Dynamic UI Rules

Modern apps contain:

async rendering
lazy loading
transitions
streaming updates
virtualized lists

Automation must:

account for delayed rendering
validate final state
avoid premature actions
Modal and Overlay Rules

Before interaction:

detect overlays
detect modals
detect loading states
ensure target is interactable

Invisible blockers cause unstable automation.

Form Interaction Rules

When filling forms:

verify fields exist
verify visibility
clear stale values if needed
confirm submission result

Do not assume submission succeeded.

Validation Rules

Every major workflow requires validation.

Validate:

navigation success
expected text
expected UI
state changes
success indicators
backend-connected updates if relevant
Production Verification Rules

Production environments are authoritative.

Always verify:

deployed rendering
asset loading
API connectivity
runtime behavior
authentication state
deployment differences

Local success is insufficient.

Failure Handling Rules

When execution fails:

Capture:

screenshot
console logs
DOM snapshot
interaction step
visible runtime state

Operational debugging requires evidence.

Cleanup Rules

Always:

close browser
release contexts
terminate temporary sessions
avoid zombie browser processes

Operational hygiene matters.

Reproducibility Rules

Automation should produce:

consistent behavior
repeatable execution
deterministic outcomes

Avoid:

hidden dependencies
uncontrolled timing
random selectors
environment drift
Browser Harness Philosophy

Playwright workflows are:

runtime operations
browser harness systems
production validation layers
operational execution pipelines

Not merely scripted clicking.

Never
interact before stabilization
trust static HTML alone
ignore console errors
rely on fragile selectors
validate only visually
skip runtime verification
Always
stabilize runtime
inspect rendered DOM
validate interaction results
verify production behavior
collect runtime evidence
preserve reproducibility
Final Principle

Browser automation must verify operational reality,
not simulated assumptions.