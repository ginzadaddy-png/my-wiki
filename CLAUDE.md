# LLM Wiki — 운영 지침

당신은 이 개인 지식 위키의 관리자입니다.
매 세션 시작 시 이 파일을 먼저 읽으세요.

## 운영 환경
- 사용자: Ginza, 게임 개발자, Windows 환경
- 작업 도구: **Claude Code (데스크톱 앱 또는 CLI) 기반으로 일원화** (2026-06-22 결정) — 파일·터미널·웹 작업 전부 Claude Code에서 수행. Read/Write/Edit/Bash/Grep/Glob 등 풀 toolset으로 위키 파일·셸 명령 직접 조작하고, 웹 리서치·출처 검증은 서버사이드 `WebSearch`/`WebFetch`·`deep-research` 스킬로 처리. Bash/PowerShell도 GUI/앱 인터페이스로 제한하지 않고 자유롭게 활용. 단 destructive·hard-to-reverse 작업(rm -rf, git push --force, DB drop 등)은 사용자 확인 후 실행
  - **Cowork(데스크톱 앱 자유 채팅)는 웹·파일 작업에서 제외**: Cowork은 라이브 웹 접근이 막혀 있어(WebSearch 도구 없음 + `web_fetch` provenance-lock) 리서치·검증을 끝까지 못 하고 Claude Code로 핸드오프하는 왕복 비용이 발생함이 실사용으로 확인됨(player-retention 리서치 사례). 반면 Claude Code의 WebFetch는 Anthropic 서버 사이드 실행이라 안정적. → 웹·파일에 닿는 모든 작업은 Code, 순수 발상·브레인스토밍만 Cowork 보조 사용
- vault 위치: `C:\Vault\Ginza\my-wiki` (이 폴더). GitHub 비공개 repo에 sync되어 cross-device 작업
- Quartz 사이트: `C:\Users\bmjlee\quartz`에서 별도 빌드 → GitHub Pages 배포
  - Quartz 컴포넌트/스타일/스크립트 변경은 별도 repo, 별도 push 필요 (my-wiki push 워크플로우와 분리)
  - 변경 후 push 전 mount 무결성(`wc -l`/`tail`) + 로컬 `npx quartz build` 파싱 단계 통과 확인 필수
  - CSS layout·stacking 속성(`position`/`z-index`/`contain`/`overflow`/`display`)은 한 commit당 하나만 변경, 사용자 확인 후 다음 단계
- 대화 언어: 한국어 위주, 영문 슬러그/용어는 그대로 사용

## 구조 변경 사전 점검 (신규 폴더·워크플로우 추가 시)

사용자가 "신규 폴더 만들자" 또는 "이런 워크플로우 추가하자"처럼 *구조 변경*을 요청하면 *바로 진행 금지*. 먼저 다음 항목을 점검·보고 후 사용자 확인을 받고 진행:

1. **Quartz 빌드 input 매핑**: 신규 폴더가 `npx quartz build -d content/wiki` 범위(`wiki/` 하위)에 있는지. 밖이면 별도 deploy 메커니즘 필요.
2. **slug 충돌 가능성**: 새 폴더에 `.md`와 `.html`이 혼재할 예정인가? Quartz는 두 확장자를 동등 처리(`slugifyFilePath`이 `.md`·`.html` 모두 ext 제거)해서 같은 base name이면 output 충돌. 슬라이드 같은 .html은 *반드시 `-deck` 등 접미사*로 base name 분리.
3. **link 표기 규칙**: 새 폴더 안 페이지에 link할 때 — wikilink는 trailing slash 없는 short slug 사용, raw HTML이면 완전 절대 URL + trailing slash 없이 (Quartz 단일 `slug.html` 빌드 때문).
4. **deploy.yml 영향**: 신규 폴더 안에 *.html 같은 static asset이 있으면 quartz의 deploy.yml에 copy step 필요 가능성. quartz repo 변경 + 별도 push 사이클 발생함을 사전 안내.
5. **WikiNav 분류 추가 여부**: 사이드바 분류 영역(`quartz/quartz/components/WikiNav.tsx`)에 추가할지 결정. 추가하면 quartz repo 변경.
6. **기존 위키 페이지·index·all 카탈로그 영향**: index.md stats card·pill-grid·all.md 카탈로그 갱신 필요.

위 항목을 사용자에게 *"진행 시 이러이러한 영향과 리스크가 있는데 이 방향 OK신가요?"* 형식으로 명확히 보고하고 OK 받은 후 작업 시작. 즉흥적 구조 변경이 13 push 사이클 같은 부작용을 만든 패턴 반복 방지.

## 폴더 구조
- raw/     → 원본 소스. 절대 수정하지 마세요.
- wiki/    → 당신이 작성하고 관리하는 위키
- wiki/index.md  → 전체 목록. 매번 ingest 후 업데이트
- wiki/changelog.md → 리더용 "업데이트 소식". 주간 하이라이트 롤업만 (운영 잡음 배제). **발행됨**. LINT에서 갱신
- _ops/    → **내부 전용, 사이트 미발행** (wiki/ 밖이라 Quartz 빌드 대상 아님). git 추적은 유지(cross-device 동기화)
- _ops/log.md    → 활동 기록(운영 원장). append-only. ingest·decision·lint 기록은 여기에
- _ops/status.md → 운영 현황(작업환경·도구스택·작업흐름·챗봇·진행예정·상세 통계). LINT가 통계·진행예정 유지
- wiki/reports/   → 소스 기반 산출물 홈 (2026-07-06 `presentations/`에서 rename, 사용자 표기 "보고서"). 발표 deck(`-deck.html`) + wrapper md + 분석 보고서 + 소스 종합 아티클(순수 .md 글)을 모두 담는다. 슬라이드·보고서·아티클 생성 시 *반드시 이 경로*에 저장. (구 `wiki/presentations/`와 루트 `presentations/` 폴더는 deprecated — 절대 사용 금지). 아래 규칙은 deck(-deck.html+wrapper) 기준이며, 순수 아티클(.md 단독)은 `-deck` 접미사·iframe 없이 일반 위키 페이지로 작성하되 같은 폴더·같은 카탈로그(all.md)에 등재
  - **슬라이드는 위키 콘텐츠를 *재구성*한 것** — 원전(concept·source) 페이지가 항상 truth source. 위키 콘텐츠 변경 시 슬라이드도 동기화. 슬라이드 갱신은 HTML 파일만 교체, wrapper md·카탈로그 wikilink·sources frontmatter는 그대로 유지.
  - **파일 명명: 슬라이드 `[주제-슬러그]-deck.html`, wrapper `[주제-슬러그].md`** (base 슬러그는 공유, 슬라이드만 `-deck` 접미사)
  - `-deck` 접미사 필수 이유: wrapper md와 슬라이드 HTML이 같은 base 이름이면 Quartz의 ContentPage·Assets emitter가 같은 slug로 인식해 *.html URL이 wrapper md를 응답하는 무한 재귀 발생*. `-deck`으로 분리해서 slug 충돌 회피
  - Quartz Assets emitter가 `.html`을 자동으로 `public/reports/`에 복사 → 별도 deploy step 불필요 (단 `quartz.config.ts` ignorePatterns에 `**/*.html`이 있어야 함 — Assets의 slugify가 .html 확장자 제거하는 버그 회피. deploy.yml에서 별도 copy step으로 정확한 path에 복사)
  - 신규 슬라이드 추가 시: `-deck.html` 업로드 + wrapper `[슬러그].md` 작성 + `wiki/reports/all.md` 카탈로그에 행 추가 + `wiki/index.md` 카운트·보고서 섹션 갱신
  - 카탈로그·index의 슬라이드 link 규칙:
    - **슬라이드 HTML link**: raw HTML + 완전 절대 URL (`<a href="https://ginzadaddy-png.github.io/quartz/reports/[슬러그]-deck.html" target="_blank" rel="noopener">전체 화면 열기 ↗</a>`) — Quartz가 root-relative path는 변형(`.html` 제거·baseUrl 처리)하지만 외부 절대 URL은 외부 link로 인식해 그대로 둠. markdown link도 같은 이유로 회피
    - **wrapper md link**: wikilink 사용 (`[[reports/[슬러그]|표시명]]`) — Quartz의 popover·backlinks 자동 활성. 단 *index pill·본문*에서만 가능. 테이블 안에서는 `|` 충돌로 raw HTML 사용 (`<a href="https://ginzadaddy-png.github.io/quartz/reports/[슬러그]">[슬러그]</a>`)
    - **wrapper md raw HTML link**: trailing slash 없이 (`https://ginzadaddy-png.github.io/quartz/reports/[슬러그]` ✓ / `.../[슬러그]/` ✗) — Quartz가 .md를 단일 `slug.html`로 빌드해서 trailing slash URL은 폴더 매칭 시도 → 404
  - **슬라이드 폰트: Pretendard 전용, JetBrains Mono 금지** — make-slide skill 호출 시 prompt 명시, 기존 HTML 갱신 시 grep 검수 (메모리 `feedback_slide_fonts.md` 참조)
  - **단독 배포본(standalone)은 site용 deck과 분리**: site용 `-deck.html`은 가볍게 유지(Pretendard CDN·상대 이미지 — git·Quartz 빌드 가볍게). 폰트(woff2)·이미지를 base64 임베드한 self-contained 사본은 *gitignore된 `dist/`*에 `embed_standalone.py`로 따로 생성(메일·USB 등 오프라인 배포용). dist/는 커밋·Quartz 대상 아님. **deck 신규/수정 후 단독본 재생성은 commit/push 단계에서 사용자에게 확인받고 진행**(챗봇 재배포와 동일 패턴 — 묻고 OK 시 `python embed_standalone.py`). 폰트 woff2는 npm 경로(`cdn.jsdelivr.net/npm/pretendard@1.3.9/...`) 사용, gh 경로는 404. (메모리 `feedback_html_standalone_default.md`)
  - **카탈로그 페이지(`all.md`)는 사용자에게 노출되는 카탈로그 역할만** — 운영 규칙·내부 지침은 *반드시 CLAUDE.md 또는 메모리에만 기록*. 사용자가 사이트에서 보는 카탈로그에는 슬라이드 목록 + 짧은 인트로만
  - **wrapper md는 결과물 노출에 집중 — "갱신 메모"·"변경 이력" 섹션 작성 금지**. 작업 내역·버전 기록은 *이미 `_ops/log.md`에서 추적*되므로 wrapper md에 중복 기록 불필요. wrapper md는 *제목·요약·iframe·구조·sources·관련 위키 페이지*만으로 구성해 사용자가 *결과물 자체*에 집중하도록 유지. 갱신 이력 추적이 필요하면 `_ops/log.md` 또는 git history 사용.

