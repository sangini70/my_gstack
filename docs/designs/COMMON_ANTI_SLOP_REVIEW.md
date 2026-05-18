# ANTI-SLOP REVIEW

목적:
AI 생성 코드의 품질 저하(sloppiness)를
사후 발견이 아니라

review 흐름 내부에서 지속적으로 감지하고 줄인다.

핵심 원칙:

“코드를 많이 생성”
보다

“slop을 지속적으로 제거”
우선.

-----------------------------------

# 1. AI Creates Slop Naturally

AI는:
기본적으로 slop을 만든다.

예시:

- unnecessary abstraction
- defensive noise
- duplicated logic
- meaningless wrapper
- fake robustness
- generic boilerplate

-----------------------------------

# 2. Slop Detection Must Be Continuous

slop 검사는:
가끔 수행하는 작업이 아니다.

반드시:

- review
- QA
- pre-ship
- refinement

흐름 안에 포함.

-----------------------------------

# 3. Review Flow Integration 중요

좋은 시스템은:
slop scan을 별도 ritual로 만들지 않는다.

우선:

- 기존 review
- existing QA
- ship flow

안에 자연스럽게 흡수.

-----------------------------------

# 4. Diagnostic > Punishment

slop 검사는:
처벌 시스템이 아니다.

목표:

- quality awareness
- drift detection
- readability 유지
- maintainability 향상

-----------------------------------

# 5. Not Every Warning Matters

모든 경고가:
실제 문제는 아니다.

반드시 구분:

- genuine issue
- intentional pattern
- acceptable compromise
- environment-specific handling

-----------------------------------

# 6. False Positives 허용

좋은 시스템은:
false positive를 허용한다.

대신 중요한 것은:

- noisy overload 방지
- 반복 패턴 발견
- quality trend 감지

이다.

-----------------------------------

# 7. Fix-First 사고

반복적으로 발생하는 문제는:
자동 수정 가능해야 한다.

우선 자동화:

- trivial cleanup
- repetitive safe fix
- boilerplate reduction

-----------------------------------

# 8. Blind Enforcement 금지

자동화는:
무조건적 enforcement가 아니다.

주의:

- context 무시
- architecture 무시
- runtime 무시
- intentional exception 무시

-----------------------------------

# 9. Intentional Exceptions 존재

때로는:
“좋아 보이지 않는 코드”
가 맞는 코드다.

예시:

- emergency fallback
- graceful shutdown
- compatibility layer
- defensive browser handling

-----------------------------------

# 10. Review Noise 최소화

좋은 시스템은:
review 피로를 줄인다.

주의:

- warning spam
- low-value lint obsession
- meaningless nitpick

-----------------------------------

# 11. Slop Trend 중요

개별 warning보다:
전체 방향이 중요하다.

질문:

- 코드가 점점 복잡해지는가
- readability가 줄어드는가
- abstraction이 과해지는가

-----------------------------------

# 12. AI Quality Drift 감지

AI 협업이 길어질수록:
quality drift가 발생할 수 있다.

반드시 감지:

- verbose code 증가
- duplication 증가
- architecture sprawl
- generic UI

-----------------------------------

# 13. Maintainability 우선

좋은 review는:
장기 유지보수를 본다.

우선 고려:

- readability
- explicitness
- predictability
- debugging ease

-----------------------------------

# 14. Slop is Often Hidden

slop은:
처음엔 그럴듯해 보인다.

특징:

- 과한 defensive code
- fake flexibility
- unnecessary config
- over-engineering

-----------------------------------

# 15. Simplicity Wins

좋은 시스템은:
단순하다.

우선 제거:

- meaningless layer
- duplicate abstraction
- speculative architecture

-----------------------------------

# 16. Review Should Teach

좋은 review는:
품질 감각을 만든다.

결과:

- 더 좋은 판단
- 더 좋은 taste
- 더 좋은 architecture instinct

-----------------------------------

# 17. Pre-Ship Quality 중요

ship 직전 검토는:
매우 중요하다.

반드시 확인:

- readability
- unnecessary complexity
- hidden risk
- AI-generated noise

-----------------------------------

# 18. 플러스펄스 적용 원칙

반드시 방지:

- signal 조건 중복
- 의미 없는 fallback
- mock contamination
- hidden state branching
- excessive UI clutter

-----------------------------------

# 19. 블로그 사이트 적용 원칙

반드시 방지:

- generic SaaS UI
- SEO boilerplate noise
- CTA overload
- readability 저하

-----------------------------------

# 20. AI 시대 핵심 변화

AI 시대 문제는:
생산성 부족이 아니다.

문제는:

- quality drift
- slop accumulation
- noisy architecture
- fake complexity

이다.

-----------------------------------

# 21. Sustainable Quality

좋은 시스템은:
품질을 지속적으로 유지한다.

우선:

- continuous review
- slop awareness
- refinement loop
- simplicity preservation

-----------------------------------

# 22. 핵심 목표

목표:

- slop 감소
- readability 향상
- maintainability 향상
- AI 협업 품질 향상
- 장기 품질 안정성 확보

-----------------------------------

# 핵심 원칙

“AI가 빠르게 생성했다”
보다

“slop이 지속적으로 제거되며
품질이 유지된다”
우선.