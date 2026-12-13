# STRUCTURE — lucentskin-sample (루센트 스킨 LUCENT SKIN)

배포: https://lucentskin-sample.lgt3232.workers.dev/ (Cloudflare Workers · 정적 자산)

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(CSS · JS · 햇빛 층 SVG 인라인) · 방향성 A 「Sunlit Beige」 | ✅ |
| ls-mark-ink-v01.png | 로고 LS 모노그램 추출(303×307 · 토프) | ✅ |
| ls-room1.webp · ls-room2.webp | 매장 사진 880×1100 (img 748115209 창가 · 765871863 관리실 · 가운데 4:5 크롭) | ✅ |
| ls-bodoni-v01.woff2 · ls-bodoni-i-v01.woff2 | Bodoni Moda 400 정자 · 이탤릭(opsz 28) 영문 서브셋 | ✅ |
| ls-pretendard-v01.woff2 | Pretendard 400–700 서브셋(화면 글자 + ASCII 전부 · R-99) | ✅ |
| og-ls-v01.jpg | 공유 이미지 1200×630(빛줄기 · LS · LUCENT SKIN) | ✅ |
| favicon-ls-v01.png | 파비콘 180×180(크림 바탕 LS) | ✅ |
| wrangler.toml | name = lucentskin-sample | 설정 |
| .assetsignore | .git · 문서 · img/ · _old 제외 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조
.sun(고정 햇빛 · 잎 그림자 층 · z-index -1) → 헤더(sticky · LS + LUCENT SKIN · 네이버 예약) → 히어로(가운데 · 투명 바탕) → #philosophy → #care(카드 3) → #foryou(5줄) → #room → #visit(정보 · 구글 지도) → 푸터 → 모바일 하단 바(네이버 예약 · 카톡 상담 · 전화). 섹션 내용은 반투명 크림 패널(.panel)

## 토큰
cream #F3EBE0 · ivory #FBF7F1 · silk #EADFCF · gold #A49074(장식) · taupe #7A664E(제목) · taupe-d #6E5A43(버튼) · ink #4A3F35 · body #5A4E43 · soft #6B5D4E · panel rgba(251,247,241,.82) · 모서리 2px