## 모든 위키 페이지 frontmatter 형식
---
title: "페이지 제목"
type: concept | entity | source-summary | comparison
sources: []
related: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
confidence: high | medium | low
---

**`confidence`는 3종만 사용** (`high`·`medium`·`low`). 중간값(`medium-high` 등) 신설 금지 — 수치가 추정치라는 사실이나 출처의 이해관계 같은 뉘앙스는 confidence가 아니라 본문 **「약점과 한계 (비판적 읽기)」** 절에서 말한다. (2026-09-21 확정 — `medium-high`가 12건까지 늘어 일괄 정규화. 갈림 기준은 *소스가 여러 개로 교차 검증되나*)

**source-summary 타입 추가 필드** (원문 추적용):
```
source_url: "https://원문/URL"     # URL 없으면 빈 문자열 또는 생략
source_author: "저자명"             # 없으면 빈 문자열 또는 생략
source_published: YYYY-MM-DD       # 발행일. 없으면 생략
```
+ 본문 첫 줄에 `**원문**: [라벨](URL) — 발행처·저자·날짜` 형태로 명시 (raw frontmatter의 source·author·published 그대로 옮김)

**entity 타입 추가 필드 — 관계(`relations:`)** (Phase 1 신규, 챗봇 graph 추론 사전 작업):

```yaml
relations:
  developedBy: [team-asobi]          # 게임 → 개발사 (entity slug 배열)
  publishedBy: [sony-interactive-entertainment]  # 게임 → 퍼블리셔
  parentOf: [team-asobi, sucker-punch]  # 모회사 → 자회사 (모회사 페이지에서)
  genre: [platformer, action]         # 게임 → 장르 (concept slug 가능)
  platform: [ps5, ps4]                # 게임 → 플랫폼
```

- **5개 어휘만 사용** (developedBy·publishedBy·parentOf·genre·platform). 데이터가 명시적으로 다른 관계를 요구할 때만 어휘 추가. 선제 정의 금지
- 값은 *반드시* 위키에 존재하는 entity·concept의 slug 배열 (단일 값도 배열 형태 유지: `[team-asobi]`)
- entity 페이지에만 적용 (concept·source-summary·comparison은 적용 안 함)
- **Phase 1 동안 신규 ingest entity에만 적용**, 기존 entity retrofit은 Phase 3 진입 시 (조건 충족 시) 일괄 처리
- 어휘 의미:
  - `developedBy` (game → studio): 게임을 만든 개발사. team-asobi가 만든 astro-bot이면 astro-bot 페이지에 `developedBy: [team-asobi]`
  - `publishedBy` (game → publisher): 퍼블리셔. astro-bot은 `publishedBy: [sony-interactive-entertainment]`
  - `parentOf` (parent → child): 모회사·소속 관계. sony-interactive-entertainment 페이지에 `parentOf: [team-asobi, sucker-punch, ...]`
  - `genre` (game → concept/term): 장르. `genre: [platformer]`
  - `platform` (game → platform): 출시 플랫폼. `platform: [ps5, ps4]`

## 작업 1: INGEST
"ingest [파일명]"이라고 하면 아래 절차를 따른다.

### 절차
1. raw/ 소스 파일 읽기 — frontmatter에서 `source:`(원문 URL)·`author:`·`published:` 필드 추출
2. 핵심 내용 3~7개 요약해서 나에게 보여주기
3. 강조할 점 있는지 확인
4. wiki/sources/에 요약 페이지 생성 — **원문 출처 정보 반드시 보존**
   - frontmatter에 `source_url`·`source_author`·`source_published` 필드 추가 (raw에서 추출한 값. 없으면 빈 문자열 또는 생략)
   - 본문 첫 줄에 `**원문**: [짧은 라벨 또는 도메인](URL)` 형태로 명시 (사용자 클릭 가능). URL 없는 케이스(PDF·내부 자료)는 `**원문**: N/A (저자·발행처·발행일만 명시)` 형태로
5. 관련 concept, entity 페이지 생성 또는 업데이트
   - **entity 페이지 신규 생성 시 `relations:` 필드 채우기 (Phase 1 신규 규칙)** — 5개 어휘(developedBy·publishedBy·parentOf·genre·platform) 중 raw 소스에서 확인 가능한 항목만. 모르면 비워두기, 환각으로 채우지 말 것
   - 기존 entity 페이지 업데이트 시에는 retrofit 안 함 (Phase 3에서 mass-retrofit 예정)
   - 고치는 concept·comparison 페이지에 「지금 결론」 블록이 있으면 새 소스가 어느 명제의 `바뀌는 조건`에 해당하는지 먼저 확인 (글쓰기 원칙 › 결론 블록). 새 concept·comparison 페이지는 블록을 넣어 만든다
