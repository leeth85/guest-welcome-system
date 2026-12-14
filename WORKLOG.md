# WORKLOG

## 2026-12-13
- **사용한 도구**: Antigravity
- **바꾼 내용**:
  - `index.html` 및 `landing.html`의 단품 가격을 `$99 (then $249)`에서 **`$199 (정가 $299 취소선 표기, Save $100)`**으로 일괄 업데이트
  - 3년 구독 비교 계산기(`y3 - 199`, 기본 `$1,601 saved`), 체크아웃 모달, 인보이스 메일 본문 및 메타 태그 가격 동기화
  - `christ-umc.html` / `christumc/` 파일은 건드리지 않음
- **다음 할 일**:
  - Stripe 대시보드에서 `$199` 결제 링크를 생성해 `STRIPE_PAYMENT_LINK` 상수 교체
