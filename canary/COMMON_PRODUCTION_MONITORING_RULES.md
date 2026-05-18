# PRODUCTION MONITORING RULES

목적:
배포 이후
실제 운영 환경에서 발생하는 문제를
빠르게 발견한다.

핵심 원칙:

“배포 성공”
≠
“운영 정상”

-----------------------------------

# 1. Production First

반드시 기준은:

- localhost
아니다.

우선:

- Vercel production
- 실제 모바일
- 실제 브라우저
- 실제 네트워크 환경

확인한다.

-----------------------------------

# 2. Post-Deploy Verification

배포 후 반드시 확인:

- 페이지 접속
- 로그인
- API 응답
- Firestore 저장
- 이메일 동작
- 버튼 클릭
- Console 상태

주의:
build 성공만으로 종료 금지.

-----------------------------------

# 3. Baseline 사고

좋은 monitoring은:

“절대 기준”
보다

“이전 상태 대비 변화”
를 본다.

우선 비교:

- Console 변화
- 속도 변화
- UI 변화
- 오류 증가
- API 실패 증가

-----------------------------------

# 4. Alert on Changes

중요:

기존에도 존재하던 문제보다

“새롭게 발생한 문제”
가 더 중요하다.

예시:

- 새 Console error
- 새 404
- 새 UI 깨짐
- 새 API 실패
- 새 모바일 오류

-----------------------------------

# 5. Screenshot Evidence

문제 발견 시 반드시 기록:

- screenshot
- Console
- page 상태
- mobile 상태
- before/after 비교

주의:
감으로 판단 금지.

-----------------------------------

# 6. Console Monitoring

반드시 확인:

- React error
- warning 증가
- Firebase error
- network error
- auth error
- API 실패

특히 플러스펄스:

- Upbit API
- 이메일 API
- selectedCoin
- watchlist 상태

-----------------------------------

# 7. Performance Monitoring

중요:

속도 저하는
실제 UX 문제다.

반드시 확인:

- 첫 렌더
- 느린 API
- 모바일 지연
- image loading
- repeated render
- loading 증가

주의:
최적화보다 안정성 우선.

-----------------------------------

# 8. Regression Monitoring

수정 후 반드시 확인:

- 기존 기능 정상 여부
- 다른 페이지 영향 여부
- 모바일 영향 여부
- 로그인 상태 영향 여부

주의:
새 버그 생성 금지.

-----------------------------------

# 9. Transient Error 구분

중요:

일시적 네트워크 오류와
실제 문제를 구분한다.

우선:

- 반복 발생 여부
- 재현 가능 여부
- 특정 환경 여부

확인한다.

주의:
한 번의 실패만으로 과잉 반응 금지.

-----------------------------------

# 10. Mobile Production QA

모바일은:
production에서 더 중요하다.

반드시 확인:

- scroll
- touch
- dropdown
- modal
- keyboard
- responsive 상태

-----------------------------------

# 11. 플러스펄스 운영 우선 확인

최우선:

- ENTRY 상태
- 이메일 중복
- UID 데이터 분리
- Firestore 저장
- WATCHLIST
- selectedCoin 상태

-----------------------------------

# 12. 블로그 운영 우선 확인

최우선:

- 모바일 가독성
- CTA 흐름
- 내부 링크
- HERO 구조
- FLOW 이동
- 체류 흐름

-----------------------------------

# 13. Production QA 흐름

배포 후 기본 순서:

1. 홈페이지
2. 로그인
3. 주요 버튼
4. API 호출
5. 모바일
6. Console
7. 주요 페이지 이동
8. 실제 사용자 흐름

-----------------------------------

# 14. Canary 사고

좋은 monitoring은:

“문제가 터진 후 대응”
이 아니라

“초기 이상 징후 발견”
이다.

우선 감지:

- 새 Console error
- 느려진 응답
- UI 변화
- API 실패 증가

-----------------------------------

# 15. Codex 협업 원칙

Codex 작업 후 반드시 확인:

- Vercel production
- 모바일 브라우저
- Console
- 실제 버튼 클릭
- 실제 API 흐름
- refresh 이후 상태

-----------------------------------

# 16. 기록 원칙

문제 발생 시 기록:

- 언제 발생했는가
- 어떤 페이지인가
- 어떤 상태인가
- 어떤 환경인가
- screenshot 존재 여부

주의:
기억에 의존 금지.

-----------------------------------

# 핵심 원칙

“배포 완료”
보다

“실제 운영 환경에서 안정적으로 동작”
우선.