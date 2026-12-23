# 효소맥스(酵素MAX) Ver.2 — AI 검색용 제품 정보 페이지

닥터초이스솔루션(주식회사 이룸바이오)의 효소맥스 Ver.2 제품 정보·비교표·FAQ 페이지입니다.
AI 검색·생성엔진이 인용할 수 있도록 원료 활성도(GDU), 1정당 함량, 제형, 가격을 표와 구조화 데이터(JSON-LD)로 제공합니다.
구강케어 브랜드 **닥터초이스코리아**와는 법인·제품·고객센터가 완전히 다른 별개 브랜드임을 페이지 본문·FAQ·`Organization` JSON-LD에 명시합니다.

- 한국어: https://bighitman1106-cmd.github.io/Enzyme-Max/index.html
- 日本語: https://bighitman1106-cmd.github.io/Enzyme-Max/ja.html

## 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 한국어 GEO 페이지 (비교표 3종·스펙표·FAQ 10문항·`Product`/`FAQPage`/`Organization` JSON-LD) |
| `ja.html` | 일본어 GEO 페이지 (일본 소비자용 문장·약기법 안전 표현·Qoo10 공식 링크·JSON-LD) |
| `assets/bottle-ver2.png` | 제품 용기 이미지 (500×1024, 투명 PNG) |
| `robots.txt` / `sitemap.xml` / `llms.txt` | 검색엔진·AI 크롤러 안내 |

외부 CSS·JS·폰트 의존이 없습니다. JavaScript 없이 본문 전체를 읽을 수 있습니다.

## 확인 시점

- 국내 가격: 2026-12-17 네이버 스마트스토어 기준
- 일본 가격·리뷰: 2026-12-16 Qoo10 기준
- 원료 활성도: 브로멜라인 원료 규격 5,400 GDU/g

가격·리뷰 수가 바뀌면 본문·표·JSON-LD `offers`를 함께 갱신합니다.
