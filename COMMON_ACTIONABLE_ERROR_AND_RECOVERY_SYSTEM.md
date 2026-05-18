# COMMON_ACTIONABLE_ERROR_AND_RECOVERY_SYSTEM

## 목적

좋은 시스템은
에러를 숨기지 않는다.

하지만 단순 실패 메시지만 출력하는 것도
좋은 시스템이 아니다.

좋은 에러 시스템은:

- 현재 문제를 설명하고
- 가능한 원인을 보여주며
- 다음 행동을 제시하고
- 복구 경로를 제공한다.

핵심 원칙:

에러는
막다른 벽이 아니라
복구 가능한 흐름이어야 한다.

---

# 핵심 원칙

## 1. Errors should be actionable

좋은 에러는:
다음 행동을 포함한다.

나쁜 에러:

- vague
- contextless
- internal-only
- unexplained

좋은 에러:

- 무엇이 실패했는가
- 왜 실패했는가
- 무엇을 해야 하는가
- 복구 가능한가

를 알려준다.

---

## 2. Recoverability matters more than perfection

좋은 시스템은:
실패하지 않는 시스템이 아니라,

실패 후:
빠르게 복구 가능한 시스템이다.

포함:

- retry path
- rollback
- checkpoint
- session restore
- graceful degradation

이다.

---

## 3. Visibility reduces recovery time

문제가 보일수록:
복구 속도는 빨라진다.

포함:

- logs
- activity history
- lifecycle visibility
- health checks
- explicit failure state

숨겨진 실패는
운영 비용을 증가시킨다.

---

## 4. Error context matters

같은 에러라도:
상황 정보가 없으면
의미가 약하다.

좋은 시스템은:

- current state
- previous action
- affected scope
- related operation
- environment condition

을 함께 제공한다.

---

## 5. Fail fast beats hidden corruption

좋지 않은 상태를
억지로 유지하지 않는다.

특히:

- stale reference
- invalid session
- broken dependency
- corrupted state

는 빠르게 중단하고
명확하게 알린다.

조용한 실패는
더 위험하다.

---

## 6. Recovery paths should be explicit

복구는:
사용자 추측에 맡기지 않는다.

예:

- rerun snapshot
- restart session
- reconnect workflow
- retry operation
- reload context

같은:
구체적 행동을 제공한다.

---

## 7. Observable lifecycle improves stability

좋은 시스템은:
현재 lifecycle 상태를 보여준다.

예:

- starting
- connected
- stale
- disconnected
- recovering
- retrying

상태가 명확할수록
불안은 감소한다.

---

## 8. Graceful degradation beats catastrophic failure

전체 시스템 붕괴보다:
부분 기능 저하가 낫다.

가능하면:

- fallback visibility
- reduced mode
- partial functionality
- safe recovery path

를 유지한다.

---

## 9. Recovery history improves future resilience

좋은 운영은:
복구 이력을 기억한다.

포함:

- recurring failure
- recovery pattern
- restart frequency
- operational anomaly
- known unstable flow

반복 기록은
미래 안정성을 높인다.

---

## 10. Operational trust comes from recoverability

사용자는:
완벽한 시스템보다

문제가 생겨도:
다시 회복 가능한 시스템을 더 신뢰한다.

신뢰는:
복구 가능성에서 나온다.

---

# 운영 원칙

## Explain failure clearly

내부 구현보다:
사용자 행동 기준으로 설명한다.

---

## Preserve recovery checkpoints

되돌릴 수 있는 상태를 유지한다.

---

## Prefer explicit recovery flow

자동 magic recovery보다:
관찰 가능한 복구 흐름을 선호한다.

---

# 금지 패턴

- vague error
- silent failure
- hidden corruption
- non-recoverable flow
- unexplained retry
- contextless crash
- invisible stale state
- catastrophic-only behavior
- retry without visibility
- internal-only diagnostics

---

# 최종 정의

좋은 에러 시스템은
단순히 실패를 출력하는 시스템이 아니라,

문제를 이해하게 만들고,
복구 경로를 제공하며,
사용자가 다시 흐름으로 돌아올 수 있도록 돕는 시스템이다.