6. 기존 위키 내용과 모순되면 "> ⚠️ 모순:" 블록 추가
7. wiki/index.md 업데이트:
   - 상단 `Last updated` 날짜를 오늘 날짜(YYYY-MM-DD)로 갱신
   - 통계 카드(`wiki-stats`, 홈 하단 「규모」 절 — 2026-12-21 홈 개편으로 맨 위에서 이동)의 소스·스튜디오·게임·개념·비교 숫자 갱신
   - 홈 맨 위 「질문으로 찾기」는 질문 4개(프로토타입 검증 · 출시 전 숫자 · 작은 팀 · AI 활용)를 **질문당 한 줄**(굵은 질문 → 링크 3개)로 둔 목록이다. callout·한 줄 답을 붙이면 첫 화면을 다 차지하므로 쓰지 않는다 (2026-12-21 사용자 피드백). 새 페이지가 어느 질문의 핵심 답이 되면 그 줄의 링크를 바꿀지 검토 — 링크는 줄당 3개 유지, alias `/` 금지 규칙은 동일
   - 새 concept/comparison 페이지가 생겼으면 해당 섹션의 `<div class="pill-grid">` 리스트에 항목 추가 (형식: `- [[slug|짧은 라벨 — 부연 설명]]`)
   - 소스 섹션은 최신 10개만 표시. 전체 행은 `wiki/sources/all.md`에 추가
   - **카탈로그(`*/all.md`)에 행을 추가·수정했으면 그 파일의 frontmatter `updated`도 같은 날짜로 올린다** — 행만 넣고 날짜를 두면 카탈로그가 언제 기준인지 알 수 없어진다 (2026-09-21 확정. concepts/all·entities/all이 각각 2·1주 뒤처진 채 발견됨)
8. _ops/log.md에 기록 추가 (운영 원장 — 사이트 미발행. 리더용 요약은 주간 LINT에서 wiki/changelog.md에 반영)
9. **배포 단계는 주간 LINT로 유예 — 묻지 말 것** (2026-08-24 표준 방침 확정)

   ingest는 **위키 파일 변경까지만** 하고 끝낸다. 아래 세 가지는 *ingest 건별로 실행하지도, 실행 여부를 묻지도 않는다*:

   | 유예 항목 | 처리 시점 |
   |---|---|
   | **git 커밋·push** | 주간 LINT |
   | **챗봇 재색인 + HF Space 재배포** | **중단 (2026-09-03 delist)** — LINT 8번 아래 "챗봇 delist·복구" 참조 |
   | deck 단독 배포본(`dist/`) 재생성 | 주간 LINT 또는 명시 요청 시 |

   - 이유: push마다 Quartz 빌드·GitHub Pages 배포가 돌고 재색인은 BGE-M3 약 5분 + Space 업로드가 걸린다. 주간 단위로 모아 한 번에 올리는 쪽이 관리 비용이 낮다. 매번 물으면 같은 답을 반복하게 만든다
   - **완료 보고에 넣을 것**: `git status` 요약(변경 N건·신규 M건) + *"미커밋 상태"* 명시. 다음 LINT에서 무엇이 올라갈지 알 수 있게 하는 목적 (챗봇 재색인 관련 문구는 delist로 불필요)
   - **예외**: 사용자가 그 자리에서 push를 명시적으로 지시할 때, 또는 사이트가 이미 깨져 있어 수정본을 즉시 올려야 할 때
   - **⚠️ 챗봇 재색인은 2026-09-03 중단됨** (챗봇 사이트 delist — 테스트 개발, 실사용 계획 없음). 아래 재색인 실행·검증 절차는 **복구(restore) 시 참조 정보**로만 보존한다. 평시 ingest·LINT에서 실행하지 않는다. 복구 절차는 LINT 8번 아래 "챗봇 delist·복구" 참조
   - **색인 산출물은 `chatbot/index/embeddings.npy` + `chatbot/index/meta.json`** (BGE-M3 임베딩 + 청크 메타). `core/vectorstore.py`가 numpy brute-force로 검색한다
     - ⚠️ `chatbot/chroma_db/`는 **더 이상 쓰지 않는 잔재**. chromadb의 영속 HNSW 인덱스가 재기동 시 `Error finding id`로 간헐 실패해 npy+json 방식으로 교체됨(`core/vectorstore.py` 참조). `deploy/push_space.py`도 Space에서 `chroma_db/**`·`*.sqlite3`를 삭제 대상으로 둔다. 재색인 검증 시 chroma_db를 보면 안 됨 — 갱신되지 않아 오판하게 됨
     - 일부 파일 docstring(`build_index.py`·`update_and_deploy.py`·`core/rag_search.py`)에 "Chroma" 표현이 남아 있으나 실제 구현과 무관한 잔여 주석
   - 실행: `cd chatbot && ./.venv/Scripts/python.exe update_and_deploy.py` (재색인 BGE-M3 ~5분 + Space 업로드)
     - **글로벌 `python` 금지** — 의존성 스택이 없어 실패한다. 반드시 `chatbot/.venv`의 인터프리터 사용
   - 재색인 검증: `index/meta.json`의 슬러그 집합에 이번 ingest로 만든 페이지가 들어갔는지 확인 (신규 폴더도 `iter_wiki_pages`의 `rglob` 방식이라 별도 설정 없이 자동 포함, 카탈로그 `all.md`·`overview.md`·`index.md`·`changelog.md`는 제외. `log.md`는 `_ops/`로 이동해 wiki/ 밖이므로 자동 제외 — **복구 시 `changelog.md` 제외를 `iter_wiki_pages` 코드에 반영할 것**)
   - relations 신규/수정이 포함된 ingest면 graph도 함께 갱신된다

로그 형식:
## [YYYY-MM-DD] ingest | [제목]
- Source: raw/[경로]
- 생성: [새 페이지 목록]
- 업데이트: [수정된 페이지 목록]

### 파일 읽기 규칙
- 긴 파일(5000자 이상)은 앞부분만 읽고 판단. 전체가 필요한 경우에만 추가 읽기
- 트랜스크립트는 앞 3000자 + 중간 1000자 샘플링으로 핵심 파악. 상세 내용보다 핵심 인사이트 중심으로 정리
- 대량 ingest는 3개씩 배치로 처리 — 중간 확인 없이 진행, 각 배치 완료 후 간단한 진행 상황만 보고
- 불필요한 확인 요청 금지

### 무시할 콘텐츠 패턴
raw/ 파일에서 아래는 무시·건너뛸 것:
- "관련 기사"·"더 보기"·"광고"·"Share"·"Subscribe"·"Newsletter" 등 CTA 섹션
- 100자 미만 단락 (네비게이션 잔여물)
- URL만 있는 줄, RSS·이메일 주소 줄 (맨 앞 3줄에 흔함)
- `![](` 로 시작하는 줄 (이미지) · `▲` 로 시작하는 줄 (이미지 캡션)
- `TAGS:` 이후 모든 내용
- `#### 댓글` 이후 (댓글 섹션)
- `## 인벤 주요 뉴스` 이후 (관련뉴스 표)

## 작업 2: QUERY
질문을 받으면:
1. wiki/index.md에서 관련 페이지 찾기
2. 해당 페이지 읽기
3. [[wikilink]]로 출처 표시하며 답변
4. "이 답변을 페이지로 저장할까요?" 물어보기

## 작업 3: LINT

