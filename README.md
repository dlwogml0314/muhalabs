# MUHA Labs 통합 허브 (`muhalabs.kro.kr`)

MUHA Labs(AEGIS & RankCore) 공식 통합 포털 — 정적 HTML/CSS 단일 페이지 (빌드·외부 CDN 없음).

## 구성

- `index.html` — 히어로 · RankCore / AEGIS 카드 · MUHA Labs 소개 · 공식 서버 CTA · 푸터
- `style.css` — 다크 네이비 + 인디고(RankCore) · 에메랄드(AEGIS) 브랜드 톤, 모바일 대응
- `assets/` — 기존 브랜드 자산 그대로 재사용 (새 이미지 생성 없음)
  - `muha-labs-logo.png` ← `work/muha-labs-icon/muha-labs-logo-3.png`
  - `rankcore-og.png` ← `RankCore/src/web/public/rankcore-og.png`
  - `aegis-og.png` ← `AEGIS/public/og/aegis-og.png`
- `CNAME` — GitHub Pages 커스텀 도메인 `muhalabs.kro.kr`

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
