# SECURITY RULES

목적:
현재 앱 구조에서
기본적인 보안 실수와 권한 오류를 방지한다.

-----------------------------------

# 1. 사용자 데이터 분리

- 사용자 UID 기준 데이터 분리
- 다른 사용자 데이터 접근 금지
- Firestore Rules 최종 검증 우선
- UI 체크만 믿지 않는다

주의:
권한 검사는 frontend가 아니라
backend/rules 기준.

-----------------------------------

# 2. 인증 확인

- 인증 없는 중요 API 금지
- 민감 설정 수정 시 auth 확인
- 권한 기본값은 deny 우선
- 사용자 role 직접 수정 금지

-----------------------------------

# 3. Input Validation

- 사용자 입력 직접 신뢰 금지
- query/body 값 검증
- null/empty 값 확인
- 숫자/문자 타입 확인
- URL/path 직접 사용 금지

-----------------------------------

# 4. Secret 보호

금지:

- API KEY 하드코딩
- token 소스코드 저장
- 비밀번호 로그 출력
- 민감정보 console 출력
- credential URL 포함

우선:
- env 사용
- 최소 노출 원칙

-----------------------------------

# 5. React 보안

금지:

- dangerouslySetInnerHTML 남용
- 사용자 HTML 직접 렌더
- 검증 없는 innerHTML 사용

우선:
- text 기반 렌더
- escape 기본 유지

-----------------------------------

# 6. Firestore/Firebase 원칙

- Firestore Rules 우선
- request.auth.uid 기준 검증
- 사용자별 document 분리
- email_verified 필요 여부 검토
- localStorage 단독 신뢰 금지

-----------------------------------

# 7. 에러 처리

금지:

- 민감정보 에러 노출
- stack trace 사용자 출력
- secret 로그 기록

우선:
- 최소 정보만 노출
- 내부 로그 분리

-----------------------------------

# 8. Codex 작업 원칙

Codex 작업 시:

- auth 흐름 함부로 수정 금지
- security 관련 코드 추측 수정 금지
- 권한 로직 수정 시 영향 범위 확인
- Firebase Rules 우선 확인

-----------------------------------

# 9. 현재 단계에서 제외

현재는 제외:

- enterprise security
- 복잡한 암호화 구조
- LDAP
- SSRF 대응 시스템
- 대규모 보안 아키텍처
- 고급 cryptography

-----------------------------------

# 핵심 원칙

“완벽한 보안”
보다

“기본적인 치명적 실수 방지”
우선.