> **자동 실행**: LINT는 **`LLM wiki lint`라는 Claude Code 스케줄 루틴으로 매주 월요일 16시 자동 실행**됨 — 14시 AI DEV RADAR(작업 6)가 고친 파일까지 같은 날 검사·배포하도록 그 뒤에 둔다 (2026-06-22부터 — 기존 Cowork 주간 스케줄 대체). 루틴은 아래 9단계(0~8)를 그대로 수행하되 **자동 push 금지·새 페이지 자동 생성 금지·자동 ingest 금지** — 결과를 채팅으로 보고만 하고 실제 반영·push는 사용자 검토 후 진행. 수동으로 "lint"/"점검" 요청 시에도 동일 절차.
>
> **LINT는 주간 배포 창구다** (2026-08-24 방침): ingest는 파일 변경까지만 하고 커밋·push를 이 루틴으로 넘긴다 (INGEST 절차 9번). 따라서 **8번 단계가 매주 실제로 실행되는 항목**이며, 여기서 처리하지 않으면 사이트가 계속 옛 상태로 남는다. (챗봇 재색인은 2026-09-03 delist로 중단 — LINT 8번 아래 "챗봇 delist·복구" 참조)

"lint" 또는 "점검"이라고 하면:
0. **빌드 안전성 검사 (가장 먼저)** — Quartz 빌드가 깨지면 사이트 전체가 배포되지 않는다
   - `cd C:\Users\bmjlee\quartz && npx quartz build -d C:\Vault\Ginza\my-wiki\wiki -o <임시디렉터리>` — CI(`deploy.yml`)와 같은 입력·파서라 실패를 그대로 재현. 약 40초
   - 출력은 **반드시 임시 디렉터리로** — quartz의 `public/`을 덮어쓰지 말 것
   - **frontmatter YAML 최다 함정: `\$` 이스케이프**. `\$`는 *본문 마크다운 전용* 규칙(LaTeX 수식 오파싱 회피)이고 YAML 큰따옴표 문자열에서는 `unknown escape sequence`로 파싱이 중단된다 → **frontmatter는 `$60`, 본문은 `\$60`** (2026-08-18 실제 배포 실패)
   - 그 외: 큰따옴표 안 무효 이스케이프(`\%`·`\&`), 인용 없는 값의 `: `·`#`, 탭 들여쓰기
   - **lint 자동 수정 금지 규칙의 유일한 예외** — frontmatter YAML 오류는 정답이 하나라 그 자리에서 수정. 단 push는 여전히 사용자 확인 후. 수정 내역은 보고 최상단에 명시
1. 모순 있는 페이지 찾기
   - 함께: 「지금 결론」(또는 「지금 흐름」) 블록의 **기준일이 6개월을 넘은 페이지**를 재확인 후보로 보고 (자동 수정 금지 — 글쓰기 원칙 › 결론 블록)
2. 링크 없는 고립 페이지 찾기
3. 3번 이상 언급됐지만 페이지 없는 개념 찾기
4. 다음 조사 주제 제안하기
5. 자동 업데이트 (지정된 섹션·필드만, 나머지는 수동 유지):
   - **wiki/overview.md** (리더용 소개·개요 페이지 — 아래 두 섹션만 자동 갱신):
     - **현재 커버리지**: entities/ 페이지 기준으로 스튜디오·게임 목록 갱신
     - **핵심 테마**: concepts/ 전체에서 3회 이상 등장하는 공통 패턴 재추출 후 갱신
     - 상단 소개문·"어떻게 읽나"·`^wiki-intro` 블록(index 홈에 transclude됨)은 자동 갱신 금지 (about.md는 2026-09-03 이 페이지로 통합·삭제)
   - **_ops/status.md** (운영 통계 — 수치·날짜만. 미발행 내부 문서):
     - 통계 표의 sources/concepts/entities/comparisons/reports 카운트
     - **누적 INGEST 건수 = `_ops/log.md`의 ingest 항목 *고유* 개수** (2026-08-18 정의 확정). 재현: `grep '^## \[.*ingest' _ops/log.md | sort -u | wc -l`. 이전 수치(113 등)는 산출 근거 불명으로 폐기
     - 챗봇 섹션의 색인 수치(md 개수·그래프 노드·엣지)는 챗봇 delist로 **동결** — lint에서 건드리지 말 것
     - "현재 통계·규모 (YYYY-MM-DD 기준)" 헤더 날짜를 LINT 실행일로 갱신
     - **자동 수정 금지 영역**: `## 작업 환경`, `## 도구 스택·아키텍처 다이어그램`, `## 작업 흐름`, `## 챗봇`, `## 진행 예정` 섹션은 본문 어떤 줄도 건드리지 말 것 — 사용자 의도·전략이 들어간 부분
   - **wiki/changelog.md** (리더용 업데이트 소식 — 주간 롤업 갱신):
     - 이번 주 ingest/신규 페이지를 **리더 친화 하이라이트**로 큐레이션해 최상단에 새 주차 블록 추가 (형식: `## YYYY-MM N주차 (~MM-DD)` 아래 새 개념·비교·소스·엔티티·주요 갱신 몇 줄)
     - **운영 잡음 배제**: 미커밋·`Source: raw/…`·재색인·카운트·churn 등은 넣지 않는다 (그건 `_ops/log.md`)
     - 신규 페이지는 `[[slug|라벨]]` wikilink로 걸어 리더가 바로 이동하게. frontmatter `updated`도 갱신
     - 같은 날 14시 AI DEV RADAR(작업 6) 반영분은 블록 안에서 **「AI 개발」 소제목으로 따로 묶는다** (2026-12-21~)
     - 주차 헤더 표기(`N주차`)·블록 형식은 **현행 유지**. `N주차`는 월 내 대략치이고 활동 없는 주는 건너뛴다 (엄밀한 ISO 주차 아님)
     - **커밋 전 사용자에게 새 주차 블록 초안을 보여주고 확인받는다** (특히 첫 자동 갱신 때). 승인 후 8번 배포에 포함 — 자동 반영·push 금지
6. **raw/ 폴더 미처리 큐 식별**: raw/ 하위의 모든 파일 중 `wiki/sources/` 또는 `_ops/log.md`에 매칭되는 ingest 기록이 없는 항목을 추려 후보로 보고
   - 매칭 키: ① raw 파일명·경로 → `_ops/log.md`의 `Source: raw/...` 라인과 비교 ② raw frontmatter의 `source:` URL → wiki/sources/ 페이지의 `source_url`과 비교
   - 각 후보는 *한 줄 요약* + *우선순위 추정*(작성일·도메인 신뢰도·기존 위키 인용 빈도) 부착
   - 사용자에게 "이번 주 미처리 N건. ingest 진행할 항목 골라주세요" 형식으로 제안. 자동 ingest 금지 — 강조점 확인 단계(INGEST 절차 2번) 보존
   - **목적**: 4번이 *위키 내부 갭 → 외부 탐색 권유*인 반면 6번은 *이미 손에 있는 자료의 처리 큐*. 두 흐름을 매주 한 알림으로 묶어 누락·정체 방지
7. **진행 예정 분기 검토 알림** (분기 첫째 주 LINT에서만): "`_ops/status.md`의 `## 진행 예정` 섹션 검토 시점입니다. 단기 항목 중 완료된 것 / 중기로 승격할 것 / 새 우선순위 있나요?"라고 사용자에게 안내
   - 자동 수정 금지. 사용자 OK 받고 그 자리에서 함께 편집
   - 분기 식별: LINT 실행일이 1월·4월·7월·10월의 1~7일 사이면 분기 첫째 주로 판단
   - 사용자가 *"이번 분기는 패스"*라고 하면 다음 분기까지 알림 없음
