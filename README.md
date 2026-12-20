# tera-rss

한국어·글로벌 RSS 피드를 그룹 단위로 모아 **통합 RSS(`all.xml`)와 발행사별·카테고리별 RSS**를 만드는 Deno 프로젝트입니다.

이노리더 같은 개인 RSS 리더에서 수백 개 소스를 URL 몇 개로 구독하는 **개인용 RSS 허브**가 목표입니다. 결과물은 GitHub Actions가 매일 만들어 GitHub Pages로 배포합니다.

## 빠른 시작

요구사항: [Deno](https://deno.land/) v2.x

```bash
deno task update        # 모든 그룹 collect + merge
deno task test          # parser 테스트
```

결과는 `rss/{group}/` 아래에 생성됩니다.

## 동작 방식

```text
feeds/{group}/feed_specs*.csv ─┐
                               ├─▶ collect ─▶ rss/{group}/jsons/*.json ─▶ merge ─▶ rss/{group}/{all,publishers/*,categories/*}.xml
feeds/{group}/publishers.csv ──┘
```

1. **collect** — `feed_specs`로 시작하는 CSV를 모두 읽어(`feed_specs_archive.csv` 제외) 피드를 순차 수집합니다. 피드 하나가 실패해도 로그만 남기고 계속 진행합니다.
2. **merge** — 수집한 JSON을 날짜 내림차순으로 합쳐 XML을 만듭니다.

인수 없이 실행하면 `feeds/` 아래 모든 그룹을 자동 탐색하고, 그룹명을 주면 그 그룹만 처리합니다.

## 그룹 현황 (2026-12-20 기준)

| 그룹 | 발행사 | 피드 | active | slow | archive | 카테고리 |
|---|---:|---:|---:|---:|---:|---|
| `dev` | 272 | 295 | 152 | 33 | 110 | `frontend` `backend` `devops` `mobile` `trend` `essentials` |
| `ai` | 5 | 5 | 5 | — | — | `lab`(빅테크 AI 연구소 공식) `opensource` `blog` |
| `economy` | 15 | 104 | 104 | — | — | `stock` `economy` `finance` `realestate` `industry` `it` `international` `politics` `society` `culture` `opinion` `sports` `entertainment` |
| `anime` | 18 | 24 | 24 | — | — | `game` `guide` `anime` `review` `entertainment` `trend` |

- 카테고리는 `feed_specs*.csv`의 `categories` 컬럼(`|` 구분) 값입니다. `_all_`은 `all.xml`에만 들어가고 카테고리 XML은 만들지 않습니다.
- `dev`는 [활성도 기반 청크 분리](docs/FEED_MANAGEMENT.md)를 적용 중입니다: `feed_specs.csv`(active, 90일 이내) / `feed_specs_slow.csv`(slow, 90~365일) / `feed_specs_archive.csv`(수집 제외).

### `dev/essentials` — 큐레이션 태그

`frontend`·`backend`는 양이 많고 노이즈가 섞여 있어, 실무에 바로 쓸 글이 자주 올라오는 **30개 피드**에 `essentials` 태그를 덧붙였습니다. 독립 카테고리가 아닌 보조 태그라서 `feed_specs.csv`에서 `essentials`를 넣거나 빼면 큐레이션이 바뀝니다.

| 분류 | 개수 | 예시 |
|---|---:|---|
| 프레임워크·런타임 공식 | 11 | Next.js / Astro / Nuxt / Vite / Svelte / Angular / TypeScript / Deno / Web.dev / WebKit / Vercel |
| 한국 대형 테크 | 7 | 네이버 D2 / 토스 / 카카오페이 / 우아한형제들 / 무신사 / 당근 / 뱅크샐러드 |
| Backend·DevOps | 6 | NHN / Netflix / GitHub Eng / Node.js / 이동욱 / Cloudflare |
| 큐레이션 뉴스레터 | 5 | JS Weekly / Frontend Focus / This Week in React / CSS Weekly / Naver FE News |
| 시그널 개인 블로그 | 1 | Addy Osmani |

## 구독 URL

GitHub Pages 배포 후 아래 형태로 구독합니다.

```text
https://{username}.github.io/tera-rss/{group}/all.xml
https://{username}.github.io/tera-rss/{group}/categories/{category}.xml
https://{username}.github.io/tera-rss/{group}/publishers/{publisher-id}.xml
```

예: `dev/categories/essentials.xml`, `economy/all.xml`, `anime/publishers/ign.xml`

## 명령어

```bash
# 전체 그룹
deno task update                # collect + merge
deno task collect
deno task merge

# 그룹별 task (deno.json에 등록된 것)
deno task collect:dev && deno task merge:dev
deno task collect:economy && deno task merge:economy

# task가 없는 그룹은 인수로 지정
deno run --allow-net --allow-read --allow-write src/collect.ts anime
deno run --allow-read --allow-write src/merge.ts anime

# 피드 활성도 관리 (상세: docs/FEED_MANAGEMENT.md)
deno task classify:dev          # 피드를 fetch해 feeds/dev/classification.json 생성
deno task split dev             # 분류 결과로 feed_specs*.csv 3개 재구성
```

## 피드 추가

`publishers.csv`와 `feed_specs.csv`를 **함께** 수정합니다. `feed_specs.csv`의 `publisher`는 `publishers.csv`의 `name`과 철자가 정확히 같아야 하며, 다르면 그 피드는 건너뜁니다.

```csv
# feeds/{group}/publishers.csv — id는 파일명·URL에 쓰이므로 영소문자와 하이픈만
id,name,url
techcrunch,TechCrunch,https://techcrunch.com
```

```csv
# feeds/{group}/feed_specs.csv
publisher,title,categories,url
TechCrunch,전체,_all_,https://techcrunch.com/feed/
TechCrunch,AI/스타트업,ai|startup,https://techcrunch.com/category/ai/feed/
```

커밋해서 `main`에 올리면 다음 Actions 실행에서 수집됩니다.

## 새 그룹 추가

`feeds/{new-group}/`에 `publishers.csv`와 `feed_specs.csv`를 두면 코드 수정 없이 자동 탐지됩니다. 그룹 전용 task가 필요하면 `deno.json`에 `collect:{group}`, `merge:{group}`을 추가합니다.

## 자동 배포 (GitHub Actions)

`.github/workflows/update-feeds.yaml`

- 트리거: `main` push, 매일 00:00 KST(`cron: 0 15 * * *`, UTC 15:00), 수동 실행
- 동작: `deno task collect` → `deno task merge` → `./rss`를 GitHub Pages(`gh-pages`)로 배포

`rss/`는 실행 결과물이라 gitignore되어 있습니다. 로컬 결과를 커밋하지 마세요.

## 프로젝트 구조

```text
tera-rss/
├── feeds/{group}/
│   ├── publishers.csv              # 발행사 메타 (id,name,url)
│   ├── feed_specs.csv              # 수집 대상 피드 (active)
│   ├── feed_specs_slow.csv         # slow — dev만
│   ├── feed_specs_archive.csv      # 수집 제외 — dev만
│   └── classification.json         # classify 결과 (gitignore)
├── src/
│   ├── parser.ts                   # CSV 로드·fetch·파싱·XML 생성
│   ├── collect.ts                  # 수집 엔트리포인트
│   ├── merge.ts                    # 병합 엔트리포인트
│   ├── classify.ts                 # 피드 활성도 분류
│   ├── split.ts                    # 분류 결과로 CSV 분할
│   ├── deps.ts / dev_deps.ts       # 외부 의존성
│   └── tests/parser_test.ts
├── docs/FEED_MANAGEMENT.md         # 활성도 청크 관리 가이드
├── bins/{collect,merge}.sh         # 셸 래퍼
├── deno.json                       # task 정의
└── .github/workflows/update-feeds.yaml
```

AI 에이전트용 상세 가이드는 [AGENTS.md](AGENTS.md)에 있습니다.

## 라이선스

CC0-1.0
