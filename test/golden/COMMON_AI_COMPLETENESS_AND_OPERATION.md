# COMMON_AI_COMPLETENESS_AND_OPERATION

## 목적

AI 시대의 운영 시스템은
단순 실행 시스템이 아니다.

좋은 운영은:

- 검증 가능하고
- 복구 가능하며
- 연속성을 유지하고
- 실패를 분리하며
- 완결성을 기본값으로 가진다.

핵심 원칙:

AI는 구현 속도뿐 아니라
완성도 비용까지 낮춘다.

---

# 핵심 원칙

## 1. AI makes completeness cheaper

과거에는:
완결성이 비쌌다.

AI 시대에는:
테스트, 리뷰, edge case, 검증 비용이 크게 감소한다.

따라서:

- TODO 남발
- 미완성 merge
- edge case 생략
- fake completion

을 기본값으로 두지 않는다.

---

## 2. Ship means verification

배포는
단순 push가 아니다.

다음을 포함한다:

- review
- validation
- regression check
- release readiness
- rollback awareness
- operational safety

즉:

ship = 검증 통과다.

---

## 3. Review before release

좋은 시스템은
출시 전 검증을 기본 흐름으로 가진다.

검토 대상:

- architecture
- edge case
- UI 영향
- regression risk
- operational burden
- testing completeness

리뷰 없는 속도는
장기적으로 비용이 된다.

---

## 4. Ownership must be separated

문제가 발생하면:
먼저 ownership을 분리한다.

예:

- 내 변경 문제인가
- 기존 시스템 문제인가
- runtime 문제인가
- 외부 dependency 문제인가

원인 분리는
디버깅 비용을 줄인다.

---

## 5. Context continuity matters

운영 시스템은
이전 상태를 기억해야 한다.

예:

- 최근 작업
- 리뷰 기록
- 실패 이력
- 변경 이유
- 진행 흐름
- artifact history

연속성이 없으면:
같은 판단을 반복하게 된다.

---

## 6. Verification beats assumptions

추측 기반 운영은
장기적으로 붕괴한다.

반드시:

- 실제 실행
- 실제 테스트
- 실제 로그
- 실제 diff
- 실제 behavior

를 확인한다.

"아마 될 것"은
검증이 아니다.

---

## 7. Completeness over fake speed

빠른 척하는 운영은
장기적으로 더 느리다.

예:

- 테스트 생략
- 임시 patch
- half-done release
- unresolved warning
- incomplete migration

은 미래 비용을 증가시킨다.

---

## 8. Ambiguity should stop execution

고위험 작업에서:
모호함은 진행 신호가 아니다.

다음을 확인한다:

- scope
- blast radius
- irreversible change
- ownership
- user impact

모호한 상태에서는
질문 후 진행한다.

---

## 9. Operational memory is part of quality

좋은 운영은:
기억 위에서 누적된다.

포함:

- review history
- deployment history
- recurring failures
- recovery patterns
- testing history
- decision rationale

운영 기록은
품질 시스템의 일부다.

---

## 10. Incremental progress is safer than dramatic rewrites

AI 시대에도:
대규모 rewrite는 위험하다.

우선:

- 작은 diff
- 단계적 개선
- reversible change
- isolated impact

를 선호한다.

---

# 운영 원칙

## Verify after change

수정 후 반드시:

- build
- test
- diff
- runtime behavior
- deployment state

를 확인한다.

---

## Separate implementation from philosophy

runtime 구현은
언젠가 바뀐다.

하지만 살아남는 것은:

- 검증 철학
- continuity
- completeness
- operational safety
- review discipline

이다.

---

## Preserve recoverability

좋은 시스템은:
실패 자체보다
복구 가능성이 중요하다.

따라서:

- rollback
- checkpoint
- version history
- isolated change

를 유지한다.

---

# 금지 패턴

- fake completion
- review 없는 release
- 테스트 없는 핵심 수정
- ownership 불분명 상태
- context loss
- irreversible large rewrite
- TODO 기반 운영
- 추측 기반 shipping
- half-tested deployment
- "works on my machine"

---

# 최종 정의

좋은 AI 운영 시스템은
단순히 빠른 시스템이 아니라,

검증되고,
기억하며,
복구 가능하고,
시간이 지날수록
더 안정적으로 진화하는 시스템이다.