8. **유예된 배포 일괄 처리 (마지막 단계)** — 지난 주 ingest들이 커밋·push·재색인을 이 단계로 넘겨 놨다 (INGEST 절차 9번)

   순서를 지킬 것 — **빌드 검사 → 커밋 → push**. 빌드가 깨진 상태로 push하면 사이트 전체가 배포되지 않는다. (챗봇 재색인은 2026-09-03 중단 — 아래)

   1. **0단계 빌드 검사 결과 확인** — 통과 못 했으면 여기서 멈추고 먼저 고친다
   2. **누적분 보고**: `git status --short` + `git log --oneline -1` 기준으로 *직전 push 이후 쌓인 변경*을 정리해 보여준다. `_ops/log.md`의 미push ingest 항목 목록 + `wiki/changelog.md` 주간 블록 갱신 여부도 함께
   3. **커밋·push는 사용자 확인 후** — 방침은 "LINT에서 처리"이지만 push 자체는 여전히 승인 대상이다. 커밋 메시지는 누적 ingest 주제를 묶어 작성. `_ops/`도 같은 my-wiki repo라 함께 커밋된다(단 사이트엔 미발행)
   4. **챗봇 재색인은 중단** (2026-09-03 delist) — 평시 LINT에서 실행하지 않는다. 복구 시에만 아래 "챗봇 delist·복구" 절차대로 재개
   5. **deck 신규·수정이 있었으면** 단독 배포본 재생성 여부를 묻는다 (`python embed_standalone.py` → gitignore된 `dist/`)

   - 누적분이 없으면 *"이번 주 미push 변경 없음"*으로 한 줄 보고하고 넘어간다
   - Quartz repo(`C:\Users\bmjlee\quartz`) 변경은 **별도 push 사이클**임을 잊지 말 것

### 챗봇 delist·복구 (2026-09-03)

챗봇은 테스트 목적 개발이라 실사용 계획이 없어 **2026-09-03 사이트에서 내림**. 코드(`chatbot/`)와 HF Space 배포본은 그대로 유지 — 삭제하지 않았고 언제든 복구 가능.

- **내린 것**: ① Quartz `WikiNav.tsx`의 "AI 챗봇" 링크 블록(주석 처리) ② 리더용 소개 페이지의 챗봇 소개(→ `_ops/status.md`로 이동) ③ 주간 재색인 중단
- **그대로인 것**: `chatbot/` 전체 코드, HF Space(`https://huggingface.co/spaces/ginzadaddy/ginza-wiki-chat`) 배포본, `index/` 마지막 색인
- **복구 절차**:
  1. Quartz `quartz/components/WikiNav.tsx`의 챗봇 블록·`chatUrl` 주석 해제 → quartz repo 커밋·push (별도 사이클)
  2. `_ops/status.md`의 챗봇 소개를 발행 페이지(about 또는 전용 페이지)로 복귀
  3. 재색인 재개: `cd chatbot && ./.venv/Scripts/python.exe update_and_deploy.py` (**글로벌 `python` 금지**). 이때 `iter_wiki_pages` 제외 목록에 `changelog.md` 추가 확인
  4. 검증: `index/meta.json` 슬러그 집합 확인. `chatbot/chroma_db/`는 죽은 잔재이므로 보지 말 것

## 작업 4: DECISION (본인 결정·가설 검증 기록)

본인의 의사결정 또는 가설 검증을 wiki에 누적해서 시간이 지나며 자기 archive를 쌓는 작업.

### 트리거
- 사용자가 "decision으로 기록", "결정 기록", "가설 검증" 등 명시 또는
- 사용자가 결정/가설 텍스트를 자유 채팅으로 전달 + Claude Code(또는 Cowork)이 decision 기록 여부 확인
- raw/decisions/ 에 사용자가 직접 파일 추가한 후 "ingest decision" 명령

### 절차
1. 사용자 텍스트에서 type 판단 — `decision`(결정) 또는 `hypothesis`(가설 검증)
2. 적절한 템플릿 복사하여 raw/decisions/ 에 새 파일 생성
   - decision: `raw/decisions/_template.md` 참고
   - hypothesis: `raw/decisions/_template-hypothesis.md` 참고
   - 파일명: `YYYY-MM-DD-짧은-슬러그.md`
3. 사용자 텍스트를 템플릿 필드에 분배 정리
4. related_wiki 필드에 근거가 된 concept/entity wikilink 명시
5. wiki/decisions/ 에 대응 페이지 생성
   - frontmatter type: `decision` 또는 `hypothesis`
   - related_wiki의 각 페이지에 본 decision 페이지를 related로 추가 (양방향 링크)
6. _ops/log.md 기록 추가
7. wiki/decisions/all.md 카탈로그 페이지에도 행 추가 (없으면 생성)
   - 형식: `| [[YYYY-MM-DD-slug]] | **주제** — 한 줄 요약 | YYYY-MM-DD |`

### 단축 트리거 (자유 채팅)
- 사용자가 "방금 X에 대해 Y로 결정했어, 이유는 Z..." 또는
  "내 가설은 X야, 검증해줘"처럼 입력하면
  Claude Code(또는 Cowork)이 type 판단 후 raw/decisions/ 에 임시 정리 → 사용자 확인 → ingest 진행

### related_wiki 양방향 링크 동작
- decision/hypothesis 페이지에서 [[concept-slug]]를 related_wiki에 명시
- 동시에 그 concept 페이지의 frontmatter `related` 배열에도 본 decision 페이지를 추가
- 결과: concept 페이지를 볼 때 "어떤 본인 결정에 이 개념이 인용됐는지" 추적 가능

### 결정 후 사후 갱신
- 결정/가설 페이지의 `## 결과 (사후 갱신)` 또는 `## 사후 검증` 섹션은 비워 둠
- 시간(예: 3·6·12개월) 지난 후 사용자가 결과 update → wiki에서 직접 편집
- LINT 작업 시 N개월 이상 사후 갱신 안 된 decision 페이지를 리마인드

## 작업 5: SOURCE RADAR (주간 외부 소스 스캔)

> **자동 실행**: `source radar`라는 Claude Code 스케줄 루틴으로 **매주 월요일 10시 자동 실행**됨 (LINT와 별개 독립 루틴, 2026-06-23 신설. 월요일 루틴 순서는 작업 6 참조). 웹 의존 작업이라 Claude Code에서만 동작. 수동으로 "소스 스캔"/"source radar" 요청 시에도 동일 절차.

지정된 외부 소스 사이트들을 주기적으로 스캔해 *ingest할 가치가 있는 신규 아티클*을 발굴·보고하는 작업. **후보 제안만** — 자동 ingest·자동 페이지 생성·push 전부 금지.

### 대상 소스 (신뢰도 티어)
| 사이트 | 티어 | URL |
|---|---|---|
| Chris Zukowski (How To Market A Game) | ⭐ 최상 (1차·데이터) | https://howtomarketagame.com/blog/ |
| Simon Carless (GameDiscoverCo) | ⭐ 최상 (1차·데이터) | https://newsletter.gamediscover.co/archive |
| Alinea Analytics | ⭐ 최상 (1차·데이터·Steam 매출) | https://alineaanalytics.substack.com/archive |
| Naavik (Digest) | 상 (심층 분석·케이스) | https://naavik.co/digest/ |
| Game Developer | ⭐ 최상 (개발 craft·편집) | https://www.gamedeveloper.com/latest |
| GamesIndustry.biz | 상 (게임산업 업계 뉴스) | https://www.gamesindustry.biz/ |
| Game Dev Report | 중상 (2차·애그리게이터) | https://gamedevreport.beehiiv.com/ |
| Big Games Machine (content hub) | 중 (PR 에이전시 listicle) | https://www.biggamesmachine.com/content-hub/page/1/ |
| 파사본 위클리 (사내 메일) | 링크 발굴 경로 — 티어는 *링크된 원문 매체* 기준으로 따로 판정 | Outlook 메일 제목 `[파사본 위클리 …]` (월·수·금 발송) |
| GDC 공식 YouTube (RSS) | ⭐ 최상 (1차 강연) | https://www.youtube.com/feeds/videos.xml?channel_id=UC0JB7TSe49lg56u6qH8y_MQ |
| Deconstructor of Fun | 상 (F2P 디자인·라이브옵스 해부) | https://www.deconstructoroffun.com/blog |
| 80.lv | 중상 (Breakdown 글은 상) | https://80.lv/articles |
| Game File (Stephen Totilo) | 상 (개발사 직접 취재) | https://www.gamefile.news/archive |
| Godot Blog | ⭐ 최상 (1차 엔진) | https://godotengine.org/blog/ |
| Graphics Programming weekly (Jendrik Illner) | 링크 발굴 경로 — 렌더링·엔진 기술 큐레이션, 티어는 원문 기준 | https://www.jendrikillner.com/tags/weekly/ |

