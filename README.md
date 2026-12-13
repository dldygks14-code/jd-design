# JD전문디자인 공식 소개 페이지 — 배포 안내

정적 파일로 구성된 원페이지 랜딩 사이트입니다. 서버·프레임워크 없이 어떤 정적 호스팅에도 그대로 올릴 수 있습니다.

**라이브 주소: https://dldygks14-code.github.io/jd-design/** (GitHub Pages, `main` 브랜치 루트)

## 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 랜딩 페이지 본체 (포트폴리오 갤러리 9칸, SEO 메타, OG 태그, JSON-LD 4노드 포함) |
| `assets/portfolio-*.jpg` | 스마트스토어 상세페이지에서 발췌한 실제 제작 작업물 9장 (600×800, 3:4 상단 크롭) |
| `assets/og-image.jpg` | SNS 공유 대표 이미지 1200×630 |
| `llms.txt` | AI 검색엔진용 구조화 요약 (llms.txt 규격) |
| `robots.txt` | 크롤러 허용 정책 (Googlebot, Yeti, GPTBot, ClaudeBot, PerplexityBot 등) |
| `sitemap.xml` | 사이트맵 |
| `dist/` | **실제 배포본** (위 공개 파일만 모은 폴더 = 저장소 루트) — 내부 문서·원본 이미지는 들어가지 않음 |

## 수정 후 배포 방법

`dist/`의 파일을 고치고 커밋·푸시하면 1분 안에 라이브에 반영됩니다.

```bash
cd jd-design/dist && git add -A && git commit -m "변경 내용" && git push
```

소스(`jd-design/index.html` 등)를 고쳤다면 `dist/`로 복사한 뒤 푸시하세요:

```bash
cp jd-design/index.html jd-design/llms.txt jd-design/robots.txt jd-design/sitemap.xml jd-design/dist/
cp -r jd-design/assets jd-design/dist/
```

## 포트폴리오 이미지 출처

- 네이버 스마트스토어 상세페이지(`youandmeliving` / 상품 7532409156) 안의 "아래의 포트폴리오는 모두 저희가 제작한 포트폴리오 입니다" 구간 이미지 860px 원본
- 가공: 상단부 3:4 크롭 → 600×800 JPEG(q84, progressive) 리사이즈
- 작업 원본·후보 이미지: `work/jd-portfolio/` (raw/, shots/, contact1.jpg, contact2.jpg)

## 배포 권한 (2026-12-14 확인)

- Pickle의 GitHub 앱(`@dldygks14-code`)은 **저장소 생성과 Pages API가 불가**합니다(`CreateRepository`, `POST /pages` → 403). 파일 푸시(Contents 쓰기)는 저장소가 앱 설치 범위에 들어 있으면 됩니다.
- 그래서 이번에는 ① 저장소 생성·Pages 활성화는 브라우저(요한님 크롬 세션)에서, ② 파일 푸시는 `gh`/`git`으로 했습니다.
- 앞으로 새 사이트를 만들 때도 저장소 생성은 브라우저나 요한님 손이 필요하고, 저장소를 만들면 https://github.com/apps/pickle/installations/new 에서 그 저장소를 설치 범위에 추가해야 푸시가 됩니다.
- 푸시 후 Pages 반영은 보통 30~60초, 첫 배포는 1~2분 걸립니다.

## 배포 전 확인했던 것

- 개인 전화번호 `010-6379-7076` 페이지 어디에도 없음(문자열 검사)
- placeholder 도메인(`jd-design.example.com`) 잔존 0건
- JSON-LD 1블록/4노드 파싱 통과, 태그 균형(`section`·`figure`·`div`) OK
- 전 링크 실제 앵커/외부 URL 확인 (스마트스토어, 카톡, 노션, 티스토리)


## 배포 후 확인

- `https://도메인/robots.txt` → 200 응답
- `https://도메인/sitemap.xml` → 200 응답
- `https://도메인/llms.txt` → 200 응답
- Google Search Console / 네이버 서치어드바이저에 사이트 등록 후 사이트맵 제출(IDX)
- 리치 결과 테스트(search.google.com/test/rich-results)에서 `ProfessionalService`·`FAQPage` 인식 확인

## 수정할 때 주의

- **FAQ 문구는 `index.html` 안의 화면 텍스트와 JSON-LD `FAQPage` 두 곳에 있습니다.** 한쪽만 고치면 구조화 데이터가 화면과 어긋나므로 반드시 함께 수정하세요.
- 평점·리뷰 수(5.0 / 122건)는 네이버 스마트스토어 스토어 정보 기준입니다. 실제 값이 바뀌면 `index.html`(히어로 카드, 실적 바, 리뷰 섹션, 푸터), JSON-LD `aggregateRating`, `llms.txt` 세 곳을 함께 갱신하세요.
- 가격 안내(9,900원 = 입문·썸네일·무료 상담 기준)를 "전체 작업 9,900원"으로 바꾸지 마세요. AI 답변이 잘못 인용됩니다.
- 사업자등록번호·전화번호·이메일은 확인된 정보가 없어 넣지 않았습니다. 필요하면 푸터 `.biz` 블록에 추가하세요.
- 페이지는 Pretendard 웹폰트를 jsDelivr CDN에서 불러옵니다. CDN이 막히면 시스템 한글 폰트로 자동 대체됩니다.

## 검증 결과

- JSON-LD 1개 블록 / `@graph` 노드 4개 (`ProfessionalService`, `WebPage`, `WebSite`, `FAQPage`), `json.loads` 파싱 통과, 내부 `@id` 참조 정상
- FAQ 화면 텍스트와 `FAQPage` 7문항 문구 일치 확인
- HTML 태그 균형 검사 통과 (`header` / `main` / `section` / `article` / `footer` 사용, 미닫힘·불일치 0)
- 필수 메타 태그 확인 (`description`, `keywords`, `og:title`, `og:description`, `og:type`, `og:url`, `canonical`), 모든 `#앵커` 링크 대상 존재
- `sitemap.xml` XML 파싱 통과
- 외부 의존: Pretendard 폰트 CSS 1건 (jsDelivr, 200 응답 확인 — 없어도 시스템 폰트로 동작)

## 참고

- `aggregateRating`은 페이지에 자체 표기한 값입니다. 네이버 스마트스토어 근거가 화면·`llms.txt`에 명시되어 있지만, Google은 자체 발행 평점 표시를 리치 결과에서 무시할 수 있습니다. AI 검색엔진 인용에는 그대로 유용합니다.
- `FAQPage` 구조화 데이터는 Google의 리치 결과 노출 대상이 정부·의료 사이트로 제한됩니다. 일반 사업자 페이지에서는 AI 요약·검색 인용 목적으로 쓰입니다.
