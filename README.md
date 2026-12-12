# caveman.aikorea24.kr (aikorea24-caveman)

네안데르탈인 시점 텍스트 게임 정적 배포본.

- 원본 아카이브 레포 `prj1-aikorea24-caveman-archive-20261125` 는 `wrangler.jsonc` 1개만 남아 있어
  `public/` 이 유실된 상태였다(2026-12-12 확인). 빌드·배포 불가.
- 라이브 서빙본(자체 완결 단일 HTML + hero 이미지)을 그대로 `public/` 에 두고 배포한다.
- 외부 의존 CSS/JS 없음(모두 인라인) — 정적 자산 2개 규모라 스냅샷 유지 비용이 낮다.

## SEO/GEO (SEO-GEO-29)
- canonical, og:image, description 유지
- JSON-LD `@graph` = [WebSite, Organization]
- `/llms.txt` (text/plain), `/sitemap.xml`