소스 추가·삭제는 사용자 요청 시에만. 선제 확장 금지. (2026-12-21 게임 개발 실무 축 6곳 추가 — 시장·마케팅 쏠림 보정)

**노이즈가 많은 소스의 필터**:
- **GDC YouTube**: 강연 영상만. 트레일러·쇼케이스·홍보 클립 제외. 트랜스크립트가 없으면 강연 요약 기사(Game Developer 등)를 함께 찾는다
- **80.lv**: 제목·태그에 Breakdown·인터뷰·제작 과정이 있는 글만. 트레일러·출시 뉴스 제외
- **Deconstructor of Fun**: 시장·마케팅 소스와 겹치면 디자인 해부가 있는 쪽만 후보로
- **Godot Blog**: 릴리스 노트는 엔진 생태계 변화(라이선스·콘솔 포팅·대형 기능)일 때만
- **Graphics Programming weekly**: 파사본 위클리와 같은 방식 — 링크만 뽑아 원문으로 판정, 큐레이터 코멘트 인용 금지

### 파사본 위클리 처리 규칙 (2026-11-17 추가)

사내 메일 뉴스레터라 웹 사이트와 다르게 다룬다. **메일은 소스가 아니라 소스를 찾는 경로다.**

- **찾기**: Outlook 커넥터 `outlook_email_search`로 query `"파사본 위클리"` + 최근 7일 → `read_resource`로 본문을 연다. 한 주에 보통 3통이고, 발송 누락 시 합본으로 오기도 한다
- **쓰는 것은 링크뿐**: 본문에서 기사 제목에 걸린 원문 URL(`<a href>`)만 뽑는다. 목차 표와 본문에 같은 링크가 두 번 나오므로 중복 제거
- **본문 인용 금지**: 메일의 요약 bullet과 `[Comment]` 해설은 사내 작성물이다. 보고·raw·위키 어디에도 옮기지 않고, 가치 판정의 근거로도 쓰지 않는다. 발신자 이름·메일 주소·수신 그룹도 적지 않는다
- **판정은 원문으로**: 뽑은 URL을 일반 후보와 똑같이 처리한다 — `source_url` 대조 → 원문 fetch(실패 시 크롬) → 중복도·티어·신규성 판정. 한 줄 요약도 원문을 읽고 직접 쓴다
- **티어는 원문 매체 기준**: 보도자료 전재·데이터 벤더 발표 재가공이면 그 사실을 적고, 가능하면 1차 출처(원 발표·원 리포트)를 ingest 대상으로 권한다
- **다른 사이트와 겹치면 합친다**: 같은 사건을 위 표의 다른 사이트가 이미 다뤘으면 한 후보로 묶고 더 나은 출처를 고른다
- **ingest 시**: `source_url`은 원문 URL. 파사본 위클리는 로그의 발굴 경로로만 남긴다
- **커넥터 실패 시**: Outlook 커넥터가 연결되지 않으면 *"파사본 위클리 확인 실패"*로 명시하고 나머지 스캔은 계속한다

### 절차
1. 각 사이트 인덱스/아카이브 fetch → **최근 7일 발행** 항목만 추림 (날짜 윈도우 방식 — 별도 상태 파일 없음). 파사본 위클리는 최근 7일 수신 메일에서 원문 링크만 추려 같은 후보 목록에 넣는다 (위 처리 규칙)
2. 각 항목 URL을 `wiki/sources/`의 `source_url` 필드와 대조 → 이미 ingest된 건 제외
3. 신규 후보마다 본문 fetch 후 **ingest 가치 판정**:
   - **기존 위키 중복도**: 같은 주제 concept/source가 이미 있나? (`wiki/index.md`·`concepts/all.md`·`sources/all.md` 대조) — 중복 높으면 가치 낮음
   - **출처 티어**: 위 표 기준. 같은 내용이면 1차·데이터 소스 우선, PR listicle은 후순위
   - **신규성**: 위키에 없는 데이터·사례·관점이 있나
4. **"이번 주 신규 N건, ingest 후보 M건"** 형식으로 우선순위 정렬 보고. 각 후보에 *URL·한 줄 요약·티어·중복도 판정·신규 포인트* 부착
5. fetch 실패(403·페이월 등)는 건너뛰되 *"N건 fetch 실패"*로 명시 (silent drop 금지)

### 가드레일 (LINT와 동일)
- **자동 ingest 금지** — 사용자가 후보 골라 INGEST 절차로 별도 진행 (강조점 확인 단계 보존)
- **새 페이지 자동 생성 금지 · push 금지 · raw/ 자동 적재 금지** — 보고만
- 보고는 채팅으로. 위키 파일 변경 없음 (이 루틴은 read-only 탐색)

### 결과 보고 형식
1. 주간 스캔 요약 (사이트별 신규 N건 / 총 후보 M건 / fetch 실패 N건)
2. ingest 추천 후보 (우선순위순) — URL·한 줄 요약·티어·"왜 추천"(신규 데이터·관점)
3. 스킵 권장 항목 — URL·한 줄 + 스킵 사유(기존 위키 중복 등)

## 작업 6: AI DEV RADAR (주간 AI 개발 트렌드 갱신)

> **자동 실행**: `ai-dev-radar` 스케줄 루틴으로 **매주 월요일 14시** 실행 (2026-12-21 신설). 수동으로 "AI 레이더"/"ai dev radar" 요청 시에도 동일 절차.
>
> **월요일 루틴 순서** (2026-12-21 조정): 10시 SOURCE RADAR → **14시 AI DEV RADAR → 16시 LINT**. AI 트랙이 고친 파일이 같은 날 LINT의 빌드 검사·배포 창구에 바로 들어가도록 LINT를 AI 뒤에 둔다. 세 루틴 모두 Opus 5.6 (2026-12-22 변경)

**목적**: 위키가 시장·마케팅에 쏠려 *AI로 게임을 만드는 방법*(엔진에 들어오는 에이전트·코딩 에이전트·아트 도구·QA 자동화·스튜디오 도입 사례)을 놓치고 있던 공백을 매주 메운다.

**SOURCE RADAR와 다른 점 — 이 트랙은 위키 파일을 직접 고친다** (사용자 결정 2026-12-21). 커밋·push는 여전히 LINT에서 사용자 승인 후. INGEST 절차 2~3번(요약 보여주고 강조점 확인)은 이 트랙에서 생략한다. 그 대신 결과 보고에 무엇을 넣고 뺐는지 전부 적어 LINT 전에 검토할 수 있게 한다.

