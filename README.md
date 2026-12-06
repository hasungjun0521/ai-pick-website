# AI PICK

상품 링크 하나 넣으면 AI 검색(ChatGPT, Gemini, Perplexity, 네이버 AI)에 인용될 만한 블로그 후기 초안 + 블로거 의뢰서까지 만들어 주는 서비스
→ 서비스 소개 사이트 + 판매자 콘솔 프로토타입

창업과 기술 팀 프로젝트 / 팀 GHOST / 2026.12

## 구성

- `index.html` 하나에 전부 들어 있음 (HTML/CSS/JS)
- 빌드 X, 별도 파일 존재 X

## 실행

- `index.html` 브라우저로 열면 끝
- GitHub Pages: Settings → Pages → `main` / `/ (root)`

## 페이지

| 주소 | 내용 |
| --- | --- |
| `#home` | 홈, 상품 링크 입력 |
| `#service` | 서비스 소개 |
| `#bloggers` | 블로거 매칭 |
| `#cases`, `#case-lumifit` | 고객 사례 |
| `#pricing` | 요금제 |
| `#app` ~ `#app-dashboard` | 판매자 콘솔 (링크 입력 → 후기 초안 → 블로거 선택·의뢰서 → 의뢰·발행 → 매출 확인) |

## 동작

- 링크 해석: 쇼핑몰, 상품번호, 검색어 추출 / 추적용 파라미터는 제거
- 후기 초안
  - AI API 연결 시 링크 기반으로 초안 자동 작성 가능함을 내부적으로 확인
  - Claude 아티팩트에서 열면 → Claude가 직접 작성
  - 일반 브라우저, GitHub Pages → 내장 템플릿으로 생성
- 진행 상태는 localStorage(`aipick-v3`)에 저장, "처음부터 다시" 누르면 초기화

## 참고

- 블로거, 고객 사례, 요금제, 성과 수치는 발표용 예시 데이터
