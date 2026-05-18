# COMMON_SOURCE_OF_TRUTH_AND_GENERATED_SYSTEMS

## 목적

좋은 운영 시스템은
지식이 여러 곳에서 따로 관리되지 않는다.

문서,
설정,
구조,
상태,
설명이 서로 분리되면
시간이 지날수록 drift가 발생한다.

핵심 원칙:

하나의 truth에서
여러 operational surface가 생성되어야 한다.

---

# 핵심 원칙

## 1. Source of truth reduces drift

같은 정보를:
여러 곳에서 수동 관리하면
불일치가 발생한다.

포함:

- outdated docs
- stale config
- incorrect examples
- broken workflow instructions
- inconsistent references

좋은 시스템은:
truth를 중앙화한다.

---

## 2. Generated systems preserve consistency

생성 가능한 것은:
가능하면 생성한다.

예:

- generated docs
- generated references
- generated config surface
- synchronized metadata
- derived operational artifacts

자동 생성은
운영 일관성을 높인다.

---

## 3. Documentation should derive from reality

문서는:
희망 사항이 아니라
실제 상태를 반영해야 한다.

좋은 문서는:

- source-aware
- implementation-aware
- operationally current
- continuously refreshed

해야 한다.

---

## 4. Drift compounds operational debt

작은 불일치는
시간이 지나며 커진다.

예:

- old command examples
- deprecated config key
- stale architecture diagram
- invalid workflow step

drift는
신뢰를 감소시킨다.

---

## 5. Generated knowledge improves scalability

시스템이 커질수록:
수동 업데이트 비용은 증가한다.

좋은 시스템은:

- reusable generation
- centralized structure
- synchronized output
- template-driven consistency

를 사용한다.

---

## 6. Explicit structure beats scattered knowledge

좋은 운영은:
지식 구조가 명확하다.

포함:

- canonical source
- derived surfaces
- synchronized references
- explicit ownership
- observable update flow

이다.

---

## 7. Automation should preserve human readability

자동 생성은:
사람 이해를 희생하면 안 된다.

좋은 generated system은:

- readable
- inspectable
- editable
- reviewable

해야 한다.

---

## 8. Operational artifacts should remain synchronized

다음은:
서로 연결되어야 한다.

- docs
- changelog
- workflow
- config
- command surface
- architecture reference

분리된 상태는
운영 혼란을 만든다.

---

## 9. Consistency improves trust

사용자는:
일관된 시스템을 신뢰한다.

예:

- docs와 실제 behavior 일치
- workflow와 implementation 일치
- command와 examples 일치

신뢰는:
정합성에서 나온다.

---

## 10. Generated systems amplify long-term maintainability

좋은 시스템은:
시간이 지나도 유지 가능해야 한다.

자동 동기화와
source-derived structure는:

- maintenance 비용 감소
- onboarding 단순화
- regression 감소
- operational clarity 증가

를 만든다.

---

# 운영 원칙

## Prefer derivation over duplication

복제보다:
생성 가능한 구조를 우선한다.

---

## Keep canonical ownership explicit

무엇이 truth인지
명확히 정의한다.

---

## Detect drift early

오래된 정보는:
빠르게 탐지하고 수정한다.

---

# 금지 패턴

- duplicated truth
- stale documentation
- manually synchronized config
- hidden source ownership
- outdated workflow guide
- disconnected architecture
- drift accumulation
- inconsistent examples
- forked operational logic
- unsynchronized artifacts

---

# 최종 정의

좋은 운영 시스템은
단순히 자동화된 시스템이 아니라,

하나의 truth를 중심으로
지식과 구조와 운영 surface가
일관되게 연결되고,
시간이 지나도
정합성을 유지하는 시스템이다.