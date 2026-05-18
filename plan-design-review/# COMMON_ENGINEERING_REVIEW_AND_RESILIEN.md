# COMMON_ENGINEERING_REVIEW_AND_RESILIENCE

## 목적

좋은 시스템은
단순히 "작동하는 시스템"이 아니다.

- 실패를 견디고
- 수정 가능하며
- 점진적으로 개선되고
- 장기 운영 가능한 구조

를 유지하는 시스템이다.

핵심 원칙:

빠른 구현보다
안정적인 진화 가능성을 우선한다.

---

# 핵심 원칙

## 1. Boring by default

검증된 구조를 기본값으로 사용한다.

원칙:

- 익숙한 기술 우선
- 검증된 패턴 우선
- 운영 경험 있는 구조 우선
- 예측 가능한 동작 우선

새로운 기술은
명확한 이점이 있을 때만 사용한다.

---

## 2. Incremental over revolutionary

한 번에 전부 바꾸지 않는다.

다음을 우선한다:

- 작은 변경
- 단계적 개선
- 점진적 마이그레이션
- rollback 가능한 구조

대규모 rewrite는
높은 리스크를 가진다.

---

## 3. Systems over heroes

시스템은
최고 컨디션의 개발자가 아니라,

피곤한 상태의 평범한 사람도
안전하게 운영 가능해야 한다.

즉:

- 명확한 구조
- predictable flow
- 복구 가능한 운영
- 문서화된 절차
- 단순한 디버깅

을 우선한다.

---

## 4. Reversibility first

틀릴 가능성을 전제로 설계한다.

따라서:

- feature flag
- rollback 가능 구조
- 단계적 배포
- 작은 diff
- safe migration

을 선호한다.

좋은 구조는
실패 비용이 낮다.

---

## 5. Blast radius awareness

모든 변경은
영향 범위를 가진다.

반드시 질문한다:

- 무엇이 깨질 수 있는가
- 얼마나 많은 사용자가 영향받는가
- 복구는 얼마나 어려운가
- 데이터 손상 가능성은 없는가

작은 수정도
시스템 전체 관점에서 본다.

---

## 6. Edge cases are real cases

edge case는 예외가 아니다.

실제 운영에서는:

- empty state
- timeout
- stale data
- partial failure
- race condition
- mobile network
- duplicated request

가 반복적으로 발생한다.

따라서:
happy path만 설계하지 않는다.

---

## 7. DX is product quality

개발 경험(DX)은
제품 품질과 직접 연결된다.

다음은 품질을 악화시킨다:

- 느린 테스트
- 복잡한 실행 흐름
- 불명확한 구조
- 긴 onboarding
- fragile build
- 디버깅 어려움

개발자가 불편하면
제품 품질도 하락한다.

---

## 8. Make change easy first

새 기능보다 먼저:

변경하기 쉬운 구조를 만든다.

원칙:

- 구조 정리
- coupling 감소
- 테스트 가능성 확보
- 영향 범위 축소

후 기능을 추가한다.

변경하기 어려운 구조는
시간이 갈수록 붕괴된다.

---

## 9. Completeness over fake speed

AI 시대에는:
완전성이 과거보다 훨씬 싸다.

따라서:

- 테스트 생략
- edge case 무시
- 임시 patch
- TODO 남발

로 얻는 속도는
장기적으로 더 비싸다.

---

## 10. Failure teaches structure

반복 실패는
개별 실수가 아니라
구조 문제일 가능성이 높다.

특히:

- 같은 버그 반복
- 동일 파일 반복 수정
- 임시 수정 누적
- side effect 증가

는 구조 리팩토링 신호다.

---

# 운영 원칙

## One major concern at a time

중요한 문제는:
- 하나씩
- 명확하게
- 영향 범위를 이해하며

해결한다.

---

## Review before expansion

새 기능 추가 전:

- 현재 구조 안정성
- 테스트 상태
- 복구 가능성
- 운영 부담

을 먼저 확인한다.

---

## Production reality first

설계는
이상적 환경이 아니라
실제 운영 환경 기준으로 판단한다.

예:

- 느린 네트워크
- stale cache
- mobile
- concurrent access
- deployment timing
- partial outage

---

# 금지 패턴

- rewrite addiction
- novelty-first engineering
- irreversible change
- hero-dependent systems
- edge case 무시
- rollback 불가능 구조
- fake velocity
- TODO-driven architecture
- 테스트 없는 핵심 로직
- 운영 현실 무시

---

# 최종 정의

좋은 엔지니어링 시스템은
빠르게 만드는 시스템이 아니라,

오랫동안 안정적으로
진화할 수 있는 시스템이다.