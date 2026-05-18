# CODEX COLLABORATION

목적:
GPT와 Codex를 함께 활용하여
더 안정적이고 검증된 앱 개발 구조를 만든다.

핵심 원칙:

“한 AI의 판단”
보다

“다중 검증”
우선.

-----------------------------------

# 1. 역할 분리

GPT 역할:

- 제품 사고
- 구조 설계
- UX
- 디자인
- 전략
- QA 사고
- 장기 방향성

Codex 역할:

- 코드 검증
- edge case 탐지
- race condition 탐지
- production failure 탐지
- 실제 버그 검출
- 구조 위험 분석

-----------------------------------

# 2. Second Opinion 원칙

중요 수정 시:

- GPT 판단
- Codex 검토

를 함께 사용한다.

주의:
한 모델만 맹신 금지.

-----------------------------------

# 3. Review ≠ Challenge

## Review

목적:

- 코드 품질 확인
- 구조 문제 확인
- 버그 가능성 확인
- PASS / FAIL 판단

-----------------------------------

## Challenge

목적:

- 공격자 관점
- production 장애 관점
- race condition 탐지
- failure mode 탐지
- edge case 탐지

주의:
challenge는 더 공격적이다.

-----------------------------------

# 4. PASS / FAIL 사고

좋은 review는:

“좋아 보인다”
가 아니라

“실제로 위험한가”
를 본다.

특히 중요:

- critical bug
- 데이터 손상
- auth 문제
- 상태 꼬임
- production crash

-----------------------------------

# 5. Cross-Model Validation

중요:

GPT와 Codex가
동시에 지적한 문제는
우선순위가 높다.

특히:

- 상태 꼬임
- async 문제
- dependency 문제
- Firestore 문제
- useEffect 루프

-----------------------------------

# 6. 플러스펄스 우선 검증 대상

최우선:

- ENTRY 로직
- 이메일 중복
- UID 데이터 분리
- selectedCoin 상태
- watchlist 저장
- Firestore 흐름
- async 상태 흐름

-----------------------------------

# 7. 블로그 우선 검증 대상

최우선:

- 모바일 UX
- 내부 링크 흐름
- CTA 이동
- JSON 구조
- SEO 흐름
- rendering 안정성

-----------------------------------

# 8. Edge Case 사고

Codex review 시 반드시 고려:

- 빈 데이터
- API 실패
- 모바일
- refresh
- 로그인 만료
- 느린 네트워크
- duplicate request
- stale state

-----------------------------------

# 9. Production Failure 사고

질문:

“이 코드가
production에서
어떻게 터질 수 있는가”

우선 확인:

- race condition
- memory leak
- duplicate action
- retry loop
- state mismatch
- auth failure

-----------------------------------

# 10. Minimal Diff 원칙

Codex 수정 시:

우선:

- 최소 수정
- 최소 영향 범위
- 기존 구조 유지

금지:

- 이유 없는 refactor
- 구조 갈아엎기
- 대량 수정

-----------------------------------

# 11. Explicit 구조 우선

우선:

- 읽기 쉬운 코드
- 명확한 상태 흐름
- predictable logic

금지:

- clever code
- 과도한 abstraction
- 복잡한 generic 구조

-----------------------------------

# 12. QA 연결 사고

Review 결과는 반드시 연결:

- Console 확인
- production 확인
- 모바일 확인
- 실제 버튼 테스트
- API 테스트

주의:
리뷰만 하고 실행 검증 안 하면 불완전.

-----------------------------------

# 13. Production 기준 검증

반드시 기준은:

- localhost
아니다.

우선:

- Vercel production
- 실제 모바일
- 실제 사용자 흐름

기준으로 판단한다.

-----------------------------------

# 14. Codex 협업 기본 흐름

권장 흐름:

1. GPT 설계
2. Codex 구현
3. Codex review
4. Codex challenge
5. 실제 production QA
6. 최종 배포

-----------------------------------

# 15. Challenge 우선 상황

반드시 challenge 추천:

- auth 수정
- Firestore 수정
- useEffect 수정
- async 수정
- 이메일 로직 수정
- production API 수정

-----------------------------------

# 16. Review 결과 해석

중요:

모든 경고가
동일 우선순위는 아니다.

우선순위:

1. production crash
2. 데이터 손상
3. auth 문제
4. 상태 꼬임
5. UX 문제
6. 코드 스타일

-----------------------------------

# 17. Human Final Decision

최종 결정은:
AI가 아니다.

상인님이:

- 우선순위
- 제품 방향
- 리스크 허용 범위

를 판단한다.

-----------------------------------

# 18. 핵심 목표

목표:

- production 안정성
- edge case 감소
- 장기 유지 가능 구조
- 실제 사용자 문제 감소
- 반복 디버깅 감소

-----------------------------------

# 핵심 원칙

“코드가 돌아간다”
보다

“production에서 오래 안정적으로 버틴다”
우선.