# EVALUATION_SCHEMA_SYSTEM

## Purpose

Define the operational data architecture for skill evaluation systems.

This system governs:

- evaluations
- grading
- benchmarking
- comparison
- iteration tracking
- runtime metrics
- execution history
- improvement loops

The objective is not storing JSON.

The objective is preserving operational truth.

---

# Core Philosophy

Evaluation data is operational memory.

Without structured evaluation history:

- improvements become random
- regressions become invisible
- benchmarking becomes unreliable
- optimization becomes hallucinated

Schemas exist to preserve:
- comparability
- reproducibility
- traceability
- iteration history

---

# Evaluation Lifecycle

The operational lifecycle:

eval
→ execution
→ grading
→ comparison
→ analysis
→ benchmark
→ iteration
→ current_best

Every stage produces structured evidence.

---

# Schema Categories

## Eval Schema

Defines:
- prompts
- expectations
- files
- expected outcomes

Purpose:
deterministic evaluation input.

---

## Grading Schema

Defines:
- expectation verification
- evidence
- pass/fail state
- runtime metrics
- claim verification

Purpose:
truth validation.

---

## Comparison Schema

Defines:
- winner
- rubric
- strengths
- weaknesses
- output quality

Purpose:
blind quality comparison.

---

## Analysis Schema

Defines:
- winner strengths
- loser weaknesses
- instruction following
- improvement suggestions
- execution patterns

Purpose:
post-hoc reasoning.

---

## Benchmark Schema

Defines:
- multi-run statistics
- variance
- pass rates
- runtime costs
- token costs
- benchmark notes

Purpose:
system-level evaluation.

---

## History Schema

Defines:
- version progression
- current best
- parent lineage
- improvement trajectory

Purpose:
persistent iteration memory.

---

# Operational Principles

Schemas must preserve:

- reproducibility
- comparability
- traceability
- validation integrity
- runtime observability

---

# Evaluation Design Rules

Good evaluations:
- discriminate quality
- detect hallucination
- verify correctness
- detect operational failure
- measure meaningful outcomes

Bad evaluations:
- check filenames only
- reward superficial completion
- cannot fail meaningfully
- verify formatting only

---

# Pass Rate Philosophy

High pass rate does NOT always mean:
- quality
- correctness
- robustness

Possible causes:
- weak assertions
- shallow checks
- overfitted workflows

Always inspect:
- assertion quality
- variance
- failure modes

---

# Benchmark Interpretation Rules

Benchmark systems must inspect:

- mean
- variance
- outliers
- runtime cost
- token cost
- stability

High variance may indicate:
- flaky workflow
- unstable prompting
- hidden dependency
- non-deterministic execution

---

# Comparison Rules

Blind comparison is preferred.

Comparator should not know:
- skill identity
- implementation author
- preferred workflow

Only outputs matter.

---

# Grading Rules

Verification requires:
- evidence
- direct inspection
- runtime validation
- operational truth

Transcript claims alone are insufficient.

---

# Metrics Rules

Track:

- tool usage
- token usage
- execution time
- retries
- errors
- output size
- recovery attempts

Operational systems without metrics become untraceable.

---

# History Rules

Every iteration must preserve:

- parent lineage
- pass rates
- benchmark state
- comparison outcome
- operational notes

Never overwrite historical context blindly.

---

# Improvement Loop

Improvement process:

1. run evaluation
2. inspect failures
3. compare outputs
4. analyze patterns
5. modify workflow
6. rerun benchmark
7. update current_best

This creates:
persistent operational refinement.

---

# Runtime Observability

Evaluation systems must reveal:

- hidden instability
- silent failures
- hallucination patterns
- runtime inefficiency
- weak assertions

The goal is visibility.

---

# Production Philosophy

A production evaluation system must answer:

- did it actually work?
- how reliably?
- under what conditions?
- compared to what?
- at what runtime cost?
- with what failure modes?

---

# Final Principle

Evaluation systems are not score systems.

They are operational truth systems.