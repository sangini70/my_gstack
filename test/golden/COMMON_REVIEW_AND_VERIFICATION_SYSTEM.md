# COMMON_REVIEW_AND_VERIFICATION_SYSTEM

## 목적

좋은 운영 시스템은
단순 실행 시스템이 아니다.

핵심은:

- 검증
- 리뷰
- 위험 탐지
- regression 방지
- release 안정성
- recoverability

이다.

AI 시대에는:
코드를 빠르게 만드는 것보다
안전하게 검증하는 능력이 더 중요해진다.

---

# 핵심 원칙

## 1. Shipping is verification

배포는:
단순 push가 아니다.

좋은 shipping은:

- review
- testing
- validation
- regression detection
- release readiness
- rollback awareness

를 포함한다.

즉:

ship = verification passed

다.

---

## 2. Review before release

좋은 시스템은
출시 전에 문제를 찾는다.

검토 대상:

- architecture
- edge case
- operational risk
- UI 영향
- state consistency
- regression 가능성
- dependency 영향

리뷰 없는 속도는
미래 비용이 된다.

---

## 3. Verification beats assumptions

추측은 검증이 아니다.

반드시 확인한다:

- 실제 실행
- 실제 로그
- 실제 diff
- 실제 behavior
- 실제 deployment 상태

"아마 괜찮다"는
운영 기준이 아니다.

---

## 4. Ownership must be separated

문제가 발생하면
먼저 ownership을 분리한다.

예:

- 내 변경 문제인가
- 기존 시스템 문제인가
- runtime 문제인가
- external dependency 문제인가

원인 분리는
디버깅 속도를 높인다.

---

## 5. Regression awareness matters

좋은 수정은:
새로운 문제를 만들지 않는다.

따라서 확인한다:

- 기존 기능 영향
- state 변화
- UI side effect
- deployment 영향
- migration 위험
- rollback 가능성

이다.

---

## 6. Stale review is dangerous

오래된 review는
현재 상태를 보장하지 않는다.

다음을 고려한다:

- review 이후 commit 수
- architecture 변화
- dependency 변화
- deployment 환경 변화

리뷰는
현재 상태 기준이어야 한다.

---

## 7. Adversarial review improves quality

좋은 검증은
반박을 허용한다.

다음을 수행한다:

- failure simulation
- edge case 공격
- assumption challenge
- recovery path 검토
- blast radius 평가

반대 시각은
안정성을 높인다.

---

## 8. Completeness reduces operational debt

AI 시대에는:
완결성 비용이 감소했다.

따라서:

- half-tested release
- TODO 기반 shipping
- fake completion
- 임시 patch
- unchecked edge case

를 기본 운영으로 삼지 않는다.

---

## 9. Recoverability matters more than perfection

좋은 시스템은
실패하지 않는 시스템이 아니라,

실패 후:
빠르게 복구 가능한 시스템이다.

포함:

- rollback
- version history
- checkpoint
- isolated change
- reversible migration

---

## 10. Small verified changes beat large uncertain rewrites

대규모 rewrite는
위험을 증폭시킨다.

우선:

- incremental improvement
- reversible change
- isolated diff
- staged rollout

를 선호한다.

---

# 운영 원칙

## Validate before merge

merge 전 확인:

- build
- tests
- review
- deployment impact
- rollback 가능성

---

## Review the real user path

테스트는:
개발자 happy path만 보면 안 된다.

실제 사용 흐름 기준으로:

- failure path
- retry flow
- loading state
- error handling
- edge interaction

을 검토한다.

---

## Preserve operational history

좋은 운영은
기억 위에서 개선된다.

기록 대상:

- deployment issue
- recurring regression
- failed release
- recovery pattern
- review finding
- root cause

---

# 금지 패턴

- review 없는 release
- 테스트 없는 핵심 수정
- fake green build
- TODO 기반 shipping
- rollback 없는 migration
- regression 무시
- stale review 신뢰
- ownership 불명 상태
- 추측 기반 운영
- works-on-my-machine 판단

---

# 최종 정의

좋은 운영 시스템은
빠르게 배포하는 시스템이 아니라,

검증하고,
기억하고,
복구 가능하며,
시간이 지날수록
더 안정적으로 진화하는 시스템이다.