# BROWSER_RUNTIME_SYSTEM

## Purpose

Define how browser environments are treated as operational runtime systems.

This document governs:

- runtime interaction
- environment stabilization
- browser cognition
- rendering verification
- operational execution
- deployment observation

The browser is treated as a production runtime layer.

---

# Core Philosophy

The browser is the visible truth of the system.

Source code is intent.

Rendered runtime is reality.

Therefore:

- operational verification happens in-browser
- runtime observation is mandatory
- visual state matters
- interaction behavior matters
- deployment behavior matters

Never assume correctness from source inspection alone.

---

# Runtime Model

Every browser operation follows:

1. Environment Detection
2. Runtime Stabilization
3. Reconnaissance
4. Interaction Execution
5. Runtime Observation
6. Validation
7. Evidence Collection

---

# Environment Detection

Before execution:

Identify:

- local development
- staging
- production
- preview deployment
- static artifact
- dynamic webapp

Different environments behave differently.

Never assume parity.

---

# Runtime Stabilization

Always stabilize runtime before interaction.

Required checks:

- page loaded
- JS execution completed
- async rendering completed
- network idle reached
- critical UI rendered

Never interact during unstable rendering.

---

# Stabilization Rules

Always wait for:

- networkidle
- critical selectors
- visible UI state
- animation completion if relevant

Avoid:

- blind fixed sleeps
- premature interactions
- DOM inspection before rendering completes

---

# Reconnaissance Layer

Before action:

Inspect:

- rendered DOM
- visible elements
- interaction affordances
- layout state
- runtime-generated selectors
- modal state
- navigation structure

Reconnaissance prevents unstable automation.

---

# Runtime Observation

Observe:

- rendering changes
- loading transitions
- navigation behavior
- UI mutations
- interaction feedback
- async updates
- error states

Operational behavior matters more than static structure.

---

# Browser Cognition

The browser provides:

- visual truth
- runtime evidence
- interaction state
- deployment reality
- operational feedback

Use the browser to understand the system.

Do not reduce it to selector clicking.

---

# Interaction Principles

Interactions must be:

- deterministic
- observable
- reproducible
- validated

Every interaction should produce verifiable state change.

---

# Dynamic Rendering Rules

Modern applications frequently use:

- hydration
- client-side rendering
- async loading
- streaming UI
- runtime mutation

Therefore:

- DOM state may change after initial load
- selectors may appear late
- rendering may be phased

Always inspect final rendered state.

---

# Production Runtime Principle

Production is the authoritative environment.

Local success does not guarantee production correctness.

Always verify:

- deployment rendering
- asset loading
- runtime API behavior
- authentication flow
- console state
- responsive behavior if relevant

---

# Evidence Collection

When debugging:

Capture:

- screenshots
- console logs
- rendered HTML
- network behavior
- interaction sequence
- error traces

Operational debugging requires evidence.

---

# Runtime Failure Conditions

Runtime failure includes:

- broken rendering
- hidden UI
- console exceptions
- infinite loading
- hydration mismatch
- interaction dead ends
- layout collapse
- state inconsistency

A successful page load alone is not success.

---

# Browser Harness Concept

Browser automation is:

- operational infrastructure
- verification harness
- runtime cognition layer
- production inspection system

Not merely testing utility.

---

# Operational Scope

This runtime system supports:

- dashboards
- admin systems
- AI interfaces
- workflow tools
- signal engines
- automation systems
- landing pages
- reporting UIs
- deployment verification

---

# Never

- trust static code without runtime validation
- inspect DOM before stabilization
- ignore console warnings
- skip production verification
- assume rendering stability
- rely only on screenshots without interaction validation

---

# Always

- verify rendered runtime state
- inspect operational behavior
- validate interaction outcomes
- observe async transitions
- confirm production correctness
- stabilize runtime before execution

---

# Final Principle

The browser is the operational surface of the system.

If runtime behavior is not verified there,
the system is not verified.