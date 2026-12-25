# WORKLOG

## 2026-12-25 (문의·신청 메일 변경)
- **사용한 도구**: Claude (GitHub)
- **바꾼 내용**:
  - `index.html`의 문의·신청 메일을 `ngmtogether@gmail.com`에서 `smallchurchtogether@gmail.com`으로 모두 교체 (푸터, 샘플 편지 안내, `$199` 청구서/체크 신청 창의 Gmail 버튼·메일 앱 버튼·복사 버튼). 바꾸기 전은 브랜치 `backup/2026-12-25`
  - 신청 창은 직접 메일을 보내지 않음. 방문자의 Gmail이나 메일 앱에 글을 채워서 열어 주고, 보내기는 방문자가 누름
  - `christ-umc.html`, `christumc/`, `christumc-wix-embed.html`의 메일은 Christ UMC 교회 주소라서 그대로 둠

## 2026-12-23 (판매 페이지 교체, $199 결제 연결, 문자 기능 제거)
- **사용한 도구**: Claude (Playwright, Stripe, GitHub)
- **바꾼 내용**:
  - `index.html` 새 버전으로 교체. 실제 엔진이 만드는 환영 이메일 원문을 교회 이름을 넣어 읽어 보는 화면, 비교표, FAQ(HTML에 직접), 접근성 수정. 원본은 브랜치 `backup/2026-12-23`에 있음
  - 단독 구매 결제 링크를 `$199`(`plink_1Uq2I0H2WobK8Spf1GfN9civ`)로 연결. `$99`는 SundayKit Plus 연간과 함께 살 때만 (가격 `price_1UgyzwH2WobK8SpfcPAM4l21`은 번들용이니 지우지 말 것)
  - 문자(SMS) 안내와 선택지 제거: `index.html`, `christ-umc.html`, `christumc/index.html`, `christumc-wix-embed.html`. Christ UMC 구글 폼에는 연락 방법 질문이 남아 있어서 페이지가 항상 `Email`로 답을 보냄. 동의 문장(`CONSENT`)은 폼 선택지와 글자 하나까지 같아야 하므로 바꾸지 말 것
  - `assets/web/`: 가벼운 그림 (원본은 `assets/`에 그대로)
- **다음 할 일**:
  - `index.html` 안의 `NOTES`는 엔진에서 뽑은 글. 엔진 문구를 바꾸면 다시 뽑아야 함
  - 온라인 주보(`christ-umc-bulletin`)의 Connect Card에는 아직 문자 선택지가 있음

## 2026-12-19 (2차 — SundayKit Platform 연간 번들 `$99` 양방향 연결)
- **사용한 도구**: Antigravity, Aside Browser, Stripe MCP
- **바꾼 내용**:
  - `index.html` 가격 섹션 하단에 **SundayKit Plus Annual (`$200/yr`) 번들 시 Guest Welcome System `$99` 할인(Save `$100`)** 배너 카드 추가 (`https://sundaykit-platform.vercel.app/pricing?billing=annual&addon=guest` 및 홈 연결)
  - 결제 모달(`#checkoutModal`) 하단과 푸터에 SundayKit Platform 연동 링크 추가
  - 모바일(`390px`)·데스크톱(`1440px`) 가로 넘침 `0px` 재검증 완료
- **다음 할 일**:
  - Stripe 대시보드(상품 `prod_ViPpA8F7TEUUg5`)에서 `$199` 일회성 가격 및 단독 구매용 결제 링크 생성 후 `index.html`의 `STRIPE_PAYMENT_LINK` 교체 (기존 `$99` 가격 `price_1UgyzwH2WobK8SpfcPAM4l21`은 SundayKit 연간 번들용 `STRIPE_PRICE_GUEST_ANNUAL`로 유지)

## 2026-12-19
- **사용한 도구**: Antigravity, Aside Browser, Stripe MCP
- **바꾼 내용**:
  - `christ-umc.html`을 최신 7단계(30일) 구성 기반의 **안전한 외부 시연용 데모 페이지**로 전면 교체 (라이브 Google Form 전송 완전 차단, 데모 결과 시뮬레이션 카드 및 랜딩 복귀 배너 추가; 팀원용 `christumc/index.html`은 미변경)
  - `index.html` 모바일 가로 깨짐(`579px` → `375px` / `360px` 기준 `0px` 넘침) 전면 수정 및 `Included/Not included` 반응형 1단 전환 적용
  - 외부 고객용 상단 네비게이션 및 하단 CTA에서 내부 제작 도구(`studio.html`) 링크 제거, 하단 CTA에 교회 체크/인보이스 버튼 추가
  - 결제 버튼 클릭 시 Stripe 결제와 인보이스/체크 요청을 함께 고르는 모달로 통일하고, `mailto:` 무응답 위험을 막기 위해 Gmail 웹 바로가기 + 원클릭 복사 기능 추가
  - 히어로 영상 안내 문구 정비, Christ UMC 데모 안내 문구 보강, `Peace-of-Mind Setup Guarantee` 추가
  - `landing.html` 중복 소스를 `index.html` 자동 리디렉션 페이지로 단순화
- **다음 할 일**:
  - Stripe 라이브 계정에서 `$199` 원타임 결제 링크 생성 및 `index.html`의 `STRIPE_PAYMENT_LINK` 교체 (기존 `$99` 링크 비활성화 검토)
  - Stripe 비즈니스 표시명(`Guest Welcome System`) 및 Pastor TK Lee 프로필 사진/소개 보강 검토

## 2026-12-13
- **사용한 도구**: Antigravity
- **바꾼 내용**:
  - `index.html` 및 `landing.html`의 단품 가격을 `$99 (then $249)`에서 **`$199 (정가 $299 취소선 표기, Save $100)`**으로 일괄 업데이트
  - 3년 구독 비교 계산기(`y3 - 199`, 기본 `$1,601 saved`), 체크아웃 모달, 인보이스 메일 본문 및 메타 태그 가격 동기화
  - `christ-umc.html` / `christumc/` 파일은 건드리지 않음
- **다음 할 일**:
  - Stripe 대시보드에서 `$199` 결제 링크를 생성해 `STRIPE_PAYMENT_LINK` 상수 교체
