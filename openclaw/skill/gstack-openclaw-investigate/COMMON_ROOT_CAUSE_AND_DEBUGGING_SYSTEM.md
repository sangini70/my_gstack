# COMMON_ROOT_CAUSE_AND_DEBUGGING_SYSTEM

## 목적

디버깅의 목적은
에러를 잠시 숨기는 것이 아니라,

문제가 왜 발생했는지를
정확히 이해하는 것이다.

핵심 원칙:

증상이 아니라
원인을 수정한다.

---

# 핵심 원칙

## 1. Root-cause-first

원인 분석 없이 수정하지 않는다.

다음을 금지한다:

- symptom patch
- guessing fix
- blind retry
- "일단 임시 수정"

증상 제거는
문제를 숨길 뿐이다.

---

## 2. Evidence before conclusion

가설보다 증거를 우선한다.

순서:

1. 증상 수집
2. 코드 흐름 추적
3. 최근 변경 확인
4. 재현 시도
5. 근거 기반 가설 수립

즉:

추측보다 관측이 먼저다.

---

## 3. Hypothesis verification

수정 전에
가설을 검증한다.

방법:

- temporary logging
- assertion
- reproduction
- state tracing

검증 없는 수정은
도박에 가깝다.

---

## 4. Pattern recognition

버그는 반복 패턴을 가진다.

반드시 확인한다:

- race condition
- nil/null propagation
- stale cache
- integration failure
- configuration drift
- state corruption

반복되는 버그는
개별 실수가 아니라
구조 문제일 가능성이 높다.

---

## 5. Minimal-diff principle

수정은 최소 단위로 수행한다.

원칙:

- 최소 파일 수정
- 최소 영향 범위
- adjacent refactor 금지
- 불필요한 구조 변경 금지

디버깅은
리팩토링 기회가 아니다.

---

## 6. Regression prevention

수정 후 반드시 재발 방지를 확인한다.

필수 항목:

- reproduction 확인
- regression test 작성
- 기존 테스트 검증
- 영향 범위 재확인

"아마 해결된 것 같다"
는 완료가 아니다.

---

## 7. Architecture suspicion

같은 영역에서
반복적으로 문제가 발생하면:

코드보다 구조를 의심한다.

특히:

- 연속된 임시 수정
- fix 후 다른 버그 발생
- 동일 파일 반복 장애
- 상태 불일치 반복

은 구조적 냄새다.

---

# 운영 원칙

## One question at a time

정보 부족 시:
- 한 번에 하나씩
- 가장 중요한 질문부터

확인한다.

질문 폭주는
노이즈를 만든다.

---

## Reproduce before shipping

재현 불가능한 수정은
검증되지 않은 수정이다.

가능하면:

- 실제 재현
- 동일 경로 테스트
- 실패 시나리오 확인

을 수행한다.

---

## External knowledge safely

외부 검색 시:

- 민감정보 제거
- hostname 제거
- path 제거
- customer data 제거

후 검색한다.

---

# 금지 패턴

- root cause 없는 수정
- symptom patching
- verification 없는 fix
- "quick fix for now"
- blind retry loop
- speculative debugging
- 과도한 refactor
- reproduction 없이 종료

---

# 최종 정의

좋은 디버깅은
빠르게 수정하는 것이 아니라,

왜 문제가 발생했는지를
명확히 설명할 수 있는 상태를 만드는 것이다.