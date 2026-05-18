# COMMON_STATE_AWARE_UI_SYSTEM

## 목적

좋은 UI는
단순히 예쁜 화면이 아니다.

사용자가:

- 현재 상태를 이해하고
- 다음 행동을 예측하며
- 흐름을 잃지 않고
- 불안하지 않게

사용할 수 있도록 만드는 것이다.

핵심 원칙:

좋은 UX는
상태(state)를 명확하게 전달한다.

---

# 핵심 원칙

## 1. Good UI handles all states

좋은 UI는
happy path만 만들지 않는다.

반드시 고려한다:

- loading
- empty
- error
- retry
- success
- disabled
- partial state

상태 누락은
사용자 혼란을 만든다.

---

## 2. UX is operational continuity

좋은 UX는
사용자의 흐름을 끊지 않는다.

포함:

- loading skeleton
- inline feedback
- toast notification
- predictable transition
- visible interaction state

사용자는:
현재 무엇이 일어나는지 이해 가능해야 한다.

---

## 3. Clarity beats decoration

장식보다 중요한 것은
명확성이다.

우선:

- readable hierarchy
- explicit feedback
- obvious interaction
- understandable layout
- visible system state

를 만든다.

---

## 4. Feedback must be visible

좋은 인터페이스는
행동 결과를 숨기지 않는다.

예:

- action confirmation
- error feedback
- loading indication
- completion signal
- retry guidance

사용자는:
자신의 행동 결과를 즉시 이해해야 한다.

---

## 5. Responsive-first thinking matters

현대 UI는:
다양한 화면 환경에서 동작해야 한다.

우선:

- mobile-first layout
- adaptive spacing
- scalable interaction
- readable density

를 고려한다.

---

## 6. Focus and accessibility are operational quality

접근성과 focus state는
부가 기능이 아니다.

포함:

- focus-visible state
- keyboard navigation
- readable contrast
- interaction visibility
- accessible feedback

좋은 접근성은
운영 품질이다.

---

## 7. Empty states deserve design

데이터가 없는 상태도
설계 대상이다.

좋은 empty state는:

- 현재 상태 설명
- 다음 행동 제안
- 불안 감소
- onboarding 역할

을 수행한다.

---

## 8. Error states should reduce anxiety

에러는:
사용자 책임처럼 보이면 안 된다.

좋은 error handling은:

- 무엇이 실패했는지
- 다시 시도 가능한지
- 다음 행동은 무엇인지

를 명확히 보여준다.

---

## 9. Scope boundaries improve UX quality

좋은 UI는
범위를 통제한다.

예:

- dark mode 분리
- personalization 분리
- advanced feature 후순위
- 핵심 workflow 우선

범위 통제는
품질 집중력을 만든다.

---

## 10. State awareness improves trust

사용자는:
시스템 상태를 이해할수록 신뢰한다.

포함:

- loading awareness
- synchronization awareness
- interaction confirmation
- progress visibility
- stable transitions

숨겨진 상태는
불안과 혼란을 만든다.

---

# 운영 원칙

## Design for real interaction

정적인 화면보다:
실제 사용 흐름을 우선 설계한다.

---

## Preserve cognitive flow

사용자가:
생각 흐름을 잃지 않게 만든다.

과도한 전환과 혼란은
인지 비용을 증가시킨다.

---

## Prefer understandable systems

복잡한 animation보다:
이해 가능한 상태 변화가 중요하다.

---

# 금지 패턴

- happy-path-only UI
- invisible loading
- unexplained error
- ambiguous interaction
- inaccessible navigation
- decoration-first design
- hidden state transition
- excessive modal flow
- mobile-last thinking
- scope explosion

---

# 최종 정의

좋은 UI 시스템은
단순히 보기 좋은 시스템이 아니라,

사용자가 현재 상태를 이해하고,
안심하며,
흐름을 유지한 채
자연스럽게 행동할 수 있도록 돕는 시스템이다.