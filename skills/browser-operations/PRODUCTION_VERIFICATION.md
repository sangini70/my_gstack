# PRODUCTION_VERIFICATION## PurposeDefine the operational verification workflow for production deployments.This system governs:- deployment validation- production runtime verification- environment consistency- browser-side production inspection- operational correctness- deployment QA- runtime monitoring- production stability checksThe objective is operational confidence in live environments.---# Core PhilosophyProduction is the authoritative environment.Local success does NOT guarantee:- deployment correctness- runtime correctness- rendering correctness- API correctness- authentication correctness- asset correctnessThe system is only verified when production behaves correctly.---# Production Verification LifecycleEvery production verification workflow follows:1. Deployment Identification2. Environment Stabilization3. Runtime Verification4. Visual Validation5. Interaction Validation6. Console Inspection7. API Verification8. Cross-State Validation9. Failure Inspection10. Evidence Collection---# Deployment IdentificationAlways identify:- production URL- preview deployment- staging environment- branch deployment- local development environmentNever confuse:- local runtime- production runtimeProduction is authoritative.---# Environment StabilizationBefore verification:Wait for:- deployment readiness- network stabilization- JS hydration- runtime rendering completion- async UI completionMandatory:```python id="y8v3pc"page.wait_for_load_state("networkidle")
Never validate unstable deployments.

Runtime Verification
Inspect:


actual rendering


route loading


runtime state


async behavior


navigation behavior


production assets


runtime configuration


Production behavior may differ from local behavior.

Visual Validation
Verify:


layout integrity


responsive behavior


visible interactions


rendering consistency


typography


spacing


overflow


visual hierarchy


A deployed app can function while remaining visually broken.

Interaction Validation
Verify:


buttons work


navigation works


modals function


forms submit correctly


runtime updates appear


user flows complete successfully


Interaction verification is mandatory.

Console Inspection
Always inspect browser console.
Check:


runtime errors


hydration mismatch


failed requests


missing assets


API failures


warning floods


Console cleanliness matters.

API Verification
Inspect:


request success


response integrity


authentication state


production API routing


environment variables


deployment connectivity


Production APIs may behave differently from local APIs.

Asset Verification
Verify:


CSS loaded


JS bundles loaded


fonts loaded


images loaded


icons loaded


CDN behavior correct


Missing assets are production failures.

Authentication Verification
Verify:


login flow


session persistence


protected routes


logout behavior


UID separation


production auth redirects


Authentication often breaks only in production.

Cross-State Validation
Inspect:


fresh session behavior


logged-in state


logged-out state


error states


loading states


empty states


edge-case navigation


Operational correctness includes state transitions.

Production-Only Failure Types
Detect:


hydration mismatch


stale cache


CDN propagation issues


environment variable mismatch


serverless runtime failure


asset version mismatch


production-only API errors


routing failures


These may never appear locally.

Evidence Collection
Capture:


screenshots


console logs


network failures


runtime observations


interaction outcomes


deployment URLs


viewport states


Operational verification requires evidence.

Vercel Verification Rules
For Vercel deployments:
Always inspect:


deployed production URL


latest deployment behavior


cache refresh state


runtime API execution


serverless response behavior


Do not rely solely on:
npm run dev
Production runtime is authoritative.

Stability Verification
Verify:


repeated navigation consistency


refresh stability


persistence behavior


interaction repeatability


runtime consistency over time


A single successful interaction is insufficient.

Operational Failure Principle
Production verification fails if:


runtime errors exist


interactions fail


rendering unstable


deployment inconsistent


auth broken


console polluted


UI visually unusable


API partially failing


Operational truth matters more than partial success.

Never


trust local-only validation


skip production verification


ignore console warnings


validate only screenshots


assume deployment parity


ignore runtime edge cases



Always


verify production directly


inspect runtime behavior


validate interactions


inspect console state


verify assets and APIs


collect operational evidence


confirm deployment stability



Final Principle
A deployment is not verified because it builds.
A deployment is verified only when the live runtime behaves correctly.