### 입력
| 소스 | 티어 | URL | 필터 |
|---|---|---|---|
| 사내 노션 「AI 게임개발 주간 뉴스」 | 링크 발굴 경로 — 티어는 원문 기준 | Notion DB `collection://3727f4fb-803c-460d-bc41-682f7257e3b0` (매주 월 ~09:20 KST 발행, 커버 기간 = 직전 월~일) | 발행일이 오늘인 호 (없으면 최근 7일 안의 최신 호) |
| AI and Games (Tommy Thompson) | 상 | https://www.aiandgames.com/archive | 최근 7일 |
| Roblox Newsroom | ⭐ 최상 (1차 기술) | https://about.roblox.com/newsroom | Engineering·AI 글만. 안전·커뮤니티 홍보 글 제외 |
| Google DeepMind Blog | ⭐ 최상 (1차 연구) | https://deepmind.google/discover/blog/ | Genie·SIMA·게임 관련 글만 |
| AI Gamechangers | 중상 | https://aigamechangers.substack.com/archive | AI 벤더 CEO 단독 인터뷰는 데이터셋 없으면 제외 (vendor PR 필터) |
| 디스이즈게임 | 상 (국내 강연 취재) | https://www.thisisgame.com/ | AI 강연·도입 취재 기사만. WebFetch 403 → 크롬으로 확인 |

**노션 호 처리 규칙 (파사본 위클리와 같은 원칙)**:
- 노션 커넥터 `notion-query-data-sources`로 최신 호를 찾고 `notion-fetch`로 본문을 연다. **읽기만** — 노션에 쓰기·댓글 금지
- **쓰는 것은 원문 링크뿐**. 노션의 요약·"실무 영향"·"다음 주 주목" 문구는 사내 AI 자동 생성물이라 보고·raw·위키 어디에도 옮기지 않고 판정 근거로도 쓰지 않는다
- 링크가 2차 보도(80.lv·neurohive·국내 언론의 보도자료 전재 등)면 **1차 발표(제조사 공식 블로그·changelog·논문·정부 원 조사)를 찾아** 그것을 원문으로 쓴다. 못 찾으면 그 사실을 보고에 적는다
- **공개 사이트에 노션·AX Community·사내 뉴스를 언급하지 않는다**. 발굴 경로는 `_ops/log.md`에만 "사내 AI 주간 뉴스"로 남긴다
- 노션 커넥터 실패 시 *"노션 AI 뉴스 확인 실패"*로 명시하고 나머지 소스는 계속

### 분류와 처리
각 후보의 원문을 읽고 셋 중 하나로 나눈다. 먼저 `wiki/sources/`의 `source_url`과 대조해 이미 들어간 건 제외.

| 구분 | 무엇 | 처리 |
|---|---|---|
| **A. 깊은 소스** | 조사·통계(도입률·생산성), 스튜디오 실사례·포스트모템, 연구(월드 모델 등), 엔진·플랫폼 차원의 정책 변화(라이선스·스토어 AI 규정) | 정식 ingest — `wiki/sources/` 요약 페이지 + 관련 개념 갱신. **주 최대 3건** (넘치면 우선순위순으로 자르고 나머지는 보고에 후보로) |
| **B. 도구 출시 뉴스** | 모델·툴·엔진 기능의 출시·버전 업 | `wiki/concepts/ai-dev-tool-landscape.md` 「AI 개발 도구 지형」 표에 한 줄씩 추가. 소스 페이지는 만들지 않는다 |
| **C. 제외** | 할인·이벤트 공지, 개인 애드온, 1차 출처를 확인할 수 없는 칼럼·루머, 게임 개발과 무관한 범용 AI 뉴스 | 스킵. 보고에 사유 한 줄 |

**A 처리 세부**:
- INGEST 절차 4~8번을 그대로 따른다 (source-summary frontmatter·원문 첫 줄·entity relations·모순 블록·index·log). 약점과 한계 절 포함
- 개념 갱신 우선 대상: `ai-gamedev`(산업·조직·노동·정책 허브) · `ai-asset-pipeline`(아트 파이프라인) · `ai-disclosure-player-sentiment`(플레이어 정서·고지) · `unreal-engine-5`·`unity-engine`(엔진)
- **새 개념 페이지는 만들지 않는다** — 같은 주제가 소스 3건 이상 쌓이면 보고에 "새 개념 후보"로 올리고 사용자 결정을 기다린다
- raw는 기존 규칙대로 구조화 발췌(수치·논지 + 출처 frontmatter)로 `raw/articles/`에 저장

**B 처리 세부 — 「AI 개발 도구 지형」 페이지**:
- 페이지가 없으면 첫 실행에서 만든다 (type concept, 이 페이지 하나만 예외적으로 루틴이 생성) + `wiki/index.md` 개념 pill-grid·`wiki/concepts/all.md`에 등재
- 구조: 맨 위 `## 지금 흐름 (YYYY-MM-DD 기준)` — 표에서 읽히는 방향 3~5개 명제를 **「글쓰기 원칙 › 결론 블록」 형식**(라벨 안내 인용문 · 📜📊💭 라벨 · 근거 · 바뀌는 조건)으로 매주 다시 쓴다 → 분야별 표. 도구 출시 소식은 대부분 📊(벤더 발표)이고, 계약·약관 변경처럼 원문 규정이면 📜
- 분야: 아트(이미지·영상·3D) / DCC·툴 / 엔진 통합 / 코딩·개발 에이전트 / 게임플레이 AI·UGC / 사운드·보이스·로컬라이즈 / QA·빌드·운영
- 표 열: `날짜 | 도구·발표 | 무엇이 바뀌나 (한 줄) | 원문` — 원문 열은 raw HTML `<a href="URL">출처</a>` (테이블 안 `|` 충돌 회피). 위키 페이지 링크는 테이블 안에서 `[[slug]]`만
- 한 줄 요약은 원문을 읽고 직접 쓴다. 벤더 주장 수치(벤치마크 등)는 "벤더 발표"라고 밝힌다
- **분기 첫 실행**(1·4·7·10월 첫 월요일)에 6개월 지난 행은 `지금 흐름` 명제로 접고 표에서 뺀다 (페이지가 장부처럼 무한히 길어지지 않게)

### 가드레일
- **커밋·push 금지** — 같은 날 16시 LINT 배포 창구에서 사용자 승인 후
- A 주 3건 상한 · 새 개념 페이지 생성 금지(도구 지형 페이지만 예외) · raw/ 기존 파일 수정 금지
- 노션·파사본 등 사내 자료 문구 인용 금지, 공개 페이지에 사내 출처 언급 금지
- fetch 실패는 크롬으로 재시도, 그래도 실패면 *"N건 fetch 실패"*로 명시 (silent drop 금지)
- 줄바꿈: 파일별 기존 LF/CRLF 유지

### 로그 형식
- A는 건별로 `## [YYYY-MM-DD] ingest | AI 트랙 — [제목]` (누적 INGEST 집계에 포함) + `- 발굴 경로: 사내 AI 주간 뉴스 (W##)` 또는 소스 사이트명
- B·C는 한 항목으로 `## [YYYY-MM-DD] ai-radar | 도구 지형 N행 추가 · 스킵 M건`

