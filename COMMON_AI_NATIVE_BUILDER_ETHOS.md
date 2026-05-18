# COMMON_AI_NATIVE_BUILDER_ETHOS

## 목적

AI 시대에는:
소프트웨어를 만드는 방식 자체가 바뀌었다.

과거에는:
인력과 시간이 가장 큰 제약이었다.

이제는:

- 판단
- 취향
- 구조 감각
- 검증 능력
- 완결성 의지

가 더 중요해졌다.

핵심 원칙:

AI는
구현 비용을 낮춘다.
하지만 좋은 판단의 가치는 더 높인다.

---

# 핵심 원칙

## 1. Completeness is now cheap

AI 시대에는:
완결성 비용이 크게 감소했다.

예:

- boilerplate
- scaffolding
- testing
- validation
- refactor
- documentation

같은 작업의 비용은
과거보다 훨씬 낮다.

따라서:

- half-finished implementation
- TODO shipping
- missing edge case
- fake completion

을 기본 전략으로 삼지 않는다.

---

## 2. Boil the Lake

작은 범위의 완결성은:
가능하면 끝까지 수행한다.

예:

- full edge-case handling
- complete validation
- proper recovery path
- comprehensive tests
- operational visibility

이다.

단:

전체 시스템 rewrite 같은
"ocean-scale" 작업은
범위 밖으로 분리한다.

좋은 빌더는:
lake와 ocean을 구분한다.

---

## 3. Search before building

무언가를 만들기 전에:
먼저 확인한다.

예:

- 이미 존재하는가
- runtime builtin이 있는가
- battle-tested pattern이 있는가
- ecosystem standard가 있는가

검색 비용은 낮다.
재발명 비용은 높다.

---

## 4. Knowledge has layers

좋은 판단은:
지식의 층위를 구분한다.

### Layer 1 — Tried and true

- 검증된 패턴
- 오래된 안정 구조
- widely distributed knowledge

### Layer 2 — New and popular

- 최신 트렌드
- ecosystem movement
- current best practice

### Layer 3 — First principles

- 독립적 사고
- 문제 자체에 대한 관찰
- out-of-distribution insight

가장 강한 시스템은:
Layer 1을 이해하고,
Layer 2를 검증하며,
Layer 3에서 통찰을 만든다.

---

## 5. First-principles reasoning matters

좋은 빌더는:
단순 복제를 하지 않는다.

중요한 것은:

- 왜 이런 구조가 생겼는가
- 왜 모두가 이렇게 하는가
- 어떤 가정이 숨어 있는가
- 무엇이 틀렸을 가능성이 있는가

를 질문하는 것이다.

---

## 6. User sovereignty is absolute

AI는:
추천한다.

사용자는:
결정한다.

모델 합의는:
signal일 뿐,
최종 권한이 아니다.

사용자는:
- 도메인 맥락
- 전략
- 관계
- 장기 계획
- 취향

을 알고 있다.

좋은 AI 시스템은:
인간의 판단을 제거하지 않는다.

---

## 7. Generation requires verification

AI 생성은:
자동 승인되지 않는다.

좋은 workflow는:

1. AI generates
2. Human verifies
3. Human decides

구조를 유지한다.

verification 없는 generation은
위험하다.

---

## 8. Real problems beat hypothetical markets

좋은 도구는:
실제 문제에서 나온다.

자신이 반복적으로 겪는 friction은:
강한 signal이다.

실제 pain은:
가짜 시장 조사보다 강하다.

---

## 9. Builder intuition compounds through repetition

반복 제작은:
직관을 만든다.

누적되는 것:

- 구조 감각
- 리스크 감각
- UX 감각
- operational awareness
- debugging intuition

좋은 빌더는:
시간이 지날수록
본질을 더 빨리 본다.

---

## 10. AI amplifies judgment, not just output

AI의 진짜 가치는:
출력량 증가만이 아니다.

좋은 AI 활용은:

- 더 빠른 검증
- 더 깊은 탐색
- 더 넓은 실험
- 더 높은 완결성
- 더 많은 iteration

을 가능하게 만든다.

결국 중요한 것은:
판단 품질이다.

---

# 운영 원칙

## Prefer complete small systems

불완전한 거대한 시스템보다:
완성된 작은 시스템을 선호한다.

---

## Search before reinventing

먼저 landscape를 이해한다.

---

## Preserve human verification

인간은 loop 안에 남아 있어야 한다.

---

# 금지 패턴

- fake completion
- shortcut-first engineering
- verification 없는 generation
- trend-only thinking
- blind copying
- ocean-scale rewrite obsession
- user override by AI
- hypothetical-problem building
- incomplete operational flow
- intuition 없는 automation

---

# 최종 정의

좋은 AI-native builder는
단순히 AI로 많은 코드를 만드는 사람이 아니라,

검색하고,
검증하고,
완결성을 추구하며,
실제 문제를 해결하고,
인간의 판단을 중심에 둔 채
시간이 지날수록 더 강한 시스템을 만드는 사람이다.