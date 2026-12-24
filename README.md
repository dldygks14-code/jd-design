# JD컴퍼니 (징검다리 컴퍼니) — 온라인 판매 원스톱 홈페이지 · 프롬프트 허브 (2.2)

정적 파일로 구성된 원페이지 허브입니다. 서버·프레임워크 없이 어떤 정적 호스팅에도 그대로 올릴 수 있습니다.

**라이브 주소: https://dldygks14-code.github.io/jd-design/** (GitHub Pages, `main` 브랜치 루트, HTTPS 강제 ON)

**2.2 메시지 리뉴얼(2026-12-23)**: JD Company = ‘징검다리 컴퍼니’ 브랜드 스토리와 B2B 핵심 메시지 — Hero “대표님은 좋은 제품만 만드세요. 온라인에서 파는 건 저희가 하겠습니다.”, 징검다리 컴퍼니 섹션(#bridge) 4카드, 하단 CTA “대표님 제품이 온라인에서 팔릴 자리, 함께 건너가 드리겠습니다.”, FAQ 2문항 추가, 무료 자료 20종.

**2.1 리뉴얼(2026-12-21)**: 애플급 타이포·모션·탈AI 디자인 전면 개편 — 퓨어 화이트/딥 블랙/서페이스 그레이 + 애플 블루 1색, 풀와이드 Hero 쇼릴 영상(실제 포트폴리오 15장 · 15초 무음 루프 · `assets/hero-showreel.mp4`), 스크롤 연동 Hero transform, **애플급 3줄 무한 모션 포트폴리오 월(72종 · 전체 보기 그리드 · 원본 라이트박스)**, 화이트/그레이 프롬프트 아코디언, 카드 그림자 제거·헤어라인 중심. 재사용 디자인 기준은 `work/jd-homepage/design-rules.md`.

## 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 홈페이지 본체 — Hero(메인 카피·1:1 무료 상담·진단 · 실제 포트폴리오·결과 보기) · 징검다리 컴퍼니(#bridge: 정체성 + 4가지 변화) · 성공 데이터(#proof: 지표·실제 구매평·**포트폴리오 월 72종 + 전체 그리드 + 원본 라이트박스**) · AI 원스톱 4단계 파이프라인(#services) · 프롬프트 복사함 12개(#prompts: 카테고리·검색·원클릭 복사·활용 팁) · 무료 자료 20종(#resources) · 인사이트(#insights) · 셀러 커뮤니티·FAQ(#community) · 무료 진단(#diagnose) · SEO 메타·OG·JSON-LD 4노드 |
| `assets/portfolio-wall/wall-NN.webp` | 스마트스토어 상세페이지에서 수집한 실제 제작 포트폴리오 72종 (640×853, 3:4 상단 크롭 WebP, 장당 약 41KB) — 모션 월 타일·그리드용 |
| `assets/portfolio-wall/full-NN.webp` | 같은 72종의 상세페이지 전체 원본 (848px 폭 WebP, 장당 약 75KB) — 라이트박스에서 스크롤해 전체 보기 |
| `assets/portfolio-*.jpg` | 기존 대표 9종 (600×800, 3:4 상단 크롭) — 삭제하지 않고 OG·JSON-LD·llms.txt 대표 이미지로 유지 |
| `assets/hero-showreel.mp4` | Hero 시네마틱 쇼릴 — 실제 포트폴리오 15장, 1600×900·30fps·15초 무음 루프, H.264 `yuv420p` `faststart`, 2.27MB (`make_showreel.py`로 재생성) |
| `assets/hero-showreel-poster.jpg` | 쇼릴 포스터(1600×900) — 자동재생 전·`prefers-reduced-motion` 정적 프레임 |
| `assets/og-image.jpg` | SNS 공유 대표 이미지 1200×630 |
| `ai-detail-page.html` | 실전 가이드 01 — AI 상세페이지 제작 (SEO/GEO 랜딩, Service·FAQPage·BreadcrumbList JSON-LD) |
| `smartstore-detail-page.html` | 실전 가이드 02 — 스마트스토어·쿠팡 상세페이지 제작 (전환 구조·검색 노출) |
| `brand-onestop.html` | 실전 가이드 03 — 중소기업·1인 브랜드 온라인 판로 원스톱 (발견·신뢰·전환, 3개월 로드맵) |
| `assets/guide.css` | 가이드 3종 공용 스타일 (index.html과 같은 색·타이포 토큰) |
| `llms.txt` | AI 검색엔진용 구조화 요약 (llms.txt 규격) |
| `robots.txt` | 크롤러 허용 정책 (Googlebot, Yeti, GPTBot, ClaudeBot, PerplexityBot 등) |
| `sitemap.xml` | 사이트맵 (루트·가이드 3종·llms.txt·og-image·soleus-pad 3개 URL) |
| `soleus-pad/` | 세코멘스 종아리 깔창패드 별도 서브페이지 (이 작업에서 내용 변경 없음) |

## 생성·수정 방법

`index.html` · `llms.txt` · `sitemap.xml`은 **빌드 스크립트**로 생성합니다. 원본 데이터는 `work/jd-homepage-data.json`(실측 수집본)입니다.

```bash
cd work/jd-homepage
python3 build_homepage.py          # → work/jd-design-repo/index.html · llms.txt · sitemap.xml 재생성
cd ../jd-design-repo
git add -A && git commit -m "변경 내용" && git push
```

- 프롬프트 문구·포트폴리오 필터·인사이트 요약·FAQ는 `work/jd-homepage/build_homepage.py` 안에 있습니다. 화면과 JSON-LD `FAQPage`가 같은 `FAQ` 배열을 쓰므로 한쪽만 어긋나지 않습니다.
- 포트폴리오 월 이미지는 `python3 work/jd-homepage/build_wall.py`로 다시 만듭니다(원본 `work/jd-homepage/portfolio_raw/idxNNN.*` → `assets/portfolio-wall/` + `work/jd-homepage/portfolio_wall.json` + 검수용 `portfolio_wall_sheet.jpg`).
- Hero 쇼릴은 `python3 work/jd-homepage/make_showreel.py`로 다시 만듭니다(실제 포트폴리오 월 15장만 사용, 텍스트·AI 합성 0건).
- 디자인 기준(탈AI 7가지·컬러/타이포/모션/컴포넌트 토큰)은 `work/jd-homepage/design-rules.md`에 정리되어 있습니다.
- 평점·리뷰 수(5.0 / 124건), 포트폴리오, 구매평 12건은 `work/jd-homepage-data.json`에서 읽어 옵니다. 값이 바뀌면 JSON을 갱신한 뒤 다시 빌드하세요.
- 푸시 후 GitHub Pages 반영은 보통 30~60초 걸립니다.

## 도메인 연결 시 (jdcompanydesign.com)

`CNAME` 파일은 도메인 DNS 연결이 준비된 뒤에만 추가하세요. (먼저 추가하면 현재 `github.io/jd-design/` 서브경로 배포가 깨집니다.)

1. `work/jd-homepage/build_homepage.py` 맨 위 `BASE = "https://dldygks14-code.github.io/jd-design/"` → `"https://jdcompanydesign.com/"` 한 줄만 바꾸고 다시 빌드 → 커밋·푸시
2. 저장소 루트에 `CNAME` 파일(`jdcompanydesign.com`) 추가 → 커밋·푸시
3. DNS: `A @ 185.199.108.153 / 185.199.109.153 / 185.199.110.153 / 185.199.111.153`, `CNAME www → dldygks14-code.github.io`
4. GitHub 저장소 Settings → Pages → Custom domain `jdcompanydesign.com` → Enforce HTTPS
5. `robots.txt`의 안내 주석 URL(사이트맵·llms.txt)은 필요 시 함께 수정

## 지키는 규칙

- **가격 표기 0건** — 상담 유도형. 상담 시 ① 판매 중인 상품 링크 ② 원하는 느낌·참고 링크 ③ 희망 일정.
- **개인 휴대폰 번호·옛 번호·닫힌 카카오 오픈채팅 링크 0건** — 문의는 카카오톡 채널 JD컴퍼니(`http://pf.kakao.com/_xoxhBQxj/chat`)와 네이버 스마트스토어 톡톡으로 통일.
- **가짜 후기·가짜 회원수·가짜 통계·가짜 커뮤니티 글 0건** — 구매평은 스마트스토어 원문 그대로, 커뮤니티는 "준비 중"을 솔직하게 안내.
- `soleus-pad/` 서브페이지와 `robots.txt`는 이 작업에서 건드리지 않습니다.

## 배포 후 확인

- `https://dldygks14-code.github.io/jd-design/` → 200
- `.../llms.txt`, `.../sitemap.xml`, `.../soleus-pad/` → 200
- 금지 문자열 grep 0건: `9,900` · `10만` · `30만` · `99만` · `150만` · `010-6379-7076` · `010-2652-2272` · `sM3fY0Qe`
- YouTube 톤 등록 시 Pretendard 웹폰트(jsDelivr CDN)가 막히면 시스템 한글 폰트로 자동 대체됩니다.

## 참고

- `aggregateRating`(5.0 / 124건)은 페이지에 표기한 값이며 근거는 네이버 스마트스토어 스토어 정보(2026-12-21 확인)입니다. Google 리치 결과는 자체 발행 평점을 무시할 수 있지만 AI 검색 인용에는 유용합니다.
- `FAQPage` 구조화 데이터는 AI 요약·검색 인용 목적으로 쓰입니다.
