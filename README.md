# MUHA Labs 통합 허브 (`muhalabs.kro.kr`)

MUHA Labs(AEGIS & RankCore) 공식 통합 포털 — 정적 HTML/CSS 단일 페이지 (빌드 없음 · 외부 자산은 Pretendard Variable 폰트 CDN jsDelivr 하나뿐).

## 호스팅

- **Vercel Hobby (무료)** 프로젝트 `muhalabs` ← 이 GitHub 저장소 `dlwogml0314/muhalabs` `main` 자동 배포
- DNS (내도메인.한국): **A `@` → `216.198.79.1`** + **TXT `_vercel` → `vc-domain-verify=muhalabs.kro.kr,f7ac3ebf46c14e450f60`**
- HTTPS: Vercel 자동 발급 (Google Trust Services, `CN=muhalabs.kro.kr`, ~2027-03-23) · http → https 308
- (GitHub Pages의 커스텀 도메인 인증서가 `bad_authz`로 막혀 Vercel로 서빙한다. GitHub Pages는 기본 주소 `dlwogml0314.github.io/muhalabs/`로만 남아 있다.)
- 도메인 만료: 2027-03-23 (내도메인.한국 `[수정]`에서 연장)

## 구성

- `index.html` — 히어로 · RankCore / AEGIS 카드 · Before→After 비교 · 작동 흐름 인포그래픽 2종 · 최신 명령어 한 장 요약 2종(접기/펼치기) · MUHA Labs 소개 · FAQ · 공식 서버 CTA · 푸터 (+ `<head>` SEO 메타·OG·JSON-LD Organizational/SoftwareApplication/FAQPage)
- `llms.txt` — AI 크롤러용 표준 요약(AI 검색 최적화, GEO). `/llms.txt`로 서빙, `index.html` `<link rel="alternate">`로 연결
- `robots.txt` — 전체 허용 + AI 검색 크롤러(GPTBot·OAI-SearchBot·ClaudeBot·PerplexityBot·Google-Extended 등) 허용 + Sitemap 안내
- `sitemap.xml` — 공개 페이지 URL(`2026-12-27` 기준)
- `style.css` — 다크 네이비 + 인디고(RankCore) · 에메랄드(AEGIS) 브랜드 톤, 모바일 대응
- `favicon.svg` · `favicon-16.png` · `favicon-32.png` · `favicon.ico` · `apple-touch-icon-180.png` · `icon-512.png` — 브랜드 팩 v7 허브 아이콘 세트(루트)
- `assets/muhalabs-og.png` — v7 OG 이미지 1200×630 (`og:image` · `twitter:image`)
- `assets/v7/` — `before-after-compare.png`, `aegis-ticket-flow.png`, `rankcore-sync-flow.png`, `aegis-commands-latest.png`, `rankcore-commands-latest.png`
- `assets/` — 이전 브랜드 자산 (새 이미지 생성 없음)
  - `rankcore-og.png` ← `RankCore/src/web/public/rankcore-og.png`
  - `aegis-og.png` ← `AEGIS/public/og/aegis-og.png`
  - (`muha-labs-logo.png` 는 v7 아이콘 적용 후 참조가 없어 2026-12-25 제거)

## 링크

| 대상 | 주소 |
|---|---|
| RankCore 대시보드 | https://rankcore.kro.kr |
| RankCore 초대 | https://discord.com/oauth2/authorize?client_id=1530130589062271006&permissions=8&scope=bot%20applications.commands&integration_type=0 |
| RankCore 약관·개인정보 | https://rankcore.kro.kr/terms · https://rankcore.kro.kr/privacy |
| AEGIS 대시보드 | https://aegisbot.kro.kr |
| AEGIS 초대 | https://discord.com/oauth2/authorize?client_id=1520676217798397993&permissions=8&scope=bot%20applications.commands&integration_type=0 |
| AEGIS 약관·개인정보 | https://aegisbot.kro.kr/terms · https://aegisbot.kro.kr/privacy |
| 공식 서버 | https://discord.gg/vA9V9wpdy6 |

내부 `/admin`·수치·비밀값은 넣지 않는다. 기존 `rankcore.kro.kr` · `aegisbot.kro.kr` 주소와 OAuth 콜백은 그대로 둔다.

## 검증·스크린샷

- `documents/muhalabs-hub-switcher-2026-12-23.png` — 허브(① ②) + RankCore 사이드바 스위처(③) · 개요 AEGIS 교차 카드(④) 라이브 검증 합본
- RankCore 커밋 `2d8a86f`(스위처·교차 카드·허브 링크) · `8f68050`(한디리 연동), `npm test` 400/400
