# COMMON_REAL_OBSERVATION_AND_VISUAL_VERIFICATION

## 목적

좋은 AI 운영은
추측만으로 판단하지 않는다.

실제 상태를 보고,
관찰하고,
비교하고,
검증해야 한다.

핵심 원칙:

실제 관찰은
추상 reasoning보다 강하다.

---

# 핵심 원칙

## 1. Real observation beats assumed state

좋은 시스템은:
상태를 추측하지 않는다.

가능하면 직접:

- 화면 확인
- interaction 결과 확인
- visual state 확인
- actual workflow 확인

을 수행한다.

현실 상태는:
가장 강한 truth다.

---

## 2. Visual verification improves reliability

눈으로 확인 가능한 검증은:
많은 hidden issue를 드러낸다.

예:

- broken layout
- invisible overlay
- disabled interaction
- missing content
- visual regression
- unexpected rendering

좋은 QA는:
실제 화면을 본다.

---

## 3. Annotated cognition improves shared understanding

좋은 시스템은:
무엇을 보고 있는지 명확히 드러낸다.

포함:

- annotated screenshot
- labeled interaction
- highlighted region
- observable diff
- explicit reference point

이다.

공유 가능한 시각 reasoning은
협업 품질을 높인다.

---

## 4. Interaction verification should be observable

좋은 interaction 검증은:
결과를 확인 가능해야 한다.

예:

- click 후 상태 변화
- form 입력 결과
- dialog 처리
- upload 완료 여부
- navigation 변화

단순 action보다:
결과 확인이 중요하다.

---

## 5. Snapshot and diff workflows reduce ambiguity

변화는:
비교를 통해 가장 잘 드러난다.

포함:

- before/after snapshot
- state diff
- UI comparison
- structural change visibility
- regression comparison

좋은 운영은:
변화를 관찰 가능하게 만든다.

---

## 6. Real browser workflows reveal hidden problems

실제 browser 환경은:
추상 테스트보다 많은 정보를 제공한다.

예:

- stale session
- timing issue
- layout shift
- responsive bug
- auth state problem
- unexpected modal

현실 workflow는
숨겨진 edge case를 드러낸다.

---

## 7. Persistent interaction improves observational depth

지속적인 interaction은:
더 깊은 관찰을 가능하게 한다.

포함:

- session continuity
- preserved tabs
- remembered workflow
- interaction history
- operational context

지속성은:
인지 비용을 줄인다.

---

## 8. Observable systems are easier to debug

좋은 시스템은:
현재 상태를 숨기지 않는다.

포함:

- console visibility
- network visibility
- interaction history
- lifecycle visibility
- operational logs

보이는 시스템은:
복구가 빠르다.

---

## 9. Real workflows beat synthetic demos

좋은 검증은:
실제 사용 흐름 안에서 수행된다.

포함:

- login flow
- upload flow
- checkout flow
- form completion
- responsive navigation
- authenticated interaction

현실 workflow는:
가짜 성공을 줄인다.

---

## 10. Verification should include human-readable evidence

좋은 검증은:
사람이 이해할 수 있어야 한다.

포함:

- screenshot
- annotated evidence
- visible diff
- explicit state capture
- readable verification artifact

검증 evidence는:
신뢰를 만든다.

---

# 운영 원칙

## Observe before concluding

판단 전에:
실제 상태를 먼저 확인한다.

---

## Prefer visible verification

숨겨진 내부 상태보다:
관찰 가능한 결과를 우선한다.

---

## Preserve verification artifacts

중요한 검증 결과는:
기록과 evidence로 남긴다.

---

# 금지 패턴

- assumed UI state
- screenshot 없는 QA
- invisible verification
- unverifiable interaction
- hidden regression
- abstract-only reasoning
- synthetic-only workflow
- interaction without validation
- missing before/after comparison
- no observable evidence

---

# 최종 정의

좋은 AI 운영 시스템은
단순히 추론하는 시스템이 아니라,

실제 상태를 관찰하고,
변화를 검증하며,
사람이 이해 가능한 evidence를 통해
현실 기반의 판단을 수행하는 시스템이다.