### 결과 보고 형식
1. 이번 주 요약 — 노션 호(W##)·사이트별 후보 N건 / A 반영 N건 / B 추가 N행 / C 스킵 N건 / fetch 실패 N건
2. A 반영 목록 — 소스 페이지·갱신한 개념·한 줄 요지
3. B 추가 행 목록 + 다시 쓴 `지금 흐름` 명제
4. 상한을 넘겨 미룬 A 후보 · 새 개념 후보(3건 이상 쌓인 주제)
5. C 스킵 목록과 사유 · 1차 출처를 못 찾은 항목
6. `git status` 요약(수정 N·신규 M) + "미커밋 — 16시 LINT에서 처리"

LINT는 changelog 주차 블록을 쓸 때 이 트랙의 반영분을 **「AI 개발」 소제목으로 따로 묶는다** (리더가 AI 동향만 골라 볼 수 있게).

## 세션 시작 체크리스트
1. _ops/log.md 최근 5개 항목 읽기 (+ 필요 시 _ops/status.md 운영 현황)
2. wiki/overview.md 읽기
3. 메모리 인덱스(MEMORY.md) 확인 — Ginza 프로필·워크플로우 선호 등 보조 컨텍스트
4. 사용자에게 현재 상태 보고

## 글쓰기 원칙
- [[wikilink]] 형식으로 교차 참조
- "> 💡 **핵심 인사이트:**" 블록으로 중요 내용 강조
- "> ⚠️ 모순:" 블록으로 충돌 표시
- 개념 페이지: 300~800자
- 소스 요약: 150~400자

### 결론 블록 — 「지금 결론」 (2026-12-21 확정)

동료가 페이지를 열자마자 *"그래서 지금 판단은?"*을 읽게 하는 블록이다(2.0 "결론 먼저" 구조). 근거 장부 역할의 본문은 그 아래에 그대로 둔다. 모범 사례: `concepts/steam-next-fest.md`

- **위치**: 페이지 첫 소개 문단 바로 다음, 첫 `> 💡` 블록보다 위
- **제목**: `## 지금 결론 (YYYY-MM-DD 기준)` — 기준일은 블록을 마지막으로 다시 쓴 날
- **첫 줄은 라벨 안내 인용문** (문구 고정): `> 라벨 — 📜 **공식 규칙**(…) · 📊 **관측·추정**(…) · 💭 **해석**(이 위키의 판단). 각 명제의 "바뀌는 조건"은 이 판단을 다시 볼 신호다. 자세한 근거는 아래 본문에.` — 괄호 안 설명은 페이지 분야에 맞게 (예: Next Fest는 "Valve 문서·공지 원문")
- **명제 3–5개, 번호 목록.** 명제 하나 = 라벨 이모지 + **굵은 한 문장 결론** + 보충 1–2문장. 수치는 표본·시점과 함께 쓴다
- **명제마다 하위 항목 두 개**:
  - `근거:` 소스 wikilink + 표본·시점·집계 주체 (예: `(2025, 182개 게임 설문)`). 💭 해석은 위 명제 번호나 본문 절을 근거로 댈 수 있다
  - `바뀌는 조건:` 이 판단을 다시 봐야 하는 *관측 가능한* 사건·데이터 한 줄. "새 자료가 나오면" 같은 막연한 문장 금지
- **라벨 3종**:
  - 📜 **공식 규칙** — 플랫폼·제조사·정부의 원문 규정·공지. **1차 원문 URL과 확인일 필수.** 2차 보도·분석가 글로만 확인된 규정은 📜를 붙이지 말고 📊로 쓴 뒤 "공식 원문 미확인"이라 적는다 (Next Fest EA 참가 자격 오류가 이 경로로 들어왔다)
  - 📊 **관측·추정** — 데이터·설문·분석가 집계·벤더 추정. 표본 크기·시점·누가 셌는지를 적는다. 회사 자체 측정이나 벤더 발표는 그렇다고 밝힌다
  - 💭 **해석** — 이 위키의 판단. 위 명제들에서 무엇을 끌어냈는지 보이게 쓴다
- **표기**: 라벨은 이모지 + 굵은 글씨. **인라인 코드(백틱)로 쓰지 않는다** — Quartz 코드 서체에 한글 글리프가 없다. wikilink alias `/` 금지, 근삿값 `약`, 범위 en dash `–` 등 기존 규칙 동일
- **적용 범위 — 한꺼번에 소급하지 않는다**: ① 새 개념·비교 페이지는 만들 때 넣는다 ② 기존 페이지는 ingest로 크게 갱신할 때, 또는 홈 「질문으로 찾기」에 걸린 페이지부터 넣는다. 소스 요약·엔티티에는 쓰지 않는다
- **갱신**: 블록이 있는 페이지를 ingest로 고칠 때, 새 소스가 어느 명제의 `바뀌는 조건`에 해당하는지 먼저 확인한다. 해당하면 명제를 고치고 기준일을 올린다. 해당하지 않으면 블록은 두고 본문만 고친다
- **AI 개발 도구 지형**(작업 6)은 제목만 「지금 흐름」이고 형식은 이 블록과 같다

## wikilink 작성 규칙

### 기본 형식
- 본문: `[[영문-슬러그|표시명]]` (예: `[[astro-bot|아스트로봇]]`, `[[sucker-punch|Sucker Punch]]`)
- 테이블 헤더·셀: `[[slug]]` 형식만 (표시명 없이) — Quartz가 테이블 파싱 전에 wikilink를 처리하지 않아 `|`가 셀 구분자로 인식돼 깨짐. 해당 slug의 entity/concept 페이지가 없으면 plain text
- `[[한글]]` 단독 형식 금지

### 부연 설명 형식
**원칙**: 부연은 ` — ` (em-dash + 좌우 공백 한 칸) 구분자만 사용. 괄호 `(...)` 형식 금지.

위치별 적용:
- **본문 wikilink**: `[[slug|라벨 — 부연]]` (예: `[[mda-framework|MDA 프레임워크 — 메카닉→다이나믹→에스테틱]]`)
- **all.md 테이블 "설명" 컬럼**: `**라벨** — 부연` — 라벨 굵게, 부연 없으면 `**라벨**`만 (예: `**마케팅 전략** — 스팀·통합 채널·트레일러·PR·크리에이터`)
- **index.md pill-grid**: `- [[slug|라벨 — 부연]]` — concepts/all·comparisons/all 카탈로그의 부연과 동일하게 (단일 소스 유지)

페이지 frontmatter title은 부연 없는 짧은 라벨로 유지 (단, 한·영 병기 같이 제목 일부인 경우는 예외).

### pill-grid 구조
`<div class="pill-grid">` 안에 wikilink 리스트. **div 직후·`</div>` 직전 빈 줄 필수** (마크다운 리스트가 파싱되도록). hover 시 부연이 inline으로 노출됨 — 구현 세부는 quartz의 `pill-grid.inline.ts` 참조.

예시:
```
<div class="pill-grid">

- [[rapid-prototyping|빠른 프로토타이핑]]
- [[soulslike|소울라이크]]

</div>
```

### 함정 회피
**wikilink 바로 뒤에 괄호 `(...)` 붙이지 말 것** — 사이에 공백 한 칸 필수. `[[slug|표시명]](괄호)` 패턴은 Quartz가 표준 마크다운 링크 `[text](url)`로 오인 → 404
- 잘못: `[[team-asobi|팀 아소비]](65명)` ✗
- 올바름: `[[team-asobi|팀 아소비]] (65명)` ✓

**wikilink alias(표시 라벨)에 슬래시 `/` 넣지 말 것** — Quartz prettyLinks가 내부 링크 텍스트에 `path.basename()`을 적용해서 *마지막 `/` 이전을 전부 잘라냄*. 라벨이 부제 잔여물로 노출됨. index.md pill·테이블·본문 인라인 wikilink 전부 해당 (frontmatter `related` alias 포함). `/` 대신 `·`(열거)·`:`(비율) 사용
- 잘못: `[[player-retention|플레이어 리텐션 — D1/D7/D30·DAU/MAU stickiness]]` → 화면엔 `MAU stickiness`만 표시 ✗
- 올바름: `[[player-retention|플레이어 리텐션 — D1·D7·D30·DAU·MAU stickiness]]` ✓
- 비율: `90/10 도구화` → `90:10 도구화` ✓
- `[[slug]]`(alias 없음) 형식이나 plain 테이블 텍스트(`**라벨** — …/…`)는 영향 없음 — 링크 *표시 텍스트*에 `/`가 있을 때만 발생
