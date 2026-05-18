# INTERACTIVE UI RULES

목적:
현대 웹 UI의
실제 interactive 구조를 이해하고
QA 누락을 방지한다.

핵심 원칙:

“보이는 UI”
보다

“실제로 클릭/선택 가능한 상태”
우선.

-----------------------------------

# 1. Modern UI는 단순 HTML이 아니다

현대 UI는:

- portal
- popover
- modal
- floating-ui
- dropdown
- autocomplete
- command palette

구조를 많이 사용한다.

주의:
단순 DOM 구조로 판단 금지.

-----------------------------------

# 2. Accessibility Tree 한계 이해

중요:

일부 interactive UI는
ARIA tree에 나타나지 않을 수 있다.

특히:

- React portal
- floating dropdown
- custom combobox
- Radix UI
- dynamic popover

주의:
“snapshot에 안 보임”
≠
“존재하지 않음”

-----------------------------------

# 3. Dropdown QA

반드시 확인:

- 실제 클릭 가능 여부
- keyboard 이동
- option 선택
- outside click close
- mobile 동작

주의:
시각적으로만 확인 금지.

-----------------------------------

# 4. Popover / Floating UI

현대 UI는 종종:

- absolute
- fixed
- high z-index

구조를 사용한다.

문제 발생 가능:

- overlay 충돌
- scroll 위치 오류
- mobile 잘림
- hidden state 꼬임

반드시 실제 테스트한다.

-----------------------------------

# 5. Autocomplete QA

반드시 확인:

- 입력 반응
- 검색 결과
- keyboard navigation
- option 선택
- focus 유지
- blur 처리

특히 모바일:
매우 중요.

-----------------------------------

# 6. Portal 구조 이해

React portal은:

DOM 위치와
실제 렌더 위치가 다를 수 있다.

즉:

- body 외부 렌더
- overlay root 사용
- z-index 분리

가능.

주의:
단순 parent-child 추적 금지.

-----------------------------------

# 7. Interactive Detection 사고

중요:

실제 interactive 요소는:

- onclick
- cursor:pointer
- tabindex
- role
- keyboard interaction

등으로 판단해야 한다.

주의:
button 태그만 interactive 아님.

-----------------------------------

# 8. Snapshot 한계 이해

snapshot은:
현재 상태를 보여줄 뿐이다.

누락 가능:

- lazy render
- animation timing
- async dropdown
- hover menu
- delayed portal

따라서 실제 클릭/입력 테스트가 중요하다.

-----------------------------------

# 9. Additive QA 사고

좋은 QA는:

“기존 기능 제거”
보다

“누락된 interactive 발견”
에 집중한다.

우선:

- hidden interaction
- dropdown state
- modal state
- mobile interaction

검증.

-----------------------------------

# 10. Low Risk 수정 원칙

UI detection 수정 시:

우선:

- additive 방식
- 기존 흐름 유지
- regression 최소화

금지:

- 전체 interactive 시스템 변경
- 기존 detection 제거

-----------------------------------

# 11. 플러스펄스 적용 원칙

특히 중요:

- WATCHLIST dropdown
- coin selector
- modal
- mobile interaction
- 상태 변경 UI

-----------------------------------

# 12. 블로그 적용 원칙

특히 중요:

- mobile menu
- CTA interaction
- search dropdown
- related post flow
- floating navigation

-----------------------------------

# 13. Codex 협업 원칙

Codex 작업 시:

- 실제 클릭 테스트
- 실제 keyboard 테스트
- mobile interaction 확인
- portal 구조 확인
- z-index 확인

-----------------------------------

# 핵심 원칙

“DOM에 존재”
보다

“실제 사용자가 상호작용 가능”
우선.