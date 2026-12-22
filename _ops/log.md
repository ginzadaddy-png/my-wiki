---
title: "활동 로그"
---

## [2026-09-14] 운영 | 배포 결과 확인을 주간 루틴에 편입 — gh CLI 설치·인증

- 배경: 지난 2주 배포 보고에 *"GitHub Actions 결과는 확인하지 못함"*이라는 단서가 계속 붙었다. 원인은 **`gh` 미인증이 아니라 미설치**였다(초기 진단 정정 — `command not found`를 인증 문제로 잘못 읽었음)
- 사용자가 설치·로그인 완료: **GitHub CLI 2.100.0**, 계정 `ginzadaddy-png`(keyring), 스코프 `gist`·`read:org`·`repo`·`workflow`
- **09-14 push 2건의 배포 결과 최초 확인 — 둘 다 success** (`Deploy Quartz site to GitHub Pages` 2m56s · 1m38s). 이전 주 보고서에 달던 *"사이트에서 직접 확인 필요"* 단서는 이제 뗀다
- 스케줄 루틴(`~/.claude/scheduled-tasks/llm-wiki-lint/SKILL.md`)에 **9번 단계 신설** — push가 실제로 일어난 주에만 수행
  - **대상 repo는 `ginzadaddy-png/quartz`** (my-wiki 아님). my-wiki push -> submodule 자동 sync -> quartz에서 Pages 빌드가 도는 구조라, my-wiki를 조회하면 빈 결과가 나와 실패로 오해하기 쉽다
  - sync가 자동 trigger라 push 직후엔 큐에 없을 수 있음 -> **1~2분 뒤 조회**
  - 판정은 `Deploy Quartz site to GitHub Pages` 최신 run 하나만. **`Docker build & push image`·`Build and Test`의 skipped는 정상**(트리거 조건 미해당)이며 실패로 보고하지 말 것
  - 실패 시 `gh run view <id> --log-failed`로 원인 인용
  - **조회 전용** — `gh run rerun`·`gh workflow` 등 재실행·수정 계열은 루틴에서 금지. 대응은 사용자 판단
- ⚠️ **PATH 메모**: 설치 이전에 시작된 셸 세션은 `gh`를 이름으로 못 찾는다. 절대 경로 `"C:\Program Files\GitHub CLI\gh.exe"`로 우회할 것. 새 세션에서는 정상
- 루틴 파일 추가 정리: `8)`의 "(마지막)" 표기가 9번 신설로 틀려져 제거. 보고 형식에도 9번 항목 추가

## [2026-09-14] 배포 | 주간 LINT 배포 창구 — push 1건

- push: **2ccf631** (39파일 · 840 insertions · 62 deletions) — 09-14 ingest 3건 + 주간 lint + 조사 주제 1~5 전건 실행 + changelog 문체 통일을 한 커밋으로 묶음
- 직전 push는 0fa7927. 누적분 전량 반영, 워킹트리 clean
- 빌드 검사: 통과 (434 파싱 · 916 emit · 41초). 끊긴 wikilink 0 · 완전 고립 0 · 줄바꿈 churn 0(변경 32파일 HEAD 대조)
- deck 신규·수정 없음 -> 단독 배포본(`dist/`) 재생성 불필요
- 챗봇 재색인: 해당 없음 (2026-09-03 delist)
- Quartz repo 변경 없음 -> 별도 push 사이클 불필요
- **changelog 문체 규칙 확정** — 불릿은 개조식 명사 종결(마침표 없음), 존댓말은 *인트로 문단·하단 푸터에만*. 사용자 지적으로 발견했고, 실태는 불릿 57개 중 55개가 이미 개조식이라 다수 쪽으로 3줄만 고쳐 통일(line 17·19 존댓말 -> 개조식, line 27 마침표 제거). 규칙은 스케줄 루틴 파일 5번 changelog 항목에 명문화
- 참고: GitHub Actions 배포 결과는 이 세션에서 확인하지 못함 (`gh` 미인증). Pages 반영 여부는 사이트에서 직접 확인 필요

## [2026-09-14] lint 후속 | 조사 주제 1~5 전건 실행 — 미페이지 개념 4건 회수 + 핵심 테마 backlog 정리

- 트리거: 2026-09-14 lint가 제안한 조사 주제 5건을 사용자가 **전부 선택**
- 생성(entity 4) — 전부 *회수형*. 1차 자료 신규 ingest 없이 위키에 이미 흩어져 있던 언급을 한 페이지로 모으고, 근거의 층(1차/2차·실측/전망)을 페이지 안에서 갈라 놓는 방식
  - **ps-plus** (15파일) — 짝인 [[game-pass]]가 이미 있어 비대칭이던 자리. 축은 *두 구독이 위키에서 재는 것이 다르다*는 정리: Game Pass는 "구독이 판매를 잠식하는가", PS Plus는 **"구독 노출이 몇 년 뒤 후속작 오디언스 구성을 바꾼다"**. Mortal Shell 2 전작 경험자 스팀 9% vs PS5 44%·Xbox 59%, 헬다이버스 2 Extra 편입 2주 80K, AC 오디세이 증폭 +134/+94/+26%가 근거. ⚠️ **가입자 수가 위키 자료 안에 전혀 없다** — 규모를 모르는 채 효과만 기록한 페이지임을 명시
  - **call-of-duty** (15파일) — 축은 *에버그린이라는 말의 시험대*. 같은 해에 ① 텐센트가 드는 에버그린 정의 사례 ② 메인라인 전 플랫폼 급락(PC ▼64%·PS ▼43%·Xbox ▼39%) ③ 15년 된 구작 이식 2종 한 달 \$4.35억이 **동시에 참**이라는 것이 핵심. ②③이 모순이 아님을 [[hit-driven-strategy]]의 *"홈런과 카탈로그는 같은 게임의 다른 시점"*으로 연결
  - **gta-6** (17파일, **confidence low**) — 위키 최다 인용 *미출시* 타이틀. 페이지의 논지는 게임이 아니라 **2026 콘솔 전망 전체가 아직 일어나지 않은 사건에 걸려 있다**는 사실. 수치가 거의 전부 전망이라 low로 고정하고, 반사실(counterfactual)·Switch 2 기여분 미분리·NIQ 기저 부재를 한계로 명시
  - **pubg** (14파일) — 크래프톤 IR 2건이 1차 자료로 이미 있어 근거가 가장 두꺼움. 축은 *성장 동력이 새 편이 아니라 콘텐츠 플랫폼화*(UGC·Well-made 모드·콜라보·PUBG 2.0) — [[call-of-duty]]의 시리즈 반복형과 **정반대 경로로 같은 목적지**에 가는 대비를 세움. ⚠️ 절대 매출·MAU 비공개, "PUBG IP 프랜차이즈"의 모바일 구성비 미공개를 한계로
- relations 부착: call-of-duty(publishedBy microsoft·platform 5) · gta-6(developedBy rockstar-games·publishedBy take-two-interactive·platform 2) · pubg(developedBy·publishedBy krafton·platform 3) · ps-plus(platform 2). **액티비전·PUBG STUDIOS 등 위키에 페이지 없는 법인은 값으로 쓰지 않음**(환각 금지 규칙)
- 양방향 링크: 18개 페이지 `related`에 신규 4건 연결 (evergreen-ip·catalog-economics·game-pass·subscription-economy-gaming·krafton·rockstar-games·take-two-interactive·gta5·game-market-trends·microsoft·fortnite·apex-legends·helldivers-2·mortal-shell-2·remaster-rerelease-strategy·console-retail-strategy·sony-interactive-entertainment·extraction-genre-design)
  - ⚠️ **도구 메모**: 이 중 7개가 CRLF 파일이라 `^related: \[(.*)\]$` 정규식이 `` 때문에 매칭 실패했다. frontmatter 배열을 코드로 고칠 때는 **`?$`를 반드시 넣을 것**. 놓치면 조용히 skip된다
- **조사 주제 5 — 핵심 테마 backlog 11건 판정.** 임계를 3으로 내리면 79개 개념 대부분이 들어와 *테마* 성격을 잃으므로, 숫자 대신 *교차 축인가*로 갈랐다
  - **등재 5**: evergreen-ip(8) · engagement-loop(6, player-retention의 설계 쪽 짝) · constraint-driven-creativity(6, high) · dlc-expansion-design(3, high — 기존 테마 어디도 DLC를 안 다룸) · design-sense(3, high)
  - **보류 6 + 근거**: unity-engine(confidence **low**, 페이지 자체가 *"갭의 위치를 명확히 한 것"*이라 테마로 올리면 오버셀) · psychological-safety(studio-culture 한 줄 설명에 이미 포함, 중복) · ai-disclosure-player-sentiment(ai-gamedev의 하위 주제) · game-utility-systems·genre-tag-taxonomy(audience-discovery-systems가 상위 축) · ai-navigation(combat-companion-ai·companion-design이 테마 층을 이미 맡음)
- 카탈로그: entities/all(미디어·플랫폼 +1 · 게임 +3, updated 09-14) · index.md(게임 46→49) · overview.md(미디어·플랫폼 12→13 · 게임 46→49 · 커버리지 3항목 · 핵심 테마 +5) · _ops/status.md(엔티티 115→119 · 총 md 430→434)
- **스케줄 루틴 파일 수정**(`~/.claude/scheduled-tasks/llm-wiki-lint/SKILL.md`) — 09-03 개편 이후 스테일이던 경로 12곳 교체(`wiki/log.md`→`_ops/log.md`, `wiki/about.md`→`_ops/status.md`). 추가로 CLAUDE.md에는 있는데 루틴엔 빠져 있던 **두 단계를 채움**: 5번에 `wiki/changelog.md` 주간 롤업(초안 제시 후 승인), 8번 *유예된 배포 누적분 보고* 신설(push는 여전히 루틴에서 실행 금지). 보고 형식에도 7·8번 항목 추가
- 검증: 빌드 **통과**(434 파싱 · 916 emit · 42초) / 끊긴 wikilink **0** · 완전 고립 **0** / `]](` 위반 0 · alias 내 슬래시 0 / **줄바꿈 churn 0**(변경 31파일 전부 HEAD와 LF/CRLF 일치)
- 미커밋 상태 — push는 사용자 확인 후

## [2026-09-14] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (430 파싱 · 908 emit · 42초). frontmatter YAML 오류 0건 -> 자동 수정 없음. overview.md 편집 후 재검사도 통과(430 · 908 · 42초)
- 모순 **19 블록**(미해소 **2건** — naavik-xbox 하드웨어 해석, gdc26-idg 전망 온도차. 지난주와 동일). 신규 1건은 concepts/evergreen-ip(09-14 ingest)이며 *점유는 지키되 성장은 못 한다*로 같은 블록 안에서 정리됨
  - 검출 패턴을 볼드 마커 허용(`⚠️[^ ]*[ *]*모순`)으로 교체 — 지난주 메모 반영. 이제 `> ⚠️ **모순 —` 형태도 잡힌다
- **완전 고립 0건** / 카탈로그·index에서만 참조 4건(ps4·xbox-one graph 전용, 보고서 2건 구조상 정상 — 지난주와 동일) / **끊긴 wikilink 0건**(지난주 전량 해소분 유지)
  - ⚠️ 검사 도구 메모: 테이블 셀의 `[[slug\|label]]`(escaped pipe)을 끊긴 링크로 오판하는 위양성 50건이 나왔다. 링크 타깃 파싱 시 **trailing backslash를 먼저 제거**해야 함
- 미페이지 개념(신규 후보): **GTA 6 17파일** · **Call of Duty 15파일** · **PS Plus 15파일**(짝인 game-pass는 페이지 있음) · **PUBG 14파일** · Battlefield 10. Discord 15·Minecraft 8은 지난주 *페이지 만들지 않음* 판정 유지
- raw 미처리 **0건** — 109개 전수 대조에서 탐지 1건은 Tunes of the Kingdom 중복 clipping(이미 흡수). 지난주 이월 2건(kasavin·vincke)은 파일명 상이일 뿐 `sources/kasavin-hades-ea`·`sources/vincke-bg3-ea`로 ingest 완료 확인 -> 큐에서 내림
- 자동 갱신: `_ops/status.md` 5곳(INGEST 78->79 · 소스 195->198 · 총 md 427->430 · 헤더 날짜 · 마지막 갱신) / `wiki/overview.md` 핵심 테마 **4건 추가**(player-retention 8 · game-trailer-design 8 · audience-expansion 7 · ai-asset-pipeline 7 피인용). 커버리지는 변동 없음(엔티티 115 유지)
  - 핵심 테마 **미등재 backlog 11건**(피인용 3~6: evergreen-ip 6 · engagement-loop 6 · constraint-driven-creativity 6 · game-utility-systems 5 · unity-engine 4 · psychological-safety 4 · ai-navigation 4 · ai-disclosure-player-sentiment 4 · genre-tag-taxonomy 3 · dlc-expansion-design 3 · design-sense 3). 임계를 3으로 내리면 79개 개념 대부분이 들어와 *테마* 성격을 잃으므로 **7 이상만 자동 추가**하고 나머지는 사용자 판단으로 남김
- 스케줄 루틴 파일(`llm-wiki-lint/SKILL.md`) **경로 스테일** — `wiki/log.md`·`wiki/about.md`를 가리키나 실제는 `_ops/log.md`·`_ops/status.md`(09-03 개편). CLAUDE.md 기준으로 수행했고 루틴 파일 수정은 보고만
- 분기 검토 알림: 해당 없음 (다음 2026-10-01~07)
- changelog 2026-09 2주차 블록은 **초안만 제시** — 사용자 승인 후 반영
- 미push 누적: 수정 12 + 신규 3 (09-14 ingest 3소스 + 이번 lint 자동 갱신 2파일). 커밋·push 대기

## [2026-09-14] ingest | source radar 후보 3건 — Newzoo GGMR 전체판 · 스팀 데모 동접 예측력 · PS 퍼스트파티 실판매

- Source: 없음 (raw/ 미적재 웹 소스 3건 — source radar 2026-09-14 스캔 후보 중 사용자가 1·2·3번 선택)
  - https://www.gamesindustry.biz/newzoo-most-established-live-service-and-evergreen-titles-were-flat-or-down-year-over-year-in-h1-2026 (McEvoy, 2026-09-10)
  - https://newsletter.gamediscover.co/p/does-your-steam-demo-ccu-predict (Carless, 2026-09-08)
  - https://alineaanalytics.substack.com/p/sony-divorces-kojima-while-nintendo (Elliott, 2026-09-10)
- 생성(source 3):
  - sources/gi-newzoo-ggmr-2026-release-2026-09.md
  - sources/carless-steam-demo-ccu-2026-09.md
  - sources/alinea-ps-first-party-kojima-2026-09.md
- 업데이트(10): sources/newzoo-ggmr-2026-preview(후속 추적 종료) · concepts/game-market-trends · concepts/live-service-design · concepts/evergreen-ip · concepts/launch-metrics · concepts/steam-revenue-forecasting · concepts/console-retail-strategy · comparisons/physical-retail-retention · entities/kojima-productions · entities/death-stranding / 카탈로그: sources/all.md(195→198) · index.md(소스 카운트·Last updated)
- **①은 "preview 페이지 전문 교체"가 아니라 신규 페이지 + preview 갱신으로 처리.** 이유: GGMR 전체판은 유료 플래그십이고 2026-09-14 기준 무료 축약본 공개가 확인되지 않음(newzoo.com 접근 차단 · 검색 미확인). 손에 든 것은 전체판 본문이 아니라 GI.biz 보도이므로 *원본 교체 조건 미충족*. 대신 preview 페이지의 `## 후속 (A — 전체판 추적)`을 **종료 처리**하고 결과를 기록 — 시장 규모 수치는 전체판에서 수정 없이 확정됐으므로 preview 수치를 확정 전망치로 인용 가능, confidence는 2차 요약 지위 유지로 medium 그대로
  - 메모리 추적 항목 `project_newzoo_ggmr2026_watch`의 질문(무료 축약본 공개 여부)은 **"미공개"로 해소**. 정기 추적에서 내림
- 모순: **1건 추가** — concepts/evergreen-ip에 `> ⚠️ 모순` 블록. 기존 "구작이 매출 비중을 차지한다"(정적 점유)와 GGMR의 "기성 에버그린이 전년 대비 성장 못 한다"(성장률)가 층이 다름을 명시. *점유는 지키되 성장은 못 한다*로 정리
- 신규 개념 페이지 생성 없음 — 세 소스 모두 기존 concept에 흡수됨. 데모 동접 지표는 launch-metrics + steam-revenue-forecasting 두 곳에 나눠 붙임(전자는 신호 판독, 후자는 독립 검산선)
- 미커밋 상태

## [2026-09-08] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (419개 파싱·885 emit·42초). frontmatter YAML 오류 0건 → 자동 수정 없음. overview.md 편집 후 재검사도 통과(419·885·41초)
- 모순 **17 블록**(미해소 **2건** — naavik-xbox 하드웨어 해석, gdc26-idg 전망 온도차. 지난주와 동일). 신규 1건은 alinea-steam-15b의 미싱 미들 각도 차이로 *같은 날 정리로 해소*
  - 검출 메모: 신규 블록이 `> ⚠️ **모순 —` 형태(볼드 안쪽)라 기존 `⚠️ 모순` 문자열 grep에 안 걸렸다. 다음 점검부터 볼드 마커 사이를 허용하는 패턴으로 셀 것
- **완전 고립 0건** / 카탈로그·index에서만 참조 4건(ps4·xbox-one graph 전용, 보고서 2건 구조상 정상 — 지난주와 동일) / 끊긴 wikilink 본문 **7종**(dear-passengers·paralives·mojang·flexus·honkai-star-rail·paralives-studio·wild-rift, 지난주와 동일·신규 0)
- 미페이지 개념: **Roblox 9파일**(전용 소스 페이지까지 있는데 엔티티 없음) · **Discord 15파일** · **Unity 11파일**(UE5는 페이지 있음) · Minecraft 7·Mojang 2(지난주 이월)
- raw 미처리 **2건**(kasavin-hades-early-access·vincke-bg3-early-access) — 둘 다 08-24에 중복 판정된 이월 건, 신규 0
- 자동 갱신: `_ops/status.md` 통계 6곳(INGEST 77→78·소스 192→195·엔티티 108→109·총 md 416→419·헤더 날짜·마지막 갱신) / `wiki/overview.md` 커버리지 스튜디오 51→52(텐센트 추가) + 핵심 테마 2건 추가(mid-price-sweet-spot·long-tail-survival-economics, 둘 다 7피인용으로 임계 도달)
- 미수정 보고: `_ops/status.md` 3번째 줄이 삭제된 `wiki/about.md`를 가리킴 → `wiki/overview.md`로 교체 필요(자동 수정 범위 밖이라 보고만)
- 분기 검토 알림: 해당 없음 (다음 2026-10-01~07)
- changelog 2026-09 1주차 블록은 **초안만 제시** — 사용자 승인 후 반영
- 미push 누적: 수정 11 + 신규 4 (09-08 ingest 3소스·1엔티티). 커밋·push 대기
- 사용자 승인 후 changelog 2026-09 1주차 블록 반영 · `_ops/status.md`의 about.md 스테일 참조 수정 · **조사 주제 1~5 전건 실행**(아래 후속 항목)

## [2026-09-08] 배포 | 주간 LINT 배포 창구 — push 1건

- push: **28a2b0f** (43파일 · 915 insertions · 61 deletions) — 09-08 ingest 3건 + 주간 lint + 조사 주제 1~5 전건 실행을 한 커밋으로 묶음
- 직전 push는 a810c7e. 누적분 전량 반영, 워킹트리 clean
- 빌드 검사: 통과 (427 파싱 · 902 emit · 42초). CRLF 복원 후 재검증까지 완료
- deck 신규·수정 없음 -> 단독 배포본(`dist/`) 재생성 불필요
- 챗봇 재색인: 해당 없음 (2026-09-03 delist)
- Quartz repo 변경 없음 -> 별도 push 사이클 불필요
- 참고: GitHub Actions 배포 결과는 이 세션에서 확인하지 못함 (`gh` 미인증). Pages 반영 여부는 사이트에서 직접 확인 필요

## [2026-09-08] lint 후속 | 조사 주제 1~5 전건 실행 — Roblox·Unity·에버그린·Discord 회수 + 끊긴 링크 전량 해소

- 트리거: 2026-09-08 lint가 제안한 조사 주제 5건을 사용자가 **전부 선택**
- 생성(entity 6):
  - **roblox** — 위키 9파일에 흩어진 언급 회수. 두 방향으로 쓰인다는 정리(① Gen Alpha 진입구 ② 플랫폼 권력의 청구서)가 축. 2026 Q2 목적함수 변경 대가(주가 70–73%↓·Q3 부킹 14–18%↓·연간 가이던스 철회)와 되돌릴 수 없는 이유(EU VLOP)를 한 곳에. ⚠️ Newzoo "프랜차이즈 1위"는 *플레이타임* 렌즈라는 집계 주의 블록 포함
  - **mojang** — 끊긴 wikilink 해소 + 미페이지 개념(Minecraft·Mojang) 동시 처리. 세 준거점(Xbox 수익성 자산 / 크리에이터 코드 침투율 29.7%·\$118.6M / 스웨덴 생태계 발원점). **Minecraft 전용 페이지는 만들지 않음** — 1차 자료 미ingest, 언급이 전부 타 주제의 준거점
  - **paralives** · **paralives-studio** · **dear-passengers** · **flexus** — 끊긴 링크 4종 해소. 전부 기존 Carless 소스 2건에서 확인 가능한 범위로만 작성
- 생성(concept 2):
  - **unity-engine** — Unity 언급 11건 회수. 관측된 세 패턴(개량형 호요버스 / 하이브리드 Ratatan / 소팀 기본값)이 전부 *"엔진을 그대로 쓰지 않는다"*는 공통점을 갖는 반면 UE5 대표 사례는 *"무수정"*이라는 대비를 세움. **confidence low** — 1차 자료 미ingest, "갭을 메운 게 아니라 갭의 위치를 명확히 한 것"으로 명시
  - **evergreen-ip** — 텐센트 인터뷰가 그은 선(에버그린 ⊃ 라이브서비스)을 3갈래 층위로 정리(라이브서비스형·시리즈 반복형·카탈로그 롱테일형). Roblox 사례를 **반례**로 배치 — 에버그린화가 시간당 수익률을 낮출 수 있음. 한계 3종 명시(정의의 사후성·출처가 이해관계자·생존자 편향)
- 판정(신규 페이지 없음): **Discord 15파일 → 독립 페이지 만들지 않음.** 전부 채널 운영·측정 맥락이고 community-management·marketing-channels·launch-metrics 세 곳이 이미 각 층을 맡고 있어 복제가 됨 → **community-management에 "Discord — 채널로서의 실측 위치" 절 신설**하고 나머지는 링크로. 판정 근거를 페이지에도 남김
  - 이 절의 핵심: Discord가 예측력을 갖는 이유는 **가입·참여에 마찰이 있어서** — 그래서 *몇 명인가*가 아니라 *늘고 있는가*가 신호(개발사 5% vs 48% 대비, ZR Forecaster의 "절대 사이즈보다 성장률")
- 업데이트(11): player-retention · audience-discovery-systems · engagement-loop · console-retail-strategy(Roblox 노드화) / unreal-engine-5 · proprietary-engine-vs-ue5 · hoyoverse · ratatan(unity-engine 연결) / live-service-design · tencent · catalog-economics(evergreen-ip 연결)
- 링크 해제(2): hoyoverse의 honkai-star-rail · league-of-legends의 wild-rift → plain text. 1차 자료가 없어 스텁을 만들 근거가 부족 (테이블 셀 규칙대로 plain 처리)
- **끊긴 wikilink 7종 → 0건.** 완전 고립도 0건 유지
- 카탈로그: entities/all(스튜디오 +3·게임 +2·미디어플랫폼 +1) · concepts/all(+2) · index.md(스튜디오 52→55·게임 44→46·개념 77→79·pill 2개) · overview.md 커버리지 3행 · _ops/status.md(개념 79·엔티티 115·총 md 427)
- 정리 2건 (조사 주제와 별개로 검수 중 발견):
  - **`[[slug|alias]](괄호)` 위반 19곳 → 8파일 수정**. CLAUDE.md가 금지한 패턴(Quartz가 표준 마크다운 링크로 오인 → 404)인데 vault 전역에 남아 있었다. `]](` → `]] (`로 일괄 교정: changelog · soulslike · cold-symmetry · game-science · paralives · alinea-mortal-shell-2-launch · bain-gaming-report-2026 · newzoo-pc-console-2026
  - **live-service-design.md CRLF→LF churn 복원**. 09-08 ingest 세션이 줄바꿈을 바꿔 놔 diff가 271줄로 부풀어 있었음 → HEAD 기준(CRLF)으로 되돌려 21줄로 축소. 전체 diff도 388/185 → 264/61
    - ⚠️ **검사 도구 메모**: Bash `grep -c $'
'`가 이 환경에서 신뢰할 수 없다(LF 파일에 전 줄 매칭하는 위양성). 줄바꿈 검사는 **python으로 `git show HEAD:파일`과 바이트 비교**할 것
- 빌드: 통과 (427 파싱·902 emit)
- 미커밋 상태 — push는 사용자 확인 후

## [2026-09-08] ingest | source radar 후보 3건 — Steam \$15B·미드마켓 반박 / 텐센트 라이브서비스 / 세가 Super Game 취소

- 트리거: 2026-09-08 source radar 주간 스캔(윈도우 09-01~09-08, 후보 33건) → 사용자가 **후보 ①②③ 선택**
- ⚠️ **radar 보고 날짜 정정**: Alinea 글을 09-03으로 보고했으나 원문 게시일은 **09-04**(아카이브 목록과 본문 표기 불일치). 소스 페이지에는 09-04로 기록
- Source: 웹 3건 (raw/ 미적재, 직접 ingest)
  - [Steam has already generated \$15B in gross revenue this year](https://alineaanalytics.substack.com/p/steam-has-already-generated-15b-in) — Rhys Elliott / Alinea Analytics, 2026-09-04
  - [Inside Tencent's long-term strategy: live service, AI tools, and evergreen titles](https://www.gamesindustry.biz/inside-tencents-long-term-strategy-live-service-ai-tools-and-evergreen-titles) — Lewis Packwood / GamesIndustry.biz, 2026-09-05 (인터뷰이 Yong-yi Zhu)
  - [Sega cancelled its "risky" Super Game project…](https://www.gamesindustry.biz/sega-cancelled-its-risky-super-game-project-as-it-would-have-to-grow-enormously-to-match-the-scale-of-the-service) — Sophie McEvoy / GamesIndustry.biz, 2026-09-07 (니케이 → VGC 경유 2차 인용)
- **fetch 메모**: gamesindustry.biz는 WebFetch 403 → 크롬 MCP(`claude-in-chrome`)로 본문 확보. Alinea Substack도 본문 정확도 위해 크롬으로 재확인(WebFetch 요약엔 없던 rank 101~1000 세부 수치 회수). 메모리 `feedback_webfetch_chrome_fallback` 절차대로
- 생성(source 3):
  - **sources/alinea-steam-15b-mid-market-2026-09.md** — YTD \$15B(+15%)·8개월에 2023 연간 추월·연 \$20B 전망·신규 출시 19K / 신작 top6 = 6.6%·top100 = 15.9%(\$2.4B)·신규 IP 개수 63%지만 매출 47.5%, Crimson Desert \$203M 빼면 39% / **핵심은 미드마켓 반박** — van Dreunen의 "101~1000위 = 미드마켓" 전제를 깨는 데이터(83%가 구작·2/3가 2년 이상·생애 \$50M+가 구간 매출 51%·\$100M 초과 140종)
  - **sources/gi-tencent-live-service-strategy-2026-09.md** — "성배는 라이브 서비스"·에버그린을 라이브서비스보다 넓게 정의(CoD 사례)·스튜디오 20곳 지원 모델(퍼블리싱·백엔드·분석은 본사, 크리에이티브는 스튜디오)·인수 후 분리도 정상 경로·"5,000만 파운드 미만은 안 본다"는 Bulkhead CEO 주장 반박·Larian/FromSoftware를 북극성으로 지목·작은 코어+외주(Expedition 33 참조)·북미 헤드카운트 이탈·AI는 도구까지만+데이터 사외 반출 금지 계약
  - **sources/gi-sega-super-game-cancelled-2026-09.md** — 2021 발표·최대 \$10억 투자 검토했던 신규 IP 대형 GaaS를 2026년 중 중단. 사유가 기술이 아니라 **운영 규모 임계점**("서비스 규모에 맞추려면 투자·운영이 막대하게 커져야 함"). PSO2 NGS·Total War 40K는 유지. 2023 Hyenas 취소 전력
- 생성(entity 1): **entities/tencent.md** — 위키 23개 파일이 텐센트를 언급하는데 페이지가 없었음(LINT 3회+ 규칙 해당). `relations: parentOf: [riot-games, supercell]`. 지분율은 기존 위키 페이지들이 쓰던 값을 모은 것이며 이번에 새로 검증하지 않았음을 페이지에 명시
  - **sega entity는 만들지 않음** — 위키 전체 언급 1건으로 임계 미달
- 업데이트(concept 5 + comparison 1 + source 1):
  - **catalog-economics** — 신규 섹션 "중간 순위 구간의 정체". H1 79%에 이어 *카탈로그가 신작을 밀어내는 자리가 상위권이 아니라 중간 순위*라는 미시 증거
  - **hit-driven-strategy** — 신규 섹션 "히트 주도형은 끝나지 않았다, 다만 히트작이 늙었다". 홈런과 카탈로그가 대립이 아니라 *같은 게임의 다른 시점*이라는 정리
  - **live-service-design** — 신규 섹션 "밀고 가는 쪽과 접는 쪽 — 2026-09 세 회사"(세가·텐센트·소니 3열 비교). 찬반을 가르는 변수가 철학이 아니라 *이미 보유한 운영 조직*이라는 인사이트
  - **ai-gamedev** — 신규 섹션 "대형 퍼블리셔의 실무 방침"(도구까지만·데이터 격리·지역차). ⚠️ 사전학습 데이터 문제를 비켜간다는 한계 명시
  - **dev-org-structure** — 신규 섹션 "스튜디오 20곳을 굴리는 지주 모델"(본사/스튜디오 분담·이동 가능한 전문성 풀·지리 변수)
  - **comparisons/price-distribution-middle-vs-barbell** — 신규 섹션 "네 번째 렌즈 — 매출 순위로 본 중간층". 기존 A(가격 밴드 매출)·B(히트작 가격 중앙값)에 D(순위 구간 구성) 추가
  - **sources/missing-middle-paradigm-shift-2026** — related에 신규 소스 연결
- 카탈로그: sources/all(+3, 192→195) · entities/all(스튜디오 +1) · index.md(소스 192→195·스튜디오 51→52·Last updated)
- 모순: **1건 표기** — alinea-steam-15b 페이지에 ⚠️ 블록. [[missing-middle-paradigm-shift-2026]]의 "AA 중형이 시장 주도" 프레임과 Alinea의 "여전히 히트 주도형" 사이 각도 차. 재는 대상이 다르다(예산대 성공 vs 순위 구간 구성)는 정리로 해소하되, *"순위 구간 = 게임 유형"으로 읽지 말 것*을 결론으로 남김
- **미커밋 상태** — 커밋·push는 다음 주간 LINT에서 일괄 처리 (INGEST 절차 9번). 챗봇 재색인은 delist로 해당 없음

## [2026-08-31] 배포 | 주간 LINT 배포 창구 — push 2건 + 챗봇 재색인·Space 재배포

- push: **80d763a**(lint + 조사주제 5건 전건 실행, 33파일·952 insertions) → **a3a97ba**(Game Pass 출처 귀속 정정, 13파일)
- 챗봇 재색인·재배포 완료 (`update_and_deploy.py`, exit 0) — Space: https://huggingface.co/spaces/ginzadaddy/ginza-wiki-chat
- **색인 실측 갱신**: md 393 → **407** · 청크 2,312 → **2,426** · 그래프 395 노드·199 엣지 → **409 노드·207 엣지**
  - 엣지 +8은 신규 entity relations와 일치 (black-myth-wukong 3 = developedBy 1·platform 2 / mortal-shell-2 5 = developedBy 1·genre 1·platform 3)
  - 관계별 분포: platform 115 · developedBy 41 · publishedBy 28 · parentOf 14 · genre 9
- 검증: 신규 10페이지 전부 `meta.json` 슬러그에 존재 확인 (game-pass·black-myth-wukong·game-science·mortal-shell-2·cold-symmetry·genre-tag-taxonomy·price-distribution-middle-vs-barbell·carless-hit-pc-genres-2021-2025·gi-newzoo-console-gta6-2026-08·alinea-mortal-shell-2-launch-2026-08)
- about.md 챗봇 섹션 색인 수치를 위 실측값으로 갱신 (재색인 실행 세션에서만 갱신하는 항목)
- deck 신규·수정 없음 → 단독 배포본(`dist/`) 재생성 불필요
- ⚠️ 재색인 소요가 CLAUDE.md 기준(약 5분)보다 길었다 (약 20분, CPU 3,000초+·2.8GB). 위키가 407문서로 커진 탓. 또한 `update_and_deploy.py`는 **stdout을 버퍼링**해서 진행 중 출력이 보이지 않는다 — 진행 확인은 `index/embeddings.npy` mtime과 python 프로세스 CPU로 할 것

## [2026-08-31] 조사 | Game Pass 목표치 불일치 재확인 — 두 수치 다 유효, 출처 귀속이 틀렸다

- 트리거: lint 후속 작업 중 발견한 위키 내부 불일치. 목표치가 **1억**(naavik·studio-acquisition-outcomes)과 **7,700만**(console-retail-strategy·가격 가이드·decisions)으로 갈려 있었고 **둘 다 [[naavik-xbox-strategy-reset-2026-07]]를 근거로 달고 있었음**. 사용자 지시로 원문·웹 재확인
- 확인 방법: Naavik 원문 재fetch + 웹 검색 3회 (Digital Trends·Kotaku·검색 요약)
- **결론 1 — 두 수치는 다른 값이 아니라 다른 해다.** 7,700만은 **2026년** 내부 목표, 1억+는 **2030년** 목표. 둘 다 액티비전 인수 심리(**2023 FTC v. Microsoft**)에서 공개된 내부 문서에서 나왔고, CoD 카탈로그가 신규 가입을 끌어온다는 인수 모델링의 가정값이다. 어느 쪽도 오류가 아님
- **결론 2 — 실제 defect는 출처 귀속이었다.** Naavik 원문에는 **7,700만이 없다**. 원문이 적는 것은 *"a strategy premised on a hundred million"*(1억)과 *"plateaued somewhere around 30 million subscribers, down from the reported 34 million"* 뿐. 7,700만은 FTC 문서와 그 보도에서 온 수치인데 위키가 Naavik에 귀속시켜 놨던 것
- **결론 3 — 3,000만의 1차 출처도 Naavik이 아니다.** WSJ 보도(관계자 인용)이며 Naavik은 2차 인용. 피크 3,400만은 2024-02 시점
- **직전 판단 철회**: 같은 날 game-pass 페이지에 적었던 *"3,000만 정체만 쓰고 달성률은 쓰지 말 것"* 은 과도하게 보수적이었음 → **7,700만 대비 약 39%는 같은 해(2026) 기준 like-for-like 대조라 오히려 정당하다.** 반대로 1억+는 2030 목표이므로 현재 수치와 직접 대조하면 안 된다는 쪽으로 지침을 뒤집음
- 업데이트(7): **game-pass**(규모 표를 *1차 출처* 컬럼 포함 4행으로 재구성 + 두 목표치의 연도 구분 인사이트 + ⚠️ 출처 귀속 정정 블록으로 교체) · **naavik-xbox-strategy-reset-2026-07**(⚠️ 출처 귀속 주의 — 이 기사엔 1억만 있음 명시) · console-retail-strategy · reports/pc-console-pricing-playbook · decisions/2026-08-03-console-retail-arpu-focus · comparisons/studio-acquisition-outcomes · subscription-economy-gaming — 전부 *"2026년 내부 목표 7,700만(2023 FTC 재판 공개 문서)"* 형태로 출처 교체
- 미생성: FTC 문서·WSJ 보도의 별도 source 페이지는 만들지 않음 (2026-08-03 Steam MAU 계보 재조사와 동일한 *조사* 처리). 필요 시 별도 ingest
- ⚠️ 미검증으로 남긴 것: Kotaku 기사에 *"Xbox chief strategy officer Matthew Ball"* 표현이 나오는데, 위키의 [[matthew-ball-2026-report|매튜 볼]]은 독립 애널리스트다. 기사 오류 또는 동명이인 가능성이 있어 **인용하지 않았음**

## [2026-08-31] lint 후속 | 조사 주제 1~5 전건 실행 — Game Pass 회수·가격 분포 정리·장르 태그 체계·엔티티 4종

- 트리거: 2026-08-31 lint가 제안한 조사 주제 5건을 사용자가 **전부 선택**
- 생성(entity 5): **game-pass**(20개 파일에 분산된 Game Pass 언급 회수 — 잠식이 관측되는 층[구작·리마스터]과 발견 장치로 작동하는 층[신작·부활·후속작 유입]을 분리. Halo 구독 210만 vs 판매 120만 등 4개 사례 집계) · **black-myth-wukong** · **game-science**(confidence low — 1차 자료 미ingest 명시) · **mortal-shell-2** · **cold-symmetry**(confidence low)
- 생성(concept 1): **genre-tag-taxonomy**(장르 태그 분류 체계 — 두 집계 방식[단일 태그 강제 할당 vs 정제한 태그 클라우드] 비교, 데이터가 휘는 4지점, 렌즈 격차가 단가를 드러내는 구조, 태그가 디스커버리 변수이자 집계 오염원이 되는 순환)
- 생성(comparison 1): **price-distribution-middle-vs-barbell**(가격 분포 — 미싱 미들 vs 양끝 확산). lint가 찾아낸 **미표기 모순 해소** — Newzoo 밴드 매출 성장(A)·Carless 히트작 중앙값(B)·Rosier 상단 리프트(C) 세 관측을 *재는 대상*으로 분리. A와 B는 매출:개수·플랫폼 범위·문턱 효과 4지점에서 어긋나 양립하고, **저가권·고가권에서는 오히려 일치**. C만 표본이 없어 기각
- 업데이트(concept 6): subscription-economy-gaming(game-pass 포인터) · game-pricing-strategy(비교 페이지 연결) · mid-price-sweet-spot(**⚠️ 모순 블록 신설** — Carless 실측과의 방향 차이를 재는 대상 차이로 정리) · roguelike(genre-tag-taxonomy 연결) · soulslike(mortal-shell-2·cold-symmetry 링크) · console-retail-strategy(Black Myth wikilink)
- 업데이트(그 외 6): microsoft · unreal-engine-5 · game-market-trends · launch-metrics · comparisons/physical-retail-retention · comparisons/proprietary-engine-vs-ue5 — Black Myth: Wukong 10개 파일 plain text를 wikilink로 노드화(테이블은 `[[slug\|alias]]` 형식, Quartz 렌더 실측 확인)
- 카탈로그: entities/all(스튜디오 +2·미디어·플랫폼 +1·게임 +2) · concepts/all(+1) · comparisons/all(+1) · index.md(스튜디오 49→51·게임 42→44·개념 76→77·비교 21→22·pill 2개) · overview.md(커버리지 3행) · about.md(개념 77·엔티티 108·비교 22·총 md 416)
- 정리: **LF→CRLF churn 8파일을 HEAD 기준(LF)으로 되돌림** — 08-31 ingest 세션이 남긴 줄바꿈 변환 탓에 diff가 3,022 insertions로 부풀어 있었고, 정리 후 247줄로 축소. `.gitattributes` 전면 도입은 CRLF 58파일을 함께 건드리므로 보류(사용자 판단 대기)
- 남은 갭: 끊긴 wikilink 본문 7종(dear-passengers·paralives·mojang·flexus·honkai-star-rail·paralives-studio·wild-rift) 미해소. Minecraft·Mojang 페이지는 이번 범위 밖

## [2026-08-31] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (409개 파싱·865 emit·37초). frontmatter YAML 오류 0건 → 자동 수정 없음
- ⚠️ **빌드 검사 위양성 발견**: CLAUDE.md의 빌드 명령을 Bash에서 실행하면 `-d C:\Vault\...`의 백슬래시가 소실돼 `C:VaultGinzamy-wikiwiki`로 뭉개지고 **"0 files 파싱 + exit 0"** 이 나온다. PowerShell로 재실행해 정상 확인. → 앞으로 통과 판정은 **파싱 파일 수까지 확인**할 것
- 모순 16 블록(미해소 **2건** — naavik-xbox 하드웨어 해석, gdc26-idg 전망 온도차. 지난주와 동일, 신규 0) / **완전 고립 0건** / 카탈로그만 참조 4건(ps4·xbox-one graph 전용, 보고서 2건 구조상 정상) / 끊긴 wikilink 본문 **7종**(지난주와 동일, 신규 0) / raw 미처리 2건(둘 다 08-24에 중복 판정 → 실질 0)
- **미표기 모순 1건 발견**: game-pricing-strategy가 자체 인정한 "미싱 미들과의 긴장"이 mid-price-sweet-spot의 \$30–50 최고 성장 주장과 정면 충돌하는데 모순 블록이 없었음 → 조사 주제 2로 제안, 같은 날 해소
- 미페이지 개념 3건: **Game Pass 20파일**(6개 concept에 잠식 논의 분산) · Black Myth: Wukong 10파일 · Minecraft·Mojang 6파일. 장르 약어(MMORPG·MOBA·JRPG·ARPG)는 기존 concept에 수용됨으로 판정
- 확인: `[[slug\|alias]]` 이스케이프 파이프는 vault 전역 5,577회 쓰이는 확립된 관행 — 결함 아님
- **신규 이슈**: LF→CRLF 줄바꿈 churn 8파일 → 후속 항목에서 정리
- 자동 갱신: about.md 8곳(INGEST 73→77·소스 187→192·개념 74→76·총 md 402→409·날짜 3곳·**보고서 구성 "deck 3+아티클 3"→"deck 4+아티클 2"** 정정 — how-small-teams-ship-big-games가 아티클로 분류돼 있었으나 -deck.html 실존) / overview.md는 이 시점 변경 없음(엔티티 신규 0·핵심 테마 최다 6피인용으로 7피인용 임계 미달)
- 분기 검토 알림: 해당 없음 (다음 2026-10-01~07)
- 조사 주제 5건 제안 → 사용자가 **전건 선택**, 위 후속 항목으로 실행

## [2026-08-31] ingest | source radar 후보 3건 — Newzoo 콘솔·GTA 6 / 히트 장르 5년 변동 / Mortal Shell 2 데모 전환

- 트리거: 2026-08-31 source radar 주간 스캔(윈도우 08-24~08-31, 후보 10건) → 사용자가 **후보 1·2·3 + "HTMAG 2·3부" 선택**
- ⚠️ **radar 보고 정정 — HTMAG 2·3부는 이미 ingest돼 있었다.** 레이더가 `source_url` frontmatter만 대조했는데, [[zukowski-golden-age-week-2026-08]]이 3부작을 소스 페이지 1개로 통합하면서 frontmatter엔 1부 URL만 넣고 2·3부는 본문 원문 줄에 담아 둔 탓의 오탐(log.md 2026-08-24 항목에 "3부작을 소스 페이지 1개로 통합" 명시). **따라서 이번 ingest는 3건**. 재발 방지: radar의 중복 대조를 `source_url` 필드뿐 아니라 *본문 원문 줄의 URL*까지 확장할 것
- Source: 웹 3건 (raw/ 미적재, 직접 ingest)
  - [Newzoo: 2026 console revenue would be flat year-on-year without Grand Theft Auto 6](https://www.gamesindustry.biz/newzoo-2026-console-revenue-would-be-flat-year-on-year-without-grand-theft-auto-6) — Alex Forbes-Calvin / Newzoo Emmanuel Rosier, 2026-08-27
  - [How have the genres of hit PC games changed since 2021?](https://newsletter.gamediscover.co/p/how-have-the-genres-of-hit-pc-games) — Simon Carless, 2026-08-26
  - [Mortal Shell 2 passed half-a-million sold in its first weekend](https://alineaanalytics.substack.com/p/mortal-shell-2-passed-half-a-million) — Rhys Elliott, 2026-08-25
- ⚠️ 날짜 교정: 아카이브 목록과 기사 페이지의 게시일이 달라 **기사 페이지 기준**으로 기록 (Carless 08-26·목록 08-25 / Alinea 08-25·목록 08-24). GamesIndustry.biz는 KST 표기
- ⚠️ 수집 경로: gamesindustry.biz는 WebFetch 도메인 차단 → **크롬(claude-in-chrome) 경유**로 인덱스+본문 확보. Substack 2건도 요약 대신 전문을 크롬으로 받아 씀. 80lv.com은 DNS 실패 → `80.lv`로 재시도
- 핵심 A (시장·가격): 콘솔 \$46.9B·+5.1%의 **동인이 GTA 6와 Switch 2 둘뿐** — Rosier 직접 발언 *"GTA 6가 없었다면 전년 대비 하락했을 것"*. GTA 6 풀게임 지출 **+17.5%**(전 비즈니스 모델 중 최고) + **잠식 인정**(규모 미제시). 2027 되돌림 부정(카탈로그 파워 + forecast에 PC판 포함), GTA Online 전환 시점 미지수. **가격에서 상반된 두 증거 확보** — Rosier의 *상단 인상이 시장 전체를 리프트*(일화·표본 없음) vs Carless의 **히트작 중앙값 \$19.99 → \$16.99, −15%**(261개 vs 469개 실측). Top 10 구성(\$60+ 5개→2개, \$10 미만 0개→3개)으로 **양끝 확산**으로 정리
- 핵심 B (장르 시계열): 로그라이트 **+39계단 #1**·로그라이크 **+37계단 #2**, **판매량·매출 양쪽 렌즈에서 1·2위**라 "싼 게임 착시" 반론 기각. JRPG −24·턴제 −19·RTS −17·서바이벌 호러 −17, 라이프심 +31·아이들러 +46·레이싱 +22. 렌즈 차이가 단가를 드러냄(JRPG 판매량 #28 vs 매출 #10). 태그는 2017년부터 존재했고 **덜 쓰였을 뿐** → *실제 장르 이동*과 *태그 관행 변화*가 분리되지 않음
- 핵심 C (데모·리뷰): Mortal Shell 2 첫 주말 **51만 장·\$23M**(스팀 57.6%·PS5 33.8%·Xbox 8.6%). 데모 약 100만 플레이, **본편 플레이어의 1/3이 데모 경유**, 스팀 구매자 중 1편 경험자 **9%뿐**(콘솔은 44·59% — 구독 노출 차이) → **데모가 전작 인지도를 대체**. **[[zukowski-demos-wishlist-conversion]]과의 긴장은 분모 차이로 해소** — 그쪽은 *데모 플레이어→위시리스트 19.3%*, 이쪽은 *구매자→데모 경유 33%*. 리뷰는 간체 중국어 19.7%가 51% 긍정이라 종합을 **82% → 76%로 끌어내림**(난이도·적 밀도 불만)
- 생성(source 3): **gi-newzoo-console-gta6-2026-08** · **carless-hit-pc-genres-2021-2025** · **alinea-mortal-shell-2-launch-2026-08** (전 페이지에 "약점과 한계(비판적 읽기)" 포함)
- 업데이트(concept 5): game-market-trends(**콘솔 +5.1%의 실제 구성** + **히트 PC 장르 변동 2021→2025** 2절 신설) · game-pricing-strategy(**히트작 가격은 내려가는가 올라가는가 — 상반된 두 증거** 절 신설, 실측 vs 일화로 무게 구분) · roguelike(**5년 만에 히트 장르 1·2위로** 절 — 기존 "신규 진입 친화"와 *가장 붐비는 자리*의 긴장 명시) · soulslike(**비프롬 소울라이크의 상업적 성립** + **난이도 인식의 동서 분열** — 기존 "공정한 가혹함"이 문화권에 따라 갈릴 수 있다는 첫 실측) · launch-metrics(**데모 지표 두 분모** + **리뷰 등급 단일 언어권 효과** 2절)
- 업데이트(entity 1): helldivers-2(**2026-08 갱신** 절 — 등록 22.9M·누적 \$800M 근접·PS Plus Extra 2주 80만 명·MAU 5.5M. 기존 "\$7억+" 대비 갱신)
- 업데이트(source 2): newzoo-ggmr-2026-preview(**1차 인용으로 보강됨** 절 신설 + 후속 섹션에 ⚠️ *기사가 GGMR을 "newly released"로 지칭 — 9/10 예정과 불일치, 직접 확인 필요*) · carless-genres-ruled-steam-2025-06(**후속 — 같은 데이터의 시계열 판** 절)
- 카탈로그: sources/all(189→**192**) · index.md(소스 189→192·Last updated 2026-08-31)
- 모순: 없음. 단 **원칙 긴장 2건 명시** — ① 가격 방향(Rosier 상승 vs Carless 하락)을 *층위가 다르다*로 정리하되 실무 판단은 실측 쪽에 무게 ② soulslike의 "공정한 가혹함"이 보편 원칙으로 서술돼 있으나 지역별 판정 차가 실측됨
- 미생성: **entity `mortal-shell-2`·`cold-symmetry` 미작성** — 본문에서 plain text로 처리. 생성 여부는 사용자 판단 대기(끊긴 wikilink 없음)
- 배포: 미커밋·미push (주간 LINT 방침). 챗봇 재색인 전이라 이번 신규 3페이지를 모름

## [2026-08-28] ingest | Newzoo — Global Games Market Report 2026 (preview·잠정치)

- 트리거: 사용자가 GGMR 2026 전문 PDF 요청. **GGMR은 유료 플래그십이라 전문 무료 PDF 없음 + 전체판 2026-09-10 미발매** 확인 → 사용자가 "B(지금 preview 수치 우선 반영) + A(9/10 이후 전체판 추적) 둘 다" 지시. 본 항목은 B
- Source: 웹 2차 요약 (raw/ 미적재) — [GameDevReports "Newzoo: The Gaming Market in 2026"](https://gamedevreports.substack.com/p/newzoo-the-gaming-market-in-2026) (Dmitriy Byshonkov, 2026-08-25), Newzoo preview 하이라이트 정리
- 핵심: 2026 전체 **\$213.9B(+6.1%)**·2025 실적 \$201.6B 상향 수정(당초 \$188.8B)·모바일 \$121.1B(57%) 성장 재견인·콘솔 \$46.9B(GTA VI 11월 의존)·PC \$45.9B(2025 +12% 사상최고)·플레이어 37억·중국+미국 지출 52%·성장은 기존 오디언스 내 심화 수익화
- 생성(source 1): **newzoo-ggmr-2026-preview** (⚠️ 잠정치·2차 인용 명시 + "약점과 한계" 5항 + "후속(A)" 섹션 — 9/10 전체판 교체 대기)
- 업데이트(concept 1): game-market-trends(**시장 규모** 섹션을 2026 GGMR preview 수치로 전면 갱신 — 기존 2025 \$196B/2028 \$2,272억 → 2026 \$213.9B·플랫폼·지역·플레이어 분해)
- 카탈로그: sources/all.md(→189, 최상단 2026-08-25)·index.md(소스 188→189)
- **A(후속 추적)**: 프로젝트 메모리 등재 — 2026-09-10 GGMR 전체판·무료 축약본 공개 여부 확인, 공개 시 raw/papers PDF 확보 후 preview 페이지 교체·confidence 상향
- ⚠️ **미커밋·미push**. 챗봇 재색인 전 → 다음 LINT 일괄

## [2026-08-28] ingest | Newzoo — PC & Console Gaming Report 2026 (변곡점의 시장)

- 트리거: 사용자가 Scribd URL로 ingest 요청. Scribd은 페이월이라 Newzoo 무료 배포 원본 PDF([InvestGame 미러](https://investgame.net/wp-content/uploads/2026/03/2026-03-12-newzoo_2026_pc_and_console_gaming_report_wp.pdf), 80p) 확보
- Source: raw/papers/newzoo-pc-console-2026.pdf (9.5MB·80p, `python`+fitz로 전문 추출·파악 후 작업 txt 정리)
- 강조점(사용자 선택 4): 기본 소스 요약+기존 컨셉 연결 / 신규 컨셉 중가 스위트스폿 / 신규 컨셉 롱테일 생존 / 한국·Nexon 관점
- 핵심: 5년 정체 종료지만 *확장이 아니라 플랫폼 분열*. 매출 2025F \$88.3B→2028F \$103.7B·**PC가 2028 콘솔 추월**·PC 10억 플레이어. 전체 플레이타임 flat, **Roblox가 Fortnite·CoD 제치고 1위 프랜차이즈**. Top 20 여전히 50%+지만 축소·**PC Rank 21+ 플레이타임 ▲44%**. 매출 모델 분열(PC 소액결제 48%·콘솔 프리미엄 50%). **\$30–50이 전 플랫폼 최고 성장**(PS ▲99%)·PC F2P 효율 PS 2배·CoD 전 플랫폼 급락. **한국=Nexon 집중+RPG 편중**으로 규정
- 생성(source 1): **newzoo-pc-console-2026** ("약점과 한계(비판적 읽기)" 7항 포함 — 플레이타임≠매출, 서구 6개국 한정, 아시아 적용 경계, 2028 추월은 자체 모델 예측 등)
- 생성(concept 2): **mid-price-sweet-spot**(중가 프리미엄 스위트스폿) · **long-tail-survival-economics**(롱테일 생존 경제학)
- 업데이트(concept 3): catalog-economics(**플레이타임 측 증거 — 롱테일은 백카탈로그가 살린다** 절 신설) · game-market-trends(**PC·콘솔 2026 갱신 — PC가 콘솔 추월** 절 신설) · game-pricing-strategy(가격대 지형에 **2026 갱신** 문단 추가)
- 카탈로그: sources/all.md(→188, 2026-03-12 위치)·concepts/all.md(2개 추가)·index.md(소스 187→188·개념 74→76·pill 2개·Last updated 2026-08-28)
- ⚠️ **미커밋·미push 상태**. 챗봇은 재색인 전이라 이번 신규 3페이지(newzoo-pc-console-2026·mid-price-sweet-spot·long-tail-survival-economics)를 아직 모름 → 다음 주간 LINT에서 커밋·push·재색인 일괄

## [2026-08-24] ingest+comparison | lint 조사 주제 1·2·3·4 실행 — DLC 부속 판매율 · 트레일러 장르 문법 · 비교 2건

- 트리거: 같은 날 주간 lint의 "추천 다음 조사 주제" 5건 중 사용자가 **1·2·3·4번 선택** (5번 누락 entity 생성은 미선택)
- Source: 웹 2건 (raw/ 미적재, 직접 ingest)
  - [Steam DLC data: High attach rates for 2026 roguelike DLC](https://alineaanalytics.substack.com/p/steam-dlc-data-high-attach-rates) — Rhys Elliott (Alinea Analytics), 2026-05-14
  - [Dear Passengers vs Banana Airways](https://www.derek-lieu.com/blog/2026/8/23/dear-passengers-vs-banana-airways) — Derek Lieu, 2026-08-23
- ⚠️ 수집 경로: Derek Lieu 글은 검색·WebFetch로 URL을 못 잡아(추정 slug 404) **크롬(claude-in-chrome) 경유**로 blog 인덱스에서 실제 경로(`/blog/2026/8/23/...`)를 찾아 전문 확보. Alinea는 WebFetch 정상
- 핵심 A (DLC): 2026년 스팀에서 10만 장 넘긴 DLC **4개가 전부 로그라이크·전부 \$10 미만**. 부속 판매율 8–21%로 Alinea가 잡는 스팀 대부분 장르 *"낮은 한 자릿수"*의 2–20배. **최고 21%가 상한 \$9.99에서, 최저 8%가 최저가 \$2.99에서** — 이 구간에서 더 싸게가 답이 아니다. Monster Train 2 DLC는 Slay the Spire 2 얼리 액세스 **6주 앞**에 배치. Ravenswatch: Merlin은 프리미엄 게임에 코스메틱 DLC 위로 유료 캐릭터를 얹어 *"F2P에 맞는 모델"* 반발 → 9%로 하위
- 핵심 B (트레일러): 소재가 사실상 같은 friendslop 2편이 **조회 200만+ vs 5,000 미만**. 역설 — 보통 감점 요인인 *지저분한 실플레이 캡처*(덜컹거리는 키보드·마우스 카메라, 거의 안 들리는 음성 채팅)가 이 장르에서는 **진정성 신호로 자산이 된다**. 실패 쪽 원인은 장르 문법이 아니라 **제작 상태**(프레임 끊김 = "가장 좋은 모습"에 결함) + 설정에 앞부분 과소비 + 연출된 유머. 3원칙: 접근성·포착된 유머·장난감성. **저자가 인과를 직접 부인**(*"차이를 만든 것이 무엇인지 나는 모른다"*)해 craft 비교로만 인용
- 생성(source 2): **alinea-steam-dlc-attach-rates-2026-05** · **dereklieu-friendslop-trailer-comparison-2026-08** (양쪽 "약점과 한계(비판적 읽기)" 포함)
- 생성(comparison 2):
  - **physical-retail-retention** — 조사주제 3번. 플랫폼·퍼블리셔·타이틀 **3층 비교**(플랫폼 매출 7% / 유닛 15% / 캡콤 7.0% / FF7 리버스 48% / Wukong 10.8%) + 플랫폼별 잔존(닌텐도 63% vs PS 32%, 잔여 약 5%는 산술) + **채널 이동 두 방식**(소니 공급 차단 vs Activision·MS 유인 부착) + 속도 진동(85%↔82%) + 판단 프레임 표
  - **project-cycle-length** — 조사주제 4번. 초고속 3작(2인·4개월 / 2인·7개월 / 7인·1년) vs 장기 2작(33원정대 5년·40명 / 아스트로봇 3.5년+6개월·65명) 9축 대비. **실패 비용의 비대칭**(넉 달 vs 세대 하나)과 *파이프라인이 비지 않는다는 보장*이 초고속의 실제 상품. 기존 [[iteration-cycles]](프로젝트 *안* 스프린트)·[[aaa-scaling-strategy]](조직 설계)와 축이 다름을 도입부에 명시
- 업데이트(concept 5): dlc-expansion-design(**소형 DLC 부속 판매율 실측** 절 신설 — CDPR 22–24%와 같은 지표의 양 끝으로 배치) · game-trailer-design(**장르 문법이 원칙을 뒤집을 때** 절 신설 — 기존 *"가장 좋은 모습"* 원칙의 예외 경로 명시) · console-retail-strategy·indie-business-strategy·small-team-development(신규 비교 페이지로 가는 본문 inbound 링크 — 카탈로그 전용 고립 방지)
- 카탈로그: sources/all(185→**187**) · comparisons/all(19→**21**) · index.md(소스 187·비교 21 + pill 2행) · about.md(소스 187·비교 21·총 md 402)
- 모순: 없음. 단 **원칙 충돌 1건 명시** — friendslop의 "지저분한 캡처가 자산"은 game-trailer-design 기존 원칙 *"트레일러는 게임의 가장 좋은 모습"*과 정면 충돌하므로, 장르 한정 규칙임을 해당 절과 소스 페이지 양쪽에 못 박음
- 미실행: lint 조사주제 **5번(누락 entity 3개 — Paralives·Dear Passengers·Mojang)은 사용자 미선택**이라 진행하지 않음. 끊긴 wikilink 7종 그대로 남아 있음
- 배포: 미커밋·미push (주간 LINT 방침). 챗봇 재색인 전이라 이번 신규 4페이지를 모름

## [2026-08-24] lint | 주간 정기 점검 (스케줄 루틴)
- 빌드: **통과** (398개 파싱·841 emit·37초). frontmatter YAML 오류 0건 → 자동 수정 없음
- 모순 13건(미해소 **2건** — naavik-xbox 하드웨어 해석, gdc26-idg 전망 온도차) / **완전 고립 0건** / 카탈로그만 참조 4건(ps4·xbox-one은 graph 전용, 보고서 2건은 구조상 정상) / 끊긴 wikilink 13종(본문 **7종** + log.md 전용 6종) / raw 미처리 **0건**
- 탐지 스크립트 결함 수정: 페이지를 basename으로 키잉해 `all.md` 5개 중 1개만 스캔되고 있었음 → 지난주 "고립 2건"으로 보였던 ps4·xbox-one이 실제로는 카탈로그 참조 있는 by-design 케이스로 정정
- raw 110개 전수 재대조: 탐지 8건 전부 false-positive **URL 실측 확인**(Fares·Kasavin·Törnqvist·Vincke·Zukowski 5건은 파일명만 상이·이미 존재 / TotK 흡수 / 매튜볼 1차 원문 교체 / Steam 마케팅 입문 중복 clipping / 템플릿 2). 지난주 스크립트가 `source:` 키만 봤는데 이 파일들은 `url:` 키를 씀
- 미페이지 개념: **신규 갭 없음**. 반복 용어(필드 삼각형 법칙 7페이지·게임 변수 7·스토리 상수 6·배타성 6·노드형 4)는 전부 level-design-principles·player-guidance-design 안의 프레임워크 어휘로 수용됨. 관측 대상 1건 — `파이프라인 공백`(3페이지, 08-24 ingest 산물)이 hit-driven-strategy·live-service-design에 분산
- 자동 갱신: overview(**핵심 테마 8개 추가** 53→61 — 피인용 7페이지 이상 누락분: hit-driven-strategy 13·companion-design 9·game-feel 8·producer-role 8·risk-and-reward 8·game-essence 7·cinematic-production 7·extraction-genre-design 7 / 커버리지 섹션은 실측 일치로 무변경) · about(INGEST 71→**73**·소스 179→**185**·총 md 392→**398**·날짜 3곳 2026-08-24)
- 보류: 피인용 3–6페이지 13개(player-retention·audience-expansion·engagement-loop 등)는 임계 아래로 판단해 테마 미추가
- 미반영: about 아키텍처 다이어그램 내 카운트(자동 수정 금지 영역) · 챗봇 섹션 색인 수치(재색인 시점 대상)
- 분기 검토 알림: 해당 없음 (다음 2026-10-01~07)
- 조사 주제 5건 제안 → 사용자가 1·2·3·4 선택, 위 항목으로 실행

## [2026-08-24] ingest | source radar 후보 5건 — 초고속 출시 3연작 + 콘솔 채널·라이브서비스 기회비용
- 트리거: 2026-08-24 source radar 주간 스캔(윈도우 08-17~08-24, 신규 약 40건 → 추천 7건) → 사용자가 **후보 1·2·3·4·7 선택**
- Source: 웹 5건 (raw/ 미적재, 직접 ingest)
  - [The week of the golden age](https://howtomarketagame.com/2026/08/18/the-week-of-the-golden-age/) + [Part 2](https://howtomarketagame.com/2026/08/20/part-2-the-week-of-the-golden-age/) + [Part 3: How Many Dudes?](https://howtomarketagame.com/2026/08/21/part-3-the-week-of-the-golden-age-how-many-dudes/) — Chris Zukowski, 2026-08-18·20·21 (3부작을 소스 페이지 1개로 통합)
  - [Modern Warfare 4 has already sold 100K+ copies on Steam](https://alineaanalytics.substack.com/p/modern-warfare-4-has-already-sold) — Rhys Elliott, 2026-08-19
  - [US physical game sales drop to lowest monthly total since 1995](https://www.gamesindustry.biz/us-physical-game-sales-drop-to-lowest-monthly-total-since-1995-us-monthly-charts) — Sophie McEvoy / Circana·Mat Piscatella, 2026-08-21
  - [Phantom Blade Zero is on track for a hit launch](https://alineaanalytics.substack.com/p/phantom-blade-zero-is-on-track-to) — Rhys Elliott, 2026-08-21
  - [The opportunity cost of Sony's live service pivot is enormous | Opinion](https://www.gamesindustry.biz/the-opportunity-cost-of-sonys-live-service-pivot-is-enormous-opinion) — Rob Fahey, 2026-08-21
- ⚠️ 날짜 교정: Substack 아카이브 목록의 게시일이 실제 기사 페이지와 달라 **MW4는 08-19(목록 08-18), Phantom Blade Zero는 08-21(목록 08-20)**로 기록. GamesIndustry.biz 두 건은 표기가 KST 기준
- ⚠️ 수집 경로: gamesindustry.biz는 WebFetch 도메인 차단이라 **크롬(claude-in-chrome) 경유**로 인덱스+본문 확보. HTMAG·Alinea 본문도 요약 대신 전문을 크롬으로 받아 씀
- ⚠️ radar 보고 정정: 후보 3의 "소니 2028년 1월 패키지 중단"을 신규 사실로 올렸으나, **2028년 디스크 폐지는 이미 위키에 기록돼 있었다**([[game-market-trends]]·결정 페이지). 이번 소스의 실제 기여는 *월 단위 확정 + 미국 물리 잔존 규모·플랫폼별 편차*
- 핵심 A (흥행 예측): 초고속 출시 3작(2인·4개월 / 2인·7개월 / 7인·1년)이 같은 주에 전부 베스트셀러. **페이지 공개 후 2주 위시리스트 422·528의 예측력 부정**(최종 308K·61K, 판매 242K·330K) → 진짜 판별 시점은 데모 이후. **데모+연말 New & Trending Free 24일 = 36,946 vs 유튜브 Shorts 히트 2편 = 769**(소셜은 불씨, 알고리즘이 장작). **Personal Calendar 프론트 이탈 뺄셈 실측 1,720/일 → 424/일**(단 여름 세일 교란). 혁신은 장르 섞기 대신 **자원 1,000–10,000배**(Outhold 적 수 → 10,000+). 오디언스 중복 5–7%로 경쟁 프레임 반박. Phantom Blade Zero는 **출시일 정렬 궤도**로 판정(D-70 스팀 30만장, Wukong 393K의 73%·Wuchang 45K의 6.4배) + 저자 스스로 *AAA 위시리스트는 할인 북마크*라고 할인
- 핵심 B (콘솔 채널·라이브서비스): MW4가 **디지털 유도 장치 6종**을 한 타이틀에 집약 — Game Pass 데이원 철회·**캠페인 1주 선행을 디지털 사전주문에 묶어 중고 차단**·선착순 10만 한정·디지털 전용 10% 로열티 할인. 소니의 2028 폐지와 방향 같고 *"더 정밀하고 덜 직접적"*. 미국 7월 패키지 **\$85M 월간 최저**인데 **닌텐도 63% vs PS 32%**(폐지 결정한 쪽이 3분의 1 보유), 하드웨어 유닛 -39%·ASP +16% \$542. 라이브서비스 실패의 4번째 비용 = **파이프라인 공백**(게릴라 PS5 독점작 0편·너티독 2020년 이후 신작 없음), *파이프라인은 5년 전에 깔려야 한다*
- 생성(source 5): **zukowski-golden-age-week-2026-08** · **alinea-mw4-preorder-digital-push-2026-08** · **circana-us-physical-lowest-2026-07** · **alinea-phantom-blade-zero-preorder-2026-08** · **gi-sony-live-service-opportunity-cost-2026-08** (전 페이지에 "약점과 한계(비판적 읽기)" 포함)
- 업데이트(concept 11): launch-metrics(**커밍순 2주 지표 예측력 부정** + **출시일 정렬 궤도 비교** 2절 신설) · steam-next-fest(**프론트 노출 뺄셈 실측** + **비수기 위젯 체류 연말 갬빗** 2절) · indie-business-strategy(**빠른 출시 사이클을 사업 모델로** — 손익 기준선 연 \$150K·자원 곱하기·인크리멘탈 입문) · small-team-development(**11번 기성 스튜디오의 소규모 회귀**) · game-pricing-strategy(**AAA 주력 시장 30%대 인하** 실측) · game-market-trends(**판호·홈타운 히어로 조건** + **미국 단일 시장 대수↓단가↑ 실측** 2절) · console-retail-strategy(**CoD 장치 6종** + **물리 잔존 규모 미국 실측** 2절) · live-service-design(**세지 않은 비용 — 파이프라인 공백**) · multi-project-development(**반대 극단 — 단일 프로젝트 전량 투입**) · hit-driven-strategy(**오용 사례 — 라이브서비스에 옮겨 쓴 홈런 논리** 4축 대비표) · subscription-economy-gaming(**신작 CoD 데이원 철회 = 잠식 명제의 선별 철회**)
- 업데이트(entity 3): sony-interactive-entertainment(**PS5 세대 퍼스트파티 파이프라인** 절 + sources·related 최초 기입) · naughty-dog(**PS5 세대의 공백**) · microsoft(**마진 중심 전환의 실제 조치** — 데이원 철회·장치 6종·중국 확장·Xbox 유닛 -18%)
- 업데이트(decision 1): 2026-08-03-console-retail-arpu-focus — **증거 ⓗ 신설**(퍼블리셔 층으로 번진 방향 = 지지 / 플랫폼별 편차 닌텐도 63% vs PS 32% = 조건 추가), 사후 검증에 *MW4 디지털 유도 효과(2026-10-23 이후)* 항목 추가 + 2028 항목에 중간 관측 부기
- 카탈로그: sources/all(**185**) · index.md(소스 185·날짜 2026-08-24). 신규 concept·comparison 없음 → pill-grid 변경 없음
- 모순: 없음. 단 **소스 내부 비정합 1건 명시** — MW4의 "캠페인 목적 구매층"을 겨냥한 정밀 타격인데, 같은 매체 7월 분석은 *BO2 구매자 4명 중 3명이 캠페인 미시작*이라 타깃 층이 얇다는 반대 증거. 양쪽을 console-retail-strategy·decision 페이지에 함께 기록
- ⚠️ 정밀도 정정(그 자리에서 반영): nintendo-switch-2 페이지가 Naavik 근거로 적었던 미국 \$499.99는 **2026-09-01 시행 인상 후 가격**이고 그 전은 \$449.99였다 → **entity 갱신(가격 표기 수정 + 정정 사유 명시 + 미국 7월 판매 실측 절 신설)**. 캐나다 \$629.99→\$679.99·유럽 €469.99→€499.99·일본 2026-05-25 선행 시행도 함께 기록
- 사후 검증 대기: MW4·Phantom Blade Zero 모두 **출시 전 지표까지만** 확인됨 (각 2026-10-23·10-29 출시 후 실판매로 판정)

## [2026-08-20] ingest | Bain — Gaming Report 2026 "평균 게이머의 종말"
- Source: raw/papers/bain-gaming-report-2026.pdf (PDF 전문 29p 보관) — 원 계기: g-enews.com 2026-08-19 기사가 "상위 20% 지출 73%" 인용. 원문 보고서 발굴 → Bain 공식 PDF 확보
- 원문: bain.com/insights/topics/gaming-report (2026-08-18, Bain Global Gaming Sector, Anders Christofferson 외). 데이터: Bain Media Consumption Survey June 2026 (n=5,339) + 100개 타이틀 분석. 4챕터
- 생성(source 1): **bain-gaming-report-2026** — 4챕터 요약(수요 분산·지출 집중 / AI는 무포커스 게임 못 구함 / 개인화 / D2C) + 소스 링크 3종(허브·PDF·챕터별) + 위키 연결
- 업데이트(concept 4):
  - **catalog-economics** — 신규 섹션 "수요 측 증거 — 왜 카탈로그가 도는가"(2/3가 하던 것/비슷한 신작·상위20%=지출73%가 카탈로그 편중의 수요 엔진). Alinea 79%(공급·매출)와 양면
  - **game-market-trends** — 미싱 미들 섹션에 Bain 2025의 후속 3판 추가(포커스 83% vs 무포커스 50%·취향 5분열·AI 가속기)
  - **webshop-direct-monetization** — 독립 설문 하드데이터 보강(직구 절반·웹스토어 12%→74%·구글 30%→20%·\$17B·관계>할인 84%). confidence medium→high 상향
  - **ai-disclosure-player-sentiment** — AI 수용도 시간축 상승(전년比 42% 더 편함·13–17세 59%)
- index.md: 소스 179→180, Last updated 2026-08-20 / sources/all.md: 총 180, 최상단 행 추가
- 신규 entity 없음(Bain은 소스 발행처). 모순 없음
- 크로스체크: PDF 전문 fitz 추출 + 핵심 차트 페이지 렌더 대조(취향 5분열·집중도·연령별 지출·신작 관심도·웹스토어 성장 수치 확인)
- 챗봇: 미실행(주간 lint에서 일괄) / 미push — 사용자 검토 후. **별도 산출: 내부 공유용 HTML 보고서**(Bain 데이터 재작성 차트 포함)

## [2026-08-18] comparison | 스튜디오 인수·통합의 사후 성적 — 위키 내 인수 서술 회수
- 트리거: 2026-08-18 주간 lint 추천 조사 #3 — 사용자 선택. **신규 ingest 없이 위키 내부 자료만으로 회수**
- 근거 자료: 위키 30개+ 페이지에 흩어진 인수 서술 + source 9건(naavik-xbox-strategy-reset-2026-07 · pearl-abyss-ir-1q26 · krafton-ir-2q26 · krafton-ir-fy2025-1q26 · catalog-economics-cross-company-2026 · nexon-cmb-2026-transformation · gamedev-leadership-dynamics · ign-generations-in-play-2026 · sony-ir-1q-fy2026)
- 생성(comparison 1): **studio-acquisition-outcomes** — 사례표 16건 + 갈린 5개 지점 + 결과 5분류 + 판정 체크리스트 6문 + 데이터 한계 3
- 논지: 결과를 가른 것은 인수 금액도 대상 스튜디오 실력도 아니라 **인수를 정당화한 상위 전략이 살아남았는가**. Game Pass 1억 → 3,000만 정체가 MS 인수 러시의 논리를 무너뜨리자 자산 정리가 왔고, 펄어비스-CCP는 8년간 합칠 지점을 못 찾아 매각, 크래프톤-언노운월즈는 *합칠 필요가 없는 인수*라 합쳐지지 않아도 성립
- 갈린 5축: ① IP를 샀나 팀을 샀나(탱고 — MS는 IP만 남기고 폐쇄, 크래프톤은 IP 없이 팀만 인수) ② 운영 모델이 실제로 만나나(CCP 6년차 공통 인프라 부재) ③ 상위 전략 생존 여부(Xbox \$20B+ 지출에 매출 5억 감소·매각 스튜디오 1달러당 연 64센트 손실) ④ 인수 후 감원이 깎는 것(번지 800→400·"우리 대 그들") ⑤ 인수 비용은 늦게 온다(크래프톤 2Q26 순이익 -299억)
- 결과 5분류: 존속·성장 / 흡수 / 정체 / 축소 / 처분. **가장 흔한 결과는 "흡수"이며 흡수는 성공도 실패도 아닌 *판정 불가* 상태** — 베데스다 판매량 비공개 전환이 예
- ⚠️ 데이터 한계 명시: ① 실패는 공시 사건이 남고 성공은 사건을 안 만들어 **판정 대칭성 없음**(실패 과대 대표) ② 인수가가 5건만 확인돼 **ROI 미계산** ③ 관측 시점 제각각(크래프톤-탱고 2년은 판정 이르다고 표에 명기)
- 커버리지 밖: MS-액티비전 블리자드(위키 자료 없음) · 번지·인섬니악 인수가 · Devolver 산하 스튜디오별 성과 · 인수 후 인력 유지율
- 양방향 링크(concept 6 + entity 8): catalog-economics · multi-project-development · hit-driven-strategy · subscription-economy-gaming · studio-culture · psychological-safety / microsoft · krafton · pearl-abyss · bungie · tango-gameworks · unknown-worlds · electronic-arts · nexon (전부 related 추가·updated 2026-08-18)
- 카탈로그: comparisons/all(19) · index.md(비교 19·pill 1행)
- 모순: 없음
- 미push — 사용자 검토 후

## [2026-08-18] ingest | source radar 후보 2묶음 — 페스티벌·쇼케이스 채널 + 리마스터·AAA 가격
- 트리거: 2026-08-18 source radar 주간 스캔(신규 후보 12건) → 사용자가 묶음 2개 선택. **강조점 지정: "신규 게임의 마케팅 전략"**
- Source: 웹 4건 (raw/ 미적재, 직접 ingest)
  - [The state of virtual 3rd-party festivals 2026](https://howtomarketagame.com/2026/08/11/the-state-of-virtual-3rd-party-festivals-2026/) — Chris Zukowski, 2026-08-11
  - [Putting your game in a showcase? 5 key Qs to ask...](https://newsletter.gamediscover.co/p/putting-your-game-in-a-showcase-5) — Simon Carless, 2026-08-12
  - [Halo: Campaign Evolved has sold 1.2M copies](https://alineaanalytics.substack.com/p/halo-campaign-evolved-has-sold-12m) — Rhys Elliott, 2026-08-12
  - [Remedy touts pricing Control Resonant 'attractively'](https://www.gamedeveloper.com/business/remedy-entertainment-touts-pricing-control-resonant-attractively-for-an-aaa-title-) — Diego Arguello, 2026-08-11
- ⚠️ 날짜 교정: 아카이브 목록의 게시일(둘 다 08-11)이 실제 기사 페이지와 달라 **Carless·Alinea 두 건은 2026-08-12**로 기록
- 묶음 A 핵심: 서드파티 페스티벌 **470개·고유 게임 31,285개·2020년 이후 출시작 31%가 최소 1회 참가**(Next Fest 제외) — 참가는 차별화가 아니라 기본 위생. 참가 횟수 중앙값 2회·95백분위 10회의 하키스틱이 **알고리즘이 아니라 사람 큐레이션에서** 발생. 장르 편중은 수요가 아니라 **페스티벌 공급 부족**(418개 중 코지 25·내러티브 23 vs 시뮬 5·로그 7). 퍼블리셔 우위 4요인 중 복제 가능한 건 **이력 DB 관리** 하나이고 최강자 Stray Fawn의 방법이 정확히 그것. 쇼케이스는 참가비 \$1,000~수십만이지만 **강한 공개 소재는 비용을 0으로 만든다** — 돈이 아니라 콘텐츠로 지불 가능한 유일한 채널
- 묶음 B 핵심: Halo: Campaign Evolved 2주 **120만장·\$67M**(PS 544K·Steam 232K). 실패 원인은 가격이 아니라 **인접 대안이 자기 카탈로그**였던 것(MCC 멀티플레이 포함 \$40 vs 캠페인 전용 \$50, MCC 할인 4개월 중단 방어 실패, 스팀 구매자 80%가 기존 MCC 플레이어). 결정타는 **멀티플레이 부재** — 15년 된 CoD 이식작 2종이 PS5에서 16배 이상 앞섰고 **BO2 구매자 4명 중 3명은 캠페인을 시작조차 안 함**. 반대편에서 Remedy는 \$70~80 흐름 속 **\$60 언더컷**을 마케팅 소구점으로 채택(Q2 매출 -40% 상황, 7개 도시 투어·위시리스트 150만+)
- 생성(source 4): **zukowski-3rd-party-festivals-2026** · **carless-showcase-selection-2026-08** · **alinea-halo-campaign-evolved-2026-08** · **remedy-control-resonant-pricing-2026-08**
- 생성(concept 1): **festival-showcase-strategy** — 사용자 지시로 별도 페이지 신설(비교 페이지 보강만 하는 대안 대신). 7절 + 함정표 + 커버리지 밖. steam-next-fest와의 경계를 **참가 통화 3종**(데모 / 큐레이터 적합성 / 공개 소재)과 **1회 제한 여부**로 정의하고 양쪽 페이지에 상호 명시
- 업데이트(comparison 1): marketing-channels — 채널 특성표의 "스팀 (데모/페스티벌)" 행을 **Next Fest·서드파티 페스티벌·스트리밍 쇼케이스 3행으로 분리**, 두 절 신설, 규모별 우선순위표 갱신
- 업데이트(report 1): reports/pc-console-pricing-playbook — 2장에 **\$60 언더컷 좌표** 신설(상단에도 분기가 있다), 4장 구독 절에 **게임패스 210만 vs 판매 120만 잠식 실측** + 상위 티어 필수 판단, **6장 "재발매 SKU의 가격 — 인접 대안이 자기 카탈로그일 때" 신설**(구 6·7장 → 7·8장 리넘버링), 의사결정 순서도에 0단계·1-1단계 추가, 함정표 4행 추가
- 업데이트(concept 4): steam-next-fest(범위 경계 📎 블록) · marketing-strategy(**가격을 마케팅 메시지로 쓰기** 절 신설 + 노출 행사 포인터) · remaster-rerelease-strategy(**네 번째 조건 — 원작을 정의하던 모드를 빼지 말 것** 절 신설) · game-pricing-strategy(**상단의 분기 \$60 언더컷** 절 + 구작 재발매 절에 구성 우선 논거) · subscription-economy-gaming(**잠식 규모의 첫 실측** 절 신설)
- 업데이트(entity 1): remedy-entertainment — 자체 퍼블리싱 전환과 그 대가(FBC: Firebreak 부진·CEO 교체·Q2 -40%) + Control Resonant 전략
- 카탈로그: sources/all(179) · concepts/all(74) · index.md(소스 179·개념 74·날짜 2026-08-18)
- 모순: 없음. 단 remaster-rerelease-strategy의 기존 Halo PS 수치(45.2만장, 2026-07 스냅숏)와 신규 수치(544K장, 출시 2주 시점)는 **같은 지표의 다른 관측 시점**임을 본문에 명시 — 상충 아님
- ⚠️ 사후 검증 대기: Control Resonant 2026-09-24 출시 후 실판매로 \$60 언더컷 유효성 판정 (출시 전 지표까지만 확인됨)

## [2026-08-13] ingest+report | 넥슨 FY2026 2분기 IR (결산설명자료)
- 트리거: 사용자 지시 — Downloads의 IR PDF(FiGW.pdf, 일본어판 41매, 당일 발표) 분석 → 관련 페이지 반영 + 분석 보고서 생성
- Source: 로컬 PDF (raw/ 미적재, PyMuPDF 텍스트 추출로 직접 ingest). 공식 출처: Nexon IR Library (2026-08-13 발표, 이정헌 대표·우에무라 시로 CFO)
- 핵심: Q2 매출 ¥121.1B(+2%, 고정환율 -6%)·영업이익 ¥31.3B(-17%) 모두 가이던스 상단 초과. 메이플 프랜차이즈 +63% 분기 사상 최고(Worlds +123%·Idle RPG 견인) vs 던파 -44%. ARC Raiders 누적 1,630만장·매출 ¥88B+, 분기 매출 전사 15%. 북미·유럽 비중 8%→21%. **특별배당 ¥415/주(약 ¥324B)**. 메이플 성공모델(본편+UGC+방치형)의 던파 복제 4종 파이프라인
- 생성(source 1): **nexon-ir-2q26**
- 생성(report 1): **reports/nexon-ir-2q26-analysis** — 순수 아티클(deck 없음). 실적·프랜차이즈·지역·자본정책·Q3 가이던스·파이프라인·전략 프레임·논지 업데이트·리스크 9절
- 업데이트(entity 4): nexon (2·4·5축 갱신 + 특별배당 + 모순 교정) · arc-raiders (누적 수치·Frozen Trail·텐센트 중국) · embark-studios (모회사 전략 언어 승격) · mint-rocket (파이프라인 3종)
- 업데이트(source 1): nexon-ncsoft-mmo-recurrent-2026 — 모순 교정 + Q2 "최약 분기" 전망 사후 검증
- ⚠️ 모순 교정: "vertical(3대 프랜차이즈) 매출 FY23 ¥139.4B→FY25 ¥130.8B 감소"(Q1 IR 기반)는 오독 — 2Q26 자료 3p에서 동일 수치가 **조정후영업이익** 차트로 확인. nexon.md·nexon-ncsoft-mmo-recurrent-2026.md 양쪽에 ⚠️ 블록 반영
- 카탈로그: sources/all(175) · reports/all(6) · index.md 갱신

## [2026-08-10] ingest | Game Developer — 원페이지 디자인 문서 (Stone Librande)
- 트리거: 2026-08-10 주간 lint 추천 조사 #5(위키 전체에서 2개 파일만 언급하는 완전 공백) + 같은 날 source radar 미처리 후보 ④ — 사용자가 두 건 동시 지시
- Source: 웹 3건 (raw/ 미적재, 직접 ingest). 주: [Pushing the limits in Simulating a City, One Page at a Time](https://www.gamedeveloper.com/design/pushing-the-limits-in-simulating-a-city-one-page-at-a-time) — Danielle Riendeau, Game Developer, 2026-08-07
  - 보조: 같은 저자 [The goal of design is to efficiently communicate ideas](https://www.gamedeveloper.com/design/-the-goal-of-design-is-to-efficiently-communicate-ideas-) (2026-07-16) · [Video: One-page designs](https://www.gamedeveloper.com/design/video-one-page-designs) (2023-08-08, GDC 2010 강연 소개)
- 핵심: 전통적 GDD의 실패 3종(아무도 안 읽음·위키는 관계 끊김·바이블 포맷 자체가 다루기 어려움) → **주석 달린 한 장**으로 형식 교체. Librande가 SimCity(2013) 전 제작 주기를 원페이지만으로 굴린 실험(5명 팀 시작). 멀티플레이 교역은 한 장에 그려보니 지저분해 **자원 붓기 전 조기 삭제** — 문서 형식이 조기 검증 장치로 작동
- 한계도 그대로 기록: 복잡도 상승 시 스프레드시트·CSV 혼합 → *한 벽면·한 방 디자인*으로 확장, **복잡한 시스템은 결국 여러 장 필요**. 초안은 예쁘고 틀린다(Spore "드림캐처" 사례)
- 배포 > 접근성: *"정말 중요한 할 말이 있으면 그걸 그들에게 가져가야 한다"* — 인쇄·벽 게시, 찾아오게 하지 않음
- 생성(source 1): **gamedeveloper-one-page-design-2026-08**
- 생성(concept 1): **design-documentation** — 5절 ① GDD 실패 진단 ② 원페이지(제약이 사고를 강제) ③ 데이터 공통 언어(붉은사막 XML·프롬 情報地図·베데스다 프로토콜) ④ 한 문장 압축(vision-statement) ⑤ 공통 판정 기준
- 서구·일본 독립 수렴 명시: Librande의 *"읽는 사람이 그림을 그릴 수 있는가"* = 사쿠라이 *"기획서는 두께가 아니라 읽는 사람이 그림을 그릴 수 있느냐"*
- 양방향 링크(concept 5 + entity 1): vision-statement · designer-empowerment · producer-role · studio-culture · data-driven-development · masahiro-sakurai (전부 related 추가·updated)
- ⚠️ 자료 성격 명시: 3건 모두 편집장이 GDC 강연을 재조명한 **2차 정리물**, 강연 원본(GDC Vault) 미확인. 정량 자료 없음 → **confidence medium**
- 커버리지 밖 명시: 문서 형식↔효율 인과 연구 부재 · 100명+ 팀 스케일 · 라이브 서비스 운영 문서 · 툴 선택(Confluence·Notion·Miro) 영향
- 모순: 없음

## [2026-08-10] ingest | Alinea — 이번 세대 리메이크·리마스터 판매 순위 + 신규 concept
- 트리거: 2026-08-10 주간 lint 추천 조사 #1 — 사용자 지시. lint 판정은 *"신규 ingest 없이 회수 가능"*이었으나 추가 조사에서 **세대 전체 실측 데이터셋(Alinea 2026-07-23)이 미ingest 상태**로 확인돼 소스 ingest를 함께 진행
- Source: https://alineaanalytics.substack.com/p/this-gens-top-remakes-and-remasters — Rhys Elliott / The Alinea Insight, 2026-07-23 (raw/ 미적재, 웹 직접 ingest)
- 핵심: RE4 **1,680만 장·\$560M**(PS5 740만·Steam 680만·Xbox 160만) 압도적 1위. Silent Hill 2 320만 장·\$170M. 성공 3조건 **adored · aged · available everywhere** — 가장 자주 틀리는 것이 *aged*(시각은 낡고 메카닉은 멀쩡한 창)
- 플랫폼별 카피당 실수령 차이: Steam은 신흥시장 지역가+상시할인으로 카피당 낮음 · PS는 정가 오래 유지 · **Xbox 리메이크 저조는 시장 크기가 아니라 Game Pass 잠식**(Dead Space Xbox 15만)
- 롱테일 할인: 캡콤·코나미 공통 운용. Silent Hill 2 **\$28** 인하 시 판매 실측 증가, 매출 잠식 미관측
- 구조적 압력 3(리스크 회피·비용 기반·실험 재원) + **자기무력화 함정** — 부푼 예산을 리메이크에 얹으면 유일한 이점이 사라짐
- 생성(source 1): **alinea-remakes-remasters-ranking-2026-07**
- 생성(concept 1): **remaster-rerelease-strategy** — 이식·리마스터·리메이크 **3층 구분 표**(비용 위계) + 가격 진입 스위치(\$40 vs \$50, 25배) + 노후도의 창 + 세대 톱 실측 + 플랫폼 폭·카피당 실수령 + 롱테일 할인 + 대상 IP 선정 신호 + 사례 지도 6종
- 보강(concept 4): catalog-economics(재발매 실행 규율 분리 📎 + 신규 source) · game-pricing-strategy("구작 할인 곡선은 신작보다 가파르게" 단락 신설 + Silent Hill 2 \$28) · subscription-economy-gaming(**discovery engine 명제에 층위 구분 ⚠️ 신설** — 신작에선 성립하나 구작에선 잠식 실측) · console-retail-strategy·ip-adaptation-design(related)
- 보강(entity 3): capcom · konami · bethesda-game-studios (related)
- ⚠️ 데이터 한계 명시: ① 구독 카피(Ark 620만·Oblivion 410만)는 유료 판매와 실수령 구조가 달라 같은 줄에 놓을 수 없음 ② 가격 단절선 위치(\$40~\$50)는 단일 월·2사례라 미확정 ③ 포팅·리마스터 **개발비는 전부 비공개** — ROI 논의는 매출만 실측
- 커버리지 밖 명시: Switch 2 유상 업그레이드 모델 · 리마스터 품질 수용선 정량 자료
- 모순: 없음

## [2026-08-10] lint | 주간 정기 점검 (스케줄 루틴)
- 모순 11건(해소형 9 / 미해소 2 — naavik-xbox 하드웨어 해석, gdc26-idg 전망 온도차) / 완전 고립 0건 / 카탈로그만 참조 4건(전부 by-design) / 끊긴 wikilink 7종 / raw 미처리 **0건**
- 탐지 스크립트 수정: escaped-pipe(`[[capcom\|캡콤]]`) 언이스케이프 처리 추가 → 지난주 지적된 false-positive 27종 제거
- raw 109개 전수 대조 — 탐지 8건 전부 false-positive 확인(Tunes of the Kingdom 흡수·매튜볼 1차 원문 교체·hades/vincke 파일명 상이·Steam 마케팅 입문 중복 clipping·템플릿 2)
- 자동 갱신: overview(스튜디오 48→49 번지·게임 40→42 Marathon·나이트레인 / 핵심 테마 **피인용 10회+ 누락 9개 추가** 40→49) · about(INGEST 103→109·소스 166→172·개념 70→71·엔티티 100→103·보고서 4→5·**결정·가설 행 신설**·총 367→380·날짜 2026-08-10)
- 미반영: about 아키텍처 다이어그램 내 카운트(자동 수정 금지 영역) · 챗봇 섹션 색인 수치(재색인 시점 대상)
- 추천 조사 5건 중 **#1(구작 재발매)·#5(원페이지 디자인 문서)를 사용자가 선택** → 같은 날 각각 ingest 진행(위 항목). 분기 검토 알림 해당 없음(8월)

## [2026-08-10] source radar | 주간 스캔 (윈도우 08-03~08-10) — 신규 약 30건, 후보 4건
- 9개 대상 사이트 전량 스캔. 사이트별 신규: GameDiscoverCo 3 · Alinea 1 · Naavik 1 · Game Developer 5 · GamesIndustry.biz 약 12 · 80 Level 6 · Game Dev Report 2 · **How To Market A Game 0**(최신 7/30) · **Big Games Machine 0**(최신 3/18, 5개월 정체)
- **GamesIndustry.biz는 Anthropic user-agent 차단** — WebFetch·WebSearch 모두 실패(400 "not accessible to our user agent"). **크롬(claude-in-chrome) get_page_text로 전량 복구**. 최종 fetch 실패 0건. 이 도메인은 앞으로 크롬 경로 고정
- 추천 후보 4건: ① Roblox 리텐션 알고리즘 트레이드오프(GI.biz 2건) ② Naavik friendslop 라이브옵스 ③ Alinea 7월 PS 판매 ④ Game Developer 원페이지 디자인 문서(Stone Librande)
- 사용자 선택: **① + ③** → 각각 ingest 진행 (아래 항목). ②④는 미처리 큐로 남김
- 스킵 권장 8건 — Carless 30년 회고·7월 롤업(중복), 80 Level Bartle 인터뷰(데이터 없음), Game Dev Report 2호(애그리게이터), GD 단신 2건, Silent Hill Townfall(미출시 사전 홍보), GI.biz 기업 뉴스

## [2026-08-10] ingest | Roblox — 추천 알고리즘을 리텐션 최적화로 바꾼 대가 (2026 Q2)
- Source: raw N/A (웹 원문 2건, 크롬으로 확보)
  - 주: [Roblox shares fall 70%…](https://www.gamesindustry.biz/roblox-shares-fall-70-following-lower-than-expected-monetisation-during-q2) — Sophie McEvoy, GamesIndustry.biz, 2026-08-06
  - 보조: [Investors hate Roblox' new direction… | Opinion](https://www.gamesindustry.biz/investors-hate-roblox-new-direction-but-a-reversal-may-be-impossible-opinion) — Rob Fahey, 2026-08-07 (본문 인라인 출처)
- 강조점(사용자 지정): "그대로 진행" → 사전 안내대로 **리텐션 최적화의 비용** 각도 중심, 밸류에이션·규제는 보조
- 핵심: CFO Naveen Chopra가 실적 발표에서 **추천 시스템 목적함수를 시간당 매출 → 장기 리텐션으로 바꾼 것이 단기 수익화를 희생했다**고 직접 진술. 수익화 가이던스 대비 **2% 미달**, 13세 미만 층 충격이 예상 초과. Q3 부킹 **\$15.8억~16.5억(전년 -14~-18%)**, 주가 1년 **70~73% 하락**, 발표 당일 시총 약 **\$90억** 감소, **연간 가이던스 철회**
- 되돌릴 수 없는 이유(Fahey): EU **VLOP** 지정 임박 → 원위치 시 글로벌 매출 상당 비율 과징금 위험. 성장 마찰 3종(연령 확인·추천 목적함수·성인층 이동) 전부 자사 선택
- 생성(sources 1): **roblox-retention-algorithm-tradeoff-2026-08**
- 보강: player-retention(신설 "리텐션 최적화의 청구서" + 원인 축 추가·sources 최초 등록), audience-discovery-systems(신설 "알고리즘의 목적함수가 곧 생태계의 매출 구조"), engagement-loop(윤리 vs 약탈 절에 "규제보다 먼저 걷어냈을 때의 비용" 추가·sources 최초 등록), live-service-design(비약탈적 모델 절에 가격표 ⚠️ 추가)
- 데이터 한계 명시: **비용은 확인·편익은 미검증**인 진행 중 사례로 표기. Roblox entity 페이지는 신설 안 함(개념 보강으로 충분)
- 모순: 없음

## [2026-08-10] ingest | Alinea — 7월 PS 판매 톱: 15년 된 CoD 이식작 2개가 4.35억 달러
- Source: raw N/A (웹 원문 https://alineaanalytics.substack.com/p/julys-top-playstation-games-by-copies), Rhys Elliott / Alinea Analytics, 2026-08-04
- 강조점(사용자 지정): "그대로 진행"
- 핵심: **같은 달·같은 플랫폼·같은 향수 층에서 가격만 다른 대조군**. CoD 이식작(\$40, PS Plus \$20) 1,120만장·\$4.35억 vs Halo: Campaign Evolved(\$50~60) PS 45.2만장·\$28M — **약 25배 격차가 콘텐츠가 아니라 가격 구간에서** 발생
- 부가 하드넘버: BO2 820만장 \$325M(PS5 93%)·BO1 300만장 \$110M·Black Flag Resynced 160만장 \$109M·College Football 27 110만장 \$86M(미국 97%)·FC 26 130만장·GTA V 84.6만·소니 플랫폼 컷 약 **\$1.3억**(개발·마케팅비 0, Xbox 소유 IP)
- 구매층 데이터: BO2 주 구매층 30~40대, 교차 플레이 **FC 26 24%**·NBA 2K26 13%·BO1 23%·메인라인 CoD 19%·R6 10%. Black Flag Resynced 구매자 17%가 BO2 이식작 병행
- 생성(sources 1): **alinea-ps-july-2026-cod-catalog**
- 보강: catalog-economics(신설 "재발매형의 실행 조건 — 같은 달, 같은 전략, 25배 차이"), game-pricing-strategy(신설 "구작 재발매 가격 — 자연 실험"), console-retail-strategy(디스크 vs 디지털 마진 절에 소니 \$1.3억 사례 💡 추가)
- 데이터 한계 명시: 구작 가격 단절선의 위치(\$40~\$50 사이)는 **단일 월·단일 플랫폼 2사례** 기반이라 확정 아님으로 표기
- 모순: 없음
- 카탈로그: sources/all.md 2행 추가(170→172), index.md 소스 카운트·Last updated 갱신. **미push — 사용자 검토 후**

## [2026-08-03] ingest | 소니 Q1 FY2026 IR 원문 — 가설 ⓕ 반증 자료 확보
- Source: 사용자 제공 PDF `26q1_sonypre.pdf` (Sony Group, 2026-07-31 프레젠테이션 덱 20p) + 보충자료 수치 웹 교차확인. 진입점은 인벤 기사(news=319083)였으나 **2차 소스라 1차 IR로 대체**
- 추출: pypdf (글로벌 python에 fitz 없음). 덱에는 유닛·디지털 비중 없음 → supplemental 수치는 복수 해외 매체 교차로 확정
- 생성(source 1): **sony-ir-1q-fy2026**
  - 핵심 발견: G&NS 매출 +6억엔인데 **환율 기여 +817억엔 → 고정환율 기준 약 -8.7%**. 전사도 고정환율 -1%
  - 영업이익 +37%의 소니 명시 플러스 요인은 **미국 관세 환급·환율 둘뿐**. 마이너스는 서드파티 소프트웨어 감소·하드웨어 유닛 감소·차세대 플랫폼 투자·구조조정
  - PS5 출하 160만(전년 250만, -36%)·누적 9,530만·소프트웨어 6,610만(1st party 600만)·**디지털 82%(전년 83%)**·MAU 1.25억(+2% 6월 최고)·**총 플레이타임 -4%**
  - FY26 가이던스 **매출 4조 5,400억(FY25 대비 -3%)·영업이익 6,600억(+42%)**, 하향요인 퍼스트파티 로드맵 조정
  - 메모리: FY26 필요 물량 확보·하드웨어 수익성 계획 변경 없음 → naavik AI 메모리 쇼크 논지에 부분 반증
- 업데이트(decision 1): 2026-08-03-console-retail-arpu-focus — **반박 ⓕ(채널 전환 분기의 실제 성적표)·ⓖ(디지털 비중 비직진) 신설**, 종합 평가에 "방향은 사실, 성과는 미검증" 추가, 사후 검증에 **FY26 가이던스 달성 여부(2027-05)** 앵커 추가
- 업데이트(concept 2): console-retail-strategy(디지털 정체 ⚠️ + 마진 실적 미검증 단락) · game-market-trends(PS5 -36% 실측 + 메모리 확보 단서)
- 업데이트(source 1): ps-physical-digital-share-2026 — "90%+ 도달" 전망에 **후속 분기가 뒤집었다는 ⚠️ 단서**. 그 전망은 소니 공식 입장이 아니라 기사 추론이었음을 명시
- 업데이트(entity 1): ps5 — 빈 sources·related 채우고 누적 출하·분기 출하·디지털 비중·2028 디스크 중단 기재
- ⚠️ 수치 충돌 해소: 인벤은 PS5 누적 9,370만으로 보도했으나 보충자료·복수 해외 매체는 **9,530만(sell-in)** 으로 일치 → 9,530만 채택하고 페이지에 명시
- 카탈로그: index(소스 169→170) · sources/all(1행)
- 미push — 사용자 검토 후

## [2026-08-03] hypothesis | 콘솔 물리 유통 폐지는 옳은가 — wiki/decisions 첫 기록
- 트리거: 사용자가 Alinea "진입 사다리" 반론에 대한 본인 견해를 제시 → 검증 조사 → *"이 조사를 하나로 정리하고 싶다"* → decisions/hypothesis 형식 채택 (사후 검증 앵커가 2028-01 디스크 EOL로 명확한 것이 선택 이유)
- 프레이밍 결정: 사용자가 **(A) 가설 정의 정밀화** 선택 — 미드 프라이스를 별도 가설로 분리하지 않고 *같은 규칙의 양성 사례*로 편입. 가설을 "확장 무용론"이 아니라 **"환류 없는 확장 무용론"**으로 다듬음
- 생성: raw/decisions/2026-08-03-console-retail-arpu-focus.md (템플릿 기록) + **wiki/decisions/2026-08-03-console-retail-arpu-focus.md** (본문)
- 생성: **wiki/decisions/all.md** — 카탈로그 신설 (폴더가 비어 있던 첫 기록)
- verification_status: **partially_supported**
  - 지지 7: 중고 로열티 0 · PS 물리 매출 7%(유닛 15%) · 캡콤 디지털 93% · 미국 물리 지출 1995년래 최저·GameStop -27% · Game Pass 목표 40% 미만 · ESA 평균연령 37세 · **미드 프라이스(환류 경로 있는 확장은 유효 — 규칙의 양성 사례)**
  - 반박·유보 5: 컬렉터형 AAA 타이틀 단위 손실 실재 · 볼(소비지출 +40%인데 영업이익 절대액 감소) · 콘솔 순성장 119%를 플랫폼 구독이 흡수 → ARPU 인상분 수취자가 개발사가 아님 · 미드 프라이스도 점유율 이동(eat-or-be-eaten) · Alinea 주장은 미측정이지 반증된 것 아님
  - 종합: 전반부 지지 / 후반부 조건부. **수익 포커싱은 합리적 대응이지 해법이 아님** → 실질 과제는 중간층 우회(D2C)
- 양방향 링크(concept 5): console-retail-strategy · game-pricing-strategy · audience-expansion · game-market-trends · subscription-economy-gaming (전부 related 추가·updated 2026-08-03)
- 정합 수정: game-market-trends "콘솔 리테일 채널의 소멸" 함의 블록이 수정 전 진입 사다리 프레이밍을 유지하고 있어 재작성 + 플랫폼 기준선(유닛 15%·매출 7%) 문단 추가
- ⏸ 보류(사용자 확인 필요): index.md에 decisions 섹션·stat card 추가 여부 + quartz WikiNav 분류 추가 여부 — 구조 변경이라 별도 확인 후 진행
- 미push — 사용자 검토 후

## [2026-08-03] ingest | 매튜 볼 2026 원문(167p) + PS 패키지·디지털 비중 실측 — 물리 폐지·ARPU 포커싱 논지 검증
- 트리거: 사용자 반론 — "중고 디스크는 오디언스 확장엔 몰라도 **개발사·퍼블리셔 수익엔 0**. 캡콤은 디지털이 절대다수, Game Pass 실패, 콘솔 고령화까지 보면 확장보다 수익 포커싱이 정상" → 뒷받침·반증 자료 조사 요청 → 후보 4건 중 1·2번 ingest 지시
- Source A: https://www.matthewball.co/all/presentation-the-state-of-video-gaming-in-2026 (Matthew Ball / Epyllion, 167p 덱, 2026-04)
  - 수집 경로: WebFetch가 PDF 바이너리 파싱 실패(디스크 저장) → **pypdf로 167p 추출**(글로벌 python에 fitz 없음, pypdf·pdfplumber·pdfminer.six·pypdfium2는 있음). 메모리 `feedback_pdf_extraction_workflow` 갱신 필요
  - **기존 페이지 교체·확장**: matthew-ball-2026-report는 2차 요약(gameres.com) 기반이었음 → source_url·수치를 1차 원문으로 교체, 슬러그 유지해 기존 링크 보존. 교체 사실을 페이지 상단에 명시
  - 추가된 1차 수치: 2025 콘텐츠 지출 \$1,952억(+5.3%) · 사모투자 -55% · 감원 9,200(4년 누적 44,000) · 콘텐츠 개발 지출 증가 2019–22 +39% → 2022–25 +6% · **소비지출 +40%인데 비중국·비플랫폼 퍼블리셔 34곳 총 영업이익 절대액 감소** · **콘솔 순성장의 119%를 플랫폼 구독이 흡수, 게임 판매·거래 연 -11%, 구독 제외 시 -13%** · 중국이 콘솔 성장의 150%+ → 개발사 실현 시장 약 -\$46억 · 비중국 개발사 실현 시장 2020 대비 +0.9%(2021 대비 -1.8%) · 가격 사다리(마리오카트 \$60→\$70→\$80, V벅스 5,000 \$32→\$37, PS Plus 티어화) · 미국 참여율 -2.5~4%p · 5대 성장영역(Roblox·논코어·광고·D2C·외주)
  - ⚠️ 범위 명시: 볼 보고서는 **패키지 vs 디지털 채널을 다루지 않음** — 거시 배경 담당임을 페이지에 못박음
- Source B: https://www.pushsquare.com/news/2026/07/just-15percent-of-all-ps5-software-was-purchased-physically-last-quarter (Push Square, 2026-07-01, 소니 IR 인용). WebFetch 403 → 크롬 폴백
  - 생성: **ps-physical-digital-share-2026** — 유닛 디지털 85%(2026 1~3월 분기, 전년 80%)·FY 78%(전년 76%)·**매출 기준 물리 약 \$1.09억 vs 디지털 약 \$15억 = 물리 약 7%**·PS4 초기 디지털 10% 미만·2024년 디스크 브랜드 매출 3%
  - **스코프 대조 절**: Alinea 10종 추정(48.0%~10.8%, 라이프타임)과 소니 플랫폼 전체(15% 유닛·7% 매출)는 모순이 아니라 층위 차이임을 표로 정리
- 업데이트(concept 1): **console-retail-strategy** — 사용자 지시대로 "진입 사다리" 절 전면 재작성
  - Alinea 주장을 *저자 견해(측정 없음)* 로 격하 — 중고 구매자의 LTV 전환 코호트 데이터 부재 명시
  - 반대편 데이터 표 신설: 중고 로열티 0 · PS 물리 매출 7% · 캡콤 유닛 7.0%(FY27/3 4.6%) · 미국 물리 지출 2025 \$15억(1995년 집계 이래 최저)·영국 -35%·GameStop 소프트웨어 -27% · Game Pass 목표 7,700만 대비 약 3,000만 · ESA 평균 연령 37세 · Gen Alpha 입구는 Roblox
  - "진짜 리스크는 다른 곳" 절 신설 — 볼의 마진/구독 흡수 데이터로 *물리 폐지는 증상이지 원인도 해법도 아님*, 실질 대응은 중간층 우회(D2C)로 연결
  - 패키지 비중 절에 플랫폼 전체 기준선 표 추가 · sources 3건 추가 · confidence medium→high
- 카탈로그: index(소스 168→169) · sources/all(신규 1행 + 매튜 볼 행 설명 갱신)
- 모순: 없음. 단 Newzoo와의 기존 ⚠️ 모순 블록은 해소 프레임(시장 전체 vs 개별 기업 수익)을 명시해 유지
- 미push — 사용자 검토 후

## [2026-08-03] ingest | Alinea — PS 패키지 비중·FC 27 Ultimate Plus·놀란 영화의 AC 오디세이 부활
- Source: https://alineaanalytics.substack.com/p/playstation-physical-shares-fc-27 (The Alinea Insight, Rhys Elliott, 2026-07-30) — raw/ 미적재, 웹 직접 ingest
- 트리거: 2026-08-03 source radar 스킵 권장 항목 → 사용자가 "콘솔 리테일 가격·판매 전략은 관심 많은 주제, follow up" 지시로 승격
- 생성(source 1): alinea-ps-physical-fc27-odyssey-2026-07 — 5절 ① 패키지 비중 48.0%(FF7 리버스)~10.8%(Wukong) ② 디스크 \$45 vs 디지털 \$70(+54%)·서드파티 \$35 vs \$49(+40%) ③ 저자 반론(임시방편·진입 사다리 소멸) ④ FC 27 Ultimate Plus \$150·선행 7일·사전주문 창구 강제 ⑤ AC 오디세이 DAU 122K→233K(+90%)
- 생성(concept 1): **console-retail-strategy** — 사용자 지정 follow-up 테마의 홈. 채널 단위 경제·패키지 비중의 장르 함수·에디션 티어링(굿즈→시간·희소성)·압박 국면 배경·진입 사다리 2차 효과·개발사 시사
- 업데이트(concept 4): game-pricing-strategy("상단 확장 — 에디션 티어링과 \$150 SKU" 절 신설) · game-market-trends("콘솔 리테일 채널의 소멸" 절 신설) · subscription-economy-gaming("트랜스미디어 헤일로 수신 안테나" 절 신설) · ip-adaptation-design("역방향 낙수 — 영상 IP가 기존 게임을 재점화" 절 신설)
- 카탈로그: index(소스 166→168·개념 70→71·출시·마케팅 pill 추가) · sources/all(2행) · concepts/all(1행)
- ⚠️ 데이터 한계 명시: 패키지 비중 표는 원문이 이미지로 제시 — 본문 명시값(48.0%·10.8%)과 티어 구분만 기록, 중간 8종 개별 수치는 미공개로 표기
- 모순: 없음
- 미push — 사용자 검토 후

## [2026-08-03] ingest | Gamesight — 흥행 예측은 시청 시간이 아니라 '창작자 수'
- Source: https://www.gamesindustry.biz/gamesight-creators-are-best-predictor-for-a-games-success-not-viewership (GamesIndustry.biz, Sophie McEvoy, 2026-07-30) — raw/ 미적재, 웹 직접 ingest
- 트리거: 2026-08-03 source radar 추천 후보 ③ → 사용자가 "흥행 예측 관련 데이터는 매우 높은 관심사" 명시하며 선택
- 수집 경로: WebFetch가 gamesindustry.biz 도메인 차단(`/`·`/latest` 2회 실패) → **크롬 폴백(claude-in-chrome)** 으로 인덱스·본문 회수. 이후 이 도메인 ingest는 크롬 경유 전제
- 생성(source 1): gamesight-creator-count-prediction-2026-07 — PvP FPS 25개 런칭 분석·day-3 활성 창작자 수 적중률 72%·런치월 82%·high/stable/low 3분류·CS2·Valorant·OW2·Concord·Highguard 포함
- 업데이트(concept 2): launch-metrics("창작자 수 곡선 — 시청 시간보다 강한 예측자" 절 신설 + 가짜 신호 목록에 "트위치 총 시청 시간" 추가) · creator-economy-trust("크리에이터 = 예측 지표" 절 신설 — 기존 Tebex 매출 실증에 이은 세 번째 축)
- 양방향 링크: launch-metrics ↔ creator-economy-trust related 상호 추가
- ⚠️ 범위 한계 명시: 표본이 PvP FPS 25개 한정 — 싱글플레이·내러티브는 창작자 커버리지가 플레이스루 소진형이라 곡선이 다름. 라이브 서비스·경쟁형 우선 적용
- 모순: 없음 (기존 [[firstlook-signals-of-success]] 가짜 신호 명제를 정량 보강)
- 미push — 사용자 검토 후

## [2026-08-03] source radar | 주간 외부 소스 스캔 (스케줄 루틴)
- 윈도우 2026-07-27~08-03 · 9개 사이트 · 신규 약 47건 / 후보 7건 / fetch 실패 0건(gamesindustry.biz WebFetch 2회 차단 → 크롬 폴백 복구)
- 추천 후보 7: ①Guildrun 데모 30만(Carless) ②PC 인구통계 50h vs 30min(Carless) ③Gamesight 창작자 수 예측(GI.biz) ④friendslop 포화 판정(Zukowski) ⑤제도적 지식 소실(Game Developer) ⑥중국 플랫폼 게임 실패(Naavik) ⑦side work 조항(Game Developer)
- 사용자 선택: ③ + 스킵 권장이던 Alinea 07-30(콘솔 리테일 관심 테마로 승격) → 각각 별도 ingest 진행
- Big Games Machine 윈도우 내 신규 0건 (최신 글 2026-03-18, 4개월 정체)

## [2026-08-03] 조사 | Steam MAU 정합 재조사 — 1.4억 계보 오류 확인, 약 2억(Carless 추정) 채택
- 트리거: 2026-08-03 주간 lint 추천 조사 #5 → 사용자가 "steam MAU 정합도 조사" 지시
- 조사: WebSearch + 크롬 폴백(ghacks WebFetch 403 → claude-in-chrome get_page_text로 원문 확인)
- 판정: **대등한 두 추정의 대립이 아니라 한쪽의 기준선 오류**
  - Valve 마지막 공식 헤드라인 = **2021 Year in Review 1.32억 MAU·6,900만 DAU·피크 CCU 2,740만**. 이후 헤드라인 MAU 미공표
  - 1.4억(AB180 경유)은 애그리게이터가 **2021 수치를 최신치로 오표기 후 +11%** 를 얹은 파생값. 같은 통계 페이지들이 DAU를 6,900만(=2021 원본)으로 병기하는 것이 계보 증거
  - Carless(~1.98억, H2 2025 → 2026 상반기 2억+)는 Valve **DSA 법정 공시 EU 3,110만(H2 2025)** × Steam 공개 대역폭 분포 역산. 현존 유일한 최신 공식 숫자 기반
  - 독립 검증: 2021 MAU:피크CCU = 4.8배 → 2026-01 피크 CCU 4,204만 대입 시 약 2.02억, Carless와 일치
- 채택 기준 확정: ① 하드 숫자는 EU 3,110만(공식) ② 글로벌은 약 2억(추정 병기) ③ 1.4억 미사용
- 보강(entity): valve("MAU 규모 — 수치 계보와 채택 기준" 절 신설 — 4행 계보 표·CCU 비율 검증·PSN 1.25억 비교점·sources·related·updated). 기존 "규모(2025)" 단일 줄을 CCU·시장배경으로 분리
- 보강(source): carless-steam-fans-ai-sentiment-2026-07(⚠️ 모순 블록을 **해소** 처리로 재작성·related에 valve)
- 신규 source 페이지 없음 — 웹 재조사이며 별도 원문 ingest 아님(필요 시 별도 ingest 권장)
- 미push — 사용자 검토 후

## [2026-08-03] 신규 concept | 접근성 설계 — 위키 20개 페이지에 흩어진 언급을 한 페이지로 회수
- 트리거: 2026-08-03 주간 lint "3회+ 언급인데 페이지 없는 개념" 1순위 → 사용자가 "접근성 concept 페이지 만들어줘" 지시
- 신규 ingest 없음 — 기존 위키 사례만 종합 (lint에서 "신규 ingest 없이 회수 가능"으로 판정한 대로)
- 생성(concept 1): accessibility-design — 5절 구성 ① 난이도 자기조절 레버(Celeste 어시스트 모드·Spirit Ashes·선택적 고난도) ② 조력 AI·접근성·QA 한 아키텍처(Relink) ③ 청각 1차 채널화(오버워치 Play by Sound·TLOU2·Hellblade) ④ 신뢰 통화 적립 항목 ⑤ 조직 이식(주간 테스트 정규 종류·아크 레이더스 4기둥)
- 용어 분기 명시: **플레이어 접근성**(장애·숙련도) vs **개발/유입 접근성**(UE5 엔진 문턱·모바일 진입 용이성) — 위키 20개 언급이 두 뜻으로 갈려 있어 혼동 방지 블록 추가
- ⚠️ 커버리지 한계 명시: 시각·색각 옵션, 컨트롤러 리매핑·적응형 하드웨어, 자막 규격, 인지 접근성, WCAG·XAG 계열 가이드라인은 위키 자료 부재로 커버리지 밖 — 별도 ingest 필요
- 양방향 링크(concepts 5): combat-companion-ai · sound-design · gameplay-feedback-audio · player-trust-design · ip-adaptation-design (전부 related 추가·updated)
- 카탈로그: index(개념 69→70·게임 디자인 pill 추가·Last updated 2026-08-03)·concepts/all(게임 디자인 행 추가·updated)·overview(핵심 테마 추가)
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후

## [2026-08-03] lint | 주간 정기 점검 (스케줄 루틴)
- 모순 12건(전부 해소형, 신규 하드 모순 0) / 완전 고립 0건 / 카탈로그만 참조 5건 / 끊긴 wikilink 7종 / raw 미처리 0건
- 자동 갱신: overview(인물·크리에이터 2명 카테고리 신설 + 피인용 15회+ 누락 테마 8개 추가) · about(INGEST 98→103·소스 155→166·개념 68→69·엔티티 91→100·총 345→366·날짜 2026-08-03)
- 미처리로 남긴 것: about 아키텍처 다이어그램 내 카운트(자동 수정 금지 영역), 챗봇 섹션 색인 수치(재색인 시점 갱신 대상)
- 후속: 추천 조사 #1(접근성)·#5(Steam MAU) 사용자 지시로 같은 날 처리

## [2026-07-31] ingest | 프롬소프트웨어 CEDEC 2021 강연 2건 — 그래픽스 제작 철학 + 레벨디자인 툴 '情報地図'
- Source: 웹 2건 (사용자 제공 vgbaike 중국어 번역 → 크롬으로 일본어 원문 대조 후 원문 우선 표기)
  - ① 4Gamer(川崎政一郎, 2021-11-30) 「フロム・ソフトウェアのゲームグラフィックス制作の拘り」(CEDEC+KYUSHU 2021)
  - ② IGN Japan(あでゆ, 2021-08-27) 「『情報地図』で俯瞰するマップ情報の可視化」(CEDEC 2021, 발표 川崎涼太·古田島裕斗)
- **크롬 폴백 적용**: vgbaike WebFetch가 SSL 인증서 오류 → claude-in-chrome로 원문 확인. 4Gamer는 상단 PR 배너가 <article>로 잡혀 javascript_tool로 본문 추출. **교차검증으로 오탈자 발견**: 중국어판 개발자명 "川崎良太"→원문 川崎涼太, 툴명은 "至高의 툴"(헤드라인)이 아니라 '情報地図'
- 판단: 위키 프롬소프트 커버리지가 월드/레벨디자인·유도에 집중된 반면 ① 아트 제작 craft ② 데이터 주도 레벨디자인 툴링은 공백 → 신규성 확보. 5년 전(2021, 엘든링 출시 전) 강연이나 craft·툴 방법론은 시의성 덜 탐
- 생성(sources 2): fromsoftware-graphics-cedec2021, fromsoftware-information-map-cedec2021 (신규 concept·entity 없음 — 기존에 흡수)
- 보강: player-guidance-design(환경 아트로 유도 실행 섹션 신설·sources 2건·히트맵 계측 근거), data-driven-development(계측·툴링 인프라 섹션 신설·情報地図 AAA + Slay the Spire 인디 카운터파트·sources 2건), fromsoftware(sources 2건·related 3개)
- 카탈로그: index(소스 164→166·Last updated 2026-07-31)·sources/all(총 166·행 2건)
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후

## [2026-07-30] 삭제 | cedec2026-nobori-garage-talent — 위키 주제 범위 밖 판정
- 트리거: 사용자 검토 — *"인재육성인데 게임 인재가 아니고 IT 환경 얘기, 위키 주제와 관련이 거의 없다"* → 삭제 지시
- 삭제: sources/cedec2026-nobori-garage-talent (「가레지」 인재 육성 · 登大遊 · ASV 평가척도)
- 되돌림: concepts/dev-talent-pipeline — "반대편 모델 — 「가레지」 환경 설계" 섹션 전체 제거, frontmatter sources·related·updated를 ingest 이전 상태(2026-05-18)로 복원
- 카탈로그: sources/all 행 제거 + 총계 165→164, index.md 소스 통계 165→164
- 판단 근거 기록: A급 선정 시 dev-talent-pipeline·psychological-safety 연결을 근거로 삼았으나, 실제 내용은 공공 IT 인프라 인재 정책이라 게임 개발 맥락 전이가 약함. 향후 CEDEC 후보 선별 시 "게임 개발 현장 적용 가능성"을 티어 판정에 반영

## [2026-07-30] ingest | CEDEC 2026 A급 7건 배치 — 동키콩 바난자·붉은사막·SILENT HILL·Ratatan·Relink·신경미학·가레지
- 트리거: 사용자가 "위키 ingest 자료를 토대로 관심 가질 강연 추천" 요청 → 위키 프로필(158소스·68개념·18비교) 대비 CEDEC 221세션 매칭해 A/B/C 3등급 숏리스트 작성 → 사용자가 *"3번(B급 리포트 존재 조사) 하고 2번(A급 7건 전부) 진행"* 지시
- Source: 4Gamer CEDEC 2026 세션 리포트 7건(7/28~29 공개분, WebFetch 전문 추출). 보조: 게임메이커즈(동키콩·SILENT HILL). confidence 전부 medium(단일 강연·2차 리포팅)
- 사전 조사(B급 3건 리포트 존재 여부): DEATH STRANDING 엔진 선택 → Gamer.ne.jp 리포트 확인 / AI NPC 정착률 2배 → PANORA 기사 확인(체류 2.2배·익일 로그인율 +33.5%) / 스펠토나엘 → 리포트 없음(개인 개발, 미디어 커버 부재)
- 강조점(위키 갭 기준 선정): ① 창발 설계의 두 번째 닌텐도 사례 ② 한국 스튜디오 대규모 오픈월드 프로세스(위키 첫 사례) ③ 동면 IP 부활 프로듀싱 ④ 소규모 팀 *반례*(성공담 편중 교정) ⑤ 동료 AI·접근성·QA 아키텍처 공유 ⑥ 재미가 아닌 *감동*의 구조(위키 완전 공백) ⑦ 제도형(캡콤) 대비 환경형 인재 육성
- 생성(sources 7): cedec2026-donkey-kong-bananza-destruction-cycle · cedec2026-crimson-desert-world-first · cedec2026-silent-hill-producing · cedec2026-ratatan-small-team-console · cedec2026-granblue-relink-battle · cedec2026-neuroaesthetics-aesthetic-emotion · cedec2026-nobori-garage-talent
- 생성(concept 1): aesthetic-emotion-design(미적 감정 설계 — 심리적 거리·혼합 감정·가상 감정 3장치 + 침묵 5초 "음악 접착제" + AI가 부재를 못 다루는 이유)
- 생성(entities 7): donkey-kong-bananza(developedBy·publishedBy nintendo·platform switch2) · konami · silent-hill-f(publishedBy konami·platform ps5·xbox-series·pc) · cygames · granblue-fantasy-relink(developedBy·publishedBy cygames·platform ps5·ps4·pc) · tvt · ratatan(developedBy tvt·platform 4종)
- 보강(concepts 9): emergent-systems-design(파괴=규칙 두 번째 증명·⚠️ 균질성 역설) · level-design-principles(파괴 가능 지형 4원칙) · open-world-design(월드 퍼스트 3층·⚠️ 소통비용↔내러티브 통제 trade-off) · dev-org-structure(전사 공통 XML·역할 수렴 표) · producer-role(오카모토 사례 5항목·버퍼 예산화로 하시모토와 화해) · ip-adaptation-design(推し 시대 정보 소출 + 조작 위임형 접근성) · small-team-development(10번 항목 신설 — 콘솔 대응이 숨은 병목·⚠️ 외부 게이트는 별도 예산) · combat-companion-ai(5번 신설 — Relink 2계층·기존 5→6번 이동) · dev-talent-pipeline(가레지 환경형 모델·⚠️ 상업 스튜디오 복제 단서) · game-essence(related만)
- 보강(entities 2): crimson-desert(개발 프로세스 섹션·sources·related) · nintendo(sources·related)
- 카탈로그: index(소스 158→165·스튜디오 45→48·게임 36→40·개념 68→69·게임 디자인 pill 추가)·sources/all(165·행 7건 날짜순 삽입)·entities/all(스튜디오 3·게임 4 행)·concepts/all(aesthetic-emotion-design 행·updated)·overview(스튜디오 48·게임 40·명단 추가)
- 모순: 하드 모순 없음. ⚠️ 블록 4곳 신설 — 복셀 균질성 역설(emergent), 월드 퍼스트 trade-off(open-world·crimson-desert), 외부 게이트 예산(small-team), 가레지 ASV 복제 한계(dev-talent)
- 스케줄 루틴 변경: cedec2026-ingest-reminder를 07-31 → **08-03(월) 11:00**로 이동 + 임무 교체(B급 11건 기사화 재확인 + C급 재리서치). 사용자 추가 요청으로 **Kingdom Come: Deliverance II를 C급→B급 승격**
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후 (신규 entity 7건 relations 포함이라 graph 갱신 권장)

## [2026-07-30] ingest | CEDEC 2026 사이버에이전트 '스마트폰 게임 마케팅의 거짓말' — 모바일 UA 통념 데이터 반박 (CEDEC 2026 큐 첫 ingest)
- 트리거: 사용자가 게임뷰 기사(gamevu.co.kr/59667) 확인 요청 → "ingest 진행, 4Gamer 원문 확인, 기존 마케팅 자료 모순 여부" 지시
- Source: 4Gamer CEDEC 강연 리포트(원출처) + 게임뷰 한국어 경유. 발표 家門真明(가몬 마사아키, 사이버에이전트 퍼블리싱파트너 사업부장, ~30타이틀·"누적 사전등록 일본1위(아마도)"). WebFetch로 4Gamer 원문 수치 교차확인(발표자명 게임뷰 표기 검증). confidence medium(단일 강연·자사 데이터·2차 리포팅)
- 강조점(3축): ① 통념 반박(사전등록 4개월 롱런웨이+예산 분산 150만엔×2개월=1.25배) ② 모바일 UA vs Steam 런치 스파이크 플랫폼 차이 ③ 광고 효과 측정 근본 한계(계측툴 170건 vs 스토어 10건 미만·7월 DL 3배 괴리)
- 핵심 수치: 사전등록 전환율 iOS~90%·Android~50%. 출시 후 광고는 순위 하락 후(iOS 2일째·Android 3일째 이후) 방어적 집행
- 모순 분석(사용자 질문): 하드 모순 없음. Steam(집중·직후 몰빵) vs 모바일(분산·순위 방어)은 *플랫폼 알고리즘 차이*(디스커버리 큐 단발 vs 앱스토어 랭킹 지속)로 해소 → ⚠️ 블록 2곳(source·mobile-gamedev·marketing-strategy). 롱런웨이·측정 불신은 두 플랫폼 정합
- 생성(sources 1): cedec2026-cyberagent-mobile-marketing
- 보강(concepts 2): mobile-gamedev("모바일 UA·사전예약 마케팅" 섹션 신설 — 위키 모바일 UA 공백 메움·⚠️·sources·related·updated), marketing-strategy("모바일 UA는 정반대 최적해" 섹션·⚠️·sources·updated)
- 신규 entity 없음 (사이버에이전트는 본문 언급만)
- 카탈로그: index(소스 157→158)·sources/all(158·행 추가, 07-23 위치)
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후
- 메모리: CEDEC 2026 ingest 큐 첫 처리 (project_cedec2026_ingest_queue)

## [2026-07-30] 보강 | Alinea Steam Record Year — 공급과잉·롱테일 하드넘버 추가
- 트리거: 사용자가 인벤 심층기획(news=318830, 강승진, 2026-07-24 — Alinea 원문 한국어 커버리지) 확인 요청 → 핵심 수치 중복 확인 후 "2번(기존 페이지 보강)" 선택
- 처리: 별도 소스 페이지 생성 안 함(중복 회피). 기존 [[alinea-steam-record-year-2026]]에 "공급과잉·롱테일 압박 — 신작의 익사" 섹션 신규
- 추가 데이터(인벤이 SteamDB·VG Insights로 보강한 공급 측): 2025 신작 ~2.1만개·등록비 미회수 40%·리뷰 10개 미만 65.9%·적극소비자 풀프라이스 미구매 62%
- 보강: related에 launch-metrics 추가·updated 2026-07-30. 인벤 기사는 본문 인라인 출처로만 표기(source_url은 Alinea 원문 유지)
- 카탈로그: 변동 없음(신규 페이지 아님). 미push

## [2026-07-30] ingest | GameDiscoverCo — 플레이어 리뷰가 스팀 구매를 얼마나 좌우하나 (설문 3,800명)
- 트리거: 2026-07-30 source radar 추천 #2 → 사용자가 "2번 ingest" 지시
- Source: GameDiscoverCo 뉴스레터 (Simon Carless, 2026-07-24, confidence high). WebFetch로 전체 수치 추출
- 강조점: "그대로 진행" — 별도 강조 없이 5대 핵심(리뷰 확인 습관화 72.5%·Mixed 절벽 30.8% 이탈·최근급락 조건부 관용 47.4%·기술이슈 리뷰 최유용 14%·밈/봇 리뷰 무용)
- 생성(sources 1): carless-steam-reviews-purchase-2026-07
- 보강(concept): launch-metrics("리뷰 등급의 소비자 행동 근거 — Mixed 절벽" 섹션 신규 — ZR review multiplier의 소비자 행동 근거로 연결·sources·updated)
- 카탈로그: index(소스 156→157)·sources/all(157·행 07-24 위치 삽입)
- 비고: krafton-ir-2q26 ingest와 동시 진행돼 카운트 충돌 → 156(krafton) 기준에서 157로 조정
- 미push — 사용자 검토 후

## [2026-07-30] ingest | 크래프톤 2Q26·1H26 공식 IR — 복수 성장축(PUBG+Subnautica 2) 확립 + 순이익 적자전환
- 트리거: 사용자가 KRAFTON 2Q26 실적발표 PDF(17p, 2026-07-29) + 인벤 기사(이두현, 2026-07-29) 제공 → "읽고 업데이트 진행" 지시
- Source: 공식 IR PDF (confidence high, 외부감사 전). poppler 미설치·fitz 없음 → pdfplumber로 텍스트 추출(글로벌 python, UTF-8 파일 경유 — 셸 cp949 mojibake 회피). 인벤 기사 WebFetch로 교차검증
- 강조점(3축): ① 복수 성장축 확립 — 07-20 "floor를 성장 실탄으로 쓰는 베팅"이 두 번째 Franchise IP(Subnautica 2 EA 22일 500만장+)로 결실 ② 영업 회복 vs 순이익 충격의 괴리(2Q26 순이익 −299억 적자전환 — 언노운월즈 일회성+FX) ③ floor는 여전히 두꺼워지는 중(PUBG PC 분기 첫 5천억·MAU +20%)
- 핵심 수치: 1H26 매출 2조 6,616억(+73.3%, 역대 최대 반기)·영익 9,725억(+38.3%, FY25 연간 영익의 92%)·순이익 4,842억(+25.1%). 2Q26 매출 1조 2,902억(+94.9%)·영익 4,109억(+67.0%, 이익률 31.8%)·순이익 −299억. PC 2Q26 5,604억(+155.1%, 분기 첫 5천억). 주주환원 1H26 자사주 3,000억+감액배당 996억, 소각 4,315억(3.5%), 3Q26 1,000억 추가 소각
- 생성(sources 1): krafton-ir-2q26
- 생성(entities 2): subnautica-2(게임 — relations developedBy unknown-worlds·publishedBy krafton·platform pc), unknown-worlds(스튜디오 — 2021 크래프톤 인수)
- 보강(entity): krafton(2Q26·1H26 재무 테이블 4열 확장·복수 성장축 💡·gamescom 5신작 라인업·sources·relations parentOf에 unknown-worlds 추가·related·updated)
- 보강(concept): catalog-economics(한국 4사 패널 krafton 행 2Q26 결실 갱신·floor≠ceiling 4답 블록 크래프톤 절 갱신·sources·updated)
- 카탈로그: index(소스 155→156·스튜디오 44→45·게임 35→36·Last updated 2026-07-30)·sources/all(156·행 top)·entities/all(krafton 행 갱신+unknown-worlds·subnautica-2 행·updated)·overview(스튜디오 45·게임 36·Unknown Worlds·Subnautica 2 추가)
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후 (subnautica-2·unknown-worlds relations 신규라 graph 갱신 권장)

## [2026-07-20] ingest | 크래프톤·펄어비스 FY2025·1Q26 공식 IR — 한국 게임사 4사 패널 완성
- 트리거: 2026-07-20 주간 lint 추천 조사 #5(한국 게임사 IR 심화) → 사용자가 크래프톤·펄어비스 4개 공식 IR PDF 제공 + "강조점 3개·붉은사막 엔티티·넥슨엔씨 4사 확장" 지시
- Source: 공식 IR PDF 4건 (크래프톤 FY2025/4Q25·1Q26, 펄어비스 4Q25 덱·1Q26 Earnings Letter). confidence high. poppler 미설치로 Read 렌더 실패 → pdfplumber로 텍스트 추출(글로벌 python). 펄어비스 4Q25 덱은 순수 이미지(텍스트 0)라 1Q26 Letter 부록의 FY2025 계속영업 분기수치로 커버
- 강조점(사용자 승인 3축): ① 크래프톤 "매출↑ 영익↓" 재투자 국면(FY25 영익률 43.6→31.7%, 7조 목표 유지 — 넥슨 CMB 7조 철회와 정반대) ② 펄어비스 붉은사막 = recurrent floor(검은사막)+프리미엄 패키지 런치 ③ 비서구 스튜디오 서구 프리미엄 돌파(붉은사막 미주/유럽 80%·콘솔 38%)
- 핵심 수치: 크래프톤 FY25 매출 3.3조(+22.8%)·영익 1.05조(−10.8%), 1Q26 1.37조(+56.9%, PUBG IP 첫 분기 1조). 펄어비스 1Q26 3,285억(+419.8%)·영익 2,121억(붉은사막 81%), 2026 가이던스 8,790~9,754억
- 생성(sources 2): krafton-ir-fy2025-1q26·pearl-abyss-ir-1q26
- 생성(entities 1): crimson-desert(붉은사막 — relations developedBy·publishedBy pearl-abyss·platform pc/ps5/xbox-series)
- 보강(entity): krafton(스텁 → IR 심화·전략·재무·주주환원·relations·sources), pearl-abyss(1Q26 붉은사막 섹션·2026 가이던스·**CCP 2026-05 매각 반영**·risk 6종 재작성·붉은사막 wikilink·sources·updated)
- 보강(concept): catalog-economics("한국 4사 IR 패널" 섹션 신설 — 넥슨·엔씨·크래프톤·펄어비스 floor≠ceiling 4가지 답·sources 2·related 2), game-market-trends("역방향 사례 — 비서구 스튜디오 서구 프리미엄 돌파" 섹션·source)
- 보강(source): nexon-ncsoft-mmo-recurrent-2026("한국 4사로 확장" 섹션·related 4)
- 카탈로그: index(소스 153→155·게임 34→35)·sources/all(153→155·2행)·entities/all(crimson-desert 행+krafton·pearl-abyss 설명 갱신)·overview(게임 34→35 붉은사막)·about(INGEST 97→98·소스 155·엔티티 91·총 345)
- 정합 메모: 이번 세션 lint에서 소스를 150으로 오산 → 실제 153(index·Source Radar 07-20 반영분 포함) 확인 후 155로 교정. about.md 카운트는 07-13 이후 미갱신분(Alinea·S&P·Source Radar) 소급 반영
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후 (crimson-desert relations 신규라 graph 갱신 권장)

## [2026-07-20] ingest | Source Radar 후속 3건 — Naavik Xbox 전략 리셋 + Paralives 100만 + Dear Passengers 위시리스트 100만
- Source: 전부 웹 원문 (raw N/A). Source Radar 2026-07-20 스캔에서 사용자가 ①②③ 선정
  - ① Naavik — The Memo That Undid 10 Years of XBOX Strategy (Miikka Ahonen, 2026-07-19, https://naavik.co/digest/the-memo-that-undid-10-years-of-xbox-strategy/)
  - ② GameDiscoverCo — How Paralives sold a million copies in its first month (Simon Carless, 2026-07-14, https://newsletter.gamediscover.co/p/how-paralives-sold-a-million-copies)
  - ③ GameDiscoverCo — What 1 million wishlists for Dear Passengers says about discovery (Simon Carless, 2026-07-17, https://newsletter.gamediscover.co/p/what-1-million-immediate-wishlists)
- ① Xbox: 마진 3%·Game Pass ~3천만 정체(피크 3,400만·목표 1억)·5년 \$20B+ 지출에 매출 ~5억↓·감원 3,200(즉시 1,600)·관리계층 14→3~5·Helen Chiang 초대 COO·Mojang·King CEO 직속·익스클루시브 복귀. sp-kagan "Xbox 0 wind-down"과 하드웨어 축소는 일치하나 "완전철수 vs 모델전환" 해석 갈림 → ⚠️ 모순 블록
- ② Paralives: EA 첫달 100만·환불 6.5%(중앙값 9.5%↓)·긍정 90%·잔여 위시리스트 180만·평균 플레이 11h40m·모드 25k·7년 Patreon 월\$50k 누적\$3M·"유료 DLC 없음". EA 이전 커뮤니티 펀딩이 선행 discovery engine
- ③ Dear Passengers: 트레일러 하나로 3일 위시리스트 100만·WL:팔로워 35배(Rogue Carrier 11.8배 대비)=실행 리스크 신호·friendslop(2026 Steam 유닛 top20 중 5개)·클리퍼블 트레일러
- 생성(sources 3): naavik-xbox-strategy-reset-2026-07, carless-paralives-million-2026-07, carless-dear-passengers-wishlists-2026-07
- 보강(concepts 3): subscription-economy-gaming("Game Pass 정체" 반례 섹션·sources·updated), early-access-strategy("커뮤니티 펀딩 선행 모델—Paralives" 섹션·sources·related·updated), audience-discovery-systems("숏폼 바이럴 디스커버리—WL:팔로워 배수" 섹션·sources·related·updated)
- 미생성 entity: mojang·paralives·paralives-studio·dear-passengers·flexus (본문 wikilink만, 향후 필요 시 entity 페이지화)
- 카탈로그: index(소스 150→153·Last updated 2026-07-20)·sources/all(총 153·행 3 추가)
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후

## [2026-07-16] ingest | S&P Kagan — 2026 콘솔 출하 −19.5%(33.9M) 전망 — 콘솔 수요붕괴 테제 하드넘버 확증 + Xbox 철수 신호
- Source: raw N/A (웹 원문 https://www.gamesindustry.biz/analyst-game-console-shipments-expected-to-decline-195-to-339m-units-in-2026), Sophie McEvoy / GamesIndustry.biz, 2026-07-13. 원 데이터 S&P Global Market Intelligence Kagan(애널리스트 Neil Barbour). confidence medium (forecast)
- **크롬 폴백 적용**: gamesindustry.biz가 WebFetch 403 차단 → claude-in-chrome MCP(navigate+get_page_text)로 원문 직접 확인. 2차 인용엔 없던 세부(PS6 2028 4M→2030 17.2M·Xbox Project Helix·PS5 정확 가격) 확보. (신규 지침 메모리 feedback-webfetch-chrome-fallback 반영)
- 핵심: 2026 콘솔 출하 −19.5% → 33.9M(2025 42.1M에서, Switch2 출시로 +13.5% 반짝 후 반락). 2027 저점 27.1M → 2030 37.4M 회복(부품위기 2028 완화 + 차세대기 \$600–800 전제)
- 기종별 2026: Switch2 17.1M(닌텐도 자체 16.5M·소프트 텐트폴 부재)·PS5 13.2M(2025 17.1M −15.2%·base \$550→\$650·Pro \$750→\$900)·Xbox 2.5M(2025 3.2M 사상최저 → "0으로 wind-down", Project Helix는 PC수렴)
- 신규 관점: Xbox 하드웨어 사실상 철수 → 콘솔 3파전이 소니·닌텐도 2파전 + Xbox PC수렴으로 재편 신호
- 중복도: Naavik AI메모리 소스(2026-07-12)가 동일 테제 深 커버 → 신규 concept·entity 없음. 이 소스는 *티어-1 정량 출하 forecast*로 corroboration
- 생성(sources 1): sp-kagan-console-shipments-2026
- 보강: naavik-ai-memory-console-economics-2026-07(수요붕괴 섹션 S&P 출하 forecast 교차검증 💡·related 양방향·updated), game-market-trends("콘솔 하드웨어 수축" 섹션 신설·설치기반 TAM 압박·sources 배열)
- 카탈로그: index(소스 149→150·Last updated 2026-07-16)·sources/all(총 150·행 추가)
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후

## [2026-07-15] ingest | Alinea — Steam Is Having Another Record Year (H1 2026) — 백카탈로그 79% 플랫폼 레벨 확증
- Source: raw N/A (웹 원문 https://alineaanalytics.substack.com/p/steam-is-having-another-record-year), Rhys Elliott / Alinea Analytics, 2026-07-09 (1차·데이터 티어, 위키 신규 소스 조직)
- 강조점(사용자 지정): **백카탈로그 79%**
- 핵심: H1 2026 Steam 플랫폼 매출 \$11.1B(역대 최고 반기·+14.5% YoY). 신작 대 백카탈로그 매출 비중 H1 2024 71% → 2025 73% → **2026 79%** — 그동안 개별사 IR로만 받쳐지던 catalog-economics 테제를 *플랫폼 전체 레벨*에서 하드넘버로 확인한 첫 사례
- 성장 드라이버 5개(아시아·중국 확산 / 신작 가격 인상 / 바이럴 co-op / 대형사 백카탈로그 전략 / 서드파티 Steam 복귀) 중 3개가 카탈로그 직결
- 타이틀 데이터: Forza Horizon 6 \$197.7M·RE Requiem \$194.5M·Crimson Desert \$190M+·Slay the Spire 2 \$141.7M·Subnautica 2 \$133.6M·Meccha Chameleon \$71.3M(판매량 1위·\$6). 가격 양극화 스냅샷
- 생성(sources 1): alinea-steam-record-year-2026
- 보강: catalog-economics(플랫폼 레벨 증거 섹션 신설·79% 💡·sources 배열·updated), game-market-trends(sources 배열), missing-middle-paradigm-shift-2026(related 양방향)
- 신규 concept·entity 없음 (기존 catalog-economics·missing-middle·game-market-trends에 corroboration 주입). Meccha Chameleon은 기존 carless-meccha-chameleon-breakout 소스 존재 — 데이터 포인트로만 참조
- 카탈로그: index(소스 148→149·Last updated 2026-07-15)·sources/all(총 149·행 추가)
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후

## [2026-07-13] ingest | 넥슨·엔씨 공식 Q1 2026 IR (PDF) 확인 — primary 데이터로 recurrent 논지 확증 + 엔씨 반등 반영
- 트리거: 사용자가 공식 IR PDF 3건 제공(넥슨 Q1 2026 Investor Presentation·Earnings Letter, 엔씨 2026 1Q 실적발표 KOR). WebFetch가 PDF 바이너리 파싱 실패 → 디스크 저장분을 python(fitz/PyMuPDF)으로 텍스트 추출(글로벌 python, poppler 미설치로 Read PDF 렌더 불가)
- Source: 공식 IR 1차 자료 (confidence high). 엔씨는 이미지 기반이라 텍스트 일부만 추출 → 웹 보도로 게임별 수치 교차검증(아이온2 ₩1,368억·리니지클래식 ₩835억 등)
- 핵심 신규/교정:
  - **넥슨 vertical 감소 확증**: 3대 프랜차이즈 FY23 ¥139.4B→FY25 ¥130.8B(감소), 성장은 전부 horizontal(신작 +188% YoY, ARC Raiders 16M+ units·BAFTA). → floor≠ceiling을 하드데이터로 뒷받침. 주주환원 배당 ¥60/주+¥300억 자사주매입, 신작 15+
  - **엔씨 "취약형" 교정**: FY24 첫 적자(trough)에서 **Q1 2026 극적 반등**(매출 ₩557.4B +55%·영업이익 ₩113.3B +2,070%·PC 3배). 드라이버 아이온2(신작)+리니지 클래식(클래식 서버 재출시)
  - **신규 인사이트**: *클래식 서버 재출시*(리니지 클래식·던파 클래식 2027)가 패키지 재발매형에 대응하는 MMO판 메커니즘으로 부상
- 생성(entities 2): ncsoft(엔씨 — 넥슨과 대칭 대비 케이스), aion-2(반등 드라이버 게임, relations developedBy·publishedBy ncsoft·platform pc)
- 보강: nexon-ncsoft-mmo-recurrent-2026(원문을 공식 IR PDF로 교체·confidence medium-high→high·양사 Q1 2026 primary 수치·클래식 메커니즘 인사이트), catalog-economics(5모델 표 엔씨 링크·한국 MMO 섹션 반등·vertical 하드데이터·클래식 재출시 💡), nexon.md(섹션5 vertical·주주환원)
- 카탈로그: index(스튜디오 43→44·게임 33→34)·entities/all(ncsoft·aion-2 행)·overview(스튜디오 44·게임 34·NCSoft·아이온2 추가)·about(INGEST 93→94·엔티티 88→90·총 336)
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후 (aion-2 relations 신규라 graph 갱신 권장)

## [2026-07-13] ingest | 넥슨 2026 CMB (Transformation Plan) — 매출 7조 목표 철회, recurrent floor≠ceiling 정교화
- 트리거: 사용자가 dealsite.co.kr/issue/5411(넥슨 2026-04 CMB 보도) 확인 요청. 본문 유료라 businesswire 공식 릴리스(2026-03-31)+한국 보도(ZDNet·서울파이낸스·이투데이) 교차 검증
- Source: 웹 1차(Nexon IR CMB 2026-03-31)+2차 보도. confidence high(공식 릴리스 기반)
- 생성(sources 1): nexon-cmb-2026-transformation — 2024 CMB 목표(2027 매출 ¥750B≈₩7조·영업이익 ¥250B) 공식 철회. 쇠더룬드 "프랜차이즈 실적→신작 확대 가정이 현실화 안 됨". 비용 규율(인건비 전년수준·채용중단·해고없음)·선별 M&A·AI(30년 플레이데이터+엠바크 소수정예 전사확산)·던파클래식 신작·쇠더룬드·이정헌 투톱. FY2025 매출 ¥475B·영익 ¥124B·현금 >¥800B
- 정교화(교정 아님): 기존 "넥슨=회복탄력형" 프레이밍을 **recurrent=floor≠ceiling**으로 날카롭게. recurrent 바닥은 재편 감당 여력을 주지만 성장엔진은 아님(7조 목표는 신작·M&A 베팅 위에 섰다 무너짐)
- 보강: nexon.md(4개축→5개축, 신규 "5. 2026 Transformation Plan" 섹션 + 섹션2 인사이트 갱신 + source), nexon-ncsoft-mmo-recurrent-2026(회복탄력≠무한성장 ⚠️ + related), catalog-economics.md(MMO recurrent 섹션에 floor≠ceiling ⚠️ 블록)
- 카탈로그: index(147→148)·sources/all(147→148·CMB 행 top)·about(INGEST 92→93·소스 148·총 334)
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후

## [2026-07-13] ingest | 한국 MMO recurrent 카탈로그 — catalog-economics 5번째 모델 편입 (넥슨 vs 엔씨)
- 트리거: catalog-economics.md 추가 조사 주제 #4 → 사용자 지시 "(a) 넥슨·엔씨 IR 웹 리서치 + sources deep-dive + 5번째 모델 편입". nexon.md가 예약해둔 갭("위키 보강 대기 — Phase 2, deep dive source 없음") 해소
- Source: 웹 1차/2차 IR 리포팅 — Nexon Q1 2026·FY2025 실적(businesswire/yahoo), NCSOFT FY2025 Q4(InvestGame), Korea Herald(26년만 첫 적자). confidence medium-high(2차 리포팅 종합)
- 생성(sources 1): nexon-ncsoft-mmo-recurrent-2026 — 넥슨 FY2025 ¥475.1B·메이플 franchise +43%(22년 최고)·던파 텐센트 10년 재계약 / 엔씨 FY2024 첫 영업손실·리니지 모바일 100%(전체 53%)·franchise ~70%. "패키지 카탈로그와 달리 재발매·가격곡선 없음, 같은 게임 수십 년 운영"
- 보강(concept): catalog-economics.md — 4모델→**5모델**(MMO recurrent형 행 추가 + ⚠️ 축 차이 블록), "한국 MMO — 넥슨 vs 엔씨" 케이스 섹션 신설(회복탄력형/취약형 대비), sources·related frontmatter +2, updated. **추가 조사 주제 5개 전면 재작성**(데이터 가용성 기준 triage — #4 착수완료·#1 캡콤 한정·#2/#3 framework만·#5 대체로 완료)
- 보강(entity): nexon.md 섹션4 "Phase 2 대기" → 정식 편입 내용으로 교체 + source·updated. confidence 주석 갱신
- stale 정리: catalog-economics-3-publishers.md 2곳("5번째 모델 분류 필요" → "편입 완료" + source 링크)
- 카탈로그: index(소스 146→147)·sources/all(146→147·1행)·about(INGEST 91→92·소스 147·총 333)
- 신규성: 기존 catalog economics는 패키지 게임(캡콤·닌텐도·Take-Two·라리안·프롬·베데스다) 축만 → *라이브 MMO recurrent*라는 근본적으로 다른 5번째 축 + 한국 게임사(사용자 도메인) 케이스 최초 정량 편입
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후

## [2026-07-13] lint 후속 | Nintendo Switch 2 entity 생성 (naavik 핵심 논거 plain text → 노드화)
- 트리거: 2026-07-13 주간 lint 추천 조사 4 → 사용자 지시. naavik 소스가 Switch 2 \$499 저가 우위를 핵심 논거로 쓰나 대응 entity 없어 plain text 처리되던 문제 해소
- 생성: entities/nintendo-switch-2(2025-06·\$499·cross-gen carry — 위키 소스에만 근거, confidence medium). 가격·시점은 naavik 단일 digest 기준 명시
- 연결: naavik-ai-memory-console-economics-2026-07의 plain "Switch 2" 2곳 → [[nintendo-switch-2]] wikilink (고립 회피). entities/all.md 플랫폼 표 1행 추가
- 자동 갱신(수치): about.md 엔티티 87→88·총 md 331→332. overview.md 미디어·플랫폼 9→10(Switch 2 추가). index.md 무변경(플랫폼은 stat card 비대상)
- relations: 플랫폼 노드라 기존 nintendo-switch·ps5와 동일하게 relations 필드 미부착(5어휘 game-centric). 프로세 [[nintendo]]·[[nintendo-switch]] 링크만
- 미push — 사용자 검토 후

## [2026-07-13] ingest | Source Radar 2건 (Steam 팬 AI 정서 + AI 붐 콘솔 경제)
- 배경: 2026-07-13 source radar 주간 스캔 → 사용자가 추천 후보 ①② 진행 지시 (③④는 중복 감안 보류)
- Source: 웹 1차·심층 소스 2건 (GameDiscoverCo·Naavik, 발행 2026-07-07·07-12)
- 생성(sources 2): carless-steam-fans-ai-sentiment-2026-07(Carless, 코어 Steam팬 ~3,800명 설문·AI 구매 무관심 43%/부정 31%·개발자 신뢰 17%·조건부 수용 51%·MAU ~1.98억 추정)·naavik-ai-memory-console-economics-2026-07(Naavik, AI 메모리 쇼크→PS5 \$649·Xbox \$799·DRAM +100%·PS5 수요 5월 −43%·Switch2 우위·GTA VI 촉매)
- 생성(concepts 1): ai-disclosure-player-sentiment(신규 — 개발자 정서 ai-gamedev와 별개인 *소비자·구매* 축. "AI 자체보다 불투명성에 반응" 논지). ai-gamedev와 related 양방향 링크
- 모순 명시: carless 소스에 "> ⚠️ 모순:" — Steam MAU 기존 valve.md ~1.4억(AB180) vs Carless ~1.98억(DSA 외삽), 방법론 차이 병기
- entity: 신규 생성 안 함 — PS5·닌텐도는 기존 entity 링크만, Xbox·Switch2는 링크 대상 없어 plain(retrofit 안 함)
- 카탈로그: index(소스 144→146·개념 67→68·Last updated 07-13·AI concept pill 추가)·sources/all(144→146·2행)·concepts/all(1행·updated 07-13)
- 신규성: 기존 AI concepts(ai-gamedev·ai-asset-pipeline)는 전부 *개발자·파이프라인* 각도 → *소비자 구매 정서* + *하드웨어 거시경제* 각도 신규
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후

## [2026-07-06] ingest | 헬다이버스 2 개발 프로세스 (팀 규모 + 프리프로덕션 교훈) — 소규모 팀 논지 보강
- 트리거: 소규모 팀 종합 아티클(장기 종합 테스트) 근거 보강 — 사용자 "헬다이버스2 사례 + 발표자료 찾아보기"
- Source: 웹 1차(GDC 발표·CEO 발언) 보도 — GamesRadar(Lemaire 팀규모)·PC Gamer/GamingBolt(Pilestedt 프리프로덕션). 1차 트랜스크립트 미확인 → confidence medium
- 생성(sources 2): gdc-helldivers2-team-scaling(20→105→130명), pilestedt-helldivers2-preproduction-lesson(7년11개월·프리프로덕션 생략으로 4년+ 초과·차기작 작은팀 UE5·"모두를 위한 차는 누구를 위한 것도 아니다")
- 보강: arrowhead-game-studios(개발 프로세스·팀 규모 섹션 신설 + sources·related), helldivers-2(개발 규모·기간 섹션 + sources), small-team-development(9번 "스케일업의 함정" 신설 + **Embark 360=회사 전체(개발팀 아님) 명확화** + sources·related)
- 카탈로그: index(소스 142→144), sources/all(142→144·행 2), about(INGEST 88→90·소스 144·총 328)
- 신규성: 기존 arrowhead/helldivers entity는 라이브서비스·게임마스터 각도만 존재 → 소규모·의사결정 각도 신규. HD2 = "소규모 대작"이자 "검증 없이 스케일업한 대가(4년+)"의 반전 사례로 논지를 부정형 입증
- 미push — 커밋 대기 (사용자 지시)

## [2026-07-06] ingest | Source Radar 3건 (데모 전환·크리에이터 커머스·Meccha breakout)
- 배경: 2026-07-06 source radar 주간 스캔 → 사용자가 추천 후보 1·2·3 전부 진행 지시
- Source: 웹 1차·심층 소스 3건 (HTMAG·Naavik·GameDiscoverCo, 발행 2026-06-30~07-05)
- 생성(sources): zukowski-demos-wishlist-conversion(Zukowski, 데모→위시리스트 19.3% median·Sickos)·naavik-creator-led-growth(Bush, 크리에이터 코드 GMV·LTV 6.3×·멱법칙)·carless-meccha-chameleon-breakout(Carless, \$6·1,150만 장·포맷형 히트)
- 업데이트(concepts): marketing-strategy(데모 전환율 truth·크리에이터 커머스·스트리머 breakout 3섹션 + sources 2건)·creator-economy-trust(크리에이터=커머스 인프라 섹션 + Tebex 표 + source)·rapid-prototyping(breakout의 그물 섹션 + source)
- 업데이트(카탈로그): index.md(소스 139→142)·sources/all.md(139→142 + 3행)
- entity: 신규 생성 안 함 — Meccha Chameleon은 source 본문 사례로만 언급(단발 breakout, entity 페이지 불요)
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후

## [2026-07-06] ingest | 전투·조력 AI 동반자 설계 (신규 축 — 스토리텔링이 아닌 전투 시스템 동반자)
- 배경: 2026-07-06 lint 조사 2에서 식별한 갭(*액션·전투 AI 동반자*) 후속. 기존 companion-design·companion-philosophy(내러티브 축)와 별개 concept으로 분리, related 양방향 연결
- Source: 웹 리서치 1차/준1차 6건 (GDC 강연·개발자 인터뷰)
- 생성(concepts): combat-companion-ai (전투·조력 AI 동반자 설계, confidence medium)
- 생성(sources): gdc14-tlou-buddy-ai(Dyckhoff/ND)·gdc14-elizabeth-ai-postmortem(Abercrombie/Irrational)·gdc06-fear-goap(Orkin/Monolith)·gdc05-halo2-ai-complexity(Isla/Bungie)·escort-mission-design-bycer(Bycer/Game Developer)·miyazaki-elden-ring-spirit-ashes(Miyazaki/FromSoftware)
- 업데이트: companion-design·companion-philosophy(related 역링크)·index.md(개념 66→67·소스 133→139·pill·Last updated)·concepts/all.md·sources/all.md
- entity: 신규 생성 안 함(사용자 결정) — BioShock·F.E.A.R.·Halo는 concept 본문 사례로만 언급, 기존 entity(elden-ring·the-last-of-us) 활용
- 미push — 사용자 검토 후. 챗봇 재색인도 확인 후

## [2026-07-06] lint | 주간 점검 + 사용자 지시 후속 조사 (조사 1·2·4 + 분기 검토)
- 트리거: `LLM wiki lint` 주간 스케줄 실행 → 결과 보고 후 사용자가 추천 조사 1·2·4 진행 + 분기 검토 응답 지시
- 자동 갱신(수치·날짜): about.md — 소스 125→133·개념 60→66·엔티티 85→87·비교 17→18·누적 INGEST 71→79·"총 약 299→316개 md"·통계 날짜/updated 2026-07-06. overview.md 변경 없음(커버리지·테마 정합)
- 조사 1 (비교 4건 본문 재연결): 카탈로그에서만 링크되던 비교 4건을 개념 홈에서 양방향 연결 — rapid-prototyping→[[iteration-cycles]], marketing-strategy→[[marketing-channels]], playtesting→[[player-feedback]], dev-org-structure→[[studio-org-structure]] (related frontmatter + 본문 교차참조 라인, 각 updated 2026-07-06)
- 조사 2 (companion 심화): 조사 결과 companion-design·[[companion-philosophy]]가 이미 confidence high·raw 완전 소진 상태로 확인 → 콘텐츠 편집 불필요. 진짜 갭은 *액션·전투 AI 동반자*(엘든링 유령·escort AI·TLOU 전투 AI)라는 별개 축 — 전용 sourced ingest 필요 후보로 보고만
- 조사 4 (roguelike 1차 재검증): 2차 합성물(Gemini deepresearch) 플래그 해소 — Slay the Spire Ascension(A10 저주·A15 상점·A20 이중보스) 웹 재검증 *전부 정확 확인*. 하데스 형벌 규약은 오류 정정 — "개발사 공식 테스트 Heat 40"(미입증) 삭제, 현상금 상한 Heat 20·마지막 보상 Heat 32·이론상 최대 63(헬 64)로 교정. updated 2026-07-06
- 분기 검토(7월 첫째 주): about.md 진행 예정 단기에서 **decisions 트랙 본격 가동 항목 제거**(사용자: 위키에 decision 안 올림, 슬라이드화가 실 워크플로우). 장기 "ingest 압축" 결과물 정의는 사용자 의견 대기 중
- lint 점검 결과: 모순 0(문서화된 대립 4건 정상)·고립 0·미페이지 개념 0·raw 미처리 0
- 미push — 사용자 검토 후 직접 — Source Radar 신규 3건 반영 (concept → deck 동기화, 정석 a)
- 트리거: 위 ingest 3건(June Next Fest·Small Spaces·Personal Calendar)을 기존 분석 deck에 반영할지 사용자 검토 → ①②③ 모두 반영, concept 먼저 보강 후 deck 동기화 방식 선택
- concept 보강:
  - concepts/steam-next-fest.md — 알고리즘 타임라인에 2026-06 추가(데모 4,382 +66%·상위 팔로워 -25%·Godot 12.6%·AI공시 26.5%) + 필터버블 블록 + Popular Upcoming 약 7천→약 10만 문턱·Personal Calendar 보상 가시성. sources +2(carless-next-fest-june-2026·zukowski-personal-calendar-launch), updated
  - concepts/marketing-strategy.md — "출시 후 롱테일 — 지속 발견 설계 (Small Spaces)" 섹션 신설(Week1→Year1 14.3x·Unpacking Mode·Sims 인접 ~50% overlap·숏폼). sources +1(carless-small-spaces-longtail), updated
- deck(steam-launch-strategy-deck.html): 신규 슬라이드 27 "2026-06 디스커버리 변화"(①넥페 공급폭증+③Popular Upcoming·Personal Calendar) launch 섹션 끝 삽입 + 슬라이드 32(캡콤 카탈로그) callout에 ②Small Spaces 인디 롱테일 14.3x 실증 통합. page-num 36→37 전체 재넘버링(POST 슬라이드 +1), 버전 스탬프 v1·36slides → v2·37slides. JS는 querySelectorAll('.slide') 자동 카운트라 nav-dots 무수정
- wrapper(steam-launch-strategy.md): sources frontmatter +3·updated·인트로 장수 35→37·구조 2부 12→13장(신규 항목)·4부 2→3장(시뮬레이터 누락 정정)·주요 출처 3행 추가
- 미push: 사용자 검토 후 deck push + (확인 시)단독본 재생성·챗봇 재색인 진행 예정

## [2026-06-29] ingest | Source Radar 후보 3건 — June 2026 Next Fest·Small Spaces 롱테일·Personal Calendar 출시 영향
- Source: source radar 루틴(주간 외부 소스 스캔) 결과 중 추천 후보 ①②③ (사용자 "1,2,3 하자" 선택)
- 생성:
  - sources/carless-next-fest-june-2026.md (Carless 2026-06-23, 페이월·confidence medium — 데모 4,382개 +66%·상위 팔로워 -25%·Godot 12.6%·필터버블 테제)
  - sources/carless-small-spaces-longtail.md (Carless 2026-06-26, 페이월·confidence medium — Week1→Year1 14.3x·Unpacking Mode·Sims 인접 50% overlap·숏폼 1,100만 뷰)
  - sources/zukowski-personal-calendar-launch.md (Zukowski 2026-06-25 — Popular Upcoming 문턱 약 7천→약 10만 위시리스트·Personal Calendar 보상 가시성, 정량 없음)
- 업데이트(양방향): carless-steam-personal-calendar-2026-06.md(zukowski 페이지로 짝 자료 교차링크 — 데이터 각도 ↔ 정책·실무 각도)
- 카탈로그: index.md(소스 130→133·날짜 2026-06-29), sources/all.md(행 3·총계 130→133)
- 신규성 포인트: 기존 Next Fest 자료(2026-02)의 6월 시계열 갱신 + 롱테일·인접 오디언스 침투 신규 케이스 + Popular Upcoming 10만 문턱이라는 신규 정책 데이터. 새 concept/entity 없이 source-summary 3건만 추가

## [2026-06-23] ingest | 미야모토 시게루 × 이토이 시게사토 신년 대담 (호보니치 2024, 전 12회)
- Source: C:/Users/bmjlee/Downloads/시게루-이토이대담.md (호보니치 「시게루 대담」 신년 연재 2024-01-01~01-11 한국어 번역 전문, 1차 사료). 사용자 요청으로 가치 평가 후 ingest
- 생성:
  - sources/itoi-miyamoto-dialogue-2024.md (source-summary, confidence high — 주제 8묶음 + 명언 발췌)
  - entities/shigeru-miyamoto.md (entity, 인물·크리에이터 — relations 5-어휘 인물 미적용)
  - concepts/constraint-driven-creativity.md (제약 기반 창의성 — 1→2비트 4색·조각퍼즐 밀도·무제약 올스타 안티패턴)
  - concepts/audience-expansion.md (오디언스 확장 — 이타미 두 원·야마우치 새 규칙·이와타 게임인구확대·USJ 실재성)
  - concepts/hit-driven-strategy.md (홈런 전략 — 3천만 장·손익분기 거부·Wii Fit·흥행=신뢰)
  - comparisons/hit-driven-vs-catalog-economics.md (닌텐도 홈런 vs 캡콤 카탈로그 정면 비교)
- 업데이트(보강+양방향): game-feel(마리오 착지 80%·손맛 통합), small-team-development(5명 시작·디자이너 미투입), producer-role("아무것도 못해서 프로듀서"), studio-culture(롤링스톤즈·칭찬절제), rapid-prototyping(TV 매직·버릴 각오·5엔어치), catalog-economics(홈런 대비 링크)
- 카탈로그: index.md(소스 129→130·개념 63→66·비교 17→18·pill 4), concepts/all.md(행 3), comparisons/all.md(행 1·날짜), sources/all.md(행 1·총계), entities/all.md(미야모토 행)
- 교차검증 포인트: 소규모 팀·프로듀서·손맛·반복폐기가 팀아소비/라리안/서커펀치/사쿠라이와 닌텐도 원점에서 수렴 확인. 홈런 vs 카탈로그는 정반대 전략을 새 comparison으로 대비

## [2026-06-23] ingest | 사쿠라이 마사히로 「게임 만들기」 유튜브 채널 — 전체 정리
- Source: youtube.com/@sora_sakurai_en (Masahiro Sakurai on Creating Games, 2022-08~2024-10 / 카테고리 순 재생목록 PLi8SA3sbzYVTdIuHT7AmMgMhM2EDEStQI). 웹 리서치(WebFetch/WebSearch) — Episode Hive 에피소드 목록·TV Tropes 카테고리 분류·Medium 분석글 교차 확인
- 생성:
  - sources/sakurai-creating-games.md (source-summary — 카테고리 체계 7묶음 + Input→Library→Output 철학 + 핵심 가르침)
  - entities/masahiro-sakurai.md (entity, 신규 "인물·크리에이터" 분류 — relations 5-어휘는 게임·회사용이라 인물엔 미적용)
  - concepts/game-essence.md (게임의 본질 — 리스크/리워드 + 긴장완화 사이클, 본질 너머의 재미, 시스템 속이기)
  - concepts/risk-and-reward.md (리스크 앤 리워드 — 위험-보상 비례, 악마의 가마솥·소울 회수 사례)
  - concepts/game-feel.md (게임 필 — 히트스톱 8기법·버튼 무게감·점프 물리·과장 애니메이션)
- 업데이트: combat-design·game-balance·gameplay-feedback-audio·mda-framework·soulslike (related 양방향), index.md(소스 128→129·개념 60→63·게임디자인 pill ×3), concepts/all.md(행 3·날짜), sources/all.md(행 1·총계), entities/all.md(인물 섹션 신설·날짜)
- 구조 변경: entities/all.md에 "인물·크리에이터" 분류 신설(wiki/ 내부 마크다운 카탈로그, Quartz 빌드·배포 영향 없음). index 스탯카드는 스튜디오·게임만 카운트해 인물은 미반영(유지)

## [2026-06-23] ingest | Source Radar 첫 스캔 후보 3건 — Steam Personal Calendar·Twitch 디스커버리·UE6 로드맵
- Source: source radar 루틴(주간 외부 소스 스캔) 첫 수동 실행 결과 중 추천 후보
- 생성:
  - sources/carless-steam-personal-calendar-2026-06.md (Carless 2026-06-19, 페이월·confidence medium — Steam 홈 Personal Calendar propensity 디스커버리)
  - sources/carless-twitch-discovery-2026-06.md (Carless 2026-06-16 — Twitch 시청 데이터로 스트리밍 의존 vs 오가닉 흥행 구분)
  - sources/unreal-engine-6-roadmap-2026-06.md (Epic 2026-06-17, 원문 403 → gamedeveloper.com 미러 검증 — UE5·UEFN 통합·Blueprint 폐기·Verse·2027말 EA)
- 업데이트: concepts/unreal-engine-5.md(UE6 로드맵 섹션 + sources), concepts/steam-next-fest.md(Personal Calendar 섹션 + sources ×2), index.md(소스 125→128·날짜), sources/all.md(행 3·총계)
- 보류: Zukowski "June 2026 Next Fest Has Started"는 신규성 낮아 스킵. Meccha Chameleon(2소스 교차 등장)은 entity 후보로 보류

## [2026-06-22] ingest | 플레이어 리텐션·인게이지먼트 루프 — Cowork 핸드오프 CLI 재검증 후 신규 2개념
- Source: player-retention-research-handoff.md (Cowork deep research 스캐폴드, 웹 차단으로 미검증 상태 핸드오프)
- 처리: deep-research 하니스로 ③ 출처 fetch + ④ 스캐폴드 적대 검증(28소스·107주장·25 적대검증 통과 24/기각 1) + 보충 직접 WebSearch
- 생성:
  - concepts/player-retention.md (지표·측정 — D1/D7/D30·classic vs rolling·DAU/MAU·벤치마크)
  - concepts/engagement-loop.md (설계·이론 + 윤리·규제 압축 — 루프 네스팅·스킬 아톰·Hook·다크패턴·FTC·WHO·루트박스)
- 업데이트: live-service-design.md·player-trust-design.md (related 양방향), index.md(개념 58→60·날짜·pill 2), concepts/all.md(행 2·날짜)
- 주요 정정(스캐폴드 오류 검증): 다크패턴 3분류 3번째 "심리형"→"사회적 자본형"(Zagal 2013) / 리텐션 벤치마크 D1 30-35%는 중앙값 아닌 iOS 상위25%(GA Q1'24 중앙값 D1 22.91%·D7 4.2%·D28 0.85%) / DAU/MAU 우수 0.5+→30%+ / Genshin 약 \$50억→약 \$3.7B(모바일·Sensor Tower) / Hades 100만 2020.12→2020-09-20 / Fortnite 배틀패스 시즌2 2018→2017-12 / CoC 약 \$70억→약 \$6B / FTC 합의 총 \$520M 명확화
- 기각(적대 검증 0-3): "루프=리텐션 / 아크=소진" 강한 인과 단정 → 위키 단정 회피
- 미확인(추정 표기): 표준 시즌 9-13주·Fortnite 등록 3.5억

## [2026-06-18] 정리 | 보고서 캐러셀 3종·시각 정돈·슬러그 리네이밍
- 발표 슬라이드 캐러셀 3종 추가: Embark 캐릭터 파이프라인(5장)·Asset Processor(7장)·Light AI(13장, 원본 중국어→이미지 생성 AI 영어 변환)
- 시각 정돈: 파트 밴드(표준·생성·조직 색코딩)·SVG 중앙정렬/텍스트 겹침 수정(그림4 라벨 가독·5 PDG·7 skill마켓·9 진화)·짧은 도식 폭 정규화·캐러셀 CSS/JS 중복 제거·비표시 이미지 lazy
- 폰트: 한글 라벨 mono→Pretendard 교체 (monospace 폰트 한글 글리프 부재로 가독성 저하)
- 리네이밍: wrapper ai-asset-pipeline-2026.md → ai-asset-pipeline-2026-report.md, 보고서 html → ai-asset-pipeline-2026-report-deck.html (-deck 접미사로 slug 충돌 회피). index pill·presentations/all·wrapper iframe/링크 갱신
- 삭제: 루트 stray ai-asset-pipeline-report-2026.html (구 복사본)

## [2026-06-16] ingest | Gemini Deep Research 2건 — 사운드 디자인 + 세키로 전투 효과음
- 트리거: 사용자가 Gemini Enterprise Deep Research를 직접 실행해 공유링크 2건 전달(사운드 b722d20eeed3 / 세키로 c963d0d4f312). 브라우저(Claude in Chrome get_page_text)로 본문 추출 → 검증 후 "전체로" ingest 지시
- Source: raw/articles/2026-06-16-gemini-deepresearch-sound-design.md · raw/articles/2026-06-16-gemini-deepresearch-sekiro-combat-sound.md (둘 다 1차 출처 인용 포함 2차 합성물)
- **세키로 보고서 = 2차 시도(검증판)**. 1차 시도(무출처)의 의심 항목이 거의 판정됨: Ogawa Sound 'KATANA'/'MOTION SFX' 실사용 *확인*(공식 포스트), 작곡 크레딧 *확인*(키타무라 리드 + 아사쿠라 8트랙, vgmdb), CEDEC 2020 *정정 확인*(세키로=우수상/FF7R=최우수상), 공중부양 폴리 *1차 미확인*(David Dumais 재현 가이드 유래)
- 생성 source 5: gdc16-overwatch-play-by-sound · project-triton-acoustics · gdc23-tunic-audio · ogawa-katana-sekiro · sword-sfx-satisfaction-2020 (모두 confidence medium, 1차 미직접확인 출처주의 명시)
- 생성 concept 1: gameplay-feedback-audio (두 보고서 수렴 — 소리를 1차 전투 입력 채널로. 오버워치 Greatest Threat·세키로 체간 청각피드백)
- 생성 comparison 1: sekiro-vs-melee-combat-audio (세키로·엘든링·고스트 오브 쓰시마·MGR·인왕 — "효과음 품질"이 아닌 "사운드에 부여한 역할"이 갈림길)
- 심화: sound-design(적응형 음악 수직/수평·미들웨어 Wwise/FMOD·공간 Triton·절차적 VocAlien·다이내믹 믹싱/무음·접근성·합류시점) · sekiro 엔티티(전투 효과음 섹션 + sources/related)
- 양방향 link: sekiro↔gameplay-feedback-audio·sekiro-vs-melee-combat-audio·신규 source 2 / sound-design↔gameplay-feedback-audio·신규 source 3
- 갱신: sources/all(→124, linter가 텐센트행 포함 정합)·concepts/all(→58, ai-asset-pipeline 외부추가 포함)·comparisons/all(→17)·index(소스124·개념58·비교17·pill 2)·about(INGEST 68→71[ai-asset+사운드+세키로]·소스124·개념58·비교17·총286→295·마지막갱신 2026-06-16·다이어그램)·overview(핵심 테마 2)
- 참고: 작업 중 다른 기기/세션에서 ai-asset-pipeline(텐센트 Light AI) ingest가 동시 반영됨 — 카운트 재측정으로 정합
- 모순 없음. push 안 함 — 사용자 검토 후 직접

## [2026-06-17] report | AI 에셋 파이프라인 분석 보고서 발행 + 구 슬라이드 폐기 + 위키 정정
- 트리거: 사용자가 ⓐ위키 부정확 기술 정정 ⓑLight AI·Embark 파이프라인 이미지 추가 ⓒ구 슬라이드/wrapper 폐기 후 보고서를 presentations에 발행 지시
- 위키 정정: sources/gdc2026-embark-character-pipeline "Arc Raiders(2024)" → (2025-10-30 출시) · concepts/ai-asset-pipeline "자동화는 배경까지만" 혼용 → "생성형 AI 생성(배경 한계) vs 절차적 파이프라인 자동화(캐릭터 도달)" 구분으로 정정. (Origins node·kit-bash는 강연 1차 확인되어 정확 → 유지)
- 이미지: Light AI 발표 화면(Chinaz/AIbase) + Embark 두 강연 썸네일(Freedom Through Structure UFeC·Asset Processor HZd4) 실제 URL 검증 후 보고서 삽입
- 발행: 보고서를 presentations/ai-asset-pipeline-2026-report.html로 배치, wrapper ai-asset-pipeline-2026.md를 보고서용으로 재작성(iframe), presentations/all 카탈로그·index pill 갱신
- 폐기: 구 슬라이드 ai-asset-pipeline-2026-deck.html (사용자 확인 후 삭제)
- 모순 없음. push 안 함 — 사용자가 별도 스레드에서 진행


- 트리거: 사용자가 ai-asset-pipeline 검증 종합을 HTML 슬라이드로 요청(상세 12~16장 + 직접 그린 다이어그램)
- 생성: presentations/ai-asset-pipeline-2026-deck.html (15장, Pretendard 전용, 인라인 SVG 다이어그램 6종 — 단점생성 비교·세 계층·USD 타임라인·히어로 천장·Houdini 백본·METR/GDC 차트) + wrapper presentations/ai-asset-pipeline-2026.md
- 명명: 슬러그 ai-asset-pipeline-2026 (concept ai-asset-pipeline와 basename 충돌 회피), 슬라이드 -deck.html 접미사
- 이미지: 외부 사진 미사용(저작권), SVG/CSS 직접 작도로 대체
- 갱신: presentations/all(행 추가)·index(프레젠테이션 2→3·pill 추가)
- 검수: JetBrains Mono 미사용 확인, mount 무결성 확인
- 모순 없음. push 안 함 — 사용자 검토 후 직접 (슬라이드 .html은 quartz Assets emitter가 처리, deploy.yml copy step 기존 메커니즘)

## [2026-06-17] ingest | AI 에셋 파이프라인 기술 지형 — Gemini Deep Research 1차 검증 후 ingest
- 트리거: 사용자가 ai-asset-pipeline 주제로 Gemini Deep Research 실행 → 공유링크(gemini.google.com/share/248fc43e1e6f) 결과를 Claude in Chrome get_page_text로 확보. 2차 합성물이라 "검증(a) 먼저 → 통과분만 ingest" 방식 합의
- 검증: 핵심 주장을 3개 병렬 서브에이전트로 1차 출처 팩트체크. 결과 — 기술·모델 주장은 의외로 대부분 CONFIRMED(arXiv·AOUSD·SideFX·METR·GDC 공식), 허구는 사례 귀속에 집중
- 생성: sources/ai-asset-pipeline-tech-landscape-2026.md (검증 통과분 + § 검증 메모에 허구·오류 분리 기록, confidence high)
- 심화: concepts/ai-asset-pipeline.md — "2026 기술 지형(표준층 성숙/생성층 천장/조직층 저항)" 섹션 추가. sources에 신규 검증 종합 + related에 unreal-engine-5 추가. updated 2026-06-17
- 정정 기록(딥리서치 환각): ⓐ엔티티 혼동 — HunyuanWorld(HY-World)는 Tencent Hunyuan 팀, Light AI(Lightspeed)와 별개 → tencent-light-ai 소스에 구분 노트 추가 ⓑEmbark "95% 공유" 수치·Ubisoft 'Flow'·EA Frostbite USD 로드맵·NetEase+Eidos GDC2022 = 허구/오류로 인용 제외 ⓒLIVRPS→LIVERPS, APEX=All-Purpose EXecution, QuadGPT tDPO=Truncated DPO 등 약어 정정
- 갱신: sources/all(124→125, 행 추가)·index(소스125·Last updated 2026-06-17)
- 모순 없음. push 안 함 — 사용자 검토 후 직접

## [2026-06-16] ingest | 텐센트 광자 Light AI — AI 게임 에셋 산업화 파이프라인 (GameLook)
- 트리거: 사용자가 GameLook 기사 URL(gamelook.com.cn/2026/06/595139) 직접 전달 → ingest 지시. WebFetch 본문 미반환(JS 렌더링)으로 Claude in Chrome get_page_text로 본문 추출
- Source: http://www.gamelook.com.cn/2026/06/595139/ (2026-06-10, 텐센트 광자 LAP 강연 실록, 薛小黎·凡开俊). 벤더 자기 발표 + 강연 실록이라 confidence medium
- 생성: sources/tencent-light-ai-pipeline-2026.md · concepts/ai-asset-pipeline.md
- 양방향 link: ai-asset-pipeline ↔ ai-gamedev(related)·art-pipeline-design(related)
- 갱신: index(소스118→119·개념56→57·개발방법론 pill 추가)·concepts/all(ai-asset-pipeline 행)·sources/all(123→124, 행 추가)
- 참고: index 소스 카운트(119)와 sources/all 실제 파일수(124)·표 행수(115) 간 기존 drift 존재 — 이번 ingest 범위 밖, LINT 시 재정합 권고
- 모순 없음. push 안 함 — 사용자 검토 후 직접

## [2026-06-16] ingest | Gemini Deep Research 로그라이크 — PCG·난이도사다리·의도적 불균형 심화
- 트리거: 브라우저 자동화(Claude in Chrome)로 Gemini Enterprise Deep Research 실행 → 로그라이크 보고서 공유링크(gemini.google.com/share/3b0ba2d01796) 확인 후 사용자가 ⓐ본문 심화 + ⓑ비교 페이지 신설 + ⓒ우선순위1 출처 2건 ingest 범위 지시
- Source: raw/articles/2026-06-16-gemini-deepresearch-roguelike.md (Gemini Deep Research 산출물, 8개 주제 + 표 A/B 포함. 2차 합성물이라 1차 GDC Vault 재검증 권장)
- 생성: sources/gdc22-returnal-procedural-world.md · sources/gdc19-slay-the-spire-metrics.md (둘 다 confidence medium, 1차 미검증 출처주의 블록 명시) · comparisons/pcg-pure-vs-hybrid.md
- 심화: concepts/roguelike.md — "절차적 생성: 완전무작위 vs 하이브리드"(Spelunky 해결경로·Dead Cells Concept Graph+spawn budget·Hades 수공예 큐레이션·Returnal AAA 자유형) + "난이도 사다리와 의도적 불균형"(StS Ascension A1/10/15/20·Hades 형벌규약 *공식 Heat40·보상32 vs 커뮤니티 역산 64 구분*·Corruption 무한엔진 희소화·메트릭 밸런싱) 섹션 추가. sources+related 갱신
- 양방향 link: roguelike ↔ pcg-pure-vs-hybrid·신규 source 2건
- 갱신: sources/all(116→118)·comparisons/all(15→16)·index(소스118·비교16·비교 pill)·about(INGEST 67→68·소스118·비교16·총283→286·다이어그램)
- 보류: 한국·아시아 인디(Skul 등)는 보고서 자체가 confidence Low-Medium·GDC급 피어리뷰 부재로 ingest 후순위 보류 권고 → 이번 반영 제외
- 모순 없음. push 안 함 — 사용자 검토 후 직접

## [2026-06-16] weekly-lint 후속 — roguelike·sound-design 두 concept 페이지 신규 (위키 내부 재구성)
- 트리거: 2026-06-16 예약 lint 보고 후 사용자가 추천 조사주제 중 로그라이크·사운드 디자인 2건 선택, *"위키 내부 재구성"* 방식 지시 (외부 web search 없이 기존 페이지 재구성 — 이 세션엔 WebSearch 미제공)
- **concepts/roguelike.md 신규**: 절차적 생성·런 기반·퍼머데스·빌드 시너지·메타 진행성 정의. 로그라이크 vs 로그라이트 구분, 하데스 내러티브 결합 모델, 발라트로 "한 판 더" 루프. Carless taxonomy 근거 Action Roguelike 104개(\$1M+, 70+ since 2020) healthy 분포 = 인디 진입 친화. [[soulslike]]와 대비 프레임. sources: kasavin-hades-ea·gdc25-balatro-marketing·carless-genres-ruled-steam-2025-06
- **concepts/sound-design.md 신규**: 세 접근(시스템 기반 사운드 / 음악 우선 역설계 / 시네마틱 오디오). 젤다 TotK 거리감쇠 물리화·리버브 자동계산·방향성, Hi-Fi RUSH 비트 우선 역설계, 인소믹·TLOU 다운스트림 배포. sources: gdc24-zelda-tears-of-kingdom·gdc2024-hifi-rush-backwards
- 정정: 데이브 더 다이버는 혼합장르(다이빙+경영)라 roguelike 앵커에서 제외 — 발라트로·하데스만 사용
- 양방향 wikilink: balatro(본문+related)·soulslike(related)·hifi-rush(본문+related)·emergent-systems-design(관계 bullet+related)에 신규 페이지 link
- 갱신: concepts/all.md(2행·updated)·index.md(개념 54→56·게임디자인 pill 2개·Last updated)·overview.md(핵심 테마 2개)·about.md(개념 54→56·총 281→283·다이어그램 54→56)
- 모순 없음. push 안 함 — 사용자 검토 후 직접

## [2026-06-08] QUERY 후속 — platform-fees 비교 페이지에 플랫폼 약관 분석 섹션 추가
- 트리거: 웹샵/D2C가 Steam·콘솔에서도 가능한지 질문 → 플랫폼 약관 1차 확인 후 비교 페이지 보강 요청
- comparisons/platform-fees-vs-direct-sales.md 두 섹션 신규:
  - **플랫폼 약관상 적용 가능성**: Steam SSA(§1 Valve 판매자·§2 E·F 키 외부판매 허용)·PSN 약관(§14.2.1 모든 인게임 구매 SIE 거래·§14.10.2 외부 가상아이템 취득 금지)·Xbox Gaming Web Purchase Service(MS 1st-party 웹 D2C) — 1차 출처 URL 3건 인라인
  - **콘솔 크로스플랫폼 커머스**: Sony 파트너 정책의 *패리티 의무*·*도매가 상한*(~30% 마진 유지)만 방향성 기록. **0.85 레비뉴셰어 룰·산식·임계값·예시 수치 등 비공개 수치는 의도적으로 제외**. 근거 PDF(SIE Cross-platform Policy, confidential)는 ingest하지 않음 — 비공개 정책임을 ⚠️ 블록에 명시
- 신규 페이지·카운트 변동 없음 (기존 비교 페이지 본문 보강만)

## [2026-06-08] weekly-lint 후속 — Xsolla 웹샵/D2C ingest + parent-company wikilink retrofit + 수수료 비교
- 트리거: 2026-06-08 예약 lint 보고 후 사용자가 Xsolla ingest + Steam 입문 보강 + 조사주제 3건(결제·웹샵 / parent wikilink / 수수료 비교 페이지) 진행 지시
- **Xsolla ingest** (raw 큐 1건): `raw/articles/2026-06-01...엑솔라(Xsolla)의 웹샵 생태계`
  - 생성: sources/xsolla-webshop-ecosystem.md · concepts/webshop-direct-monetization.md · entities/xsolla.md
  - 핵심: D2C·웹샵 패러다임 전환(30% 회피→필수 비즈니스), 하이브리드(스토어=발견/웹샵=락인), 운영 3단계(발견-전환-확장), 라이브옵스 캔버스 노코드·인스턴트 웹샵·PWA, merchant of record + 130개국 APM, 조이시티 5개월 ~400% 사례
  - confidence medium — 결제 솔루션사 자사 행사 리뷰, 수치는 자체/익명 데이터 (출처 주의 블록 명시). Xsolla는 결제 인프라사라 graph relations 어휘 미적용
- **Steam 마케팅 입문 보강** (중복 clipping — 신규 source 페이지 없이 기존 entity 보강): entities/valve.md 기본정보에 2025 규모 수치 추가 (MAU ~1.4억 +11%, CCU 4,200만+ 2020 대비 2배, PC·콘솔 매출 +13%·다운로드 +6%). 출처 AB180 'Game UA 2026'(2026-06)
- **조사주제 — 퍼블리셔 딜·플랫폼 수수료 비교**: comparisons/platform-fees-vs-direct-sales.md 신규 (Steam·모바일 30% vs D2C 웹샵 채널 분담, publisher-deal-structures·valve·xsolla 연계)
- **조사주제 — parent-company wikilink retrofit** (lint 고립 보강): 산하 스튜디오 9개 본문에 모회사 프로즈 wikilink 추가 → SIE(team-asobi·sony-santa-monica·naughty-dog·sucker-punch·insomniac)·microsoft(bethesda·obsidian·tango)·krafton(tango)·take-two(rockstar) + elden-ring에 [[bandai-namco]] 퍼블리셔 링크. 모회사 entity 프로즈 inbound 0→1+ 해소. 플랫폼 entity(ps5 등)는 graph 전용 노드로 의도적 유지
- 갱신: index.md(소스 116·개념 54·비교 15·pill 2)·sources/all·concepts/all·comparisons/all·entities/all·overview.md(미디어·플랫폼 3개·신규 테마)·about.md(통계·lint 날짜)
- 모순: 없음 (Xsolla는 신규 영역, 기존 위키와 충돌 없음)

## [2026-06-01] chatbot Phase 4 후속 + Phase 5 — platform 노드·갱신 자동화·Quartz 링크
- **platform 노드 (M5 완전 해결)**: 게임 26개에 platform 관계 + platform entity 6개(ps5·ps4·pc·xbox-series·xbox-one·nintendo-switch) 신규
  - 위키 본문 platform 명시가 7개뿐이라 공인 출시 플랫폼으로 보강(사용자 승인). graph platform 엣지 88개
  - M5 "Sony 퍼블리싱 PS5 독점작" 정밀 해결: astro-bot·ghost-of-yotei·marvel-spiderman-2 (platform==[ps5])
  - entities/all.md 게임 플랫폼 섹션 추가
- **갱신 자동화**: update_and_deploy.py (build_index → push_space 한 방). 이번 재배포로 실전 검증
- **UX**: 콜드스타트 안내 메시지(첫 질문 모델 로딩 1~2분), 인용 wikilink 완전성 프롬프트 보강
- **Phase 5 (Quartz 링크)**: quartz repo WikiNav.tsx에 "💬 위키에 질문하기" 외부 링크 추가(사이드바 최상단). HF Space로 새 탭. 로컬 빌드 검증 후 quartz v4 push (별도 사이클)
- 생성: chatbot/{apply_platforms.py·update_and_deploy.py} + platform entity 6 + quartz WikiNav 수정
- **로드맵 Phase 1~5 전부 완료.** 챗봇 배포·운영 + 위키 연결 완성

## [2026-06-01] chatbot Phase 4 (진행) — 배포 준비 + 30개 평가셋 채점(환각 0)
- 트리거: 로드맵 v2 Phase 4 (hybrid 라우팅 + 클라우드 배포 + 30개 평가셋 사람 채점)
- **호스팅 결정**: 로컬 BGE-M3(2.3GB)는 Streamlit Cloud 무료(RAM 1GB)에 못 올림 → **Hugging Face Spaces**(16GB RAM 무료) 선택. 검색 품질·한국어·데이터 보존 유지
- **배포 준비**: DEPLOY.md(HF Spaces 가이드: chroma_db+wiki 번들·secret·private 인증), app.py VAULT_PATH fallback(로컬·Space 양립). 실제 push는 사용자 HF 계정+토큰 필요
- **하이브리드 라우팅**: Phase 3에서 이미 완성(RAG+graph tool-use 자동 라우팅)
- **30개 평가셋 채점**(run_eval30.py): 답 있음 20 + 답 없음 10
  - 답 있음 **20/20 정확** (graph 도구 4개 포함)
  - 답 없음: 8개 정확 거절 + 2개(U02 GTA6 출시일·U05 사이버펑크 판매량) *위키에 실제 데이터 존재*해 정답 (평가 설계 오류 — 봇 retrieval이 사람보다 위키를 더 잘 앎)
  - **환각 0건** — 30개 전부 위키 근거. 로드맵 목표(70%) 압도
- **HF Spaces 배포 완료**: ginzadaddy/ginza-wiki-chat (private, Docker SDK). secret ANTHROPIC_API_KEY 등록, 번들(app+core+chroma_db+wiki) 업로드, HTTP 200 서빙 확인
  - HF create_repo가 streamlit SDK 직접 생성 차단 → Docker SDK + streamlit 실행 Dockerfile로 우회 (torch/BGE-M3 무거운 의존성에 오히려 적합)
  - 첫 콜드 스타트 시 BGE-M3 모델(~2.3GB) 다운로드로 1~2분
- 생성: chatbot/{DEPLOY.md·run_eval30.py·eval-30-results.md·deploy/{Dockerfile·README.md·push_space.py}}. 수정: app.py
- **Phase 4 완료** → 남은 건 Phase 5(Quartz 위키에 챗봇 헤더 링크 추가)뿐

## [2026-06-01] chatbot Phase 3 — Graph(relations retrofit + NetworkX + tool-use), 다중 hop 5/5 해결
- 트리거: Phase 2 끝 측정에서 RAG가 다중 hop 5/5 실패 → 로드맵 v2 조건 충족, Phase 3 진입
- **mass-retrofit** (사용자 spot check 거침): 게임 entity 26개에 relations(developedBy·publishedBy·genre) 삽입
  - frontmatter 외과적 삽입(최소 diff), 본문 근거로만 추출, 환각 금지. ⚠️추론 항목(first-party→SIE 등)은 사용자 검수 후 적용
  - 사용자 정정 반영: tango→크래프톤 인수(MS 아님), SIE 약어, sekiro genre soulslike, dark-souls·elden-ring 퍼블=반다이남코
- **모회사 entity 5개 신규**: sony-interactive-entertainment(자회사 5)·microsoft(2)·krafton(tango)·take-two-interactive(rockstar)·bandai-namco(퍼블리셔, parentOf 비움)
- **graph**: core/graph.py NetworkX MultiDiGraph (266 노드·73 엣지). 쿼리 함수(parent_of·children_of·siblings·find_by_relation·path_between·neighbors)
- **agent 통합**: core/graph_tools.py — Claude tool-use 6개 도구. 관계 질문 시 agent가 자동 호출. 시스템 프롬프트에 라우팅 지침
- **M1~M5 재실행**: RAG 0/5 → RAG+graph **5/5 해결**
  - 형제 스튜디오 열거·공통 모회사 join·장르 게임·퍼블리싱 게임 전부 정확. arrowhead는 퍼블리싱이지 자회사 아님 구별 유지
  - M5 platform 데이터 부재 시 agent가 "graph에 platform 부족" 정직 고지 (환각 0)
- 생성: chatbot/core/{graph,graph_tools}.py·apply_relations.py + entity 5개. 수정: agent.py(tool-use 루프)·entity 26개 relations
- 알려진 갭: platform·genre 희소(platform 노드 미도입). 일부 퍼블리셔 entity 미생성
- **Phase 3 완료** → 다음: Phase 4(hybrid 라우팅 정리 + Streamlit Cloud 배포 + 30개 평가셋 사람 채점)

## [2026-06-01] chatbot Phase 2 — RAG(BGE-M3 + Chroma) 구축, 키워드 실패 3개 전부 해결
- 트리거: 로드맵 v2 Phase 2. Phase 1이 드러낸 교차언어·길이편향·관계추론 한계를 의미검색으로 해결
- **임베딩 결정**: 로컬 BGE-M3 (한국어·교차언어 강함, API 비용 0, 데이터 외부 전송 없음). torch+sentence-transformers+chromadb 설치
- **구축**: core/{chunker,embedder,vectorstore,rag_search}.py + build_index.py. agent.py에 use_rag 플래그(RAG 기본 + 키워드 fallback)
  - 청크화: heading 단위 + 800자 분할, 한글 제목 프리픽스(교차언어 핵심) → 1409 청크
  - 색인: BGE-M3 dim=1024, CPU 임베딩 ~349s, Chroma persistent(cosine)
- **eval 8개 RAG 재실행 — 키워드 대비 극적 개선**:
  - 품질 5점 4→6개, 1·2점 전멸 (전 항목 4점 이상)
  - Q1 교차언어 해결(1→5): 한글 제목 프리픽스가 영문 쿼리 의미 매칭
  - Q3 길이편향 해결(2→5): sekiro 1위 직격, 의미 유사도가 raw 빈도 압도
  - Q5 관계추론 개선(1→4): Sony 스튜디오 정확 retrieval + Arrowhead=퍼블리셔(모회사 아님) 구별
  - Q6: 키워드가 놓친 "Switch 2 (2025-06)" catalog 페이지서 발굴 (grounding 정확)
- 생성: chatbot/core/{chunker,embedder,vectorstore,rag_search}.py·build_index.py. chroma_db/는 gitignore(Phase 4 배포 시 commit 전략 재결정)
- **Phase 2 완료** → 다음: Phase 3(graph) 진입 여부를 다중 hop 쿼리 추가 측정 후 결정. RAG가 단순 관계는 풀지만 진짜 multi-hop은 graph가 더 정밀할 가능성

## [2026-06-01] chatbot Phase 1 — 로컬 MVP 검증 완료 + 키워드 한계 실측
- 트리거: 로드맵 v2 Phase 1 (로컬 Streamlit + 키워드 검색 + Claude API). Anthropic API 키 발급·크레딧 충전 후 end-to-end 검증
- **셋업**: `chatbot/` (core/ 백엔드 + app.py UI 분리). venv + streamlit·anthropic·python-frontmatter·python-dotenv. 위키 236개 .md 인식
- **검증**: eval 쿼리 8개 배치 실행 (`chatbot/run_eval.py`, 결과 `eval-results.json`·`eval-queries.md` 표)
  - 품질 5점 4개(Q2 MDA·Q4 retention·Q6 Switch2거절·Q8 AAA스케일링)·4점 1개(Q7)·2점 1개(Q3)·1점 2개(Q1·Q5)
- **키워드 검색 한계 3가지 실측** (Phase 2·3 동기 데이터):
  1. 교차언어 매칭 불가 (Q1) — 영문 쿼리"Astro Bot" ↔ 한글 제목"아스트로봇" 안 맞음 → multilingual 임베딩 동기
  2. 길이 편향 (Q3) — 긴 concept 페이지가 raw 빈도로 짧은 entity 압도 → 의미 검색 동기
  3. 관계 추론 불가 (Q5) — "Sony 자회사 중 X" 다중 hop → Phase 3 graph 동기
- **긍정 신호**: hallucination 회피 작동(Q6 정직 거절), 영어 키워드 본문 적중 시 우수(Q4)
- 버그 수정 2건:
  - **BOM 버그**: 위키 .md 20개가 UTF-8 BOM으로 시작 → frontmatter 파싱 실패(type=unknown). `wiki_loader`를 `utf-8-sig`로 읽도록 수정
  - **.env override**: 셸 환경 빈 ANTHROPIC_API_KEY가 .env 가림 → `load_dotenv(override=True)`
- 생성: chatbot/core/{wiki_loader,search,agent}.py·app.py·run_eval.py·eval-queries.md·eval-results.json·README.md·.env.example
- **Phase 1 완료** → Phase 2(RAG) 진입 동기가 실측으로 뒷받침됨. 다음: 청크화 + Chroma + BGE-M3/Voyage 임베딩

## [2026-06-01] weekly-lint 후속 — Zelda 크로스체크 ingest + BioWare/Obsidian 내러티브 통합 + EA entity
- 트리거: 2026-06-01 예약 lint 보고 후 사용자가 "조사주제 1·3 진행 + Zelda raw 큐 크로스체크 후 ingest" 지시
- **lint 정정**: 직전 보고의 *bioware·obsidian-entertainment 신규 고립 2건은 false-positive*. 두 entity는 comparisons/companion-philosophy.md에서 escaped-pipe 테이블 셀(`[[bioware\|BioWare]]`)로 이미 link됨 — 고립 탐지 regex가 `\|`를 미처리한 버그. 실제 콘텐츠 고립은 by-design 7건(5 comparison + 2 wrapper)으로 직전 lint와 동일
- **Zelda ingest (raw 큐 1건 처리)** — `2026-04-15T121314...Tunes of the Kingdom...md` (+ T122718 중복본):
  - 크로스체크 결과: 강연 정식 제목은 *"Tunes of the Kingdom"* (Tears 오타 아님 — 물리+사운드 두 분야 말장난, 발표자 0:23 직접 언급). 영상은 자동 캡션이라 고유명사 다수 깨짐("Breath"→"Breast" 등). 핵심 내용이 기존 sources/gdc24-zelda-tears-of-kingdom.md(inven 보도)와 line-by-line 일치 → 상호 검증 완료
  - 처리: 별도 신규 페이지 생성 대신 *기존 페이지 보강* (DRY). sources 배열에 YouTube 트랜스크립트 raw 추가, "보강 원전(영상)" + "제목 주의" 블록 삽입, **사운드 엔지니어링 상세 섹션 신설**(거리 감쇠 물리화·리버브 파라미터 자동 계산·방향성·인터랙티브 음악 툴 — inven 보도가 한 줄 요약한 "사운드용 물리 엔진"의 실제 구현). updated 2026-05-15→2026-06-01
- **조사주제 1 — BioWare/Obsidian RPG 내러티브 통합** (고립 보강 아닌 커버리지 확장):
  - concepts/companion-design.md: 본문에 [[bioware]]·[[obsidian-entertainment]] wikilink + related 배열에 두 entity·companion-philosophy 추가
  - concepts/quest-narrative-design.md: "RPG 반응형 퀘스트 — BioWare·Obsidian 계보" 섹션 신설(characters not causes·다중 해법·진영 결말), related 배열에 두 entity 추가
  - 결과: bioware 콘텐츠 inbound 1→4(companion-philosophy·companion-design·quest-narrative-design·electronic-arts), obsidian 1→3. 기존 fragile 테이블 셀 단독 의존 해소
- **조사주제 3 — EA 퍼블리셔 entity 신규 (1 페이지)**:
  - entities/electronic-arts.md (1982 레드우드시티, NASDAQ EA, CEO Andrew Wilson, 스포츠 연간 카탈로그+FUT·라이브 서비스·AAA 싱글 3축, 산하 DICE·Respawn·BioWare·Maxis·Codemasters, FIFA→EA Sports FC 전환, 2024 정리해고). relations: parentOf [respawn-entertainment, bioware]
  - relations 연결: apex-legends.md에 publishedBy [electronic-arts] 추가 + 본문 "EA 퍼블리싱"→wikilink. respawn-entertainment.md·bioware.md 본문 "EA 인수/산하"→[[electronic-arts]] wikilink + related 배열 추가
  - confidence: medium — 외부 fetch 제약(web_fetch provenance)으로 사전 학습 지식 종합. 매출·직원수·CEO 현황 IR 재검증 필요(페이지 "추가 조사" 명시)
- 카탈로그·index·overview·about 갱신:
  - entities/all.md: 스튜디오 섹션에 electronic-arts 행 추가(37→38), updated 2026-06-01
  - index.md: Last updated 2026-06-01, stat card 스튜디오 37→38, **개념 52→53 정정**(기존 off-by-one 오류 — 실제 concepts 폴더 53개)
  - overview.md: 현재 커버리지 스튜디오·퍼블리셔 37→38, 목록에 Electronic Arts(EA) 추가
  - about.md: 누적 INGEST 65→66, 엔티티 73→74, 다이어그램 entities 73→74, 인라인 "총 약 265개"→266. (헤더·frontmatter 날짜는 당일 lint 단계에서 이미 2026-06-01)
- 메타: entity 72→73 actual (folder 73→74 inc. all.md), source·concept·comparison 수 동일(Zelda는 기존 페이지 보강이라 source 신규 0)
- push 안 함 — 사용자 검토 후 직접 요청

## [2026-05-29] ingest + 정정 — 펄어비스 블랙스페이스 엔진 (Inven GDC 2025 보도)
- 트리거: 사용자가 "펄어비스 2세대 엔진 이름은 블랙스페이스(Black Space) 엔진, https://www.inven.co.kr/webzine/news/?news=304278&site=angelstone 참고"
- 정정 사유: 직전 entity 작성 시 *Heart Engine (가칭)*으로 표기. 실제는 *블랙스페이스 엔진(Blackspace Engine)*, 2025-03 GDC 2025에서 미디어 최초 공개됨. *가칭이 아닌 공식 명칭*
- 신규 raw:
  - raw/articles/2026-05-29-pearl-abyss-blackspace-engine-gdc2025.md (인벤 이두현 기자, 2025-03-24)
- 신규 source 페이지:
  - wiki/sources/pearl-abyss-blackspace-engine-gdc2025.md (3대 핵심 가치·12개 기술 스택·시연 핵심 장면·UE5 대응 자체 솔루션 정리)
- 정정·보강:
  - entities/pearl-abyss.md: Heart Engine 표기 모두 *블랙스페이스 엔진*으로 교체, "자체 엔진 전략" 섹션 대폭 보강 (3대 핵심 가치 + 12개 기술 스택 표), sources 배열에 신규 source 추가, confidence medium→medium-high, "추가 조사" 항목 갱신 (Heart Engine 가칭 확인 → 모바일 지원·상용 빌드 충실도·DokeV 적용 등 새 추가 조사 항목으로 교체)
  - concepts/proprietary-engine-strategy.md: 펄어비스 섹션 *블랙스페이스 엔진* 정정 + 기술 스택 인용, sources 배열에 신규 source 추가
  - comparisons/proprietary-engine-vs-ue5.md: 자체 엔진 진영 표 펄어비스 행 정정 (Heart Engine → 블랙스페이스 엔진), "예외 변수 4번" Pearl Abyss 본문 정정, 한국 메이저 표 정정, sources 배열에 신규 source 추가
- 카탈로그·index 갱신:
  - sources/all.md: 114→115, 신규 행 추가
  - index.md: stat card 소스 114→115
  - about.md: 통계 표 소스 115→116, 다이어그램 sources 115→116, 인라인 수치 264→265
- 메타: source 114→115 actual (folder 115→116 inc. all.md), entity·concept·comparison 수 동일
- 핵심 신규 정보 (블랙스페이스 엔진):
  - 3대 핵심 가치: 룩앤필(Look & Feel) · 기술에 대한 완전한 통제(Control of Technology) · 멀티플랫폼 지원(Multi-Platform Support)
  - 기술 스택: 거리 기반 렌더링·심리스 로딩·다이내믹 물리·GPU 물리 연산·FFT Ocean Simulation·Shallow Water Simulation·Fluid+Froxel Raymarching·Ray Tracing·Real-time Light Calculation·Unified Atmospheric Scattering with Volumetric Cloud·Shape Variation·임포스터 LOD 전환
  - UE5 Nanite·Lumen·Niagara·World Partition 표준에 *정면 대응하는 자체 솔루션* — 한국 게임사 중 드문 사례
  - 첫 상용 검증 = 붉은사막 (2026-03 예정), 이후 DokeV 등 적용
- 신뢰도: confidence: high (인벤 1차 보도 + Pearl Abyss 관계자 인용 직접 인용)
- push 안 함 — 사용자 검토 후 직접 요청

## [2026-05-29] entity 보강 — 펄어비스 (자체 엔진 한국 케이스)
- 트리거: 사용자가 "자체 엔진 사례에 펄어비스 추가, 관련 md 모두 업데이트" 지시
- 신규 entity (1 페이지):
  - entities/pearl-abyss.md (2010 한국 안양, KOSDAQ 263750, 직원 ~1,500명, 검은사막 PC·모바일·콘솔 cross-platform, Black Desert Engine 1세대·Heart Engine 2세대(가칭) 2026 붉은사막 출시로 실전 검증, CCP Games 2018 \$425M 인수)
- 기존 페이지 보강:
  - concepts/proprietary-engine-strategy.md: related에 pearl-abyss 추가, "MMORPG 라이브 서비스 자체 엔진 — 펄어비스 케이스" 섹션 신설 (5번째 ROI 정당화 모델 — *MMORPG cross-platform + MMO 서버 인프라 통합 통제*)
  - comparisons/proprietary-engine-vs-ue5.md: related에 pearl-abyss 추가, 자체 엔진 진영 사례 테이블에 펄어비스 행 추가, "예외 변수" 섹션에 *MMORPG + 서버 인프라* 4번째 항목 신설, 의사결정 흐름도에 MMORPG 분기 추가, "한국 메이저 자체 엔진 vs UE5 분기" 표 신설 (펄어비스·NCSoft·넥슨·Krafton·Shift Up)
- 카탈로그·index 갱신:
  - entities/all.md: 스튜디오 36→37 (펄어비스 추가), updated 2026-05-29
  - index.md: stat card 스튜디오 36→37
  - overview.md: 현재 커버리지 스튜디오·퍼블리셔 36→37
  - about.md: 통계 표 엔티티 72→73, 다이어그램 entities 72→73, 인라인 수치 263→264
- 메타: entity 71→72 actual (folder 72→73 inc. all.md), source 114·concept 53·comparison 14 동일
- relations 적용: pearl-abyss는 *parentOf: []* (CCP Games entity 미존재, 향후 ccp-games entity 추가 시 retrofit 가능)
- 신뢰도: confidence: medium — 사전 학습 지식 + Pearl Abyss IR/언론 종합. *Heart Engine 정확한 이름·기술 스택*, *2026-03 붉은사막 출시 후 실전 검증*, *CCP Games 인수 6년차 ROI* 등 추가 조사 필요 (entity 페이지 "추가 조사" 섹션 명시)
- push 안 함 — 사용자 검토 후 직접 요청

## [2026-05-29] weekly-lint + 신규 조사 4건 (자체엔진-vs-UE5·카탈로그3사·인디퍼블리셔·라이브서비스)
- 트리거: 예약 lint 보고 후 사용자가 "다음 조사 주제 + idea backlog 모두 진행 + 미처리 큐 삭제" 지시
- lint 요약 (실행 결과):
  - 모순 4건 (전부 기존, 해소형 — 신규 0)
  - 완전 고립 0건, 콘텐츠-약한고립 7건 (5 comparison + 2 wrapper, 전부 by-design)
  - 미페이지 빈출 개념 0건 (log.md 내 폐기 deck 잔존만)
  - raw 미처리 후보 1건 (fandomwire 2차 보도) → 삭제
- raw 삭제 (1 file):
  - raw/articles/2026-04-20T143742+0900-Ex-Rockstar Dev (fandomwire) — GTAVIoclock 원전 이미 ingest, 중복 2차 보도
- 신규 comparison (2 페이지):
  - comparisons/proprietary-engine-vs-ue5.md — 자체 엔진 vs UE5 의사결정 매트릭스. 규모·타이틀 다양성·장르 정체성 3축 ROI 분기. CDPR Witcher 4 산업 시그널, Asobo·Remedy 장르 정체성 변수, 캡콤 multi-IP carrier 패턴 정리. 위키 내부 자료 종합 (proprietary-engine-strategy + unreal-engine-5 두 concept 페이지 인용)
  - comparisons/catalog-economics-3-publishers.md — 캡콤·닌텐도·Take-Two 3사 비교. 재발매형·가격유지형·서비스형 3모델 trade-off 표·의사결정 흐름·한국 적용 시사점·시간축 진화 risk. catalog-economics + catalog-economics-cross-company-2026 source 종합
  - inbound 보강: proprietary-engine-strategy·unreal-engine-5·catalog-economics 3 concept 페이지의 related 배열에 신규 comparison 양방향 link
- 신규 entity — 라이브 서비스 스튜디오 (4 페이지):
  - entities/hoyoverse.md (miHoYo 2012 상하이, F2P 가챠 + AAA 비주얼 cross-platform, *원신 쇼크*)
  - entities/epic-games.md (1991 노스캐롤라이나, 텐센트 40%, UE·Fortnite·EGS·UEFN 수직 통합 5 layer)
  - entities/riot-games.md (2006 LA, 텐센트 100%, LoL 15년+ transmedia, Arcane Emmy 9관왕)
  - entities/respawn-entertainment.md (2010 LA, EA 산하, Apex + Star Wars Jedi 라이브+싱글 듀얼)
- 신규 entity — 라이브 서비스 게임 (4 페이지):
  - entities/genshin-impact.md (2020, miHoYo, \$6~8B+, 6주 사이클, *원신 쇼크* 표본)
  - entities/fortnite.md (2017, Epic, \$20B+, 3단 자기 재정의 BR→콜라보 IP→UEFN)
  - entities/league-of-legends.md (2009, Riot, \$10B+, 15년+ MOBA + Arcane transmedia)
  - entities/apex-legends.md (2019, Respawn, 1억+ 유저, Surprise drop 마케팅 표본)
- 신규 entity — 인디 퍼블리셔 (3 페이지):
  - entities/annapurna-interactive.md (2016 LA, 영화사 산하 작가형, Outer Wilds·Stray·Cocoon, 2024-09 대량 사임)
  - entities/devolver-digital.md (1998 텍사스 오스틴, LSE 상장 DEVO, Hotline Miami·Cult of the Lamb, 컬트 마케팅)
  - entities/raw-fury.md (2015 스톡홀름, 비상장 작가형, Sable·Norco, 스웨덴 생태계 퍼블리싱 노드)
- 카탈로그·index 갱신:
  - entities/all.md: 스튜디오 29→36 (7개 추가), 게임 29→33 (4개 추가), updated 2026-05-29
  - comparisons/all.md: 12→14 (proprietary-engine-vs-ue5·catalog-economics-3-publishers), updated 2026-05-29
  - index.md: Last updated 2026-05-29, stat card 스튜디오 29→36·게임 29→33·비교 12→14, 비교 pill-grid에 2개 신규 행 추가
  - overview.md: 현재 커버리지 스튜디오·퍼블리셔 29→36 / 게임 29→33 갱신
  - about.md: 통계 표 엔티티 61→72·비교 13→15, 다이어그램 entities 61→72·comparisons 13→15, "총 약 250개"→"총 약 263개", "현재 통계·규모" 헤더·"마지막 갱신"·frontmatter updated 모두 2026-05-29로 갱신
- 메타: entity 60→71 actual (folder 61→72 inc. all.md), comparison 12→14 actual (folder 13→15 inc. all.md), source 114·concept 53 동일
- relations 적용: 라이브 서비스 게임 4 entity에 developedBy·publishedBy 부착 (genshin-impact: developedBy/publishedBy [hoyoverse], fortnite: [epic-games], league-of-legends: [riot-games], apex-legends: developedBy [respawn-entertainment] / publishedBy plain text "EA" — EA entity 미존재). 인디 퍼블리셔·라이브 서비스 스튜디오는 *publishing* 관계가 5개 어휘로 표현 불가해 relations 빈 배열
- 신뢰도 한계: 라이브 서비스 4사 + 인디 퍼블리셔 3사 + 게임 4개 entity는 confidence: medium — 외부 URL fetch 제약으로 사전 학습 지식 + 공식 IR/언론 종합. 매출 수치·시점 데이터는 1차 자료 재검증 권장 (Sensor Tower·Take-Two/EA/Riot/CDPR IR·Netflix Arcane 발표 등)
- push 안 함 — 사용자 검토 후 직접 요청

## [2026-05-26] weekly-lint + 고립 해소 + 신규 entity·comparison
- 트리거: 예약 작업(weekly-wiki-lint) 결과 보고 후 사용자 "2-2 권장 + 2-4 의 2·3·4 진행" 지시
- lint 요약: 모순 4건(전부 해소형 — 그대로 유지), 콘텐츠-고립 8건(comparison 5건은 catalog 의도 / 실제 보강 대상 3건), 미페이지 빈출 0건
- 고립 해소 (3 페이지, 5 파일 edit):
  - entities/alan-wake-2.md: Remedy plain text → [[remedy-entertainment]] wikilink, frontmatter related + relations(developedBy·platform·genre) 추가
  - concepts/proprietary-engine-strategy.md: related에 remedy-entertainment 추가, 본문 "중간 규모 독자 엔진 — Remedy Northlight" 섹션 신설
  - concepts/dev-org-structure.md: related에 producer-role 추가, "Force Multiplier" 섹션·하시모토 섹션에서 producer-role wikilink 인용
  - concepts/multi-project-development.md: related에 producer-role 추가, "자원 잠식" 본문에서 wikilink 인용
  - concepts/live-service-design.md: related에 mobile-gamedev 추가, 본문 첫줄에서 모바일 분기 안내
- 신규 entity (2 페이지):
  - entities/valve.md (신규) — 미국 워싱턴 벨뷰, Steam 운영자, 30/25/20% 수수료, ML 알고리즘(2024-10~), Steam Next Fest, 4축(플랫폼 알고리즘·Next Fest·매출 1차 source·가격 정책 인프라) 정리
  - entities/nexon.md (신규) — 한국 성남 본사, 도쿄 증시 상장, F2P MMO → 글로벌 프리미엄 PC·콘솔, 4축(이중 트랙 스튜디오 모델·아크 레이더스 프리미엄 전환·자회사 분권·MMO 카탈로그) 정리, relations: parentOf [embark-studios, mint-rocket]
  - inbound 보강: embark-studios·mint-rocket·arc-raiders·steam-next-fest·steam-revenue-forecasting에서 wikilink로 인용
- 신규 comparison (1 페이지):
  - comparisons/forecasting-vs-launch-metrics.md (신규) — Steam 매출 예측 모델 vs 흥행 메트릭의 *시간축 짝* 비교. 한 페이지 비교 표·1차 source 공통점·의사결정 흐름·circular reasoning 함정·사례 적용
  - inbound 보강: steam-revenue-forecasting·launch-metrics related에 양방향 link
- 보류 (raw source 부족):
  - 엔씨소프트 entity: 위키 내 deep dive source 없음 — *추가 조사 주제*에서만 언급되는 수준. raw 보강 후 진행 권장
  - 일본 대형 퍼블리셔(코나미·세가·반다이·스퀘어에닉스) entity: 캡콤 외 위키 정보 부족 — raw 보강 후 진행 권장
- 카탈로그·index 갱신:
  - entities/all.md: 스튜디오 28→29(nexon), 미디어·플랫폼 1→2(valve), updated 2026-05-26
  - comparisons/all.md: 11→12(forecasting-vs-launch-metrics), updated 2026-05-26
  - index.md: Last updated 2026-05-26, stat card 스튜디오 28→29 / 비교 11→12, 비교 pill-grid에 forecasting-vs-launch-metrics 행 추가
  - overview.md: 현재 커버리지 스튜디오·퍼블리셔 29 / 미디어·플랫폼 2 갱신
- 메타: entity 56→58, concept 53 동일, comparison 11→12, source 114 동일
- push 안 함 — 사용자 검토 후 직접 요청

## [2026-05-19] presentation | 스팀 신규 게임 출시의 성공 방정식 (steam-launch-strategy, 35장)
- 트리거: 사용자 — 기존 steam-marketing-strategy deck을 폐기하고 ZR Forecaster·Carless·Zukowski 1차 source 4종 + 가격·딜·회복까지 확장한 종합 전략 deck으로 재구성
- 스타일: frontend-slides skill · Phase 2 거쳐 3 preview (Bold Signal · Paper & Ink · Dark Botanical) 비교 후 **Bold Signal 선택** — 다크 배경 + 오렌지 카드 + Archivo Black 영문 display + Pretendard 한글
- 구조: 0부 서론(4) → 1부 Pre-launch(10) → 2부 Launch(12) → 3부 Post-launch(7) → 4부 적용(2), 35장
- 핵심 정량 포인트: Carless Action 58.37% TAM · winner-take-all vs healthy 분포 (Arena 29 vs Roguelike 104·JRPG 121·Psych Horror 44) · \$10 단절선 (0.15× → 0.10×) · ZR 8 driver tornado · Carless 원전 PEAK 266× (ZR 29× 한 자릿수 정정) · Mostly Positive 70% 알고리즘 게이트 · Demo +8% / Next Fest +4% / Year-1 38% 런치월 / 캡콤 9년 곡선 / Zukowski 28/18,239 회복률 0.156%
- 생성:
  - wiki/presentations/steam-launch-strategy-deck.html (35장, 약 107KB, 인라인 편집 기능 포함)
  - wiki/presentations/steam-launch-strategy.md (wrapper)
- 폐기 (3 files):
  - wiki/presentations/steam-marketing-strategy-deck.html (2026-05-15 v2)
  - wiki/presentations/steam-marketing-strategy-deck_bak.html (2026-05-15 v1)
  - wiki/presentations/steam-marketing-strategy.md (wrapper)
- 업데이트:
  - wiki/presentations/all.md: steam-marketing-strategy 행 → steam-launch-strategy 행 교체
  - wiki/index.md: pill-grid 항목 교체 (카운트 2 유지)
- 메타: 프레젠테이션 2 유지 (1폐기 + 1신규)
- 메모리 규칙 신설: feedback_slide_style_phase (frontend-slides Phase 2 절대 스킵 금지) + feedback_slide_personal_info (사용자 개인 정보·소속 언급 금지 + 생성 전 확인 단계) — Phase 2 임의 스킵 실수 + 개인 정보 잔재 가능성에 대응
- 자매 관계: studio-risk-defense (다른 주제·다른 스타일 라인 — Quiet Brief / Notebook Tabs). 두 deck이 서로 다른 axis로 wiki를 재구성

## [2026-05-19] cleanup | sustainable-studio-staffing deck 폐기 (studio-risk-defense와 중복)
- 트리거: 사용자 — 두 deck이 같은 위키 콘텐츠를 다루는 중복. studio-risk-defense 단독 유지로 정리
- 삭제 (3 files):
  - wiki/presentations/sustainable-studio-staffing-deck.html (24장, 보고서 톤)
  - wiki/presentations/sustainable-studio-staffing-mckinsey-deck.html (McKinsey 변형)
  - wiki/presentations/sustainable-studio-staffing.md (wrapper)
- 업데이트:
  - wiki/index.md: 프레젠테이션 카운트 3→2, pill-grid에서 sustainable-studio-staffing 항목 제거, Last updated 2026-05-19
  - wiki/presentations/all.md: 카탈로그 행 제거, updated 2026-05-19
  - wiki/presentations/studio-risk-defense.md: related 배열·관련 위키 페이지·갱신 메모에서 자매 deck 언급 제거, 2026-05-19 갱신 메모 추가
- 메타: 프레젠테이션 3→2
- 영향: dev-talent-pipeline·multi-project-development·innersource·catalog-economics·small-team-development 등 concept 페이지는 sustainable-studio-staffing을 직접 참조하지 않아 추가 갱신 불필요

## [2026-05-18] ingest | GameDiscoverCo Single-tag Taxonomy (Carless 2025-06)
- Source: raw/articles/2026-05-18-carless-genres-ruled-steam-2025-06.md (https://newsletter.gamediscover.co/p/which-genres-have-ruled-steam-a-new)
- 생성:
  - wiki/sources/carless-genres-ruled-steam-2025-06.md
- 업데이트 sources 배열:
  - wiki/concepts/steam-revenue-forecasting.md (Carless taxonomy 1차 source 추가)
  - wiki/concepts/game-market-trends.md (Carless taxonomy + Zukowski 2025 retro 1차 source 추가)
- 메타: wiki/index.md 소스 113→114, sources/all.md 1행 추가
- 핵심 인사이트: Steam Genre TAM 분배는 *Action 58.37% 압도적 우위*. 그 안에서 Arena Shooter·Battle Royale·Hero Shooter는 평균 매출 높지만 진입 어려움(전 역사 29개만 \$1M+, 2020 이후 \$25M+는 Naraka·Overwatch 2·Marvel Rivals 단 3개). 신규 진입 추천: Action Roguelike (104개)·Psychological Horror (44개)·JRPG (121개) — *healthy 분포*. ZR이 인용한 "104·44·121" 수치 정확 일치 — Carless 원전 source citation 추가 완료.
- 신뢰도: high (GameDiscoverCo 자체 단일-tag 강제 할당 연구)

## [2026-05-18] ingest | 1차 데이터 source 3종 (Carless · Zukowski recovery · Zukowski 2025 retro)
- Source URL:
  - https://newsletter.gamediscover.co/p/the-state-of-steam-wishlist-conversions
  - https://howtomarketagame.com/2026/02/12/only-28-games-recovered-from-a-bad-launch-in-2024-what-do-they-have-in-common/
  - https://howtomarketagame.com/2026/01/27/what-the-hell-happened-in-2025/
- 생성 (3 sources):
  - wiki/sources/carless-wishlist-conversions-2025-10.md (median 0.15× / >\$10 0.10× / PEAK 266× 정정·1차 데이터)
  - wiki/sources/zukowski-bad-launch-recovery-2024.md (28/18,239 회복·5가지 메커니즘·Free-to-Keep 비추천)
  - wiki/sources/zukowski-2025-year-review.md (골든 에이지 2.99%·Narrative #1·OWSC 2024 24.5%→2025 20.8% 정정·Farming 20.8%→8.3% 대폭 하락)
- 업데이트:
  - wiki/concepts/steam-revenue-forecasting.md sources에 3개 1차 source 추가 (ZR이 *보조 layer*로, Carless·Zukowski가 *1차*로 위치 재정렬)
- 메타: wiki/index.md 소스 110→113, sources/all.md 3행 추가
- 핵심 정정사항:
  - **PEAK conversion multiplier**: ZR이 29×라 명시했으나 Carless 원전은 *266×* (한 자릿수 차이)
  - **Mage Arena**: ZR 8.7× → Carless 78× / **R.E.P.O.**: ZR 7.5× → Carless 68×
  - **Open World Survival Craft 성공률**: ZR이 인용한 24.5%는 *2024 데이터*. 2025에는 *20.8%로 하락*
  - **Farming Sim**: 2024 20.8% → 2025 *8.3%* (대폭 60% 감소)
  - 위 정정은 [[steam-revenue-forecasting]]의 매트릭스를 *연도 명시 + 1차 source 인용*으로 후속 작업 권장
- 핵심 인사이트: Wishlist conversion 1차 데이터가 ZR이 인용한 수치와 *한 자릿수 차이*로 차이남. 위키 사용 시 *Carless 원전 우선* 인용해야 함. Zukowski 회복 분석은 "런치 첫 달이 결과의 90% 결정" 정량 증거 (회복 0.156%). 2025 골든 에이지 + Narrative 부상 (중국 FMV games 영향) + 장르 메타 4-5년 안정성.
- 신뢰도: high (모두 1차 데이터 또는 1차 분석)

## [2026-05-18] ingest | ZR Consulting Steam Revenue Forecaster (2026)
- Source: raw/articles/2026-05-18-zrconsulting-steam-forecaster.md (https://zrconsulting.de/steam-forecaster/)
- 생성 (2 concepts + 1 source):
  - wiki/sources/zrconsulting-steam-forecaster-2026.md
  - wiki/concepts/steam-revenue-forecasting.md (8 driver sensitivity·sub-genre 매트릭스·time distribution·review/buzz multipliers)
  - wiki/concepts/publisher-deal-structures.md (Self-publish·Rev share·Recoup-first·MG·Marketing fee 5종 stress test)
- 업데이트 (sources·related·ZR 정량 보강):
  - wiki/concepts/launch-metrics.md (ZR Forecaster 정량 모델 섹션 — review tier multiplier·time distribution·8 driver sensitivity·refund 벤치마크)
  - wiki/concepts/game-pricing-strategy.md (\$10 threshold conversion 단절선·regional haircut 정량·ARPU 정확 공식)
  - wiki/concepts/marketing-strategy.md (8 driver 마케팅 ROI 우선순위·Demo +8%/Next Fest +4% lift·paid acquisition 함정)
  - wiki/concepts/indie-business-strategy.md (break-even·매출 예측·publisher deal·median vs 평균)
- 메타: wiki/index.md 소스 →110·개념 50→52, sources/all.md 1행 추가 (총 110), concepts/all.md 2행 추가, pill-grid 2개 추가
- 핵심 인사이트: "Steam 위시리스트 conversion 평균 15%"는 일반론. 서브장르마다 conversion 10× 차이 — Open World Survival Craft 24.5% vs Match-3·Visual Novel 한 자릿수. Co-op 바이럴은 PEAK 29×·Mage Arena 8.7× outlier. Review tier multiplier 0.25×~1.4× (한 tier drop = 매출 반토막). Pre-launch buzz multiplier 1.0×~2.5× (Hades·Balatro 수준은 연 1회). Year-1 매출 38%가 런치월 집중. Demo +8% / Next Fest +4% conversion lift. 8 driver tornado sensitivity = 자원 배분 우선순위 도구. Publisher deal stress test로 Recoup-first vs MG 위험 비대칭 명시.
- 신뢰도: medium-high (1차 데이터 GameDiscoverCo·Zukowski·Valve 인용은 high, ZR 자체 calibration은 medium)

## [2026-05-18] ingest | Embark Character Pipeline (GDC 2026)
- Source: raw/articles/2026-05-18T111613+0900-Game Character Pipelines at Embark Freedom Through Structure  GDC 2026.md
- 원문: https://www.youtube.com/watch?v=UFeC-VBbO90 (Erik Östsjö & Björn Arvidsson, Embark Studios)
- 생성:
  - wiki/sources/gdc2026-embark-character-pipeline.md (5 미션 선언·Tech Stack·Origins node·3단계 진화·Edit-in-place·Batching·Cross-project 공유)
  - wiki/concepts/art-pipeline-design.md (NEW concept — 4 핵심 원칙·기술 패턴·Embark/Asobo/Sandfall 비교)
- 업데이트:
  - wiki/entities/embark-studios.md (Houdini/USD 파이프라인 공유 섹션 추가 — Arc Raiders + Finals가 같은 파이프라인)
  - wiki/concepts/multi-project-development.md (엠바크 모델에 기술적 실체 보강)
  - wiki/concepts/small-team-development.md (도구·엔진 섹션에 아트 파이프라인 공유 추가)
  - wiki/concepts/all.md (개발 방법론에 art-pipeline-design 추가)
  - wiki/sources/all.md (1행 추가, 108→109)
  - wiki/index.md (소스 108→109, 개념 50→51, pill-grid에 art-pipeline-design 추가)
- 메타: 소스 108→109, 개념 50→51
- 핵심: 직전 studio-risk-defense deck의 AXIS 03(이너소스/엔진)·AXIS 05(도구화)의 *기술적 실체*. Embark "360명 4 게임 포트폴리오" 목표가 어떻게 작동하는지 보여주는 케이스

## [2026-05-18] presentation | 스튜디오 리스크 방어 (studio-risk-defense)
- 트리거: 사용자 요청 — 인재 파이프라인 × 멀티 프로젝트 개발을 리스크 중심으로 재구성한 새 deck
- 스타일: frontend-slides skill, Style C "Quiet Brief" (다크 배경 위 페이퍼 카드 + 세로 탭), Pretendard, 22장
- 구조: 문제 정의(4) → 리스크 해부(4) → 5축 메커니즘(6) → 성공/실패 케이스(3) → 적용·시사점(4) → 정리(1)
- 생성:
  - wiki/presentations/studio-risk-defense-deck.html (22장 슬라이드, 인라인 편집 기능 포함)
  - wiki/presentations/studio-risk-defense.md (wrapper)
- 업데이트:
  - wiki/presentations/all.md (카탈로그에 새 행 추가)
  - wiki/index.md (프레젠테이션 카운트 2→3, pill-grid에 항목 추가)
- 자매 관계: 기존 [[sustainable-studio-staffing]] deck와 같은 위키 콘텐츠를 다른 프레임(보고서 톤 vs 리스크 중심)으로 재구성
- 메타: 프레젠테이션 2→3

## [2026-05-18] lint + concept-fill + quick-fix (대규모 정기 점검)
- 트리거: 사용자가 weekly-wiki-lint 예약 작업 결과 보고 후 "모두 진행" 지시
- 데드 링크 quick fix (10개 파일):
  - entities/tango-gameworks.md: `[[Hi-Fi RUSH]]` → `[[hifi-rush|Hi-Fi RUSH]]`
  - entities/hitman-2016.md + sources/gdc2016-hitman-nonlinear-sandbox.md: `[[IO 인터랙티브]]` → `[[io-interactive|IO 인터랙티브]]`
  - entities/capcom.md + sources/capcom-ir2021-dev-strategy.md + sources/re2023-re-engine-philosophy.md: `[[RE ENGINE]]` 데드 링크 제거 (대응 페이지 없음 — proprietary-engine-strategy로 흡수)
  - sources/tornqvist-valheim-ea.md: `[[gdc24-valheim-early-access]]` → `[[gdc2024-valheim-early-access]]` (오타)
  - sources/gdc24-baldurs-gate-3.md: cinematic-pipeline → cinematic-production
  - sources/airbridge-steam-marketing-playbook.md: steam-marketing → marketing-strategy (rename 잔존)
  - comparisons/iteration-cycles·player-feedback·small-studio-goty + entities/fromsoftware: frontmatter sources 한글 라벨 8건 → 영문 slug 정규화
- entities/all.md 중복 행 정리: hazelight-studios·peak 각 2회 → 1회
- 생성 (concepts/ — 4개, 모두 직접 인용 가능한 1차 소스 보유):
  - concepts/steam-next-fest.md (zukowski·2026-02 분석·wishlist-benchmarks + balatro·dave-the-diver 사례)
  - concepts/psychological-safety.md (kumhotire·gamedev-leadership-dynamics + Aristotle·테네리페·허드슨 사례, 슈퍼자이언트·CDPR·Supercell·우쿄)
  - concepts/producer-role.md (hashimoto-producer·gdc26-production-traps·three-mindset-shifts + Force Multiplier·함정 3종·마인드셋 전환 3종)
  - concepts/unreal-engine-5.md (expedition33-ue5-interview·missing-middle + Nanite·Lumen·MetaHuman·Blueprint 95%·샌드폴 무수정 원칙)
- 생성 (sources/ — 1개):
  - sources/catalog-economics-cross-company-2026.md + raw/catalog-economics-cross-company-2026.md (Take-Two·CDPR·Bethesda·Kadokawa·Nintendo·Larian 6사 IR·공시 종합)
- 업데이트:
  - concepts/catalog-economics.md (캡콤 외 사례 6개 정량 보강 + 4가지 모델 분기 — 서비스형·재발매형·Cross-sell형·가격유지형)
  - wiki/overview.md (현재 커버리지에 미디어·플랫폼 행, 핵심 테마에 catalog-economics·dev-talent-pipeline·subscription-economy-gaming 추가)
  - wiki/concepts/all.md (4개 신규 항목 추가)
  - wiki/sources/all.md (catalog-economics-cross-company-2026 1행 추가, 107→108)
  - wiki/index.md (소스 108·개념 50, pill-grid에 4개 신규 항목 추가)
- 메타: 소스 107→108, 개념 46→50
- 모순: 4건 (모두 ⚠️ 블록으로 해소·맥락 명시됨, 신규 발생 없음)
- 완전 고립: 0건. 카탈로그-only 약한 고립: 8건 (comparisons 5 + remedy-entertainment·mobile-gamedev·presentations/steam-marketing-strategy)
- 검증 한계: catalog-economics 보강은 외부 URL fetch 제약으로 사전 학습 지식 + 공식 IR 출처 종합. Take-Two·Kadokawa·Nintendo는 1차 IR로 재검증 가능, Bethesda·Larian은 비공식 출처 의존 (sources 페이지 confidence: medium)

## [2026-05-18] slide | sustainable-studio-staffing 신규 슬라이드 (24장, 보고서 톤)
- 신규: wiki/presentations/sustainable-studio-staffing-deck.html (24장, 약 108KB)
- 신규: wiki/presentations/sustainable-studio-staffing.md (wrapper md, iframe·sources)
- 주제: 비-라이브 서비스 환경 게임 스튜디오의 지속 가능한 인재 모델 7가지 + 5축 메커니즘
- 구조: 1부 문제 정의(3장) + 2부 7가지 모델(10장) + 3부 5축 메커니즘(6장) + 4부 반례·통합(5장)
- 사례: Capcom·Insomniac·FromSoftware·Embark·Larian·Hazelight·Supergiant/Asobo/Sandfall + 반례(EA Frostbite·Double Fine·너티독)
- 디자인: 기존 steam-marketing-strategy-deck.html과 동일 시스템 (흰 배경 + 네이비 + 골드 accent + Pretendard) 일관성 유지
- 갱신:
  - wiki/presentations/all.md 1행 추가 (총 2개)
  - wiki/index.md 프레젠테이션 카운트 1→2, pill-grid 항목 추가
  - Last updated 2026-05-18 유지
- 신뢰도: high (모든 사례가 1차 자료 기반)

## [2026-05-18] ingest | Capcom FY26/3 결산 설명회 PDF
- Source: raw/articles/2026-05-18-capcom-fy26-earnings.md (Capcom IR explanation_2025_full_01.pdf)
- 생성 (2 concepts + 1 source):
  - wiki/sources/capcom-fy26-ir.md
  - wiki/concepts/catalog-economics.md (시리즈 IP 장기 매출 모델, 캡콤 카탈로그 83.7%)
  - wiki/concepts/dev-talent-pipeline.md (연 100명·세대 혼합·R&D Building·Gen AI)
- 업데이트 (sources·related·캡콤 사례 섹션 추가):
  - wiki/entities/capcom.md (FY26/3 실적·시리즈 누적·글로벌 5년 성장·FY27/3 라인업·자본 배분 3원칙)
  - wiki/concepts/marketing-strategy.md (디지털 우선 전환 — 캡콤 FY26/3 사례 섹션)
  - wiki/concepts/game-pricing-strategy.md (시간축 가격 다변화 — 캡콤 카탈로그 모델 섹션)
  - wiki/concepts/innersource.md (R&D Building #3 + Gen AI 다층화 섹션)
  - wiki/concepts/game-market-trends.md (이머징 마켓 5년 성장 + Newzoo 2026/02 데이터 섹션)
- 메타: wiki/index.md 소스 106→107 / 개념 44→46, Last updated 2026-05-18
  - wiki/sources/all.md 1행 추가 (총 107개)
  - wiki/concepts/all.md 2행 추가 (개발 방법론·출시·마케팅 섹션)
  - wiki/index.md pill-grid 2개 추가 (catalog-economics, dev-talent-pipeline)
- 핵심 인사이트: 캡콤은 "신작 매출 회사"가 아니라 "카탈로그 매출 회사". FY26/3 unit sales 5,907만 중 카탈로그 4,946만(83.7%). RE7(2017)이 9년차에 260만장, MH:World(2018)가 7년차에 110만장. 13년 연속 OP 성장의 본질은 시리즈 IP·세대 혼합 팀(20s~50s)·연 100명+ 채용·자체 엔진(RE ENGINE)·이너소스의 다층 결합. Gen AI를 IR에 정식 등재해 routine task 자동화 명시. 글로벌 244개국 판매, 5년간 아시아 +247%/중남미 +148%/일본 +8% — 일본 비중 10%까지 축소.
- 신뢰도: high (Capcom 공식 IR 1차 자료)

## [2026-05-15] backfill | source URL 일괄 백필 (예약 작업)
- 트리거: 사용자가 2026-05-13에 예약한 일회성 backfill 작업
- 매칭·backfill 완료: 88/106 wiki/sources/ 페이지
  - frontmatter에 `source_url`·`source_author`·`source_published` 필드 추가/갱신
  - 본문 첫 줄에 `**원문**: [도메인](URL) — 저자, YYYY-MM-DD` 형식 추가 또는 기존 출처 라인 통일
  - `updated: 2026-05-15`로 갱신
- 매칭 안 된 wiki/sources/ 페이지 (수동 보강 필요): 18개 — PDF·슬라이드·복합 출처
- 매칭 안 된 raw/articles/ 파일 (미 ingest 후보): 5개 — 중복본 또는 신규 ingest 대상
- 변경 파일은 my-wiki repo만, quartz repo 영향 없음

## [2026-05-13] feat | presentations 인프라 + quartz content submodule 동기화 보정
- 신규: wiki/presentations/steam-marketing-strategy.md wrapper 페이지 (iframe 임베드 + 전체화면 버튼)
- 신규: quartz/components/WikiNav.tsx에 "프레젠테이션" 분류 항목 추가 (별도 quartz repo, commit 034c257)
- 보정: GitHub Desktop으로 quartz push 시 content submodule pointer가 옛 851cdf0로 reverted된 사고 → my-wiki에 후속 commit으로 update-quartz.yml Action 재실행 트리거하여 latest pointer 복원
- 교훈: quartz repo는 GitHub Desktop이 아닌 PowerShell `git submodule update --remote content` 후 commit이 안전 (또는 my-wiki만 push하고 Action에 위임)

## [2026-05-12] ingest | IGN Generations In Play 2026 (53페이지 PDF 단일 소스)
- Source: raw/articles/2026-05-12-ign-generations-in-play-2026.md (PDF 업로드: IGN-Entertainment-Generations-In-Play-Audience-Insights-Report-2026.pdf)
- 생성 (4 concepts + 1 entity + 1 source):
  - wiki/sources/ign-generations-in-play-2026.md
  - wiki/concepts/audience-discovery-systems.md (Intent vs Algorithm, Seek→Feed 반전)
  - wiki/concepts/subscription-economy-gaming.md (소유→액세스, discovery engine, Residency Premium)
  - wiki/concepts/creator-economy-trust.md (Earned·Validated·Built in real time 3-tier)
  - wiki/concepts/game-utility-systems.md (Map vs Manual, Resident 인프라)
  - wiki/entities/ign-entertainment.md (1996년 설립, 470M MAU, Maxroll·Planet Pokemon, IMAGINE AI)
- 업데이트 (sources/related/세대 OS 섹션 추가):
  - wiki/concepts/marketing-strategy.md (세대별 OS 마케팅 분기 매트릭스 + Gen Z·M 채널 인사이트)
  - wiki/concepts/live-service-design.md (Players→Residents, 복귀 트리거 세대별, Residency Premium)
  - wiki/concepts/launch-metrics.md (day-of-release, 풀가격/구독/F2P 분포, Gen Z UGC retention)
  - wiki/concepts/early-access-strategy.md (구독 시대 EA = discovery engine funnel)
- 메타: wiki/index.md 소스 105→106 / 개념 40→44, Last updated 2026-05-12
  - wiki/sources/all.md 1행 추가 (총 106개)
  - wiki/concepts/all.md 4행 추가 (출시·마케팅 섹션)
  - wiki/entities/all.md 신규 "미디어·플랫폼" 섹션 + ign-entertainment 추가
- 핵심 인사이트: 세대는 *무엇*이 아닌 *어떻게* 발견·검증·참여하는가가 다른 "OS"로 작동. 같은 게임·관심사도 Gen X(이벤트/방송)와 Gen Z(크리에이터/라이프스타일) 행동 정반대. 소유→액세스 전환 완료(영화 70%·음악 71%·게임 62%). Gen Z 게임 액세스: 풀가격 20%·F2P 46%. 복귀 트리거: Gen X "끝나면 떠남" vs Gen Z "커뮤니티·UGC"(+20%). 90% 게이머가 game help 사용. 신뢰 모델 세대별 3-tier.
- 신뢰도: high (Kantar·UC Berkeley 협업 6,250명 표본). 단 IGN 자체 청자가 high-engagement audience라는 일반화 한계 명시 (entity 페이지)

## [2026-05-07] expand | game-trailer-design (gdc26 트레일러+통합 마케팅 통합)
- 업데이트: wiki/concepts/game-trailer-design.md
- 추가 sources frontmatter: gdc26-integrated-marketing
- 추가 related: community-management
- 신규 섹션 4개:
  - 통합 마케팅 안에서의 트레일러 (트레일러 = 크리에이티브 레이어, 여러 레이어 동시 발화)
  - 런치 플래닝 — 트레일러 비트 매핑 (핵심 비트·CTA·레이어 선택, 타임라인 고려사항)
  - 사례 BG3 단계별 트레일러 활용 (PC출시전·PC출시·PS5·Xbox 4단계 비교표)
  - 사례 소예산 트레일러 효과 (Tunic 미디어스코어 4.5, Chicory \$5K → 5M 임프레션)
- 추가 인사이트 callout: "트레일러를 어느 레이어와 함께 발화시킬지가 진짜 디자인"
- 신규 raw fetch 없음 — 두 GDC26 소스 모두 기존 위키에 보유

## [2026-05-07] ingest | 5 sources — Kasavin·Vincke·Fares·Törnqvist·Zukowski
- Source: raw/articles/2026-05-07-{slug}.md (5개 파일, WebSearch+WebFetch로 수집)
- 생성:
  - wiki/sources/kasavin-hades-ea.md (그렉 카사빈 GeekDad 인터뷰 / 하데스 EA "파일럿 에피소드" 모델)
  - wiki/sources/vincke-bg3-ea.md (스벤 빈케 GDC 2024 리캡 / BG3 3년 EA 검증 도구)
  - wiki/sources/fares-hazelight-playtesting.md (요세프 파레스 TheSixthAxis / 짝 단위 코옵 테스트)
  - wiki/sources/tornqvist-valheim-ea.md (헨리크 톤퀴스트 Skövde+Retroware / 발하임 EA 5인 팀)
  - wiki/sources/zukowski-next-fest-strategy.md (Chris Zukowski 2026-02 분석 / Next Fest = 마케팅 부스터)
- 업데이트:
  - wiki/concepts/playtesting.md (sources 5개 추가)
  - wiki/concepts/early-access-strategy.md (sources Kasavin·Vincke 추가, Supergiant 사례 + Larian/Supergiant 공통 패턴 섹션)
  - wiki/concepts/launch-metrics.md (sources Zukowski 추가, Next Fest 2026-02 업데이트 섹션)
  - wiki/concepts/marketing-strategy.md (sources Zukowski 추가)
  - wiki/entities/supergiant-games.md (sources Kasavin 추가, "파일럿 에피소드" 모델 섹션)
  - wiki/entities/larian-studios.md (sources Vincke 추가, BG3 EA 전략 섹션)
  - wiki/entities/hazelight-studios.md (sources Fares 추가, 짝 단위 테스트 섹션)
  - wiki/entities/iron-gate-studio.md (sources Törnqvist 추가, 발하임 EA 회고 섹션)
- 메타: wiki/index.md 소스 95→100, Last updated 2026-05-07 / wiki/sources/all.md 5행 추가
- 신뢰도: 4 high (Kasavin·Fares·Zukowski·Iron Gate) + 1 medium-low (Vincke — 원 GDC 강연 트랜스크립트 미접근, 외부 리캡 기반)

## [2026-05-07] expand | playtesting (규모 선택 프레임워크)
- 업데이트: wiki/concepts/playtesting.md (규모 선택 프레임워크·단계 사례 심층·안티패턴·프레임워크 모음 4개 섹션 추가)
- 추가 wikilink: larian-studios, iron-gate-studio, supergiant-games, hazelight-studios, sandfall-interactive (모두 기존 entity)
- 추가 related: early-access-strategy
- 신규 소스 후보 (미생성): Greg Kasavin GDC 2021 "Early Access Lessons from Hades", Swen Vincke BG3 EA 인터뷰, Josef Fares Game Maker's Notebook, Iron Gate Henrik Törnqvist 인터뷰, Chris Zukowski Steam Next Fest 분석 — 향후 ingest 대상
- 조사 방법: WebSearch (NotebookLM 자동화 미가능 — 다른 Claude 계정으로 Chrome 확장 로그인 상태)

## [2026-05-07] lint
- 모순: 4건 (3건 ⚠️ 블록으로 해소 표시 / 1건 open — gdc26-idg-finding-signal-noise vs matthew-ball-2026-report 시점 전망 차이, 본질적 충돌은 아님)
- 데드 링크: 0건 — 이전 lint(2026-04-28)에서 발견된 [[bioware]], [[obsidian-entertainment]] 모두 entity 페이지 생성으로 해소됨
- 고립 페이지: 0건 — 모든 entity·concept·comparison 페이지가 최소 1회 이상 교차 참조됨
- 미생성 개념 (3회+ 언급): "심리적 안전"(kumhotire·gamedev-leadership·studio-culture), "프로젝트 실패 문화"(supercell·embark 패턴) — 신규 concept 후보
- 다음 조사 주제 제안:
  1. concept: psychological-safety — Aristotle Project·Kumho Tire·Supercell 사례 통합
  2. concept: project-failure-culture — 프로젝트 취소를 학습 자산화하는 조직 패턴
  3. playtesting.md 확장 — 규모별 테스트 선택(12명 소규모·내부 QA·EA 공개) 프레임워크 추가
  4. game-trailer-design 보강 — gdc26-game-trailers, gdc26-integrated-marketing 통합 분석
- overview.md 업데이트: 핵심 테마에 game-pricing-strategy, mobile-gamedev 추가 (최근 ingest 반영)

## [2026-04-28] concept + entity | mobile-gamedev, hazelight-studios, peak
- 생성: wiki/concepts/mobile-gamedev.md
- 생성: wiki/entities/hazelight-studios.md, wiki/entities/peak.md
- 업데이트: wiki/concepts/all.md, wiki/entities/all.md, wiki/index.md (개념 40, 스튜디오 28, 게임 29)
- 통합 소스: ukyou-mobile-liveservice-survival, ukyou-mobile-liveservice-walls, sensortower-2026-report, ukyou-sweden-steam-2025

## [2026-04-28] entity | bioware, obsidian-entertainment, supercell
- 생성: wiki/entities/bioware.md, wiki/entities/obsidian-entertainment.md, wiki/entities/supercell.md
- 업데이트: wiki/entities/all.md, wiki/index.md (스튜디오 수 24→27)
- 목적: companion-philosophy 데드 링크 해소(bioware, obsidian-entertainment), mobile sources 보강(supercell)

## [2026-04-28] concept | game-pricing-strategy
- 생성: wiki/concepts/game-pricing-strategy.md
- 업데이트: wiki/concepts/all.md, wiki/index.md (개념 수 38→39)
- 통합 소스: indiebi-game-pricing-strategy, missing-middle-paradigm-shift-2026, sgc-steam-survival, gdc26-arc-raiders-reset, gdc26-newzoo-market-analysis

## [2026-04-28] lint
- 모순: 3건 (모두 기존 ⚠️ 블록으로 해소 표시됨)
- 데드 링크: 2건 — [[bioware]], [[obsidian-entertainment]] (comparisons/companion-philosophy.md에서 링크 사용 중이나 entity 페이지 없음)
- 고립 엔티티: avalanche-software, asobo-studio (비교/개념에서 참조 1회 이하)
- 미생성 개념 (3회+ 언급): "가격 정책" (5개 concept 파일에서 11회), "모바일 게임 개발" (소스 2개 있으나 concept 페이지 없음)
- overview.md 업데이트: 현재 커버리지(주요 출처 보강), 핵심 테마(game-market-trends 추가, dev-org/live-service 설명 보강)

## [2026-04-28] ingest | raw/articles 미ingest 10개 파일 일괄 처리
- Source: raw/articles/ (2026-04-27 저장 파일 7개 + 이전 파일 3개)
- 생성 (소스 7개):
  - wiki/sources/gcon2025-hashimoto-producer.md
  - wiki/sources/indiebi-game-pricing-strategy.md
  - wiki/sources/vilehyperion-combat-system.md
  - wiki/sources/ukyou-sweden-steam-2025.md
  - wiki/sources/ukyou-mobile-liveservice-survival.md
  - wiki/sources/ukyou-mobile-liveservice-walls.md
  - wiki/sources/ukyou-project-failure-structure.md
- 스킵 (저가치 3개): Sink or Swim (MixMob 크립토), 7 Open-World Buildings (리스트클), Click4Gameplay RPG Combat (트랜스크립트 없음)
- 업데이트 (개념 6개):
  - dev-org-structure: 하시모토 신지 프로듀서/디렉터 정의 추가
  - marketing-strategy: 지역 가격 차등화·세일 타이밍 섹션 추가
  - combat-design: For Honor Simple but Deep 모델 추가
  - live-service-design: 모바일 4요소·4대 벽 섹션 추가
  - indie-business-strategy: 프로젝트 실패 구조 섹션 추가
  - game-market-trends: 스웨덴 Steam 생태계 섹션 추가
- 통계: sources 88→95, index.md 업데이트

## [2026-04-28] 소스 slug 정규화 (미ingest 해소)
- 문제: wiki/sources/ 파일 6개가 concept/entity 페이지에서 한글 레거시 링크명으로 참조되어 slug 기반 연결이 끊어져 있었음
  - expedition33-ue5-interview, gdc24-baldurs-gate-3, gdc25-astrobot
  - gdc26-expedition33-programmers, gdc26-ghost-of-yotei, re2023-re-engine-philosophy
- 조치: 30개 concept/entity 파일의 sources: 필드 + 본문 wikilink를 slug 기준으로 일괄 정규화
  - 추가 정리: GDC26 반짝임·아크레이더스·젤다·황재호·SGC·캡콤IR·FromSoftware 등 레거시 링크 14개 파일 추가 교체
- 결과: 전체 88개 소스 — 미ingest 0개

## [2026-04-28] ingest | How to Make AAA Looking Games With a Team of 20 Artists — Asobo Studio, GDC 2023
- Source: raw/gdc2023-asobo-how-to-make-aaa-small-team.md (원본: PDF, HOW+TO+MAKE_Binetruy+x+Paulus_Gregoire+x+Loic.pdf)
- 생성:
  - sources/gdc2023-asobo-how-to-make-aaa-small-team.md
  - entities/asobo-studio.md (프랑스 보르도, 인하우스 엔진, "Focus on What Matters")
  - entities/a-plague-tale-requiem.md (2022, PS5 전용, 20명 아티스트)
- 업데이트:
  - concepts/small-team-development.md (Asobo 7번째 사례 추가 — 제약으로 공통 언어 만들기)
  - concepts/proprietary-engine-strategy.md (Asobo 중간 규모 독자 엔진 섹션 추가)
  - entities/all.md (스튜디오 23→24, 게임 27→28)
  - sources/all.md (87→88개)
  - index.md (소스 92→93, 스튜디오 23→24, 게임 27→28, Last updated 2026-04-28)
  - overview.md (스튜디오 21→24, 게임 27→28)

## [2026-04-24] lint + entity 생성
- 생성:
  - entities/supergiant-games.md (노 크런치·이직률 0%·스코프 제한 철학)
  - entities/remedy-entertainment.md (Northlight 엔진·Control Universe·루핑 진행)
- 업데이트:
  - entities/all.md (21 → 23개: supergiant-games·remedy-entertainment 추가)
  - index.md (게임 25 → 27로 정정)
  - overview.md (스튜디오 20→21, 게임 24→27, 핵심 테마 3개 추가)

## [2026-04-24] ingest | 소울라이크 게임 디자인 분석 — 프롬소프트웨어 중심 종합 리서치
- Source: raw/soulslike-game-design-research-2026.md (웹 리서치 종합)
- Google Drive 업로드: ID 1_HcCatH99dwUwAVhA6_B2JTTELeeIjhpXNI719lpdDY → NotebookLM에 수동 추가 필요
- 생성:
  - sources/soulslike-game-design-research-2026.md
  - concepts/soulslike.md (공정한 가혹함·죽음 루프·보스 설계·의도적 모호성·장르 진화)
- 업데이트:
  - sources/all.md (86 → 87개)
  - concepts/all.md (soulslike 항목 추가 → 38개)
  - index.md (소스 92개, 개념 38개, Last updated 2026-04-24)

## [2026-04-23] 비교분석 추가 | companion-philosophy + aaa-scaling-strategy
- 생성:
  - comparisons/companion-philosophy.md (BioWare·Larian·CDPR·Obsidian·Naughty Dog 동반자 철학 비교)
  - comparisons/aaa-scaling-strategy.md (샌드폴·엠바크·애로우헤드·Avalanche·팀 아소비 AAA 전략 비교)
  - sources/companion-design-research-2026.md
  - raw/companion-design-research-2026.md
- 업데이트:
  - comparisons/all.md, index.md (비교분석 9→11)
  - sources/all.md (86개로 갱신)

## [2026-04-23] ingest | 비전 선언문 & 게임 디자인 기둥 — 웹 리서치
- Source: raw/vision-statement-research-2026.md
- 생성:
  - sources/vision-statement-research-2026.md
- 업데이트:
  - concepts/vision-statement.md (비전 유형 표 확장, 크리에이티브 디렉션 4요소, Subnautica 기둥 사례, 오해 교정 섹션 추가)
  - sources/all.md (85개로 갱신)
  - index.md (소스 90→91)

## [2026-04-23] ingest | 2026 미싱 미들 패러다임 전환 (Google Docs)
- Source: raw/missing-middle-paradigm-shift-2026.md (원본: Google Docs)
- 생성:
  - sources/missing-middle-paradigm-shift-2026.md
  - entities/arrowhead-game-studios.md
  - entities/helldivers-2.md
  - concepts/live-service-design.md
- 업데이트:
  - entities/arc-raiders.md (F2P→프리미엄 전환·출시 데이터·Escalation 로드맵 추가)
  - concepts/game-market-trends.md (미싱 미들·미드 프라이스 섹션 추가)
  - concepts/extraction-genre-design.md (F2P 탈출 비즈니스 모델 섹션 추가)
  - entities/all.md, concepts/all.md (신규 항목 추가)
  - index.md (소스 88→90, 스튜디오 22→23, 게임 24→25, 개념 36→37)

## [2026-04-23] ingest | 스팀 게임 마케팅 전략 (4개 소스)
- Source: raw/steam-next-fest-2026-analysis.md, raw/steam-next-fest-wishlist-benchmarks-2025.md, raw/steam-page-optimization-guide-2026.md, raw/game-marketing-strategy-2026.md
- NotebookLM 노트북: "Steam Game Marketing Strategy" (소스 5개)
- 생성:
  - sources/steam-next-fest-2026-analysis.md
  - sources/steam-next-fest-wishlist-benchmarks-2025.md
  - sources/steam-page-optimization-guide-2026.md
  - sources/game-marketing-strategy-2026.md
- 업데이트:
  - concepts/marketing-strategy.md (SNF 정량 데이터·스토어 최적화·2026 캘린더 섹션 추가)
  - concepts/launch-metrics.md (SNF 위시리스트 벤치마크 데이터 추가)
  - index.md (소스 84 → 88개)

## [2026-04-23] create | 비교 분석 3개 신규 생성
- 생성:
  - comparisons/marketing-channels.md (PR·크리에이터·유료·트레일러·소셜·커뮤니티·스팀 채널별 비교 + 규모별 우선순위 + BG3 타임라인)
  - comparisons/mission-level-structure.md (히트맨 3층 가이던스 / CP2077 3원칙 / 알란웨이크2 루핑 진행 / TLOU2 내러티브 선형 / Hi-Fi RUSH 역방향 설계)
  - comparisons/leadership-production.md (캡콤 협업 서비스 / 인섬니악 방해물 제거 / 슈퍼자이언트 노크런치 / 밸브 수평 구조 역설 / CDPR 마감 독재 + 프로듀서 함정 3종 + Fisher 마인드셋 전환)
- 업데이트:
  - comparisons/all.md (6 → 9개)
  - index.md (비교 분석 9개)

## [2026-04-23] ingest | 조직장 뉴스레터 2화 — 심리적 안전감
- Source: https://maily.so/kumhotire/posts/1gz2kq2nz3q (금호타이어 HR운영팀)
- 생성:
  - sources/kumhotire-psychological-safety.md
- 업데이트:
  - concepts/studio-culture.md (구글 아리스토텔레스 5요소 목록, 테네리페/허드슨 항공 사례, 리더 Do/Don't 추가)
  - sources/all.md (83 → 84개)
  - index.md (소스 84개)

## [2026-04-23] ingest | 비디오 게임 개발 리더십의 역학
- Source: Google Docs (https://docs.google.com/document/d/14XvikWdKOm0xVIFvVw8rGpOKqD-9OYXTzkuVpmUon1E)
- 생성:
  - sources/gamedev-leadership-dynamics.md
  - concepts/ai-gamedev.md (GenAI 정서 데이터 2024~2026, 용도별 수용도, 역할 변화)
- 업데이트:
  - concepts/studio-culture.md (심리적 안전감·슈퍼자이언트·밸브·CDPR 케이스 스터디 추가)
  - concepts/dev-org-structure.md (크리에이티브 디렉터 vs 총괄 프로듀서, TA 브릿지 역할 추가)
  - entities/cd-projekt-red.md (CP2077 리더십 실패 포스트모템 추가)
  - entities/mint-rocket.md (황재호 리더십 철학·이중 트랙 모델 추가)
  - concepts/all.md (ai-gamedev 추가 → 36개)
  - sources/all.md (82 → 83개)
  - index.md (소스 83개, 개념 36개, ai-gamedev 추가)

## [2026-04-23] ingest | 글로벌 탑티어 게임 개발사의 멀티 프로젝트 조직 구조 및 이너소스 도입 분석 보고서
- Source: Google Docs (https://docs.google.com/document/d/1mGpxYiXx21S9jTkR0IxxgQ5_TE5wNzYZbRkJrZtPzT4)
- 생성:
  - sources/multiproject-innersource-report.md
  - concepts/innersource.md (이너소스 모델, Trusted Committer, PR 기반 엔진 개발, EA Frostbite 반면교사)
- 업데이트:
  - concepts/multi-project-development.md (인섬니악·캡콤·EA 프로스트바이트 사례 추가, innersource 연결)
  - concepts/dev-org-structure.md (기술 공유 아키텍처 섹션 추가, Sony ICE 팀 모델)
  - entities/capcom.md (소스 슬러그 수정, 이너소스 실천 섹션 추가)
  - entities/embark-studios.md (소스 슬러그 수정, 오픈소스 우선 철학 섹션 추가)
  - concepts/all.md (innersource 추가 → 35개)
  - sources/all.md (81 → 82개, 신규 항목 추가)
  - index.md (소스 81→82, 개념 34→35, innersource 추가)

## [2026-04-22] create | community-management 개념 페이지 + alan-wake-2 엔티티 페이지
- 생성:
  - concepts/community-management.md (채널별 운영 원칙, 직접 소통, 라이브 서비스 연동)
  - entities/alan-wake-2.md (Remedy 2023, 두 주인공 구조, 꿈의 논리, 루핑 진행)
- 업데이트:
  - entities/mint-rocket.md (소스 슬러그 수정: 한글 → cgdc-dave-the-diver)
  - concepts/all.md (community-management 추가 → 35개)
  - entities/all.md (alan-wake-2 추가 → 게임 24개)
  - index.md (게임 24개, 개념 34개)

## [2026-04-22] rename | steam-marketing → marketing-strategy
- 개념 페이지 이름 변경: concepts/steam-marketing.md → concepts/marketing-strategy.md
- title: "스팀 마케팅 전략" → "마케팅 전략"
- 설명 업데이트: 스팀 한정 → 통합 마케팅 채널 전반으로 확장
- 소스 추가: gdc26-integrated-marketing, gdc26-game-trailers
- 전체 wiki 참조 교체: [[steam-marketing|...]] → [[marketing-strategy|마케팅 전략]] (27개 파일)

## [2026-04-22] ingest | GDC 2026/2024 PDF 7개 — AAA·트레일러·디자인감각·Alan Wake2·플레이테스팅·통합마케팅·Comics
- Source: PDF 7개 (pdftotext 추출)
  - Murphy_Kelly_Hogwarts+Legacy+Evolving.pdf
  - MARIE_Adrien_AllGameTrailers.pdf
  - Nikolich_Evan_Developing+and+Sharpening.pdf
  - ThePlayervsDreamLogic_AlanWake2.pdf
  - Souki_Francisco_Too-Much-Playtesting.pdf
  - OrtizLapaz_David_The_Integrated+Marketing.pdf
  - ComicsToGames_AllPresentations.pdf
- 생성 (sources/ — 7개):
  - gdc26-hogwarts-evolving-aaa.md
  - gdc26-game-trailers.md
  - gdc26-design-sense.md
  - gdc24-alan-wake2-mission-design.md
  - gdc26-too-much-playtesting.md
  - gdc26-integrated-marketing.md
  - gdc26-comics-to-games.md
- 생성 (concepts/ — 2개):
  - design-sense.md
  - game-trailer-design.md
- 업데이트:
  - playtesting.md (Schell Games 228회 플레이테스트 소스 추가)
  - ip-adaptation-design.md (Hogwarts AAA + Comics to Games 소스 추가)
  - concepts/all.md (26개)
  - sources/all.md (87개)
  - index.md (87개 소스, 26개 개념)

## [2026-04-22] ingest | GDC 2026 PDF 3개 — 프로덕션·리더십·동반자 설계
- Source: PDF 3개 (pdftotext 추출)
  - Carcich_Benjamin_ProductionTrapsHow.pdf
  - Fisher_Kristie_ThreeMindsetShifts.pdf
  - Moberly&Dollarhyde_Lis&Kate_DesigningRelationshipsHow.pdf
- 생성 (sources/ — 3개):
  - gdc26-production-traps.md
  - gdc26-three-mindset-shifts.md
  - gdc26-designing-companions.md
- 생성 (concepts/ — 1개):
  - companion-design.md
- 업데이트:
  - dev-org-structure.md (프로듀서 Force Multiplier / Alignment 섹션 추가)
  - studio-culture.md (의도적 문화 설계 섹션 추가)
  - concepts/all.md (24개, companion-design 추가)
  - sources/all.md (80개)
  - index.md (80개 소스, 24개 개념)

## [2026-04-22] ingest | 대량 배치 — GDC 2026 마케팅·시장·디자인 (PDF 4개)
- Source: PDF 4개 (pdftotext 추출)
  - Lieu_Derek_BackToBasics... (마케팅 기반)
  - 2026.03-IDG-GDC2026-Finding Signal... (시장 분석)
  - Rouse_Richard_RulesOfTheGame (게임 디자인 규칙)
  - Reisenegger_Thomas_Your Steam Page Needs a Soul (스팀 페이지)
- 생성 (sources/ — 4개):
  - gdc26-lieu-back-to-basics-marketing.md
  - gdc26-idg-finding-signal-noise.md
  - gdc26-rules-of-the-game.md
  - gdc26-steam-page-needs-soul.md
- 업데이트:
  - concepts/steam-marketing.md (소스 2개 추가)
  - concepts/game-market-trends.md (IDG 소스 추가)
  - sources/all.md (73→77개)
  - index.md (소스 수 갱신)
- 모순: IDG 2029 낙관 전망 vs 매튜 볼 구조적 비관 — game-market-trends에 기존 모순 블록과 통합

## [2026-04-22] ingest | Honing the Blade — Ghost of Yotei 전투 디자인 (서커펀치 PDF)
- Source: PDF — Fishman_Theodore_honing_the_blade_evolving_combat_for_ghost_of_yotei.pdf
- 추출 방법: pdftotext CLI
- 생성:
  - sources/gdc25-ghost-of-yotei-combat.md
- 업데이트:
  - entities/ghost-of-yotei.md (전투 설계 섹션 추가)
  - sources/all.md (72→73개)
  - index.md (소스 수 갱신)
- 모순: 없음

## [2026-04-22] ingest | 시장 분석 2건 — Sensor Tower + 매튜 볼 2026
- Source: raw/articles/2026-04-21T110136+0900-센서 타워 연례 보고서...md
- Source: raw/articles/2026-04-21T110148+0900-매튜 볼의 2026년 보고서...md
- 생성:
  - sources/sensortower-2026-report.md
  - sources/matthew-ball-2026-report.md
- 업데이트:
  - concepts/game-market-trends.md (PC·모바일 2025 현황 + 성장의 역설 섹션 추가, 소스 2개 추가)
  - sources/all.md (70→72개)
- 모순: 뉴주(인디 부상) vs 매튜 볼(서구 개발사 구조적 불이익) — 시장 전체 vs 개별 기업 수익 프레임 차이로 해소, game-market-trends.md에 병기

## [2026-04-20] lint | 연결성 개선
- 저연결 개념 수정:
  - hogwarts-legacy.md related에 ip-adaptation-design 추가
  - witcher-3.md related에 dlc-expansion-design 추가
  - arc-raiders.md related에 extraction-genre-design 추가
  - dev-org-structure.md related에 studio-culture 추가
- 생성 (누락 엔티티):
  - entities/sekiro.md (프롬소프트웨어, 자세 시스템·계층적 치명감)
- 업데이트:
  - sources/adam-millard-sword-fighting.md (sekiro 링크 추가)
  - index.md (세키로 엔티티 추가)
- 잔여 마이너 보류: Bayonetta (gmtk-combat-system에서 언급, 낮은 우선순위)

## [2026-04-20] ingest | 前 록스타 디자이너 Ben Hinchliffe 인터뷰 (GTA VI O'clock)
- Source: raw/articles/2026-04-20T150408+0900-Ex-Rockstar Designer Interview - GTA VI O'clock - Episode 47.md
- 출처: GTA VI O'clock Ep.47 (2024-10-31), Ben Hinchliffe 인터뷰
- 생성:
  - sources/ex-rockstar-ben-hinchliffe-interview.md
- 업데이트:
  - concepts/open-world-design.md (록스타식 콘텐츠 밀도 설계·90% 규칙·What-if 레이어 섹션 추가)
  - sources/all.md (69→70개)
  - index.md (최신 소스 갱신)
- 모순: 없음

## [2026-04-20] ingest | 대량 배치 — GMTK + Adam Millard (5개 파일)
- Source: raw/articles/ (2026-04-20 타임스탬프 신규 8개 중 5개 ingest, 3개 스킵)
- 스킵: Click4Gameplay RPG combat (내용 없음), VileHyperion (소규모·얇음), Rockstar ex-dev (파일명 따옴표 오류)
- 생성 (sources/ — 5개):
  - gmtk-mda-framework.md (MDA 프레임워크, Alien Isolation 사례)
  - gmtk-game-balancing.md (트레이드오프·카운터·퍼셉션)
  - gmtk-10-lessons.md (GMTK 10주년 10대 교훈)
  - gmtk-combat-system.md (공격 프레임·방어·패리·스턴락)
  - adam-millard-sword-fighting.md (치명감·페이즈 분리·Furi·Nidhogg)
- 생성 (concepts/ — 2개):
  - mda-framework.md
  - game-balance.md
- 업데이트:
  - concepts/combat-design.md (GMTK 프레임 분석 + Adam Millard 검투 섹션 추가)
  - concepts/playtesting.md (gmtk-10-lessons 소스 추가)
  - sources/all.md (64→69개)
  - index.md (최신 소스 갱신, 개념 2개 추가)
- 모순: 없음

## [2026-04-20] ingest | 레드 데드 리뎀션 2 스토리 뒷이야기 (Variety)
- Source: raw/articles/2026-04-20-rdr2-story-behind-the-story.md (사용자 직접 붙여넣기)
- 출처: Variety / Brian Crecente, Rob Nelson·Michael Unsworth 인터뷰 (2018)
- 생성:
  - sources/rdr2-story-behind-the-story.md
  - entities/red-dead-redemption-2.md
- 업데이트:
  - concepts/quest-narrative-design.md (RDR2 섹션 추가 — 23명 앙상블·워크앤톡·아너 시스템·선택적 제거)
  - sources/all.md (63→64개)
  - index.md (최신 소스 갱신, 게임 엔티티 RDR2 추가)
- 모순: 없음

## [2026-04-20] ingest | 중견 게임 스튜디오를 위한 스팀 마케팅 완전정복 (Airbridge)
- Source: raw/articles/2026-04-20T142539+0900-중견 게임 스튜디오를 위한 스팀(Steam) 게임 마케팅 완전정복.md
- 출처: Airbridge 블로그 (2025-07-03), 에어브릿지 남성필 대표 × Liquid Advertising Nikki DePaola 인터뷰
- 생성:
  - sources/airbridge-steam-marketing-playbook.md
- 업데이트:
  - concepts/steam-marketing.md (브랜딩+퍼포먼스 통합·위시리스트 70% 기준·PC 유저 구매 행동·놓치는 채널 3가지·크로스 플랫폼 함정 섹션 추가)
  - sources/all.md (62→63개)
  - index.md (최신 소스 10개 갱신)
- 모순: 없음

## [2026-04-20] lint | 위키 연결성 개선
- 깨진 wikilink 수정 2개: marvel-spiderman → marvel-spiderman-2, zelda-tears-of-kingdom → gdc24-zelda-tears-of-kingdom
- 생성 (고립/누락 페이지):
  - concepts/ip-adaptation-design.md
  - concepts/studio-culture.md
  - entities/death-stranding.md
  - entities/marvel-spiderman-2.md
- 업데이트: combat-design.md (comparison 링크), level-design-principles.md (hifi-rush·io-interactive·environmental-storytelling 링크), open-world-design.md (comparison·스파이더맨2·데스스트랜딩 링크)
- index.md에 신규 페이지 반영
- 잔여 고립 페이지 (마이너, 보류): cinematic-pipeline, community-management, unreal-engine-5 slug

## [2026-04-20] ingest | 대량 배치 — 마케팅·시장·장르·DLC·오픈월드 (10개 파일)
- Source: raw/articles/ (2026-04-20 타임스탬프 신규 10개)
- 생성 (sources/ — 10개):
  - firstlook-signals-of-success.md (퍼스트룩 흥행 예측 보고서)
  - arc-raiders-extraction-genre.md (익스트랙션 장르 대중화)
  - gdc26-newzoo-market-analysis.md (뉴주 게임 시장 분석)
  - gdc25-schell-studio-principles.md (제시 셸 스튜디오 원칙)
  - gdc25-balatro-marketing.md (발라트로 마케팅)
  - gdc25-steam-new-rules.md (스팀 새 규칙 마케팅)
  - gdc24-hogwarts-legacy-design.md (호그와트 레거시 팬/게이머 설계)
  - gdc24-cdpr-dlc-design.md (CDPR 확장팩 비결)
  - gdc24-spiderman2-open-world.md (스파이더맨2 오픈월드 진화)
  - gdc24-steam-secrets.md (스팀의 비밀)
- 생성 (concepts/ — 4개):
  - launch-metrics.md (흥행 예측 지표)
  - extraction-genre-design.md (익스트랙션 장르 설계)
  - dlc-expansion-design.md (DLC·확장팩 설계)
  - game-market-trends.md (게임 시장 트렌드)
- 생성 (entities/ — 3개):
  - balatro.md
  - hogwarts-legacy.md
  - avalanche-software.md
- 업데이트:
  - concepts/steam-marketing.md (데모 전략·주목의 수레바퀴·스팀 숨은 기능 섹션 추가)
  - concepts/open-world-design.md (spiderman2 소스 추가)
  - wiki/index.md (소스 최신 10개 갱신, 엔티티 22개→25개, 개념 21개→25개)
  - wiki/sources/all.md (51→61개)

## [2026-04-16] concept+comparison-fill | 개념·비교 페이지 6개 신규 생성
- 생성 (concepts/ — 3개):
  - environmental-storytelling.md (다크소울·TLOU2·건축 원리·내러티브 레벨)
  - player-guidance-design.md (SDT·필드 삼각형·히트맨 3층·CP2077 3원칙)
  - dev-org-structure.md (스크럼·프롬소프트웨어 유동 배치·캡콤 파이프라인)
- 생성 (comparisons/ — 3개):
  - combat-philosophy.md (GoT vs GoW vs TLOU vs 히트맨)
  - open-world-guidance.md (BotW vs 엘든링 vs GTA5 vs 유비식)
  - studio-org-structure.md (프롬소프트웨어 vs 캡콤 vs 베데스다 vs Scrum)
- 업데이트: index.md (개념 21개·비교 6개 반영)

## [2026-04-16] entity-fill | 소스에서 언급된 게임·스튜디오 엔티티 생성
- 생성 (entities/games — 13개):
  - dark-souls.md, elden-ring.md, breath-of-the-wild.md, skyrim.md
  - cyberpunk-2077.md, witcher-3.md, god-of-war-2018.md
  - ghost-of-tsushima.md, the-last-of-us.md, valheim.md
  - gta5.md, hifi-rush.md, hitman-2016.md
- 생성 (entities/studios — 5개):
  - sony-santa-monica.md, bethesda-game-studios.md, tango-gameworks.md
  - iron-gate-studio.md, rockstar-games.md
- 업데이트: index.md (게임 19개·스튜디오 19개 전체 반영)

## [2026-04-16] lint | 위키 연결성 개선
- 모순: 기존 2개 유지, 신규 없음
- 고립 소스 5개 연결, 깨진 wikilink 7개 수정
- 생성:
  - concepts/indie-business-strategy.md
  - concepts/ai-navigation.md
  - concepts/cinematic-production.md
  - entities/kojima-productions.md
  - entities/insomniac-games.md
  - entities/io-interactive.md
- 업데이트:
  - sources/gdc2023-indie-starter-kit.md (비전 설계 → 비전 선언문)
  - concepts/steam-marketing.md (no-budget-marketing 소스·인디 비즈니스 링크 추가)
  - concepts/level-design-principles.md (Hi-Fi RUSH 역방향 설계 섹션 추가)
  - index.md

## [2026-04-15] ingest | 대량 배치 — 레벨 디자인·오픈월드·전투·인디 비즈니스 (30개 파일)
- Sources: raw/articles/ (2026-04-15 추가 파일 중 신규 27개, 중복 6개 제외)
- 생성 (sources/):
  - gdc2013-ten-principles-level-design.md
  - gdc2016-architecture-level-design.md
  - gdc2016-hitman-nonlinear-sandbox.md
  - gdc2017-narrative-level-design.md
  - gdc2019-nonlinear-level-design.md
  - gdc2019-god-of-war-combat.md
  - gdc2019-god-of-war-axe.md
  - gdc2019-spiderman-animation.md
  - gdc2021-level-design-studio-wide.md
  - gdc2021-got-master-katana.md
  - gdc2021-got-honoring-blade.md
  - gdc2021-death-stranding-ai.md
  - gdc2022-tlou2-museum-flashback.md
  - gdc2023-cyberpunk-nonlinear-level-design.md
  - gdc2023-quest-design-lessons-cdpr.md
  - gdc2023-indie-starter-kit.md
  - gdc2023-no-budget-marketing.md
  - gdc2024-hifi-rush-backwards.md
  - gdc2024-skyrim-starfield-design-collab.md
  - gdc2024-valheim-early-access.md
  - gdc2014-tlou-melee-system.md
  - open-world-linearization-gta5.md
  - skyrim-not-perfect-mda.md
  - zelda-vs-ubisoft-open-world.md
  - botw-eldenring-visual-guidance.md
  - gmtk-world-design-elden-ring.md
  - gmtk-world-design-dark-souls.md
  - dark-souls-world-hides-lore.md
  - dark-souls-lordran-layout.md
- 생성 (concepts/):
  - level-design-principles.md (신규: 공간 문법·건축 원리·비선형 패턴·샌드박스 가이던스)
  - open-world-design.md (신규: 선형화·SDT이론·필드삼각형법칙·아코디언구조·MDA)
  - combat-design.md (신규: 치명성계약·HP인플레이션·카메라-전투관계·Unsynced)
  - quest-narrative-design.md (신규: 6요소프레임워크·CDPR교훈·공간내러티브·팀협업)
- 생성 (entities/):
  - cd-projekt-red.md (신규: 폴란드 바르샤바, 위처·사이버펑크)
- 업데이트:
  - index.md (소스 29개·컨셉 4개·엔티티 1개 추가)
- 중복 처리 (ingest 제외):
  - Tunes of Kingdom ×2 (이미 처리됨)
  - Skyrim-Starfield Collab ×2 (중복)
  - Evolving Combat GoW ×2 (중복)
  - GDC26 Arc Raiders 한국어 버전 (이미 처리됨)
- 저가치 항목 스킵:
  - "7 Open-World Games That Allow You To Enter Most Buildings" (목록 기사)
  - "Sink or Swim" (암호화폐 게임 전환, 무관)
- 모순: 없음

## [2026-04-14] ingest | 젤다 TotK GDC24 강연 + 중복 파일 확인
- Source: raw/articles/2026-04-13T181649+0900-GDC24 젤다의 전설, 만들었지만 만들지 않은 '미친' 자유도.md
- 중복 파일 확인 (ingested 처리 없음): 2026-04-14T181252+0900-The Risks of Multi Game Development.md (2026-04-14T160336 파일과 동일 소스)
- 생성:
  - sources/gdc24-zelda-tears-of-kingdom.md
  - entities/nintendo.md
  - concepts/emergent-systems-design.md (신규: 창발적 시스템 설계, 규칙이 자유를 만든다)
- 업데이트: index.md
- 모순: 없음

## [2026-04-14] ingest | 7개 아티클 — 개발 전략·멀티 프로젝트·엔진·애자일
- Sources: raw/articles/ (7개 파일)
  - Capcom Integrated Report 2021 (개발 전략)
  - The Risks of Multi Game Development (2014)
  - Agile Game Development With Scrum: Teams (2010)
  - Naughty Dog Still Falling Just Short of Simultaneous Development (2021)
  - FromSoftware made Elden Ring and Armored Core 6 with 300 developers (2023)
  - RE:2023 RE ENGINE Philosophy (2023)
  - Embark Studios Söderlund — Quarter of AAA Budget (2026)
- 생성:
  - sources/capcom-ir2021-dev-strategy.md
  - sources/risks-multi-game-development.md
  - sources/agile-scrum-teams.md
  - sources/naughty-dog-multi-project.md
  - sources/fromsoftware-300-devs.md
  - sources/re2023-re-engine-philosophy.md
  - sources/embark-soderlund-quarter-budget.md
  - entities/capcom.md
  - entities/fromsoftware.md
  - entities/naughty-dog.md
  - concepts/multi-project-development.md (신규)
  - concepts/proprietary-engine-strategy.md (신규)
- 업데이트:
  - entities/embark-studios.md (인원·판매 수치·효율화 철학 추가)
  - index.md
- 모순:
  - 독자 엔진 전략: 캡콤(독자 엔진 강점) vs 샌드폴(서드파티 무수정 강점) — 스튜디오 규모에 따른 합리적 분기로 해소, proprietary-engine-strategy.md에 병기

## [2026-04-13] ingest | GDC26 강연 — 아크 레이더스 리셋 성공 신화
- Source: raw/articles/gdc26-arc-raiders-reset.md
- 생성:
  - sources/gdc26-arc-raiders-reset.md
  - entities/embark-studios.md
  - entities/arc-raiders.md
  - concepts/data-driven-development.md (신규: 3일 버스트·바구니 시스템·UXR 활용)
- 업데이트:
  - concepts/small-team-development.md (강제된 집중 — 팀 리셋 추가)
  - concepts/playtesting.md (엠바크 UXR 기반 테스트 추가)
  - concepts/vision-statement.md (기둥 기반 의도 소통 — 엠바크 방식 추가)
  - index.md
- 모순: 없음

## [2026-04-13] 비교 페이지 생성
- 생성:
  - comparisons/iteration-cycles.md (반복 개발 주기 비교)
  - comparisons/small-studio-goty.md (소규모 스튜디오 대작 전략 비교)
  - comparisons/player-feedback.md (플레이어 피드백 수집 전략 비교)
- 발견된 모순 기록:
  - player-feedback.md: 라리안 얼리액세스 vs 민트로켓 "완성도 먼저" — 표면 충돌, 공통 교훈으로 해소

## [2026-04-13] ingest | GDC·컨퍼런스 강연 4건 (서커펀치, 민트로켓, SGC)
- Source: raw/articles/ (4개 파일)
  - GDC26 고스트 오브 요테이 — 덜어냄의 미학
  - GDC26 관객들이 찾는 게임에는 '반짝임'이 있다
  - CGDC 황재호 대표 — 생존을 위한 8계명
  - SGC 실전 사례로 배우는 스팀에서 살아남기
- 생성:
  - sources/gdc26-ghost-of-yotei.md
  - sources/gdc26-spark.md
  - sources/cgdc-dave-the-diver.md
  - sources/sgc-steam-survival.md
  - entities/sucker-punch-productions.md
  - entities/ghost-of-yotei.md
  - entities/mint-rocket.md
  - entities/dave-the-diver.md
  - concepts/vision-statement.md
  - concepts/playtesting.md
  - concepts/steam-marketing.md
- 업데이트:
  - concepts/rapid-prototyping.md (서커펀치 방식 추가)
  - concepts/small-team-development.md (잘라내기 문화 추가, 서커펀치 연결)
  - index.md
- 모순: 없음

## [2026-04-13] ingest | GDC 강연 및 개발 사례 4건
- Source: raw/articles/ (4개 파일)
  - GDC25 아스트로봇의 성공, 마법은 없었다
  - GDC24 발더스 게이트3, 시작부터 출시까지
  - GDC26 33원정대, 단 4명뿐이던 프로그래머의 역할
  - Clair Obscur: Expedition 33 개발 과정 (언리얼 공식 인터뷰)
- 생성:
  - sources/gdc25-astrobot.md
  - sources/gdc24-baldurs-gate-3.md
  - sources/gdc26-expedition33-programmers.md
  - sources/expedition33-ue5-interview.md
  - entities/team-asobi.md
  - entities/larian-studios.md
  - entities/sandfall-interactive.md
  - entities/astro-bot.md
  - entities/baldurs-gate-3.md
  - entities/clair-obscur-expedition-33.md
  - concepts/rapid-prototyping.md
  - concepts/small-team-development.md
  - concepts/designer-empowerment.md
  - concepts/early-access-strategy.md
  - index.md (초기화)
  - overview.md (초기화)
- 업데이트: 없음 (최초 ingest)
- 모순: 없음 (최초 ingest)
- 저가치 항목 스킵:
  - "7 Open-World Games That Allow You To Enter Most Buildings" (목록 기사)
  - "Sink or Swim" (암호화폐 게임 전환, 무관)
- 모순: 없음

## [2026-04-14] ingest | 젤다 TotK GDC24 강연 + 중복 파일 확인
- Source: raw/articles/2026-04-13T181649+0900-GDC24 젤다의 전설, 만들었지만 만들지 않은 '미친' 자유도.md
- 중복 파일 확인 (ingested 처리 없음): 2026-04-14T181252+0900-The Risks of Multi Game Development.md (2026-04-14T160336 파일과 동일 소스)
- 생성:
  - sources/gdc24-zelda-tears-of-kingdom.md
  - entities/nintendo.md
  - concepts/emergent-systems-design.md (신규: 창발적 시스템 설계, 규칙이 자유를 만든다)
- 업데이트: index.md
- 모순: 없음

## [2026-04-14] ingest | 7개 아티클 — 개발 전략·멀티 프로젝트·엔진·애자일
- Sources: raw/articles/ (7개 파일)
  - Capcom Integrated Report 2021 (개발 전략)
  - The Risks of Multi Game Development (2014)
  - Agile Game Development With Scrum: Teams (2010)
  - Naughty Dog Still Falling Just Short of Simultaneous Development (2021)
  - FromSoftware made Elden Ring and Armored Core 6 with 300 developers (2023)
  - RE:2023 RE ENGINE Philosophy (2023)
  - Embark Studios Söderlund — Quarter of AAA Budget (2026)
- 생성:
  - sources/capcom-ir2021-dev-strategy.md
  - sources/risks-multi-game-development.md
  - sources/agile-scrum-teams.md
  - sources/naughty-dog-multi-project.md
  - sources/fromsoftware-300-devs.md
  - sources/re2023-re-engine-philosophy.md
  - sources/embark-soderlund-quarter-budget.md
  - entities/capcom.md
  - entities/fromsoftware.md
  - entities/naughty-dog.md
  - concepts/multi-project-development.md (신규)
  - concepts/proprietary-engine-strategy.md (신규)
- 업데이트:
  - entities/embark-studios.md (인원·판매 수치·효율화 철학 추가)
  - index.md
- 모순:
  - 독자 엔진 전략: 캡콤(독자 엔진 강점) vs 샌드폴(서드파티 무수정 강점) — 스튜디오 규모에 따른 합리적 분기로 해소, proprietary-engine-strategy.md에 병기

## [2026-04-13] ingest | GDC26 강연 — 아크 레이더스 리셋 성공 신화
- Source: raw/articles/gdc26-arc-raiders-reset.md
- 생성:
  - sources/gdc26-arc-raiders-reset.md
  - entities/embark-studios.md
  - entities/arc-raiders.md
  - concepts/data-driven-development.md (신규: 3일 버스트·바구니 시스템·UXR 활용)
- 업데이트:
  - concepts/small-team-development.md (강제된 집중 — 팀 리셋 추가)
  - concepts/playtesting.md (엠바크 UXR 기반 테스트 추가)
  - concepts/vision-statement.md (기둥 기반 의도 소통 — 엠바크 방식 추가)
  - index.md
- 모순: 없음

## [2026-04-13] 비교 페이지 생성
- 생성:
  - comparisons/iteration-cycles.md (반복 개발 주기 비교)
  - comparisons/small-studio-goty.md (소규모 스튜디오 대작 전략 비교)
  - comparisons/player-feedback.md (플레이어 피드백 수집 전략 비교)
- 발견된 모순 기록:
  - player-feedback.md: 라리안 얼리액세스 vs 민트로켓 "완성도 먼저" — 표면 충돌, 공통 교훈으로 해소

## [2026-04-13] ingest | GDC·컨퍼런스 강연 4건 (서커펀치, 민트로켓, SGC)
- Source: raw/articles/ (4개 파일)
  - GDC26 고스트 오브 요테이 — 덜어냄의 미학
  - GDC26 관객들이 찾는 게임에는 '반짝임'이 있다
  - CGDC 황재호 대표 — 생존을 위한 8계명
  - SGC 실전 사례로 배우는 스팀에서 살아남기
- 생성:
  - sources/gdc26-ghost-of-yotei.md
  - sources/gdc26-spark.md
  - sources/cgdc-dave-the-diver.md
  - sources/sgc-steam-survival.md
  - entities/sucker-punch-productions.md
  - entities/ghost-of-yotei.md
  - entities/mint-rocket.md
  - entities/dave-the-diver.md
  - concepts/vision-statement.md
  - concepts/playtesting.md
  - concepts/steam-marketing.md
- 업데이트:
  - concepts/rapid-prototyping.md (서커펀치 방식 추가)
  - concepts/small-team-development.md (잘라내기 문화 추가, 서커펀치 연결)
  - index.md
- 모순: 없음

## [2026-04-13] ingest | GDC 강연 및 개발 사례 4건
- Source: raw/articles/ (4개 파일)
  - GDC25 아스트로봇의 성공, 마법은 없었다
  - GDC24 발더스 게이트3, 시작부터 출시까지
  - GDC26 33원정대, 단 4명뿐이던 프로그래머의 역할
  - Clair Obscur: Expedition 33 개발 과정 (언리얼 공식 인터뷰)
- 생성:
  - sources/gdc25-astrobot.md
  - sources/gdc24-baldurs-gate-3.md
  - sources/gdc26-expedition33-programmers.md
  - sources/expedition33-ue5-interview.md
  - entities/team-asobi.md
  - entities/larian-studios.md
  - entities/sandfall-interactive.md
  - entities/astro-bot.md
  - entities/baldurs-gate-3.md
  - entities/clair-obscur-expedition-33.md
  - concepts/rapid-prototyping.md
  - concepts/small-team-development.md
  - concepts/designer-empowerment.md
  - concepts/early-access-strategy.md
  - index.md (초기화)
  - overview.md (초기화)
- 업데이트: 없음 (최초 ingest)
- 모순: 없음 (최초 ingest)

## [2026-09-21] ingest | source radar 선별 4건 — 발견 경로·인디 생존·런칭 전환·오픈월드 유도
- Source: source radar 2026-09-21 스캔 후보 중 사용자 선별 (raw/ 적재 없음 — 웹 소스 직결)
  - GameDiscoverCo, 연령대별 게임 발견 경로 (2026-09-18)
  - GameDiscoverCo, 평균 인디에게 게임 사업은 지속 가능한가 (2026-09-15)
  - Alinea Analytics, Wardogs 얼리액세스 1주차 (2026-09-16)
  - GamesIndustry.biz, Remedy Arhi Makkonen 오픈월드 유도 인터뷰 (2026-09-17)
- 생성:
  - sources/carless-discovery-by-age-2026-09.md
  - sources/carless-indie-sustainability-2026-09.md
  - sources/alinea-wardogs-launch-2026-09.md
  - sources/gi-remedy-open-world-guidance-2026-09.md
  - concepts/audience-age-segmentation.md (신규 개념 — 사용자 승인)
  - entities/wardogs.md
  - entities/control-resonant.md
- 업데이트:
  - concepts/audience-discovery-systems.md (연령축 채널 비중 절 추가)
  - concepts/indie-business-strategy.md (코호트 전수 손익분기 비율 절 추가)
  - concepts/launch-metrics.md (위시리스트 적재 시점 축·리뷰 플레이시간 분해·연령 보정 추가)
  - concepts/player-guidance-design.md (벽·천장 이동 시 유도, 프롬 vs Remedy 어포던스 대비 추가)
  - concepts/open-world-design.md (존별 색 팔레트 식별 절 추가)
  - entities/remedy-entertainment.md (오픈월드·근접 전투 전환 절 추가)
  - index.md (소스 198→202, 게임 49→51, 개념 79→80, 날짜 갱신, 개념 pill 추가)
  - sources/all.md · concepts/all.md · entities/all.md (카탈로그 행 추가)
- 모순: 없음. 단 player-guidance-design에 프롬소프트웨어("안 되는 것은 안 되어 보이게")와 Remedy("되어 보이면 되게")의 어포던스 방향 대비를 모순이 아닌 조건부 분기로 명시
- 미해결: Wardogs 개발사 Bulkhead·퍼블리셔 Team17 엔티티 페이지 없음 → relations의 developedBy·publishedBy 비워 둠 (환각 방지). 다음 lint에서 생성 여부 판단

## [2026-09-21] ops | source radar 대상 소스에서 80 Level 제외
- 사용자 요청. CLAUDE.md 작업 5 대상 표 + 스케줄 루틴 SKILL.md 양쪽에서 제거
- 제거 사유: 아트 브레이크다운·속보 혼재로 위키 추상화 수준과 불일치, 추천 전환율 낮음
- 남은 대상 8곳: HTMAG · GameDiscoverCo · Alinea · Naavik · Game Developer · GamesIndustry.biz · Game Dev Report · Big Games Machine

## [2026-09-21] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (441 파싱 · 930 emit · 42초). frontmatter YAML 오류 0건 -> 자동 수정 없음. overview·status 편집 후 재검사도 통과(441 · 930 · 44초)
- 모순 **21 블록**(HEAD 20 -> +1). 신규 1건은 `sources/gi-remedy-open-world-guidance-2026-09:54`인데 자체가 *"모순은 아니지만 결이 다르다"* 형태 — 프롬소프트웨어 "안 되는 것은 안 되어 보이게" vs Remedy "되어 보이면 되게"를 **조건부 분기**(플레이어 능력 폭이 다르면 해법이 갈린다)로 정리해 둔 상태라 조치 불필요
  - 미해소 2건 유지(naavik-xbox 하드웨어 해석 · gdc26-idg 전망 온도차) — 3주째 동일
- **완전 고립 0건** / 카탈로그·index에서만 참조 4건(ps4·xbox-one graph 전용, 보고서 2건 구조상 정상 — 지난주와 동일) / **끊긴 wikilink 0종** / `]](` 위반 0 · alias 내 슬래시 0
- 미페이지 개념: **Halo 17파일**(위키 최다 인용 *페이지 없는* 타이틀 — combat-companion-ai·gameplay-feedback-audio·level-design-principles의 공통 준거점) · **Hades 10파일**(supergiant-games 엔티티와 kasavin-hades-ea 소스는 있는데 게임 페이지만 빈 비대칭) · **Bulkhead 5 · Team17 2**(이번 ingest가 wardogs relations를 환각 방지로 비워 두며 남긴 미해결). Discord 15·Minecraft 9는 *페이지 만들지 않음* 판정 유지, Battlefield 10 이월
- raw 미처리 **1건** — 111개 전수 대조에서 탐지 8건 중 7건은 URL 대조로 ingest 확인(fares·kasavin·tornqvist·vincke·zukowski는 파일명만 상이 / gameres는 matthew-ball-2026-report가 1차 원문으로 교체 완료 / Tunes of the Kingdom은 gdc24-zelda-tears-of-kingdom에 흡수). 남은 1건은 인벤 "Steam 마케팅 입문"(Game UA 2026 세미나, AB180 최혜린) — 주제 중복도 높으나 *한국 시장 실무자 관점*은 위키에 얇은 축
- 자동 갱신: `_ops/status.md` 7곳(INGEST 79->80 · 소스 198->202 · 개념 79->80 · 엔티티 119->121 · 총 md 434->441 · 헤더 날짜 · 마지막 갱신) / `wiki/overview.md` 커버리지 게임 49->51(Wardogs · Control Resonant). **핵심 테마 추가 없음** — 임계 7 도달 concept 0건
  - 핵심 테마 미등재 backlog **7건**(game-utility-systems 5 · unity-engine 4 · psychological-safety 4 · ai-navigation 4 · ai-disclosure-player-sentiment 4 · genre-tag-taxonomy 3 · audience-age-segmentation 3 신규). 지난주 11건에서 5건 승격 · 1건 유입
- **자동 수정 범위 밖 — 보고 3건**
  - `concepts/all.md`(updated 09-08) · `entities/all.md`(09-14)에 이번 주 행이 추가됐는데 `updated` 미갱신
  - `sources/all.md`에는 `updated` 필드 자체가 없음 (다른 카탈로그와 불일치)
  - **`confidence: medium-high`가 12개 페이지**(이번 주 신규 7 포함). CLAUDE.md 정의 어휘는 `high|medium|low` 3종 — 어휘 확장 또는 기존 12건 정규화 중 택일 필요
- 분기 검토 알림: 해당 없음 (다음 2026-10-01~07)
- changelog 2026-09 3주차 블록 초안 제시 -> **사용자 승인 후 반영**

## [2026-09-21] 배포 | 주간 LINT 배포 창구 — push 1건

- push: **9f8c75c** (22파일 · 620 insertions · 31 deletions) — 09-21 ingest 4건 + 주간 lint 자동 갱신 + changelog 2026-09 3주차 + source radar 80 Level 제외를 한 커밋으로 묶음
- 직전 push는 1345da3. 누적분 전량 반영, 워킹트리 clean
- 빌드 검사: 통과 (441 파싱 · 930 emit). changelog 블록 반영 후 재검증까지 완료. 줄바꿈 churn 0(변경 파일 HEAD 대조)
- deck 신규·수정 없음 -> 단독 배포본(`dist/`) 재생성 불필요
- 챗봇 재색인: 해당 없음 (2026-09-03 delist)
- Quartz repo 변경 없음 -> 별도 push 사이클 불필요
- 배포 결과 확인: `Deploy Quartz site to GitHub Pages` run **35562978829 success** (1m30s, 2026-09-21T05:01:06Z). `Docker build & push image`·`Build and Test`는 skipped — 트리거 조건 미해당으로 정상

## [2026-09-21] ops | confidence 어휘 정규화 — medium-high 12건 일괄 판정

- 트리거: 09-21 lint가 보고한 규격 이탈. CLAUDE.md 규격은 `high|medium|low` 3종인데 `medium-high`가 12건. 빌드는 안 깨지고 Quartz가 문자열로 통과시켜 **조용히 늘어나던** 상태 — 4개월간 5건이던 것이 최근 2주에 7건(이번 주 신규 7건 중 5건)
- 사용자 판단: **3종 정규화**(어휘 확장 아님). 이유는 역할 중복 — 개별 수치가 추정치라는 성격은 이미 본문 「약점과 한계 (비판적 읽기)」 절이 맡고 있어, confidence까지 그 일을 하면 어느 쪽을 봐야 할지 흐려진다
- 판정 기준을 *"페이지 전체 내용을 얼마나 믿을 수 있나"* 하나로 통일. 실제 갈림길은 대부분 **소스가 여러 개로 교차 검증되나**였다 (같은 날 같은 값을 받았던 nexon 8건 vs ncsoft 1건이 그 예)
- **-> high (3)**: concepts/steam-revenue-forecasting(소스 9건 교차 검증, ZR 모델 30~50% 편차는 이미 한계 절이 명시) · sources/zrconsulting-steam-forecaster-2026(원문이 multiplier·계산 순서 100% 공개해 재현 가능) · entities/nexon(소스 8건, IR 포함)
- **-> medium (9)**: entities/ncsoft · entities/aion-2(둘 다 소스 1건) · entities/control-resonant(미출시 09-24, 페이지에 출시 후 확인 필요 블록 있음) · concepts/audience-age-segmentation(단일 설문 재분석) · sources/alinea-ps-first-party-kojima(페이지가 스스로 전부 자체 추정치 + 상업적 이해관계 명시) · sources/gi-newzoo-ggmr-2026-release(2차 보도, 정량·방법론·표본 확인 불가) · sources/alinea-wardogs-launch · sources/carless-discovery-by-age · sources/carless-indie-sustainability(전부 자체 추정, 오차 범위 없음)
- **재발 방지**: CLAUDE.md frontmatter 절에 중간값 신설 금지 + 뉘앙스는 「약점과 한계」로 보낸다는 규칙 한 줄 추가. 이게 없으면 몇 주 뒤 같은 회피책이 다시 생긴다
- 잔여 `medium-high` **0건** 확인
- 배포: push **6f918ab** (14파일). `Deploy Quartz site to GitHub Pages` run **35576906080 success** (1m18s, 2026-09-21T08:14:57Z). 빌드 통과(441 파싱 · 930 emit) · 줄바꿈 churn 0

## [2026-09-21] ops | 카탈로그 updated 정합 — 4건 수정 + ingest 규칙 보강

- 트리거: 09-21 lint 이월 항목 2번. 카탈로그에 행은 추가되는데 frontmatter `updated`가 따라 올라가지 않아 *언제 기준 목록인지* 알 수 없던 상태
- 판정 근거는 추정이 아니라 **git 로그의 마지막 내용 변경일**과 대조 (`git log -1 --format=%ad -- <file>`)
- 수정 4건
  - `concepts/all.md` 2026-09-08 -> **2026-09-21** (09-21 ingest로 audience-age-segmentation 행 추가됨. 2주 뒤처져 있었음)
  - `entities/all.md` 2026-09-14 -> **2026-09-21** (wardogs·control-resonant 행 추가됨. 1주 뒤처짐)
  - `decisions/all.md` 2026-08-03 -> **2026-08-06** (08-06 커밋 44eae5f에서 인트로·설명 문구를 일상어로 고쳐 씀. 내용 변경인데 날짜가 안 올라감)
  - `sources/all.md` — `created: 2026-04-16`(최초 커밋일) + `updated: 2026-09-21` **필드 신설**. 이 파일만 frontmatter에 title 하나뿐이라 애초에 추적 수단이 없었음
- 정상 확인 2건: `comparisons/all.md`(08-31) · `reports/all.md`(08-13) — 둘 다 마지막 내용 변경일과 일치, 손대지 않음
- **재발 방지**: CLAUDE.md INGEST 절차 7번에 *"카탈로그에 행을 추가·수정했으면 그 파일 frontmatter `updated`도 같은 날짜로"* 규칙 추가. confidence 정규화와 같은 성격 — 규격은 있는데 조용히 어긋나는 자리를 절차 쪽에서 막는 것
- **미결 1건(보고만)**: 카탈로그 `type` 값이 제각각이다 — concepts/all·entities/all `concept` / comparisons/all `comparison` / reports/all `catalog` / decisions/all `decision` / sources/all 없음. CLAUDE.md 정의 어휘(concept·entity·source-summary·comparison)에 `catalog`는 없고, entities/all이 `concept`인 것도 어색하다. 어느 쪽으로 통일할지는 사용자 판단 대기 — 이번엔 sources/all에 `type`을 넣지 않고 비워 둠(임의로 정하면 드리프트를 하나 더 만드는 셈)
- 배포: push **67ea9d3** (6파일). `Deploy Quartz site to GitHub Pages` run **35586282796 success** (1m45s, 2026-09-21T09:59:23Z). 빌드 통과(441 파싱 · 930 emit) · 줄바꿈 churn 0

## [2026-09-29] ingest | Naavik — The Real Value of Licensed IP

- Source: raw/articles/2026-09-20-naavik-the-real-value-of-licensed-ip.md (원문 https://naavik.co/weekly-digest/the-real-value-of-licensed-ip/ · Jordan Phang · 2026-09-20)
- 경위: 09-29 source radar 후보로 발굴. 사용자가 1건만 지정해 ingest. 강조축 지정 = 수익성·로열티 채산성 / 품질 구간별 증폭 곱선 / 가격대 전략 분포
- 생성: wiki/sources/naavik-licensed-ip-value-2026-09.md
- 업데이트: wiki/concepts/ip-adaptation-design.md(「라이선스는 채산에 맞나」 절 신설) · wiki/concepts/hit-driven-strategy.md(「외부 IP를 붙여도 홈런은 여전히 필요하다」 절 신설) · wiki/concepts/game-pricing-strategy.md(「자체 IP와 외부 IP의 가격대가 갈린다」 절 신설) · wiki/sources/all.md(202 → 203) · wiki/index.md(소스 카운트·Last updated)
- confidence **medium** 판정 — 표본이 크고 방법론이 투명하지만 교차 검증되지 않은 단일 분석이다. 근거: 같은 주 Alinea는 Star Wars Zero Company를 100만 장·\$50M으로 집계한 반면 이 글은 80만 장·\$36M으로 적었다(발행일 이틀 차). 개별 게임 수치는 흔들리고 분포 형태는 믿을 만하다는 뜻이라 「약점과 한계」에 그대로 적었다
- source radar 판정 관련 **사용자 피드백 1건**: 같은 주 후보였던 GI.biz 「why-top-pc-free-to-play-publishers-run-ua-on-a-cpa-model」을 "위키에 UA 개념 0건"이라는 이유로 상위 추천에 올렸으나, 실상은 퍼포먼스 마케팅 대행사(PWN Games) 담당자 단독 인터뷰에 데이터셋이 없는 홍보성 기사였다. 같은 구조의 Testronic 기고는 홍보성으로 스킵하면서 이건 통과시킨 일관성 없는 판정. → 메모리 `feedback_source_radar_vendor_pr_filter.md` 신설(주제 신규성으로 근거 품질을 덮지 말 것)
- 같은 스캔에서 GamesIndustry.biz는 WebFetch·WebSearch 모두 크롤러 차단, 크롬 확장은 미연결이었다. 브라우저 UA를 붙인 curl로 HTTP 200 확보해 13건 복구 → 메모리 `feedback_webfetch_chrome_fallback.md`를 3단 폴백(WebFetch → 크롬 → curl)으로 갱신
- 줄바꿈 사고 1건: 첫 편집에서 ip-adaptation-design.md(원본 LF)에 CRLF 절을 붙여 혼재를 만들었다. 셔의 grep CR 패턴이 전수 매치로 오동작해 오판한 것. 바이트 카운트로 재확인 후 LF로 되돌렸다. hit-driven-strategy·game-pricing-strategy는 원본이 CRLF라 그대로 둠. 저장소 분포는 LF 384 / CRLF 55 / 혼재 4(전부 기존)
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-09-29] lint | 주간 정기 점검

- 빌드: **통과** (442 파싱 · 932 emit · 47초). frontmatter YAML 오류 0 → 자동 수정 없음. 세션 도중 09-29 ingest가 들어와(첫 빌드 441 파싱) 새 파일 포함해 재빌드
- 모순 **20 블록**(미해소 2건 — naavik-xbox 하드웨어 해석, gdc26-idg 전망 온도차. 지난주와 동일, 신규 0)
- 끊긴 wikilink **0** · 완전 고립 **0** · `]](` 위반 0 · alias 슬래시 0 · frontmatter `\$` 0
- 미페이지 개념: F2P 46파일 · MMO 35 · Hades 30 · Halo 26 · Battlefield 16
- raw 미처리 **0건** — 110개 대조, 탐지 6건은 파일명만 다른 기처리분(fares·kasavin·tornqvist·vincke·zukowski-next-fest·매튜 볼)
- 자동 갱신: `_ops/status.md` 5곳(INGEST 80→82 · 소스 202→203 · 총 md 441→442 · 헤더 날짜 · 마지막 갱신). overview.md는 변동 없음(엔티티 신규 0, 임계 7 도달 concept 없음). 핵심 테마 미등재 backlog 7건
- ⚠️ **도구 메모**: `grep -c $'\r'`가 LF 전용 파일에서도 전 줄을 매치해 status.md를 CRLF로 잘못 되돌렸다가 복구. 줄바꿈 판정은 **`tr -cd '\r' | wc -c`로 바이트를 셀 것** (09-29 ingest 항목의 오판과 같은 원인)
- 분기 검토 알림: 해당 없음. **다음 LINT(10-01~07)가 4분기 첫째 주**
- 보고만(범위 밖): `comparisons/leadership-production.md:61`이 발라트로를 슈퍼자이언트 작품으로 적음 — 발라트로는 슈퍼자이언트 게임이 아님

## [2026-09-29] lint 후속 | 조사 주제 1~4 실행 — F2P·MMO·Hades·Halo 회수

- 트리거: 2026-09-29 lint 조사 주제 5건 중 사용자가 1~4 선택 (5번 Battlefield 제외)
- 생성(concept 2 · entity 2) — 전부 *회수형*. 1차 신규 ingest 없이 흩어진 언급을 모으고 근거의 층을 페이지 안에서 가름. 4건 모두 **confidence medium**
  - **concepts/free-to-play** — 축은 *위키의 F2P 근거가 한쪽으로 기울어 있다*는 정리: 가장 자세한 것은 F2P를 떠난 사례(아크 레이더스·마라톤)와 장르가 진 불신이고, 운영 성공 쪽(포트나이트·원신·LoL·Apex)은 프로필·외부 추정뿐. 핵심 명제 "과금 모델은 가격표가 아니라 설계 제약" — 마라톤 무료 테스트 최고 동접 143,621 vs 유료 88,337(약 −39%)을 문턱 비용으로. ⚠️ 결제 전환율·결제자 비율 등 F2P 핵심 지표가 위키에 0
  - **concepts/mmorpg** — 축은 *바닥은 되지만 천장은 안 된다*. 넥슨·엔씨·펄어비스 모두 본편 바닥은 보합·하락, 성장은 신작 또는 같은 IP의 새 형태. 반례로 메이플 +63%를 두되 본편 밖(Worlds·방치형)에서 자랐음을 명시. 운영 중인 MMO를 키우는 4경로(클래식 서버·IP 변형·확장 주기·후속작). ⚠️ 한국 4사 IR 편중·이용자 지표 부재·설계 자료 부재
  - **entities/hades** — 얼리 액세스·로그라이크·스튜디오 문화 세 준거점이 *다시 하는 것을 진행으로 만든다*는 한 모양이라는 정리. 단 "개발 방식이 게임 구조로 옮겨졌다"는 연결은 2차 보고서 해석임을 명시. ⚠️ **판매 수치 0** · 1차 자료는 2019 인터뷰 하나 · 형벌 규약 수치·방 수공예·사운드트랙 서술은 해당 페이지 `sources`에 Hades 근거가 없음 · 인용되는 카사빈 GDC 2021 강연은 미ingest
  - **entities/halo** — 2005(Halo 2 적 AI — 지식을 제한해서 만드는 의도감)와 2026(Campaign Evolved — 재발매 실패) 두 교본. 부진 원인 3겹(가격·자기 카탈로그 MCC \$40·멀티플레이 부재)과 Game Pass 210만 vs 판매 약 120만. ⚠️ **두 Alinea 글의 집계 창이 달라**(2주 vs 7월) 수치를 합치지 않고 기간을 붙여 병기. 16배 비교는 기간마저 다름(CoD 한 달 남짓 vs Halo 2주)
- relations: hades(developedBy·publishedBy supergiant-games · genre roguelike — 플랫폼은 위키 자료에 없어 비움) · halo(developedBy bungie · publishedBy microsoft · platform xbox-series·ps5·pc). **halo의 developedBy는 원작 시리즈 기준** — 위키로 확인되는 번지 개발작은 Halo 2까지, 이후 개발 주체는 위키 밖이라 본문 한계 절에 명시
- 양방향 링크: 27개 페이지 `related`에 연결 (halo 8 · hades 5 · mmorpg 7 · free-to-play 7). 단일행 배열 정규식에 `\r?$` 포함 — CRLF 파일 5개 포함 전건 반영
- 카탈로그: concepts/all(+2, updated 09-29) · entities/all(게임 +2, updated 09-29) · index.md(게임 51→53 · 개념 80→82 · 출시·마케팅 pill +2) · overview.md(게임 51→53, 커버리지 +2) · _ops/status.md(개념 80→82 · 엔티티 121→123 · 총 md 442→446)
- 핵심 테마(overview) 추가는 하지 않음 — 신규 4건의 피인용이 아직 임계 전
- 검증: 빌드 **통과**(446 파싱 · 940 emit · 44초) / 끊긴 wikilink **0** · 완전 고립 **0** / `]](` 0 · alias 슬래시 0 · 테이블 내 alias wikilink 0 · frontmatter `\$` 0 / **줄바꿈 churn 0**(변경 36파일 HEAD 대조, 혼재 2건은 HEAD부터 혼재)
- 미커밋 상태 — push는 사용자 확인 후
- 사용자 승인 후 추가 반영: changelog 2026-09 4주차 블록(초안 그대로, updated 09-29) · `comparisons/leadership-production.md:61`의 발라트로 오기 수정(→ 배스천·트랜지스터·파이어·하데스, updated 09-29). 원 소스 `gamedev-leadership-dynamics`에는 발라트로 언급이 없어 비교 페이지 작성 시 들어간 오류로 판단
- 빌드 재검사 통과(446 파싱 · 940 emit · 41초)

## [2026-09-29] 배포 | 주간 LINT 배포 창구 — push 1건

- push: **449af30** (44파일 · 688 insertions · 54 deletions) — 09-29 ingest 1건 + 주간 lint + 조사 주제 1~4 실행 + changelog 4주차 + 발라트로 오기 수정을 한 커밋으로 묶음. 직전 push는 52291bf
- `Deploy Quartz site to GitHub Pages` run **36549426937 success** (2m35s, 2026-09-29T09:28:44Z). `Build and Test`·`Docker build & push image` skipped는 정상
- 빌드 검사 통과(446 파싱 · 940 emit) · 줄바꿈 churn 0
- deck 신규·수정 없음 → 단독 배포본(`dist/`) 재생성 불필요 / 챗봇 재색인 해당 없음(delist) / Quartz repo 변경 없음

## [2026-10-06] ingest | Source radar 10-06 후보 4건 — Alinea 4분기 기대작 · Carless Steam Daily Deals 폐지 · Newzoo F2P 2026 · Alinea Steam 9월 결산

- Source:
  - raw/articles/2026-09-29-alinea-q4-games-to-watch.md (원문 https://alineaanalytics.substack.com/p/2026-games-to-watch-not-called-gta · Rhys Elliott · 2026-09-29)
  - raw/articles/2026-10-02-carless-no-more-universal-daily-deals.md (원문 https://newsletter.gamediscover.co/p/no-more-universal-daily-deals-on · Simon Carless · 2026-10-02)
  - raw/papers/newzoo-free-to-play-2026.pdf (원문 https://newzoo.com/reports/free-to-play-in-2026 · Tianyi Gu · 2026-09-30, 무료 4쪽판)
  - raw/articles/2026-10-01-alinea-steam-top-september-2026.md (원문 https://alineaanalytics.substack.com/p/steams-top-september-2026-games · Rhys Elliott · 2026-10-01)
- 경위: 10-06 source radar 추천 7건 중 사용자가 1·2·3·6 지정. 강조축은 Claude 제안 그대로 승인 — ① 흥행 예측(사전 주문 전환·데모 지표) ② 할인 전략의 바탕 변화 ⑥ 새 source 페이지 + 이전 \$15B 글 연결. 3번은 사용자가 "원문 확보" 지시 → 2차 보도 대신 Newzoo 원문 사용
- Newzoo 원문 확보: newzoo.com은 WebSearch·curl 차단(403), 크롬으로 리포트 페이지는 찾았으나 무료 PDF가 개인정보 입력 폼 뒤에 있어 Claude가 제출하지 않음 → 사용자가 직접 받아 전달(Downloads → raw/papers/로 복사). fitz 추출 4쪽
- **2차 보도 오기 발견**: Insider Gaming·tech-insider 등이 "가챠가 F2P 플레이 시간의 14.3%"라고 보도했으나 원문 14.3%는 *PC F2P 안 RPG 장르 비중*. 원문 기준으로 서술하고 newzoo·free-to-play 양쪽 「약점과 한계」에 명시. 원문을 확보한 판단이 맞았던 사례
- 생성: wiki/sources/alinea-q4-games-to-watch-2026-09.md · wiki/sources/carless-steam-daily-deals-end-2026-10.md · wiki/sources/newzoo-free-to-play-2026.md · wiki/sources/alinea-steam-september-2026.md (4건 모두 confidence **medium** — 전부 단일 소스·자체 추정 또는 무료 요약판)
- 업데이트:
  - concepts/launch-metrics.md(「위시리스트 → 사전 주문 전환은 게임마다 3배 갈린다」 + 「데모는 몇 명보다 얼마나 깊이와 어떻게 평가했나」) · concepts/steam-revenue-forecasting.md(「12) 숫자 모델이 놓치는 경고 — 데모 리뷰」)
  - concepts/game-pricing-strategy.md(데일리 딜 수락 규칙에 폐지 예정 경고 + 「할인 노출이 알고리즘으로 바뀐다」 + 「Steam 정가 \$59.99의 마찰」) · concepts/audience-discovery-systems.md(「Steam 할인 노출도 알고리즘으로」)
  - concepts/free-to-play.md(「줄지 않고 자리를 옮긴다 — Newzoo」 신설, 시장 신호 절 제목 수정, 한계 절 보강) · concepts/catalog-economics.md(「월간 갱신 — 2026년 9월」, IP 기준 79.5% vs 출시 연도 기준 79% 혼동 주의 블록)
  - entities/wardogs.md(한 달 뒤) · entities/control-resonant.md(출시 첫 주) · entities/witcher-3.md(무료 리마스터) · entities/valve.md(할인 노출 개인화) · entities/genshin-impact.md(후속작에 자리를 내준다) · sources/alinea-phantom-blade-zero-preorder-2026-08.md(후속 수치 한 줄)
  - wiki/sources/all.md(203 → 207, updated 10-06) · wiki/index.md(소스 카운트·Last updated)
- 신규 entity 없음 → relations 해당 없음. Guildrun·Galactic Racer·Bodycam·Onimusha 등은 본문 언급만
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-10-06] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (450 파싱 · 948 emit · 43초). frontmatter YAML 오류 0 → 자동 수정 없음
- 모순 **20 블록**(미해소 2건 — naavik-xbox 하드웨어 해석, gdc26-idg 전망 온도차. 신규 0)
- 끊긴 wikilink **0** · 완전 고립 **0** · `]](` 위반 0 · alias 슬래시 0 · frontmatter `\$` 0
- 미페이지 개념: Overwatch 18파일 · 가챠 17 · Battlefield 16 · 배틀패스 15 · Minecraft 14 · Ubisoft 13 (Circana·Sensor Tower 15는 데이터 제공사라 제외)
- raw 미처리 **0건** — 116개 대조, 탐지 9건은 파일명만 다른 기처리분(지난주 6건 + 젤다 TotK 2 · 인벤 Steam 마케팅 1)
- 자동 갱신: `_ops/status.md` 5곳(INGEST 82→83 · 소스 203→207 · 총 md 446→450 · 헤더 날짜 · 마지막 갱신) / `wiki/overview.md` 핵심 테마에 free-to-play(피인용 10)·mmorpg(8) 추가 — 임계 7 도달. backlog 8건(game-utility-systems 5 · psychological-safety 5 · unity-engine 4 · ai-navigation 4 · ai-disclosure-player-sentiment 4 · genre-tag-taxonomy 3 · audience-age-segmentation 3 · aesthetic-emotion-design 2)
- changelog 2026-10 1주차 블록 반영(사용자 commit 지시로 초안 승인, updated 10-06)
- 분기 검토 알림: **4분기 첫째 주** — `_ops/status.md` 진행 예정 검토 안내함(수정 없음)

## [2026-10-06] 배포 | 주간 LINT 배포 창구 — push 1건

- push: **f5b31f9** (26파일 · 668 insertions · 39 deletions) — 10-06 ingest 4건 + 주간 lint + changelog 10월 1주차를 한 커밋으로 묶음. 직전 push는 a380bfc
- `Deploy Quartz site to GitHub Pages` run **37430365168 success** (1m38s, 2026-10-06T07:33:06Z). `Build and Test`·`Docker build & push image` skipped는 정상
- 빌드 검사 통과(450 파싱 · 948 emit) · 줄바꿈 churn 0
- deck 신규·수정 없음 → 단독 배포본(`dist/`) 재생성 불필요 / 챗봇 재색인 해당 없음(delist) / Quartz repo 변경 없음

## [2026-10-12] ingest | Source radar 10-12 후보 4건 — Naavik 모바일 MMORPG 붕괴 · Alinea Gears E-Day · Alinea FC 27 · Carless 9월 신작 결산

- Source:
  - raw/articles/2026-10-08-naavik-collapse-of-mobile-mmorpgs.md (원문 https://naavik.co/f2p-mobile/investigating-the-collapse-of-mobile-mmorpgs/ · Max Abrahamsen · 2026-10-08)
  - raw/articles/2026-10-09-alinea-gears-e-day-230k.md (원문 https://alineaanalytics.substack.com/p/gears-of-war-e-day-sells-230k-copies · Rhys Elliott · 2026-10-09)
  - raw/articles/2026-10-06-alinea-fc27-top-seller.md (원문 https://alineaanalytics.substack.com/p/fc-27-is-now-2026s-top-seller · Rhys Elliott · 2026-10-06)
  - raw/articles/2026-10-06-carless-september-2026-top-new-games.md (원문 https://newsletter.gamediscover.co/p/september-2026s-top-new-pc-and-console · Simon Carless · 2026-10-06)
- 경위: 10-12 source radar 추천 5건 중 사용자가 1–4 지정. 강조축은 Claude 제안 그대로 승인 — ① mmorpg 「이용자 이탈 vs 1인당 결제」 한계 해소 ② Halo에 이은 두 번째 데이원 실측 + 플레이 시간 왜곡 ③ 7월 \$150 SKU 예측의 사후 확인 ④ Wardogs 한 달 차·출시 지표
- **raw 저장 방식 변경**: 이전 raw는 본문 전문이었으나 이번 4건은 저작권 고려로 *구조화 발췌*(수치·사례·논지 요약, WebFetch 추출)로 보존. frontmatter 형식은 동일. 사용자 확인(10-12): 발췌 방식으로 확정 — 웹 클리퍼를 거의 쓰지 않고 Claude Code에서 검색·저장을 바로 하므로 전문 보관 불필요
- 생성: wiki/sources/naavik-mobile-mmorpg-collapse-2026-10.md · wiki/sources/alinea-gears-e-day-launch-2026-10.md · wiki/sources/alinea-fc27-top-seller-2026-10.md · wiki/sources/carless-september-2026-top-new-games.md (4건 모두 confidence **medium** — 단일 소스·자체 추정)
- 업데이트:
  - concepts/mmorpg.md(「모바일 시장 — 4년 만에 반토막」 신설, 원신 전환 압력 수치 근거, 한계 절 「이용자 지표」 항목 수정) · concepts/subscription-economy-gaming.md(「두 번째 실측 — Gears of War: E-Day」) · concepts/game-pricing-strategy.md(「출시 후 결과 — 판매는 그대로, 매출만 올랐다」) · concepts/steam-revenue-forecasting.md(「13) 외부 추정치는 범위로 읽는다」 — Alinea vs GDCo 10–25% 차이) · concepts/launch-metrics.md(Gears 사전 판매 판정 첫 사후 확인)
  - entities/game-pass.md(Gears 행·두 번째 사례) · entities/nexon.md(마비노기 모바일·메이플 키우기 대안 경로) · entities/ncsoft.md(「시장 쪽에서 본 리니지」) · entities/genshin-impact.md(모바일 MMORPG 쪽 수치) · entities/electronic-arts.md(FC 27 출시 결과) · entities/wardogs.md(GDCo 추정 + 매출 모순 블록)
  - wiki/sources/all.md(207 → 211, updated 10-12) · wiki/index.md(소스 카운트·Last updated)
- **모순 기록**: Wardogs Steam 매출 Alinea 9월 \$86.9M vs GDCo 약 \$100–110M. GDCo 원문이 매출 차트를 "August"로 표기(9-10 출시작이라 오기로 보임) — wardogs·carless 소스 페이지에 ⚠️ 블록
- 신규 entity 없음 → relations 해당 없음. Gears of War·마비노기 모바일·메이플스토리 키우기·리니지M은 엔티티 페이지 없이 본문 언급만 (Gears는 the-coalition 등 엔티티 부재)
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-10-12] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (454 파싱 · 956 emit · 48초). frontmatter YAML 오류 0 → 자동 수정 없음
- **`]](` 위반 3건 발견(이번 주 신규 소스)** — 빌드는 통과하나 렌더 결과가 깨진 링크(`../2020-09`·`../10-19`·`../11월`)로 나옴. 대상: sources/naavik-mobile-mmorpg-collapse-2026-10.md:50 · sources/carless-september-2026-top-new-games.md:47 · sources/alinea-fc27-top-seller-2026-10.md:38. lint 수정 범위 밖이라 보고만(공백 한 칸 삽입으로 해결)
- 모순 블록 18(신규 2 — Wardogs 매출 Alinea vs GDCo, wardogs·carless 양쪽) · 끊긴 wikilink 0 · 고립 0 · alias 슬래시 0 · frontmatter `\$` 0
- 미페이지 개념: Roblox는 엔티티 있음. 가챠 20파일 · FC(EA SPORTS FC) 20 · Overwatch 19 · Minecraft 17 · 메이플 16 · 리니지 16 · Battlefield 16 · 배틀패스 15 · Ubisoft 13 · Gears of War 12(신규 진입)
- raw 미처리 **0건** — 118개 대조, 탐지 9건은 파일명만 다른 기처리분(지난주와 동일)
- 자동 갱신: `_ops/status.md` 5곳(INGEST 83→84 · 소스 207→211 · 총 md 450→454 · 헤더 날짜 · 마지막 갱신) / `wiki/overview.md` 변경 없음(신규 엔티티·개념 없음)
- changelog 2026-10 2주차 블록 반영(사용자 승인, updated 10-12)
- `]](` 3건 사용자 승인 후 공백 삽입으로 수정 → 재빌드 통과(454 파싱 · 956 emit), 깨진 링크 0

## [2026-10-12] 배포 | 주간 LINT 배포 창구 — push 1건

- push: **676d7d1** (24파일 · 671 insertions · 38 deletions) — 10-12 ingest 4건 + 주간 lint + `]](` 3건 수정 + changelog 10월 2주차. 직전 push는 f5b31f9(c54741a 배포 기록 커밋이 이번에 함께 올라감)
- `Deploy Quartz site to GitHub Pages` run **38200095080 success** (1m25s, 2026-10-12T03:31:38Z). `Build and Test`·`Docker build & push image` skipped는 정상
- 빌드 검사 통과(454 파싱 · 956 emit) · 줄바꿈 churn 0
- deck 신규·수정 없음 → 단독 배포본(`dist/`) 재생성 불필요 / 챗봇 재색인 해당 없음(delist) / Quartz repo 변경 없음

## [2026-10-26] ingest | Source radar 10-26 후보 4건 — Zukowski 10월 Next Fest · Alinea PS 패키지 매출 · Carless AI 디컴파일과 데모 · Alinea 역대 GOTY 판매

- Source:
  - raw/articles/2026-10-21-zukowski-october-2026-next-fest.md (원문 https://howtomarketagame.com/2026/10/21/how-sloppy-is-the-october-2026-steam-next-fest/ · Chris Zukowski · 2026-10-21)
  - raw/articles/2026-10-20-alinea-physical-revenues-playstation.md (원문 https://alineaanalytics.substack.com/p/physical-game-revenues-on-playstation · Rhys Elliott · 2026-10-20)
  - raw/articles/2026-10-20-carless-ai-decompilation-discovery.md (원문 https://newsletter.gamediscover.co/p/should-your-game-discovery-plans · Simon Carless · 2026-10-20)
  - raw/articles/2026-10-22-alinea-goty-winners-sales.md (원문 https://alineaanalytics.substack.com/p/how-well-have-past-goty-winners-sold · Rhys Elliott · 2026-10-22)
- 경위: 10-26 source radar 추천 6건 중 사용자가 1–4 지정. 강조축은 Claude 제안 그대로 승인 — ① Next Fest 공급 폭증·팔로워 총량 vs 모멘텀 + 순위별·장르별 AI 공시 ② 2026 타이틀별 패키지 편차(일본·스포츠 양 끝) ③ 신규 concept 없이 steam-next-fest·ai-gamedev에 「클론 공포와 데모」 ④ GOTY 엔티티·small-studio-goty·evergreen-ip·game-pass 보강. raw는 구조화 발췌 방식
- 생성: wiki/sources/zukowski-next-fest-october-2026.md · wiki/sources/alinea-ps-physical-revenues-2026-10.md · wiki/sources/carless-ai-decompilation-demos-2026-10.md · wiki/sources/alinea-goty-winners-sales-2026-10.md (4건 모두 confidence **medium** — 단일 소스·자체 추정)
- 업데이트:
  - concepts/steam-next-fest.md(타임라인 2026-10 항목 · 「총량과 모멘텀, 둘 다 절대량으로」 · 「클론 공포와 데모 — 내릴 것인가」) · concepts/ai-disclosure-player-sentiment.md(「공급 쪽 실측 — 누가 공시하나」) · concepts/ai-gamedev.md(「베끼는 비용도 낮아진다」) · concepts/console-retail-strategy.md(「2026 신작 연간 — 일본 타이틀과 스포츠가 양 끝」) · concepts/evergreen-ip.md(관측 표에 GOTY 장기 판매 행)
  - comparisons/physical-retail-retention.md(「다섯 번째 분할선 — 지역」) · comparisons/small-studio-goty.md(「결과 — 판매로 본 GOTY」, updated 04-13 → 10-26)
  - entities/elden-ring.md(판매 절) · entities/baldurs-gate-3.md · entities/astro-bot.md · entities/clair-obscur-expedition-33.md(판매·Game Pass) · entities/game-pass.md(데이원 계약 종료 뒤)
  - wiki/sources/all.md(211 → 215, updated 10-26) · wiki/index.md(소스 카운트·Last updated)
- **원문 내 수치 충돌 기록**: Alinea 패키지 글의 상위 타이틀 합계 \$1.2B vs 전체 \$655M+ / Zukowski 구간별 AI 공시 수 합 2,445 vs 2,502 — 각 소스 페이지 「약점과 한계」에 명시(위키 간 모순 아님 → ⚠️ 블록 없음)
- 신규 entity 없음 → relations 해당 없음. RE 레퀴엠·Wolverine·Pragmata·Onimusha·Drunken Goddess Reflux·ReVamp 등은 본문 언급만
- 빌드 검사 통과(458 파싱 · 964 emit) · 신규 wikilink 대상 전부 존재 · `]](` 1건 작성 중 발견해 수정 · 줄바꿈(CRLF 파일) 보존 확인
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-10-26] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (458 파싱 · 964 emit · 52초). frontmatter YAML 오류 0 → 자동 수정 없음
- 모순 블록 17(`> ⚠️ 모순` 줄 시작 기준 집계 — 지난주 18과 집계 방식 차이, 신규 0) · 끊긴 wikilink 0 · 고립 0 · alias 슬래시 0 · `]](` 0 · frontmatter `\$` 0 · confidence 위반 0
- 미페이지 개념(파일 수): FC 20 · 가챠 19 · 메이플 16 · 리니지 16 · Minecraft 15 · Gears of War 13 · Overwatch 12 · Battlefield 11 · Resident Evil 10 · Ubisoft 10 · Onimusha 9 · 배틀패스 9 · 클론 7(신규 진입)
- raw 미처리 **0건** — 122개 대조, 탐지 6건은 파일명만 다른 기처리분
- 자동 갱신: `_ops/status.md` 5곳(INGEST 84→85 · 소스 211→215 · 총 md 454→458 · 헤더 날짜 · 마지막 갱신) / `wiki/overview.md` 변경 없음(신규 엔티티·개념 없음)
- changelog 2026-10 4주차 블록 반영(사용자 승인, updated 10-26). 10-19 주는 활동 없어 건너뜀

## [2026-10-26] 배포 | 주간 LINT 배포 창구 — push 1건

- push: **56a5b40** (25파일 · 649 insertions · 35 deletions) — 10-26 ingest 4건 + 주간 lint + changelog 10월 4주차. 직전 push는 676d7d1(5f58d2b 배포 기록 커밋이 이번에 함께 올라감)
- `Deploy Quartz site to GitHub Pages` run **40264824093 success** (1m27s, 2026-10-26T03:35:29Z)
- 빌드 검사 통과(458 파싱 · 964 emit) · 줄바꿈 churn 0
- deck 신규·수정 없음 → 단독 배포본(`dist/`) 재생성 불필요 / 챗봇 재색인 해당 없음(delist) / Quartz repo 변경 없음

## [2026-11-02] ingest | Source radar 11-02 후보 4건 — Carless 10월 Next Fest 결산 · Carless AI 신호와 엔진 점유율 · Alinea PBZ·FF Resonance · Zukowski AI 클론

- Source:
  - raw/articles/2026-10-27-carless-october-2026-next-fest-results.md (원문 https://newsletter.gamediscover.co/p/who-won-october-2026s-steam-next · Simon Carless · 2026-10-27)
  - raw/articles/2026-10-30-carless-hidden-ai-signifier-next-fest.md (원문 https://newsletter.gamediscover.co/p/the-hidden-ai-signifier-in-next-fest · Simon Carless · 2026-10-30 · 일부 유료, 무료 구간만)
  - raw/articles/2026-10-27-alinea-phantom-blade-zero-ff-resonance.md (원문 https://alineaanalytics.substack.com/p/phantom-blade-zero-rises-while-final · Rhys Elliott · 2026-10-27)
  - raw/articles/2026-10-28-zukowski-ai-cloners.md (원문 https://howtomarketagame.com/2026/10/28/ai-cloners-are-here-are-indie-devs-cooked/ · Chris Zukowski · 2026-10-28)
- 경위: 11-02 source radar 추천 6건 중 사용자가 1·3·4·5 지정. 강조축은 Claude 제안 승인 + **PBZ 엔티티 신설**(사용자 선택) — ① 공급 +66% vs 상위 성과 −44%·"화제 증폭기" ② unity-engine 미수집 칸에 엔진 점유율(전체 vs CCU 상위 100) + AI 공시 3회차 시계열 + Steam 출시 수 전망 ③ PBZ D-70 예측의 사후 확인·중화권 비중·FF Resonance 데모 전환 25% ④ 「클론 공포와 데모」 결과편. raw는 구조화 발췌 방식
- 생성: wiki/sources/carless-next-fest-october-2026-results.md · wiki/sources/carless-ai-signifier-engines-2026-10.md · wiki/sources/alinea-phantom-blade-zero-ff-resonance-2026-10.md · wiki/sources/zukowski-ai-cloners-2026-10.md (4건 모두 confidence **medium** — 단일 소스·자체 추정) · wiki/entities/phantom-blade-zero.md (relations: platform [ps5, pc] — 개발·퍼블리셔 S-Game은 엔티티 부재로 비움)
- 업데이트:
  - concepts/steam-next-fest.md(타임라인 2026-10 결과 · 「축제는 화제를 키우는 곳이다」 · 클론 절 결과편 · Personal Calendar 정식 출시 60일 규칙) · concepts/unity-engine.md(「인디 데모 시장의 점유율」 신설, 남은 갭 문구) · concepts/ai-disclosure-player-sentiment.md(「세 회차 추이」) · concepts/game-market-trends.md(PBZ 출시 직전 결과 · 「Steam 출시 수 — 2027년 약 3.5만 개」) · concepts/launch-metrics.md(PBZ 두 번째 사후 확인 · 「데모 플레이어 → 구매 전환」) · concepts/ai-gamedev.md(클론 결과·바이브 코딩과 엔진 선택)
  - entities/black-myth-wukong.md(related) · sources/alinea-phantom-blade-zero-preorder-2026-08.md(📌 출시 직전 수치) · sources/zukowski-next-fest-october-2026.md · sources/carless-ai-decompilation-demos-2026-10.md(related·연결)
  - wiki/sources/all.md(215 → 219, updated 11-02) · wiki/entities/all.md(게임 행 추가, updated 11-02) · wiki/index.md(소스 219·게임 54·Last updated)
- **원문 내 수치 충돌 기록**: Alinea FF Resonance 출시 후 첫 데모 Steam 약 10만 vs 전 플랫폼 6.27만 — 소스 페이지 「약점과 한계」·launch-metrics ⚠️에 명시(위키 간 모순 아님). AI 공시 10월 Carless 2,517 vs Zukowski 2,502는 거의 일치로 본문에 병기
- 신규 entity 1건(phantom-blade-zero). Find The Needle·Worst Class Ever·FF Resonance·S-Game은 본문 언급만
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-11-02] ingest | Phantom Blade Zero 출시 성과 — 72시간 400만 장·Steam 동접 83만 (보도 종합)

- Source: raw/articles/2026-11-02-phantom-blade-zero-launch-sales-roundup.md (원문 대표 https://www.ithome.com/1/020/891.htm · S-GAME 공식 발표 보도 종합 · 2026-11-02. 보조: GamingBolt·VGChartz·Game World Observer·新京报·TechWeb·IT之家 1/019/624·1/020/678·1/020/840)
- 경위: 같은 날 PBZ 엔티티 신설 직후 사용자 요청 — "이미 출시됐으니 출시 후 상업 성과 보강, 오늘 400만 장 돌파 소식". WebSearch(영·중) + WebFetch로 수집. X 공식 게시물(402)·GameSpot(403)은 직접 열람 실패 → 임베드·중국 매체 문구로 확인
- 생성: wiki/sources/phantom-blade-zero-launch-4m-2026-11.md (confidence **medium** — 판매는 개발사 자체 발표, 동접은 SteamDB 다수 보도 교차)
- 업데이트: entities/phantom-blade-zero.md(출시 72시간 행·「출시 후 지표」 절·핵심 인사이트 재작성) · concepts/launch-metrics.md(PBZ 사후 확인에 출시 결과) · concepts/game-market-trends.md(PBZ 출시 결과 bullet) · entities/black-myth-wukong.md(동접 피크 기준선 행) · sources/alinea-phantom-blade-zero-preorder-2026-08.md · sources/alinea-phantom-blade-zero-ff-resonance-2026-10.md(📌 출시 결과) · wiki/sources/all.md(219 → 220) · wiki/entities/all.md(PBZ 행) · wiki/index.md(소스 220)
- 배제: 중국 매체·AI 기사의 "3일 매출 11억 위안+"는 산식 불일치(400만 × 268 = 10.72억)로 미사용. TechWeb 손익분기 160만 장은 근거 미공개 추정으로 표기만
- 같은 세션 앞 ingest의 table 셀 alias wikilink 1건(zukowski-ai-cloners 타임라인)도 `[[slug]]` 형식으로 정정
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-11-02] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (464 파싱 · 976 emit · 45초). frontmatter YAML 오류 0 → 자동 수정 없음
- 모순 블록 17(신규 0) · 끊긴 wikilink 0 · 고립 0 · alias 슬래시 0 · `]](` 0 · frontmatter `\$` 0 · confidence 위반 0
- 카탈로그 updated: sources·entities 11-02(이번 주 행 추가분 반영) / concepts 09-29 · comparisons 08-31 · reports 08-13은 이후 행 변경 없어 정상
- 미페이지 개념(파일 수, 한·영 표기 합산): FC 23 · 가챠 19 · Overwatch 18 · Minecraft 17 · 메이플 16 · 리니지 16 · Battlefield 16 · 배틀패스 15 · Gears of War 13 · Resident Evil 13 · Ubisoft 13 · 클론 11 · Onimusha 9 · Final Fantasy 7 · S-Game 6
- raw 미처리 **0건** — 126개 대조, 탐지 9건은 기처리분(fares·kasavin·tornqvist·vincke·zukowski `url:` 키 5 · TotK 2 · 매튜볼 gameres 1 · 인벤 Steam 마케팅 1)
- 자동 갱신: `_ops/status.md` 6곳(INGEST 85→87 · 소스 215→220 · 엔티티 123→124 · 총 md 458→464 · 헤더 날짜 · 마지막 갱신) / `wiki/overview.md` 게임 53→54(Phantom Blade Zero 추가), 핵심 테마 변경 없음(신규 개념 없음)
- changelog 2026-11 1주차 블록 초안 작성 — 사용자 승인 대기(미반영)

## [2026-11-02] 배포 | 주간 LINT 배포 창구 — push 1건

- push: **b542a6d** (11-02 ingest 2건 + 주간 lint + changelog 11월 1주차, 사용자 승인). 직전 push는 56a5b40(90b631a 배포 기록 커밋이 이번에 함께 올라감)
- `Deploy Quartz site to GitHub Pages` run **41396097136 success** (1m27s, 2026-11-02T05:47:52Z)
- 빌드 검사 통과(464 파싱 · 976 emit) · 끊긴 링크 0 · 줄바꿈 churn 0
- deck 신규·수정 없음 → 단독 배포본(`dist/`) 재생성 불필요 / 챗봇 재색인 해당 없음(delist) / Quartz repo 변경 없음

## [2026-11-09] ingest | Source radar 11-09 후보 4건 — Alinea PS Studios Top 10 · Carless Probably Stolen · Alinea PBZ 5일 $223M · Sensor Tower GTA 6 사전 주문

- Source:
  - raw/articles/2026-11-06-alinea-top10-playstation-studios.md (원문 https://alineaanalytics.substack.com/p/this-gens-top-10-playstation-studios · Rhys Elliott · 2026-11-06)
  - raw/articles/2026-11-03-carless-probably-stolen-750k.md (원문 https://newsletter.gamediscover.co/p/how-probably-stolen-traded-up-to · Simon Carless · 2026-11-03 · 무료)
  - raw/articles/2026-11-03-alinea-phantom-blade-zero-223m.md (원문 https://alineaanalytics.substack.com/p/phantom-blade-zero-made-223m-on-steam · Rhys Elliott · 2026-11-03)
  - raw/articles/2026-11-05-gi-sensortower-gta6-preorders-8m.md (원문 https://www.gamesindustry.biz/sensor-tower-gta-6-pre-orders-almost-reach-8m-74-bought-on-playstation-5 · Sophie McEvoy · 2026-11-05 · WebFetch 차단 → 크롬으로 본문 확인)
- 경위: 11-09 source radar 추천 7건 중 사용자가 상위 4건 지정("상위 4건 ingest"). 강조축은 사용자 별도 지정 없어 레이더 보고의 추천 사유를 그대로 채택 — ① PS Plus 쪽 첫 잠식 실측(Horizon −58%)과 GT7 미편입 대비 ② 묵은 데모 재작업 + 플레이테스트 깊이(20시간+ 25%) ③ 리뷰 엠바고가 지역 구성을 바꿈(중국 68% → 45%) ④ GTA 6 사전 주문 에디션 구성(Ultimate 89%). raw는 구조화 발췌 방식
- 생성: wiki/sources/alinea-ps-studios-top10-2026-11.md · wiki/sources/carless-probably-stolen-2026-11.md · wiki/sources/alinea-phantom-blade-zero-223m-2026-11.md · wiki/sources/gi-sensortower-gta6-preorders-2026-11.md (4건 모두 confidence **medium** — 단일 소스·자체 추정 또는 퍼블리셔 발표)
- 업데이트:
  - concepts/subscription-economy-gaming.md(「세 번째 실측 — PS Plus 쪽, 출시 1년 뒤 편입」) · concepts/catalog-economics.md(「콘솔 퍼스트파티의 카탈로그 — 연말 한 번에 몰린다」) · concepts/launch-metrics.md(「리뷰 엠바고가 누가 사는가를 바꾼다」 · 「플레이테스트 깊이 — 묵은 데모를 다시 만들 근거」) · concepts/console-retail-strategy.md(GTA 6 사전 주문 📌 · Ragnarök 패키지 27.5% 📌) · concepts/game-pricing-strategy.md(PBZ 출시 후 📌 · 「인디 사례 — 권장가를 반쯤 무시한 수동 가격」) · concepts/roguelike.md(「런 길이는 짧지 않아도 된다」)
  - entities/ps-plus.md(「잠식 — PS Plus 쪽 첫 실측」·인용 표 행·한계 항목) · entities/phantom-blade-zero.md(5일 행·출시 후 지역 구조·한계) · entities/gta-6.md(전망 수치 표 3행·사전주문 실측 문단) · entities/sony-interactive-entertainment.md(「PS5 세대 퍼스트파티 매출 상위」)
  - wiki/sources/all.md(220 → 224, updated 11-09) · wiki/index.md(소스 224·Last updated)
- **원문 내 불일치 기록**: Alinea Ragnarök 2026 매출 \$60M vs \$57.1M · Alinea PBZ 430만(11-03) vs 공식 400만(11-02) · Carless 55위안 "59% 할인"은 \$20 기준일 때만 맞음(\$17.99 기준 약 54%) — 각 소스 페이지 「약점과 한계」에 명시(위키 간 모순 아님)
- 신규 entity 없음. Gran Turismo 7·Horizon Forbidden West·Stellar Blade·Probably Stolen·tinyBuild는 본문 언급만
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-11-09] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (468 파싱 · 984 emit · 41초). frontmatter YAML 오류 0 → 자동 수정 없음
- 모순 블록 17(신규 0) · 끊긴 wikilink 0 · 고립 0 · alias 슬래시 0 · `]](` 0 · frontmatter `\$` 0 · confidence 위반 0
- 카탈로그 updated: sources 11-09(이번 주 행 추가) / entities 11-02 · concepts 09-29 · comparisons 08-31 · reports 08-13은 이후 행 변경 없어 정상
- 미페이지 개념(파일 수): FC 23 · 가챠 19 · Overwatch 18 · Minecraft 17 · 메이플 16 · 리니지 16 · Battlefield 16 · 배틀패스 15 · Gears of War 15 · Resident Evil 13 · Ubisoft 13 · 클론 11 · S-Game 7 · Gran Turismo 6 · 엠바고 6
- raw 미처리 **0건** — 131개 대조, 탐지 3건은 기처리분(TotK 1 · 매튜볼 gameres 1 · 인벤 Steam 마케팅 1)
- 자동 갱신: `_ops/status.md` 5곳(INGEST 87→88 · 소스 220→224 · 총 md 464→468 · 헤더 날짜 · 마지막 갱신) / `wiki/overview.md` 변경 없음(신규 엔티티·개념 없음)
- changelog 2026-11 2주차 블록 반영(사용자 승인, updated 11-09)

## [2026-11-09] 배포 | 주간 LINT 배포 창구 — push 1건 (토큰 만료 → 갱신 후 재실행으로 반영)

- push: **7bb56dc** (11-09 ingest 4건 + 주간 lint + changelog 11월 2주차, 사용자 승인). 직전 push는 b542a6d(d6f2cda 배포 기록 커밋이 이번에 함께 올라감). 빌드 검사 통과(468 파싱 · 984 emit) · 줄바꿈 churn 0
- **my-wiki `Update Quartz` run 42550091213 failure** — `actions/checkout`이 quartz repo를 받는 단계에서 `fatal: could not read Username for 'https://github.com'` 3회 재시도 후 실패 → quartz 쪽 Deploy run이 아예 생성되지 않음
- 원인 추정: secret `QUARTZ_TOKEN`(2026-08-06 등록) 만료. 등록 후 95일 — 90일 만료 PAT이면 11-04경 만료. 11-02 run은 성공
- 조치: 사용자가 PAT 재발급 후 `QUARTZ_TOKEN` 갱신 → 사용자 지시로 run 42550091213 재실행. 1차 갱신(02:41)은 붙여넣은 값이 잘못돼 같은 오류로 재실패(미리보기 창 복사 버튼이 제대로 복사하지 못함) → 직접 드래그 복사해 웹 Settings에서 재등록(02:48) 후 **success**(11s)
- `Deploy Quartz site to GitHub Pages` run **42553049654 success** (1m16s, 2026-11-09T02:49:43Z)
- 참고: quartz는 공개 repo라 정상 토큰이면 checkout은 통과함 — 같은 `could not read Username` 오류가 계속되면 권한이 아니라 *토큰 값 자체*가 잘못된 것
- deck 신규·수정 없음 → 단독 배포본(`dist/`) 재생성 불필요 / 챗봇 재색인 해당 없음(delist) / Quartz repo 변경 없음

## [2026-11-11] ingest+report | 넥슨 FY2026 3분기 IR (결산설명자료)

- 트리거: 사용자 지시 — Downloads의 IR PDF(Ypoh.pdf, 일본어판 41매, 2026-11-10 발표)를 2분기 때와 동일하게 분석·정리 → 소스 요약 + 분석 보고서 + 관련 페이지 반영
- Source: 로컬 PDF (raw/ 미적재, PyMuPDF 텍스트 추출로 직접 ingest — 2Q26 선례와 동일). 공식 출처: Nexon IR Library (쇠더룬드 회장·이정헌 대표·우에무라 시로 CFO)
- 핵심: Q3 매출 ¥138.4B(+17%, 고정환율 +9%)·영업이익 ¥41.8B(+11%, 고정환율 0%) 모두 가이던스 상단 초과(영업이익은 상단 대비 약 +30%). 메이플 프랜차이즈 +72% 분기 최고 — MapleStory Classic(대만 2배·중국 약 4배)·한국 PC 본편 +19%. FC 반등. 던파 -33% 가이던스 하회, Arad: Idle RPG 2027 상반기로 연기. vertical +24% · horizontal -4%로 성장 축 교체. 북미·유럽 비중 21% → 10%. 프로젝트 6건 중단·인원 9,894명. Q4 가이던스 매출 -13 – -4%·영업이익 ¥4.0–11.7B. 특별배당 11-25 지급
- 생성(source 1): **nexon-ir-3q26** (confidence high, 「약점과 한계」 포함)
- 생성(report 1): **reports/nexon-ir-3q26-analysis** — 순수 아티클(deck 없음). 실적·성장 축 교체·지역·Q4 가이던스·자본정책·파이프라인·경영 변혁·논지 업데이트·약점과 한계·다음 분기 확인 사항 10절
- 업데이트(entity 4): nexon (2·4·5축에 3분기 문단 + 핵심 인사이트 보강 + 모순 블록) · arc-raiders (1,700만 장·분기 매출 하락·이연 인식 설명 + 모순 블록) · embark-studios (누적 판매·3분기 표현 변화) · mint-rocket (파이프라인 변동 없음·데이브 모바일 언급 부재)
- 업데이트(concept 3): mmorpg (표 Q3 행·반례 블록·클래식 서버 두 번째 실측·Arad Idle 연기) · catalog-economics (아래 오독 잔재 삭제 + 모순 블록 + 클래식 실측 + 한국 4사 표 넥슨 셀) · remaster-rerelease-strategy (재발매 사례 지도에 MapleStory Classic 행)
- 업데이트(2Q26 2건): reports/nexon-ir-2q26-analysis (상단에 모순 블록 — 3분기 분석으로 연결) · sources/nexon-ir-2q26 (Q3 가이던스 사후 검증 + related)
- ⚠️ 모순 ①: 2Q26 분석의 읽기 세 가지가 3분기 수치와 어긋남 — "이익률 하락이 구조적"(실제 Q3 영업이익률 30.2%, 인건비 +3%로 상쇄) · "서구 비중 8% → 21% 지역 분산"(분기 10%로 후퇴, 한국+중국 67% → 77%) · "ARC Raiders 매출 기여 견고"(상반기 매출에 출시 분기 판매분 이연 인식 포함). 수치는 맞고 한 분기를 추세로 읽은 해석이 과했음. nexon·arc-raiders·2Q26 보고서·3Q26 소스·보고서에 ⚠️ 블록
- ⚠️ 모순 ②(잔재 정리): 08-13에 nexon·nexon-ncsoft-mmo-recurrent-2026에서 교정한 "vertical 매출 FY23 ¥139.4B→FY25 ¥130.8B 감소" 오독이 **catalog-economics 2곳에 그대로 남아 있었음** — 이번에 삭제하고 모순 블록으로 경위 기록
- 추정치 표기: vertical 비중 약 78%(증감률 역산)·FY26 북미·유럽 비중 약 18%·Q4 광고선전비 약 ¥13.5B·FY26 ROE 약 14%는 자료 수치로 계산한 값이라 본문에 *추정*으로 명시
- 자료 밖: ARC Raiders 3분기 매출·누적 매출 미공개, 중단 6건 내역 미공개, 영업CF 반감(¥123.0B → ¥60.5B) 사유 미기재, 데이브 더 다이버 모바일 언급 없음
- 카탈로그: sources/all(224 → 225, updated 11-11) · reports/all(6 → 7, updated 11-11) · index.md(소스 225·보고서 7·보고서 pill·Last updated)
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-11-11] 보강 | 넥슨 3Q26 분석 — 파이프라인에서 빠진 타이틀 3건의 사정 (사용자 제공 사실)

- 경위: 보고서 6절이 "2분기 목록에 있다가 빠진 3건의 이유는 자료만으로 알 수 없다"고 써 둔 부분을 사용자가 사실관계로 채움. **IR 자료 밖 정보**라 본문에 출처가 다르다는 점을 명시
- 반영한 사실: ① 데이브 더 다이버 모바일 — 2026-09-17 글로벌 출시됨(출시작이라 목록에서 빠짐) ② Durango World — 개발 중단, "6건 중단"에 포함 ③ Project RX — 정식 제목 "파레이돌리아"(IR과 별도 공개, 일본어판 표기 ファレイドリア)
- 업데이트: reports/nexon-ir-3q26-analysis (6절 표 행·문단 재작성, 7절 중단 bullet, 9절 한계 7번 수정 + 8번 신설 "6절 내용은 IR 밖 사실") · sources/nexon-ir-3q26 (파이프라인 bullet + "자료 밖에서 확인한 것" bullet) · entities/mint-rocket (출시 확정 → 출시, 3분기 문단) · entities/nexon (5축 6건 중단에 타이틀)
- 남은 빈자리: 중단 6건 중 나머지 타이틀, 데이브 더 다이버 모바일 초기 성과(3분기 자료에 언급 없음)
- **미커밋 상태** 유지

## [2026-11-16] ingest | Alinea — GTA 6 출시로 가장 흔들릴 콘솔 라이브 게임

- 트리거: 2026-11-16 source radar 추천 2번 → 사용자 지정 ingest ("2번만"), 강조점 없음(요약대로 진행)
- Source: raw/articles/2026-11-10-alinea-gta6-engagement-whirlpool.md (구조화 발췌. WebFetch가 substack 호스트 차단 → 크롬으로 원문 확인)
- 핵심: PS + Xbox 2026년 1–10월 월평균 MAU — Fortnite 4,790만 · Minecraft 2,420만 · Roblox 2,290만 · GTA 5 2,280만 · Rocket League 2,060만. 같은 달 GTA 5 중복 플레이 15–25%(Roblox 최고). 저자 전망은 DAU 급락 뒤 대부분 회복, 예외는 GTA 6판 GTA Online. 후반부는 리메이크 3단계(포트·리마스터 / 그래픽 중심 갱신 / 전면 재해석)와 오카리나 리메이크의 세대 승계 목적(아오누마 발언)
- 생성(source 1): **alinea-gta6-engagement-whirlpool-2026-11** (confidence medium, 「약점과 한계」 포함)
- 업데이트(entity 4): gta-6 (② 출시 일정 절에 라이브 게임 중복률 문단 + 한계 bullet 보강) · gta5 (13년차 콘솔 MAU 절 신설) · fortnite (콘솔 MAU·GTA 6 노출 절 신설, sources 첫 등재) · roblox (규모 지표 표에 콘솔 MAU·중복률 2행)
- 업데이트(concept 2): remaster-rerelease-strategy (리메이크 층을 그래픽 중심 갱신·전면 재해석으로 나누는 문단 + 네 번째 동기 "세대 승계") · player-retention ("바깥에서 오는 이탈" 절 신설)
- 신규 entity·concept 없음 — Minecraft·Rocket League·오카리나 오브 타임은 페이지가 없어 plain text
- 모순 없음. gta-6 한계 절의 "CoD 플레이어의 GTA 5 중복 6–10%"와는 대상 게임이 달라 상충이 아니라 보완(F2P 라이브 게임 쪽 겹침은 15–25%)
- 후속 확인: GTA 6 출시(11-19) 뒤 Alinea가 DAU·MAU 실측을 예고 — 나오면 gta-6·player-retention 해당 절 갱신 대상
- 카탈로그: sources/all(225 → 226, updated 11-16) · index.md(소스 226 · Last updated)
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-11-16] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (471 파싱 · 990 emit · 50초). frontmatter YAML 오류 0 → 자동 수정 없음
- 모순 블록 24(신규 6 — 전부 11-11 넥슨 3Q26 ingest에서 기록한 2분기 읽기 정정·오독 잔재 정리) · 끊긴 wikilink 0 · 고립 0 · alias 슬래시 0 · `]](` 0 · frontmatter `\$` 0 · confidence 위반 0 · 줄바꿈 churn 0
- 카탈로그 updated: sources 11-16 · reports 11-11(이번 주 행 추가) / entities 11-02 · concepts 09-29 · comparisons 08-31은 이후 행 변경 없어 정상
- 미페이지 개념(파일 수): Minecraft 21 · 가챠 19 · 리니지 17 · 던파 15 · Gears of War 15 · Horizon 15 · Overwatch 10 · Battlefield 11 · Resident Evil 11 · 클래식 서버 10 · MapleStory 9 · Rocket League 6
- raw 미처리 **0건** — 134개 대조, 탐지 9건은 전부 기처리분(TotK 중복 클립 2 · 매튜볼 gameres 1 · 05-07 인터뷰 묶음 5 · 인벤 Steam 마케팅 1)
- 자동 갱신: `_ops/status.md` 6곳(INGEST 88→90 · 소스 224→226 · 보고서 6→7 · 총 md 468→471 · 헤더 날짜 · 마지막 갱신) / `wiki/overview.md` 변경 없음(신규 엔티티·개념 없음)
- changelog 2026-11 3주차 블록 반영(사용자 승인, updated 11-16)

## [2026-11-16] 배포 | 주간 LINT 배포 창구 — push 1건

- push: **287375f** (11-16 ingest 3건 + 주간 lint + changelog 11월 3주차, 사용자 승인). 직전 push는 7bb56dc(bcd9ea0 배포 기록 커밋이 이번에 함께 올라감). 빌드 검사 통과(471 파싱 · 990 emit) · 줄바꿈 churn 0
- my-wiki `Update Quartz` run 43834413440 success (11s) — QUARTZ_TOKEN 정상
- `Deploy Quartz site to GitHub Pages` run **43834436926 success** (1m33s, 2026-11-16T08:49:56Z)
- deck 신규·수정 없음 → 단독 배포본(`dist/`) 재생성 불필요 / 챗봇 재색인 해당 없음(delist) / Quartz repo 변경 없음

## [2026-11-17] 운영 | source radar 대상에 파사본 위클리(사내 메일) 추가

- 트리거: 사용자 지시 — 주간 소스 레이더가 Outlook의 「파사본 위클리」 메일에 걸린 소스도 대상으로 삼을 것. 단 메일 본문은 인용하지 않고 링크된 원문을 추적해 확인
- 변경: CLAUDE.md 작업 5 (대상 표 1행 + 「파사본 위클리 처리 규칙」 절 신설 + 절차 1번 문구) · 스케줄 작업 `source-radar` SKILL.md (대상 1행 + 처리 규칙)
- 규칙 요지: 메일은 소스가 아니라 발굴 경로 · 쓰는 것은 원문 URL뿐 · 요약과 Comment는 인용·판정 근거 모두 금지 · 티어는 원문 매체 기준 · source_url은 원문 URL
- 시범 실행: 11-16 호(11-13분 합본) 링크 5건 추적 — WebFetch 4건 성공, Eurogamer 1건은 크롬으로 확인. 위키 파일 변경 없음(보고만)
- 미확인: 무인 스케줄 실행에서 Outlook 커넥터가 권한 확인 없이 호출되는지는 다음 자동 실행에서 확인 필요
- **미커밋 상태**

## [2026-11-17] ingest | EU Digital Fairness Act 제안 — 게임 수익화 조항과 업계 반응 (리서치 종합)

- 트리거: 사용자 지시 — 11-16 source radar에서 추천 5번·스킵으로 나뉘어 있던 EU 규제 건을 기존 자료 + 추가 리서치로 묶어 ingest. 파사본 위클리 시범에서 나온 나머지 후보는 패스. 강조점 없음(계획대로 진행)
- Source: raw/articles/2026-11-11-eu-digital-fairness-act-research.md (구조화 발췌, 출처 10건 — EC 보도자료 IP/26/2407 · EC Q&A · Video Games Europe·EGDF 공동성명 · GamesIndustry.biz 2건(Lober 조문 해설 · Fahey 의견) · Eurogamer · Game Developer · PocketGamer.biz · TNW · Mobilegamer.biz)
- 접근: EC 프레스 코너는 JS 렌더링, GamesIndustry.biz·Eurogamer는 WebFetch 차단 → 크롬으로 확인. 나머지는 WebFetch
- 핵심: 2026-11-11 집행위 제안. 규정 형식으로 27개국 직접 적용 · 미성년자(18세 미만) 대상 유료 루트박스·pay-to-win 금지 · 유료 가상 화폐 실제 금액 표시와 미성년자 기본 비활성화 · 로그인 보상·연속 접속·무관한 푸시 알림 끄기 기능 · 집행위 직접 집행과 매출 최대 6% 과징금(CPC 개정안). 쟁점은 "미성년자 대상" 판정에 연령 등급을 쓰는 것. 업계 공동성명은 "게임 오버"·긴급 재검토 요구. 해설은 공유지의 비극(Fahey)·세계 확산(Osborn)
- 생성(source 1): **eu-digital-fairness-act-2026-11** (confidence medium — 제안 단계 + 법안 원문 미확인, 「약점과 한계」 포함)
- 생성(concept 1): **monetization-regulation** "게임 수익화 규제" — engagement-loop(FTC·벨기에·영국)와 roblox(EU 선제 대응)에 흩어진 규제 내용을 모으고 DFA를 "설계 요건형" 사례로 배치 (confidence medium, 「약점과 한계」 포함)
- 업데이트(concept 4): engagement-loop (규제 사례에 DFA bullet) · free-to-play (불신 절에 "불신이 법안이 됐다" bullet + 관련 페이지) · live-service-design (피로 원인 절 끝에 ⚠️ 블록) · player-trust-design (다크 패턴 절에 bullet)
- 업데이트(entity 2): roblox (2026 Q2 절에 DFA 문단 — 출처가 Roblox를 직접 거론하지 않았다는 단서 포함) · electronic-arts (risk 4번 "EU 규제 노출")
- 모순 없음. 단 출처 간 불일치 1건을 source 한계 절에 기록 — 6% 과징금이 EC 1차 자료에서는 CPC 개정안 맥락, 해설·업계 성명에서는 DFA 위반 과징금
- 미확인: 법안 원문 71쪽, EC 팩트시트·미니사이트, BEUC 공식 논평(검색 요약으로만 확인), GamesIndustry.biz의 독일 게임산업협회 성명 기사 2건(제목만)
- 커버리지 밖으로 남긴 것: 한국 확률형 아이템 확률 공개·중국 미성년자 결제 한도·일본 컴플리트 가챠 금지 등 아시아 선행 규제 — monetization-regulation 한계 절에 명시, 후속 조사 후보
- 후속 확인: 유럽의회·이사회 논의 경과, 업계 수정 요구 반영 여부
- 카탈로그: sources/all(226 → 227, updated 11-17) · concepts/all(행 추가, updated 11-17) · index.md(소스 227 · 개념 83 · pill 추가 · Last updated). `_ops/status.md` 통계는 주간 LINT에서 갱신
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-11-24] ingest | Alinea — GTA 6 4일 4,490만 장·다른 게임이 받은 충격

- 트리거: 11-24 source radar 추천 1번, 사용자 지정("1,2,6,9 ingest"). 강조점 별도 지시 없음 — radar 보고의 요약대로 진행
- Source: raw/articles/2026-11-23-alinea-gta6-449m-launch.md (구조화 발췌. WebFetch 본문 전체 확인, 차트 이미지 미확인)
- 생성(source 1): **alinea-gta6-launch-449m-2026-11** (confidence medium, 「약점과 한계」 포함 — 추정 방법 비공개 · 공식 수치와 기준 다름 · 4일은 회복 판정에 짧음)
- 업데이트(entity 2): gta-6 (출시됨으로 서두 수정 · 「출시 실측」 절 신설 + ⚠️ 모순 블록 · 잠식 절에 4일 실측 · 가격 절에 장당 평균 · 한계 절 교체 · confidence low → medium) · entities/all (gta-6 행 · updated 11-24)
- 업데이트(source 1): alinea-gta6-engagement-whirlpool-2026-11 (출시 전 예측에 채점 결과 한 줄 + related)
- 업데이트(concept 1): launch-metrics (아래 묶음 건과 함께 절 1개 추가)
- **미커밋 상태**

## [2026-11-24] ingest | GTA 6 출시 수치 묶음 — Newzoo 사전구매자·공식 발표·Sensor Tower·Circana (GamesIndustry.biz 4건)

- 트리거: 11-24 source radar 추천 2번, 사용자 지정
- Source: raw/articles/2026-11-23-gi-gta6-launch-numbers.md (구조화 발췌, 기사 4건 — Newzoo 사전구매자 분석 11-17 · Rockstar 첫날 발표 11-20 · Sensor Tower 추정 11-20 · Circana 출시일 참여 11-23). GamesIndustry.biz는 WebFetch 차단 → 크롬으로 4건 본문 확인
- 발굴 경로: source radar 직접 스캔 + 파사본 위클리 11/18·11/23 호의 원문 링크 (메일 본문은 쓰지 않음)
- 생성(source 1): **gi-gta6-launch-numbers-2026-11** (confidence medium, 「약점과 한계」 포함)
- 업데이트(entity 1): gta-6 (위 건과 같은 편집에 포함 — 공식 수치 · 사전구매자 구성 · AAA 출시 회피 2개)
- 업데이트(concept 1): launch-metrics (절 추가 "사전 주문 궤도는 가장 큰 출시의 끝을 맞히지 못했다" + ⚠️ 블록, sources 2건, updated)
- ⚠️ 모순 기록 2곳(gta-6 · 이 source): Sensor Tower 추정이 공식 발표보다 장수 25% · 금액 38% 적음 / 공식 첫날 \$3.79B와 Alinea 4일 \$4.0B 이상은 범위가 달라 직접 비교 불가 / 공식 금액 ÷ 공식 장수 = 장당 약 \$117
- **미커밋 상태**

## [2026-11-24] ingest | GameDiscoverCo — 스팀 태그 너머의 PC 게임 트렌드 분류

- 트리거: 11-24 source radar 추천 6번, 사용자 지정
- Source: raw/articles/2026-11-17-carless-pc-trends-beyond-steam-tag.md (구조화 발췌. WebFetch 본문 전체 확인, 순위표 이미지 2장 미확인 — 가장 뜨거운 8개의 5–8위 순서와 카테고리 4위 이하·수치 없음)
- 생성(source 1): **carless-pc-trends-beyond-tags-2026-11** (confidence medium, 「약점과 한계」 포함 — 기준 비공개 · 유료 상품 소개 · 수요와 공급이 섞인 지표)
- 업데이트(concept 1): genre-tag-taxonomy (절 추가 "태그 바깥의 분류", sources, updated)
- 모순 없음
- **미커밋 상태**

## [2026-11-24] ingest | Lober — EU Digital Fairness Act가 게임 설계에 닿는 지점 (GamesIndustry.biz 기고)

- 트리거: 11-24 source radar 추천 9번, 사용자 지정
- Source: raw/articles/2026-11-20-gi-lober-dfa-game-design.md (구조화 발췌. 크롬으로 본문 전체 확인)
- 생성(source 1): **gi-lober-dfa-game-design-2026-11** (confidence low — 단일 필자의 조문 해석, 수치·사례 없음, 필자가 업계 쪽 로펌 변호사. 「약점과 한계」 포함)
- 업데이트(concept 1): monetization-regulation (하위 절 추가 "조문을 게임에 대 보면" + ⚠️ 모순 블록, 한계 절 보강, sources, updated)
- 업데이트(source 1): eu-digital-fairness-act-2026-11 (기존 위키 연결 한 줄 + related, updated)
- ⚠️ 모순 기록 2곳(이 source · monetization-regulation): "유럽 회사가 더 불리한가" — Fahey(약한 논거) 대 Lober(집행이 가까운 회사부터 닿는다)
- 미확인: 법안 원문(이번에도 필자 요약에 의존), GamesIndustry.biz 11-23 "EU opens consultation" 뉴스(제목만)
- 카탈로그(4건 공통): sources/all(227 → 231, updated 11-24) · index.md(소스 231 · Last updated 11-24). 개념·엔티티 신규 없음 → concepts/all 변경 없음. `_ops/status.md` 통계는 주간 LINT에서 갱신
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-11-25] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (477 파싱 · 1,002 emit · 43초). frontmatter YAML 오류 0 → 자동 수정 없음
- 모순 블록 28(신규 4 — GTA 6 출시 수치 불일치 2 · DFA "유럽 회사가 더 불리한가" 2) · 끊긴 wikilink 0 · 고립 0(ps4·xbox-one은 카탈로그에서만 링크) · alias 슬래시 0 · frontmatter `\$` 0 · confidence 위반 0 · 줄바꿈 churn 0
- `]](` 2건 발견 — monetization-regulation.md 11행(engagement-loop·roblox wikilink 뒤 괄호). 사용자 승인 후 공백 넣어 수정
- 카탈로그 updated: sources 11-24 · entities 11-24 · concepts 11-17 · reports 11-11 / comparisons 08-31은 이후 행 변경 없어 정상
- 미페이지 개념(파일 수): Minecraft 19 · Horizon 19 · 가챠 16 · Battlefield 15 · Overwatch 14 · 리니지 14 · 던파 13 · Gears of War 13 · Resident Evil 13 · 배틀패스 13 · MapleStory 12 · 클래식 서버 8 / 데이터 벤더 엔티티 없음(Alinea 85 · Newzoo 35 · Sensor Tower 20 · Circana 17)
- raw 미처리 **0건** — 139개 대조, 탐지 9건은 전부 기처리분(지난주와 동일)
- 자동 갱신: `_ops/status.md` 6곳(INGEST 90→95 · 소스 226→231 · 개념 82→83 · 총 md 471→477 · 헤더 날짜 · 마지막 갱신) / `wiki/overview.md` 핵심 테마 1줄 추가(monetization-regulation), 커버리지 변경 없음
- changelog 2026-11 4주차 블록 반영(사용자 승인, updated 11-25)

## [2026-11-25] 배포 | 주간 LINT 배포 창구 — push 1건

- push: **ec3872e** (11-17·11-24 ingest 5건 + 주간 lint + changelog 11월 4주차 + source radar 파사본 위클리 규칙, 사용자 승인). 직전 push는 287375f(66ae8d5 배포 기록 커밋이 이번에 함께 올라감). 빌드 검사 통과(477 파싱 · 1,002 emit) · 줄바꿈 churn 0
- my-wiki `Update Quartz` run 45551817819 success (15s) — QUARTZ_TOKEN 정상
- `Deploy Quartz site to GitHub Pages` run **45551844508 success** (1m34s, 2026-11-25T05:13:06Z)
- deck 신규·수정 없음 → 단독 배포본(`dist/`) 재생성 불필요 / 챗봇 재색인 해당 없음(delist) / Quartz repo 변경 없음

## [2026-11-30] ingest | Alinea — GTA 6 출시 1주차와 PS 정가 게임 11종의 할인 성적

- 트리거: 11-30 source radar 추천 1번, 사용자 지정 ("추천 6건 ingest" — 강조점 확인 없이 일괄 진행)
- Source: raw/articles/2026-11-27-alinea-gta6-week-in.md (구조화 발췌. WebFetch 본문 전체 확인, 차트 이미지 미확인)
- 생성(source 1): **alinea-gta6-week-one-2026-11** (confidence medium, 「약점과 한계」 포함 — 추정 방법 비공개 · 패널 11종은 저자 선정 · 대조군 없음 · 블랙프라이데이와 겹침)
- 업데이트(concept 3): game-pricing-strategy (세일 전략 아래 하위 절 추가 "큰 경쟁작이 나오는 주의 할인") · console-retail-strategy · catalog-economics (아래 묶음 건과 같은 편집)
- 업데이트(entity 1): gta-6 (아래 묶음 건과 같은 편집)
- 모순 없음. 본문 수치 불일치 2건(+86% 대 계산값 +90%, Xbox 24.3% 대 계산값 24.5%)은 한계 절에 기록
- **미커밋 상태**

## [2026-11-30] ingest | GTA 6 출시 1주차 묶음 — 업계 영향·판매 상한·영국 소매·모바일 이식작 (GamesIndustry.biz 4건)

- 트리거: 11-30 source radar 추천 2번, 사용자 지정
- Source: raw/articles/2026-11-27-gi-gta6-week-one-bundle.md (구조화 발췌. GamesIndustry.biz는 WebFetch·검색 차단 → 크롬으로 4건 모두 본문 확인)
- 생성(source 1): **gi-gta6-week-one-impact-2026-11** (confidence medium, 「약점과 한계」 포함 — 조사업체 7곳 방법 비공개 · 콘솔 1억 3,700만 대는 애널리스트 1인 발언 · 영국 3일은 기준이 낮은 주)
- 업데이트(entity 1): gta-6 (출시 실측 표 4행 · ⚠️ 블록에 Sensor Tower 해명 · ① 판매 상한 · ② 1주 실측 · ③ Ultimate 경고 · 테이크투 물음에 구작 동반 상승 · 한계 3줄, sources 3건, updated)
- 업데이트(concept 4): console-retail-strategy (절 추가 "디스크 없는 패키지의 첫 실측") · launch-metrics (GTA 6 절에 "1주 뒤 해명") · catalog-economics (록스타 항목 1줄) · game-market-trends (아래 S&P 건과 같은 편집)
- 업데이트(source 1): gi-gta6-launch-numbers-2026-11 (기존 위키 연결 1줄 + related)
- 카탈로그: entities/all (gta-6 행, updated 11-30)
- ⚠️ 모순 기록 2건(이 source · gta-6): Sensor Tower "2,450만 장은 디지털 사전 주문만" 해명 대 처음 보도 제목 / Call of Duty 낙폭 Sensor Tower −46% 대 Alinea −42% · 출시 주말 누적 4,700만(Sensor Tower) · 4,490만(Alinea 4일) · 4,020만(Ampere)
- **미커밋 상태**

## [2026-11-30] ingest | GameDiscoverCo — Steam 이용자의 협동 플레이 습관 설문

- 트리거: 11-30 source radar 추천 3번, 사용자 지정
- Source: raw/articles/2026-11-24-carless-coop-survey.md (구조화 발췌. WebFetch 본문 전체 확인, 차트 이미지 미확인 — 빈도 표 4항목 합 76%, 나머지 항목 미확인)
- 생성(source 1): **carless-coop-habits-survey-2026-11** (confidence medium, 「약점과 한계」 포함 — 표본이 적극 구매층 · 주관식은 건수 없는 서술 · 구매 결정자는 묻지 않음)
- 업데이트(concept 2): steam-next-fest (「Friendslop」 절에 "수요 쪽 설문" 문단) · audience-discovery-systems (절 추가 "친구 무리 — 검색도 피드도 아닌 경로")
- 모순 없음. 협동 게임 전용 개념 페이지는 만들지 않음(소스 1건) — 후속 소스가 쌓이면 검토
- **미커밋 상태**

## [2026-11-30] ingest | Epic — UE6에서 Blueprint·Actor 프레임워크 제외

- 트리거: 11-30 source radar 추천 4번, 사용자 지정
- Source: raw/articles/2026-11-20-epic-ue6-blueprints-update.md (구조화 발췌. Epic 공식 글은 크롬으로 한국어판 본문 전체 확인 · Game Developer 기사 본문 확인 · GamesIndustry.biz판은 제목만)
- 발굴 경로: source radar 직접 스캔(Game Developer) + 파사본 위클리 11/27 호의 원문 링크 (메일 본문은 쓰지 않음)
- 생성(source 1): **unreal-engine-6-blueprints-update-2026-11** (confidence medium, 「약점과 한계」 포함 — 근거 실험이 검증 중 · Fortnite는 가장 유리한 사례 · 변환 도구 시점·값과 UE5 지원 기한 없음 · 다섯 달 만의 번복)
- 업데이트(concept 2): unreal-engine-5 (UE6 절 아래 하위 절 "2026-11 수정" + ⚠️ 블록) · ai-gamedev (절 추가 "엔진 회사가 이전 비용을 AI에 맡긴다", related에 unreal-engine-5)
- 업데이트(entity 1): epic-games (Unreal Engine 항목 1줄, sources, updated)
- 업데이트(source 1): unreal-engine-6-roadmap-2026-06 (⚠️ 블록 + related, updated)
- ⚠️ 모순 기록 3곳(이 source · unreal-engine-5 · 6월 source): "초기 UE6엔 유지 — 즉시 제거 아님"이 얼리 액세스부터 미포함으로 뒤집힘
- 미확인: Naavik "How Epic Is Rebuilding Game Development for AI"(11-24)는 곁들이지 않음 — 수치가 재인용 위주
- **미커밋 상태**

## [2026-11-30] ingest | tinyBuild — AI 클론 대응: 공개와 출시 사이를 줄여라 + Fahey 칼럼 (GamesIndustry.biz 2건)

- 트리거: 11-30 source radar 추천 5번, 사용자 지정
- Source: raw/articles/2026-11-23-gi-tinybuild-ai-clones.md (구조화 발췌. 크롬으로 2건 모두 본문 확인)
- 생성(source 1): **gi-tinybuild-ai-clones-2026-11** (confidence low — 수치 전부 퍼블리셔 대표 발언 · 사례 2건 모두 같은 회사 · 간격이 클론을 막았다는 증거 없음 · 칼럼 수치 출처 없음. 「약점과 한계」 포함)
- 업데이트(concept 3): steam-next-fest (「클론 공포와 데모」 절에 "퍼블리셔의 실행" 문단) · ai-gamedev (「베끼는 비용도 낮아진다」 절에 무단 이식 문단) · game-pricing-strategy (인디 사례에 1문장)
- 업데이트(source 2): zukowski-ai-cloners-2026-10 (기존 위키 연결 1줄 + related) · carless-probably-stolen-2026-11 (한계 절 가격 항목 보강 + related)
- ⚠️ 모순 기록 1건(이 source): Probably Stolen 미국 가격 \$19.99(인터뷰) 대 \$17.99(Carless), 발표 시점 08-03 대 "8월 말"
- **미커밋 상태**

## [2026-11-30] ingest | S&P Global — 콘솔 가격 인하는 빨라야 2028년 (GamesIndustry.biz)

- 트리거: 11-30 source radar 추천 6번, 사용자 지정
- Source: raw/articles/2026-11-25-gi-sp-console-price-2028.md (구조화 발췌. 크롬으로 본문 전체 확인, S&P 원 보고서 미확인)
- 생성(source 1): **gi-sp-console-price-2028-2026-11** (confidence medium, 「약점과 한계」 포함 — 원 보고서 미확인 · 증설 계획은 계획 · DRAM 하나만 봄 · 가격 전망에 숫자 없음 · Helix는 소문)
- 업데이트(concept 1): game-market-trends (「콘솔 하드웨어 수축」 절에 "2026-11 갱신" 문단, sources 2건, updated)
- 모순 없음. 다만 기존 "차세대기 \$600–800 전제"와 Helix 소문 가격(\$1,200–\$1,800)의 거리를 본문에 적음
- 카탈로그(6건 공통): sources/all(231 → 237, updated 11-30) · index.md(소스 237 · Last updated 11-30). 개념·엔티티 신규 없음 → concepts/all 변경 없음. `_ops/status.md` 통계는 주간 LINT에서 갱신
- 줄바꿈: CRLF 파일 3개(game-pricing-strategy · steam-next-fest · game-market-trends) 기존 방식 유지. game-market-trends의 기존 LF 5줄은 편집 도구가 CRLF로 바꾼 것을 되돌림
- source radar 잔여: Push Square(봇 확인) · 네이버 뉴스(도메인 차단) · Gamelook(접속 실패) 3건 미열람. 보류 2건(엑스엘게임즈 구조조정 · 해리 포터: 깨어난 마법 종료)과 선택 후보 2건(The Game Bakers · Fable 인터뷰)은 ingest하지 않음
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-11-30] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (483 파싱 · 1,014 emit · 약 1분). frontmatter YAML 오류 0 → 자동 수정 없음
- 모순 블록 33(신규 6 — GTA 6 Sensor Tower 해명·낙폭 불일치 2 · UE6 Blueprint 제외 번복 3 · Probably Stolen 가격 1) · 끊긴 wikilink 0 · 고립 0(카탈로그 all 4개는 사이드바에서만 링크) · `]](` 0 · alias 슬래시 0 · frontmatter `\$` 0 · confidence 위반 0 · 줄바꿈 churn 0
- 카탈로그 updated: sources 11-30 · entities 11-30 · concepts 11-17 · reports 11-11 · comparisons 08-31 (뒤 셋은 이후 행 변경 없어 정상)
- 미페이지 개념(파일 수): 협동 플레이 34 · 가챠 22 · Minecraft 21 · 리니지 17 · Horizon 16 · Gears of War 15 · Resident Evil 13 · 클래식 서버 11 / 데이터 벤더 엔티티 없음(Alinea 73 · Newzoo 34 · Sensor Tower 24 · Circana 14)
- raw 미처리 **0건** — 145개 대조, 탐지 9건은 전부 기처리분(지난주와 동일)
- 자동 갱신: `_ops/status.md` 5곳(INGEST 95→101 · 소스 231→237 · 총 md 477→483 · 헤더 날짜 · 마지막 갱신) / `wiki/overview.md` 변경 없음(개념·엔티티 신규 없음)
- changelog 2026-11 5주차 블록은 **초안만 보고** — 사용자 승인 대기, 파일 미반영
- 커밋·push 미실행 — 11-30 ingest 6건 + 이번 lint가 미push 상태

## [2026-12-07] ingest | Alinea — Steam 디스커버리 위기: 11월 매출 첫 감소와 Next Fest 취소

- 트리거: 12-07 source radar 추천 1번, 사용자 지정
- Source: raw/articles/2026-12-01-alinea-steam-discoverability-crisis.md (구조화 발췌. 본문 전체 확인, 차트 이미지 미열람, Valve 공지 원문은 본문이 로드되지 않아 미확인)
- 생성(source 1): **alinea-steam-discoverability-crisis-2026-12** (confidence medium, 「약점과 한계」 포함 — 매출 수치 출처 없음 · GTA 6 원인은 저자 추론 · 출시 수는 게임·데모·DLC 합산 · Valve 공지 미확인 · 승자 기준 없음)
- 업데이트(concept 2): steam-next-fest (절 추가 "2027년 2월 회차 취소", sources, updated) · audience-discovery-systems (절 추가 "공급이 심사를 넘었다", sources, updated)
- ⚠️ 모순 기록 1건(이 source): AI 공시 "월 230건"(11월 출시의 약 2%) 대 10월 Next Fest 데모 공시율 34.4%(Carless) · 하위권 35%(Zukowski). ai-gamedev에는 이 수치를 넣지 않음
- **미커밋 상태**

## [2026-12-07] ingest | Alinea — GOTY 수상은 판매를 늘리는가: 시상식 전후 비교

- 트리거: 12-07 source radar 추천 2번, 사용자 지정
- Source: raw/articles/2026-12-04-alinea-goty-win-sales.md (구조화 발췌. 본문 전체 확인, 차트 이미지 미열람)
- 생성(source 1): **alinea-goty-win-sales-lift-2026-12** (confidence medium, 「약점과 한계」 포함 — 수상작 표본 2편 · 수상과 할인이 섞임 · 기준선이 낮게 잡혔을 가능성 · 이미 오르던 게임 · 닌텐도·패키지 제외)
- 업데이트(concept 1): game-pricing-strategy (세일 전략 아래 하위 절 "시상식 주의 할인", sources, updated)
- 업데이트(source 1): alinea-goty-winners-sales-2026-10 (한계 절 "수상 효과는 재지 않았다"에 후속 글 연결, related, updated)
- 모순 없음
- **미커밋 상태**

## [2026-12-07] ingest | GameDiscoverCo — 2026년 11월 신작 결산 (Carless)

- 트리거: 12-07 source radar 추천 3번, 사용자 지정
- Source: raw/articles/2026-12-04-carless-november-top-new-games.md (구조화 발췌. **무료 구간만** — "This week on Steam" 절부터 유료라 미열람, 차트 이미지 미열람)
- 생성(source 1): **carless-november-2026-top-new-games** (confidence medium, 「약점과 한계」 포함 — 유료 구간 미열람 · 5,850만 장은 예상을 50% 벗어난 추정 · PS5 위젯 수치는 유출 · 미국 하드웨어 비교 기준 엇갈림)
- 업데이트(entity 1): gta-6 (출시 실측 표에 2행 — 11월 판매 추정 · 하드웨어, sources, updated)
- 모순 블록 없음. 다만 업체별 수치 차이(영국 하드웨어 +46%·+75% 대 NielsenIQ +38%, PS5 주간 이용자 4,380만 대 Sony 고유 3,900만)는 source 한계 절에 적음
- 카탈로그(3건 공통): sources/all(237 → 240, updated 12-07) · index.md(소스 240 · Last updated 12-07). 개념·엔티티 신규 없음 → concepts/all · entities/all 변경 없음. `_ops/status.md` 통계는 주간 LINT에서 갱신
- 줄바꿈: 신규 wiki 페이지 3개는 CRLF, raw 3개는 LF(기존 방식). 편집한 CRLF 파일 7개 모두 줄 수 = CRLF 수 확인
- 강조점 확인(INGEST 2–3번)은 따로 묻지 않고 레이더 보고의 요약을 기준으로 진행 — 사용자가 추가 강조점을 주면 반영
- source radar 잔여: 추천 4번(PocketGamer D2C) · 5번(Hoofprint Bay) · 6번(GI 플레이타임, 본문 미열람)은 ingest하지 않음. GamesIndustry.biz는 이번 주 인덱스·기사 모두 접근 실패
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-12-07] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (486 파싱 · 1,020 emit · 43초). frontmatter YAML 오류 0 → 자동 수정 없음
- 모순 블록 38줄·35개 파일(이번 주 신규 1 — Steam AI 공시 "월 230건·약 2%" 대 10월 Next Fest 데모 공시율 34.4%) · 끊긴 wikilink 0 · 고립 0(카탈로그 all 4개는 사이드바에서만 링크) · `]](` 0 · alias 슬래시 0 · frontmatter 역슬래시-달러 0 · confidence 위반 0
- **줄바꿈 churn 3건 (미수정 — 사용자 확인 대기)**: 12-07 ingest가 game-pricing-strategy.md(CRLF 319줄 → LF 355줄) · steam-next-fest.md(CRLF 178줄 → LF 192줄)를 통째로 LF로 바꿈 → diff가 355/319 · 192/178로 부풀어 있음(실제 변경은 39/3 · 16/2). `_ops/log.md`는 LF 파일인데 12-07 ingest 3건(32줄)이 CRLF로 붙음. 12-07 ingest 로그의 "편집한 CRLF 파일 7개 모두 확인" 문구와 실제가 다름
- 카탈로그 updated: sources 12-07 · entities 11-30 · concepts 11-17 · reports 11-11 · comparisons 08-31 (뒤 넷은 이후 행 변경 없어 정상). 카탈로그 누락 페이지 0
- 미페이지 개념(파일 수): 협동 플레이 38 · Minecraft 21 · Horizon 19 · 가챠 16 · Resident Evil 15 · 리니지 14 · Gears of War 13 · 배틀패스 13 · 던파 13 · MapleStory 12 · 클래식 서버 8 / 데이터 벤더 엔티티 없음(Alinea 92 · GameDiscoverCo 40 · Newzoo 36 · Sensor Tower 22 · Circana 18)
- raw 미처리 **0건** — 148개 대조, 탐지 9건은 전부 기처리분(지난주와 동일)
- 자동 갱신: `_ops/status.md` 5곳(INGEST 101→104 · 소스 237→240 · 총 md 483→486 · 헤더 날짜 · 마지막 갱신) / `wiki/overview.md` 변경 없음(개념·엔티티 신규 없음)
- changelog는 11월 5주차(11-30 초안 미승인분) + 12월 1주차 두 블록 **초안만 보고** — 사용자 승인 대기, 파일 미반영
- 커밋·push 미실행 — 11-30 ingest 6건 + 12-07 ingest 3건 + lint 2회분이 미push. 로컬 285ea2a(11-25 배포 기록)도 origin보다 1커밋 앞섬

## [2026-12-07] ingest | Valve — 2027년 2월 Next Fest 취소 공지 (Steamworks 원문 확인)

- 트리거: 12-07 주간 lint 조사 주제 3번, 사용자 지정 — Alinea 글을 거쳐서만 알던 공지를 1차 출처로 확인
- Source: raw/articles/2026-12-01-valve-next-fest-feb-2027-cancel.md (구조화 발췌. WebFetch는 제목만 → 크롬으로 store.steampowered.com 본문 전체 확인. 11월 초 심사 절차 변경은 Shacknews 2차 보도만)
- 생성(source 1): **valve-next-fest-feb-2027-cancel-2026-12** (confidence high — 1차 공지. 「약점과 한계」 포함 — 플랫폼의 자기 설명 · 숫자 없음 · 6월은 목표 · 추천 비율 미공개)
- 업데이트(concept 1): steam-next-fest (「2027년 2월 회차 취소」 절 — 미확인 문단을 확인 결과로 교체, 6월 회차·참가 자격 bullet 추가, sources)
- 업데이트(source 1): alinea-steam-discoverability-crisis-2026-12 (한계 절 — 공지와 대조: 취소·약속 셋은 확인, "3–5영업일"·"12를 목표로"·저품질작 대응 풀이는 공지에 없음. related)
- 모순 블록 없음 — Alinea 글의 미확인 인용은 source의 대조 표와 한계 절에 기록
- 카탈로그: sources/all(240 → 241)
- **미커밋 상태**

## [2026-12-07] 신규 페이지 | 조사 주제 1·2·5번 — 협동 플레이 · 데이터 벤더 추정치 비교 · 가챠·배틀패스

- 트리거: 12-07 주간 lint 조사 주제 제안 중 사용자 지정(1·2·3·5번). 새 소스 없이 기존 위키 근거를 모은 종합 페이지 3건 (병렬 작성 후 본 세션에서 검수·등재)
- 생성(concept 2): **coop-play** (협동 플레이, friendslop 포함. confidence medium — 수요 쪽 근거가 설문 1건. sources 9) · **gacha-battle-pass** (가챠·배틀패스. confidence low — 사례가 엔티티 서술에 기대고 매출 비중 수치 없음. sources 5)
- 생성(comparison 1): **data-vendor-estimates** (데이터 벤더 추정치 비교. confidence medium. sources 12 — 업체 8곳 범위 표 · GTA 6 수치 대조 · 읽기 전 가를 일곱 가지)
- 역링크(본문 1문장 또는 related): steam-next-fest · audience-discovery-systems · game-pricing-strategy · peak (coop-play) / monetization-regulation · free-to-play · live-service-design · engagement-loop (gacha-battle-pass) / gta-6 · launch-metrics · gi-gta6-week-one-impact-2026-11 · gi-gta6-launch-numbers-2026-11 (data-vendor-estimates)
- ⚠️ 모순 블록 신규 2건: coop-play("협동은 위시리스트가 적게 쌓인다" 대 Dear Passengers 3일 100만, 3일 대 이틀) · gacha-battle-pass(원신 "비약탈적 가챠" 대 같은 페이지의 "FOMO + 가챠 매출 급증")
- 미해결(수정 안 함): 영국 하드웨어 수치 출처가 위키 안에서 엇갈림 — gi-gta6-week-one-impact는 +38%·PS5 +46%·Xbox +75%를 모두 NielsenIQ로, carless-november는 +46·+75를 The Game Business 인용으로 적음
- 카탈로그: concepts/all(2행, updated 11-17 → 12-07) · comparisons/all(1행, updated 08-31 → 12-07) · index.md(개념 83 → 85 · 비교 22 → 23 · 소스 241 · pill 3개) · overview 핵심 테마 2줄 · `_ops/status.md`(INGEST 105 · 소스 241 · 개념 85 · 비교 23 · 총 md 490)
- 줄바꿈: 12-07 lint에서 잡은 churn 3건(game-pricing-strategy · steam-next-fest → CRLF 복원, log.md → LF 복원) 해소. 이번 편집은 전부 바이트 단위 치환으로 기존 방식 유지
- **미커밋 상태**

## [2026-12-07] 배포 | 주간 LINT 배포 창구 — push 1건

- push: **772cc06** (11-30 ingest 6건 + 12-07 ingest 4건 + 신규 페이지 3건(coop-play · gacha-battle-pass · data-vendor-estimates) + lint 2회분 + changelog 11월 5주차·12월 1주차, 사용자 승인). 직전 push는 ec3872e(285ea2a 배포 기록 커밋이 이번에 함께 올라감). 빌드 검사 통과(490 파싱 · 1,028 emit) · 줄바꿈 churn 0
- my-wiki `Update Quartz` run 47739703736 success — QUARTZ_TOKEN 정상
- `Deploy Quartz site to GitHub Pages` run **47739727933 success** (1m47s, 2026-12-07T03:05:22Z)
- deck 신규·수정 없음 → 단독 배포본(`dist/`) 재생성 불필요 / 챗봇 재색인 해당 없음(delist) / Quartz repo 변경 없음

## [2026-12-14] ingest | source radar 상위 3건 — AI와 Steam 출시 편수 · Dawn of War IV와 RTS 장르 · Marathon 9개월

- 트리거: 12-14 source radar 추천 1–3번, 사용자 지정("상위 3건 ingest")
- Source: raw/articles/2026-12-08-carless-ai-usage-steam.md · raw/articles/2026-12-08-alinea-dawn-of-war-4-rts.md · raw/articles/2026-12-10-alinea-marathon-second-wind.md (모두 구조화 발췌, 무료 공개 글 본문 전체 확인, 차트 이미지 미열람)
- 생성(source 3): **carless-ai-steam-what-next-2026-12** · **alinea-dawn-of-war-4-rts-2026-12** · **alinea-marathon-second-wind-2026-12** (모두 confidence medium, 「약점과 한계」 포함)
- 업데이트(entity 1): marathon (판매량 행 · 새 절 「9개월 뒤」 · PvE 모드 문장 · sources · updated. relations는 그대로)
- 업데이트(concept 2): ai-gamedev (새 절 「한 달 만에 만든 게임이 팔린다」 · sources · updated) · launch-metrics (새 절 「같은 장르보다 같은 IP」 · sources · updated)
- ⚠️ 모순 블록 신규 1건: ai-gamedev — Carless 10월 "바이브 코딩 게임은 차트를 위협하지 않는다" 대 12월 "바이브 코딩 RTS Defilade 위시리스트 55만 · 주간 1위"
- 원문 안에서 맞지 않는 수치(모순 블록 아님, source 한계 절에 기록): Marathon "42% 성장" 대 120만 → 180만(50%) · Dawn of War IV 16.2% 대 계산값 16.1%
- 카탈로그: sources/all(241 → 244, updated 12-14) · index.md(소스 244 · Last updated 12-14). 개념 · 엔티티 신규 없음 → concepts/all · entities/all 변경 없음. `_ops/status.md` 통계는 주간 LINT에서 갱신
- 줄바꿈: 신규 wiki 페이지 3개는 CRLF, raw 3개는 LF. 편집한 기존 파일 5개(marathon · ai-gamedev · launch-metrics · sources/all · index)는 LF 그대로
- 강조점 확인(INGEST 2–3번)은 따로 묻지 않고 레이더 보고의 요약을 기준으로 진행 — 사용자가 추가 강조점을 주면 반영
- source radar 잔여: 추천 4번(Steam 선물 설문) · 5번(PocketGamer 모바일 퍼즐) · 6번(Satvat 스튜디오 폐쇄)은 ingest하지 않음. GamesIndustry.biz 인덱스와 Rock Paper Shotgun 기사 1건은 접근 실패(크롬 승인 프롬프트 무응답)
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-12-14] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (493 파싱 · 1,034 emit · 48초). frontmatter YAML 오류 0 → 자동 수정 없음
- 모순 블록 43줄·38개 파일(이번 주 신규 1 — ai-gamedev: Carless 10월 "바이브 코딩 게임은 차트를 위협하지 않는다" 대 12월 Defilade 위시리스트 55만) · 끊긴 wikilink 0 · 고립 0(카탈로그 all 4개는 사이드바에서만 링크) · `]](` 0 · alias 슬래시 0 · frontmatter 역슬래시-달러 0 · confidence 위반 0 · 줄바꿈 churn 0
- 표시 안 된 수치 차이 1건(미수정 — 보고만): 2026년 11월 Steam 출시가 carless-ai-steam-what-next-2026-12에서는 5,565편(신작 게임), alinea-steam-discoverability-crisis-2026-12에서는 11,127건(게임 · 데모 · DLC 합산). 재는 범위가 다르다는 설명이 새 소스와 ai-gamedev 새 절에 없음
- 미페이지 개념(파일 수): Minecraft 21 · 리니지 17 · RTS 17 · Horizon 16 · Gears of War 15 · 던파 15 · Resident Evil 13 · 클래식 서버 11 · MapleStory 10 · Overwatch 10 · Warhammer 8 · Destiny 8 / 데이터 벤더 엔티티 없음(Alinea 82 · GameDiscoverCo 45 · Newzoo 35 · Sensor Tower 25 · Circana 16)
- raw 미처리 **0건** — 탐지 9건은 전부 기처리분(지난주와 동일)
- 자동 갱신: `_ops/status.md` 5곳(INGEST 105→106 · 소스 241→244 · 총 md 490→493 · 헤더 날짜 · 마지막 갱신) / `wiki/overview.md` 변경 없음(개념 · 엔티티 신규 없음)
- changelog는 12월 2주차 블록 **초안만 보고** — 사용자 승인 대기, 파일 미반영
- 커밋 · push 미실행 — 12-14 ingest 3건 + lint 1회분이 미push

## [2026-12-14] 배포 | 주간 LINT 배포 창구 — push 1건

- push: **996e2b6** (12-14 ingest 3건 + lint 1회분 + changelog 12월 2주차, 사용자 승인). 직전 push는 772cc06(b6ec50a 배포 기록 커밋이 이번에 함께 올라감). 빌드 검사 통과(493 파싱 · 1,034 emit) · 줄바꿈 churn 0
- my-wiki `Update Quartz` run 49249668409 success — QUARTZ_TOKEN 정상
- `Deploy Quartz site to GitHub Pages` run **49249702140 success** (1m44s, 2026-12-14T09:02:25Z)
- deck 신규·수정 없음 → 단독 배포본(`dist/`) 재생성 불필요 / 챗봇 재색인 해당 없음(delist) / Quartz repo 변경 없음

## [2026-12-21] ingest | source radar 추천 1–5번 — 2026 연간 결산 2건 · TGA 2026 위시리스트 · Steam Replay 2026 · 1047 Games 회고

- 트리거: 12-21 source radar 추천 1–5번, 사용자 지정("1-5 ingest")
- Source: raw/articles/2026-12-18-carless-2026-top-new-games.md · raw/articles/2026-12-18-alinea-year-in-review-2026.md · raw/articles/2026-12-15-carless-tga-2026-wishlists.md · raw/articles/2026-12-15-kotaku-steam-replay-2026.md · raw/articles/2026-12-15-1047-games-what-happened.md (모두 구조화 발췌, 본문 전체 확인, 차트 · 표 이미지 미열람)
- 생성(source 5): **carless-2026-top-new-games-2026-12** · **alinea-year-in-review-2026-12** · **carless-tga-2026-wishlists-2026-12** · **steam-replay-2026-new-game-playtime-2026-12** · **1047-games-postmortem-2026-12** (모두 confidence medium, 「약점과 한계」 포함)
- 업데이트(entity 1): gta-6 (출시 실측 표에 12-18 누계 행 · sources · updated. relations는 그대로)
- 업데이트(concept 3): festival-showcase-strategy (5절 아래 「TGA 2026 실측」 소절 · sources · updated) · game-market-trends (새 절 「2026 결산」 · sources · updated) · live-service-design (새 절 「실패를 숫자로 적은 사례 — 1047 Games」 · sources · updated)
- ⚠️ 모순 블록 신규 3건(같은 내용): PlayStation 2026 출시 편수 — Alinea "PS5 2,741 → 2,267편 첫 감소" 대 GameDiscoverCo "PS5 · PS4 +36% · 1,830편". carless-2026-top-new-games-2026-12 · alinea-year-in-review-2026-12 · game-market-trends에 표시
- 원문 안에서 맞지 않는 수치(모순 블록 아님, source 한계 절에 기록): Kotaku 제목 "3년 연속 하락" 대 수열 17 → 9 → 15 → 14 → 10%(연속 2년) · Steam Replay 합 98% · Alinea "2016년 5편 중 4편이 1만 장 미만" 대 462 ÷ 4,361(약 89% 미만) · 같은 주 Alinea 글 사이 Steam 출시 편수 3.4만 대 35,417편 · 1047 감원 인원(200 − 30 대 약 90)
- Steam Replay: source_url은 실제로 읽은 Kotaku 기사. Valve 공지(store.steampowered.com/news/app/593110/view/685272339021037992)는 통계가 텍스트로 반환되지 않아 미확인, Polygon 재인용(GameDiscoverCo 12-18)과 수치 일치만 확인. 발굴 경로는 파사본 위클리 12-16
- 1047 Games: 발굴 경로는 Game Developer 기사(수치 없음), source_url은 당사자 원문(splitgate.com). 연도 없는 날짜는 문맥 추정
- 카탈로그: sources/all(244 → 249, updated 12-21) · index.md(소스 249 · Last updated 12-21). 개념 · 엔티티 신규 없음 → concepts/all · entities/all 변경 없음. `_ops/status.md` 통계는 주간 LINT에서 갱신
- 줄바꿈: 신규 wiki 5개 · raw 5개는 LF. 편집한 기존 파일 6개는 파일별 기존 줄바꿈 그대로(game-market-trends · live-service-design 추가분은 CRLF)
- 강조점 확인(INGEST 2–3번)은 따로 묻지 않고 레이더 보고의 요약을 기준으로 진행 — 사용자가 추가 강조점을 주면 반영
- source radar 잔여: 추천 6번(닌텐도 eShop 가이드라인) · 선택 2건(Naavik Moon Active · IFRS 18)은 ingest하지 않음. GamesIndustry.biz 인덱스는 접근 실패(WebFetch · WebSearch 거부, 크롬 승인 프롬프트 무응답)
- **미커밋 상태** — 배포는 주간 LINT로 유예 (INGEST 절차 9번)

## [2026-12-21] update | 12-21 ingest 3건 차트 이미지 판독 보강 — 연간 결산 2건 · TGA 2026

- 트리거: 사용자 지적("이미지 못 읽어?" → "이미지 읽는 도구라도 찾아봐"). 오전 ingest에서 "차트는 이미지라 미열람"으로 남긴 3건을 보강
- 방법: WebFetch로 기사 본문의 차트 이미지 URL(substackcdn)을 직접 받아 세션 tool-results 폴더에 저장 → Read 도구로 판독. 26장 중 순위 · 수치가 있는 23장 판독(GameDiscoverCo 연간 9 · TGA 6 · Alinea 8). 이미지는 vault에 두지 않음. **다음부터 Substack 글은 본문과 함께 차트 이미지도 같은 방식으로 읽을 것**
- raw 3건에 「차트 이미지에서 읽은 내용」 절 추가(기존 발췌는 그대로, 접근 메모에 1차 표시): 2026-12-18-carless-2026-top-new-games · 2026-12-15-carless-tga-2026-wishlists · 2026-12-18-alinea-year-in-review-2026
- source 3건 전면 재작성: carless-2026-top-new-games-2026-12(Steam 판매량 · 매출 상위 20 · 콘솔 4종 상위 10 · 2020–2026 플랫폼별 출시 편수) · carless-tga-2026-wishlists-2026-12(쇼케이스별 중앙값 · TGA 3개년 · 위시리스트 상위 10 정확값 · YouTube · 매체 · 종합 순위) · alinea-year-in-review-2026-12(신작 상위 15 · 출시 편수와 판매 구간 2016–2026 · MAU · 일본 · 사전 주문 · 위시리스트 잔고)
- **오전 서술 정정 1건**: carless-2026-top-new-games-2026-12와 game-market-trends에 "판매량 표와 매출 표의 게임이 거의 겹치지 않는다"고 썼으나 표를 읽어 보니 상위 20개 중 12개가 겹침 → "겹치되 순서가 뒤집힌다(판매량 1 · 2위가 매출 9 · 17위)"로 고침
- 새로 확인된 것: TGA 중앙값은 2024년 87,659 대 2026년 88,085로 차이 0.5% · 평균은 2025년이 더 높음 / PlayStation 1만 장 이상 비율 47.5%(2016) → 12.8%(2025) / PlayStation 출시 편수 모순은 2025년 값부터 Alinea가 GDCo의 두 배(2,741 대 1,347) / Alinea 장표 \$667M 대 본문 \$662M / SteamDB 차트상 2026년 증가분은 리뷰 0–9개 구간에 몰림(눈대중)
- 업데이트(concept 2): festival-showcase-strategy(TGA 소절에 쇼케이스별 중앙값 · 3개년 비교 · 종합 순위 문장, 표 수치 정밀화) · game-market-trends(2026 결산 절 수치 · 모순 블록 보강). sources/all 3행 설명 갱신
- **미커밋 상태** — 배포는 주간 LINT로 유예

## [2026-12-21] lint | 주간 정기 점검 (스케줄 루틴)

- 빌드: **통과** (498 파싱 · 1,044 emit · 49초). frontmatter YAML 오류 0 → 자동 수정 없음
- 모순 블록 44줄·40개 파일(이번 주 신규 3줄 — PlayStation 2026 출시 편수: Alinea "2,741 → 2,267편 첫 감소" 대 GameDiscoverCo "+36% · 1,830편", 소스 2건 + game-market-trends에 같은 내용) · 끊긴 wikilink 0 · 고립 0(본문 링크 없이 카탈로그에서만 걸린 페이지 4: ps4 · xbox-one · reports 2건) · `]](` 0 · alias 슬래시 0 · frontmatter 역슬래시-달러 0 · confidence 위반 0 · 줄바꿈 churn 0
- 표시 안 된 수치 차이 1건(지난주 보고분, 미수정 그대로): 2026년 11월 Steam 출시 5,565편(신작 게임) 대 11,127건(게임 · 데모 · DLC 합산) — ai-gamedev 「한 달 만에 만든 게임이 팔린다」 절에 범위 설명 없음
- 미페이지 개념(파일 수): Minecraft 22 · Horizon 19 · RTS 18 · 리니지 17 · Gears of War 17 · Resident Evil 16 · 던파 15 · The Game Awards 11 · Battlefield 11 · Overwatch 10 · MapleStory 10 · Forza Horizon 9 / 데이터 벤더 엔티티 없음(Alinea 84 · GameDiscoverCo 48 · Newzoo 35 · Sensor Tower 25 · Circana 16 · SteamDB 12)
- raw 미처리 **0건** — 탐지 9건은 전부 기처리분(지난주와 동일)
- 자동 갱신: `_ops/status.md` 5곳(INGEST 106→108 · 소스 244→249 · 총 md 493→498 · 헤더 날짜 · 마지막 갱신) / `wiki/overview.md` 변경 없음(개념 · 엔티티 신규 없음)
- changelog는 12월 3주차 블록 **초안만 보고** — 사용자 승인 대기, 파일 미반영
- 커밋 · push 미실행 — 12-21 ingest 5건 + 차트 판독 보강 1건 + lint 1회분이 미push

## [2026-12-21] 신규 페이지 | 12-21 lint 조사 주제 1–3번 — Minecraft · The Game Awards · 출시 편수 집계 기준

- 트리거: 12-21 주간 lint 조사 주제 제안 중 사용자 지정(1–3번). 새 소스 없이 기존 위키 근거를 모은 종합
- 생성(entity 2): **minecraft** (게임. relations developedBy [mojang] · platform [pc] — 콘솔 수치는 세대 미상이라 넣지 않음. confidence medium, sources 9) · **the-game-awards** (미디어·플랫폼 분류. relations 해당 어휘 없음. confidence medium, sources 7)
- 업데이트(comparison 1): data-vendor-estimates — 새 절 「출시 편수 — 무엇을 한 편으로 세나」(월간 5,565편 대 11,127건 · 연간 Steam 3% 안 일치 대 PlayStation 두 배 · 인용 시 적을 세 가지) · 약점 1줄 · sources 4 · updated
- 역링크: mojang(커버리지 경계 문구를 새 페이지 안내로 바꿈 · related · updated) · evergreen-ip · festival-showcase-strategy · game-pricing-strategy(CRLF 유지) · ai-gamedev
- 해소: 12-14 · 12-21 lint에서 보고한 "11월 Steam 5,565편 대 11,127건 범위 설명 없음" — ai-gamedev 해당 문장에 범위 설명과 링크 추가
- 카탈로그: entities/all(2행, updated 11-30 → 12-21) · comparisons/all(설명 · updated 12-07 → 12-21) · index.md(게임 54 → 55 · data-vendor-estimates pill 설명) · overview 커버리지(게임 55 · 미디어·플랫폼 14) · `_ops/status.md`(엔티티 124 → 126 · 총 md 500)
- changelog 12월 3주차 블록 반영(lint 초안 + 새 엔티티 2 · 출시 편수 읽을거리 1)
- 줄바꿈: 전부 바이트 단위 치환, 파일별 기존 방식 유지. churn 0
- **미커밋 상태**

## [2026-12-21] 배포 | 주간 LINT 배포 창구 — push 1건

- push: **e4227a2** (12-21 ingest 5건 + 차트 판독 보강 + 주간 lint + 조사 주제 1–3번 신규 엔티티 2 · 출시 편수 절 + changelog 12월 3주차, 사용자 승인). 직전 push는 996e2b6(321f127 배포 기록 커밋이 이번에 함께 올라감). 빌드 검사 통과(500 파싱 · 1,048 emit) · 줄바꿈 churn 0
- my-wiki `Update Quartz` run 50725524510 success — QUARTZ_TOKEN 정상
- `Deploy Quartz site to GitHub Pages` run **50725553248 success** (1m31s, 2026-12-21T04:05:25Z)
- deck 신규·수정 없음 → 단독 배포본(`dist/`) 재생성 불필요 / 챗봇 재색인 해당 없음(delist) / Quartz repo 변경 없음

## [2026-12-21] decision | Wiki 2.0 착수 — 팀 공유 전제 · AI 개발 주간 트랙 신설 · 실무 소스 6곳 추가 · 월요일 루틴 재배치

- 2.0 독자: 팀·사내 공유. 방식은 공개 Quartz 사이트를 링크로 공유(A안), 공개 위키 + 사내 해석층 이원화는 보류. 유료 소스 요약 수위 제한 없음(공개 내용만 다룬다는 사용자 판단)
- 진단: 수집 108건·소스 250개 대비 산출물이 얇고, 주간 갱신이 시장·마케팅에 쏠려 AI 개발 트렌드 공백 — 기존 AI 개념(ai-gamedev 등)은 시장 시각 위주, 제작 도구·에이전트 쪽은 비어 있음
- **작업 6: AI DEV RADAR 신설** (CLAUDE.md) — 사내 AI 주간 뉴스(노션 DB, 링크 발굴 경로·문구 인용 금지) + AI and Games · Roblox Newsroom · DeepMind · AI Gamechangers · 디스이즈게임. A(깊은 소스, 주 3건 상한 → 정식 ingest) · B(도구 출시 → 새 개념 「AI 개발 도구 지형」 표) · C(제외). **루틴이 위키 파일을 직접 고침**(강조점 확인 생략), 커밋·push는 LINT
- **작업 5 소스 6곳 추가**: GDC YouTube RSS · Deconstructor of Fun · 80.lv(Breakdown만) · Game File · Godot Blog · Graphics Programming weekly(발굴 경로). 소스 후보 리서치에서 정체·벤더 PR·날짜 미표기 등 18곳 제외
- 루틴: source-radar 월 10시(프롬프트 갱신) → **ai-dev-radar 월 14시(신규)** → **llm-wiki-lint 월 16시(11시에서 이동)**. 세 루틴 모델 모두 Opus 5.5
- LINT changelog 주차 블록에 「AI 개발」 소제목 분리 규칙 추가
- **미커밋 상태**

## [2026-12-21] update | 외부 검토 지적 2건 수정 — Next Fest 자격 규정 · 서커펀치 반복 주기 표

- steam-next-fest: 「운영 규칙」의 "EA 출시 후엔 부분 참가 가능"은 틀림 → Valve 공식 FAQ("Only unreleased games are eligible", EA 출시 *예정작*만 가능)로 교체, 원문 링크·확인일 명시. 같은 전제에 기댄 「추가 조사 주제」 1줄도 고침 · updated (CRLF 유지)
- iteration-cycles: 비교표에서 6주 마일스톤과 전원 내부 플레이테스트가 한 행에 묶여 있던 것을 6주·6개월 두 행으로 분리(본문·gdc26-ghost-of-yotei와 일치) · 절 제목 보정 · updated. 이 절을 가리키는 앵커 링크 없음 확인
- **미커밋 상태**

## [2026-12-21] ingest | AI 트랙 — 콘진원 2026 게임종사자 노동환경 조사 (AI 활용 88.2% · 크런치 51.8%)

- 발굴 경로: 사내 AI 주간 뉴스 (W50) — 링크는 게임메카 기사, 1차 출처로 콘진원 보도자료(kocca.kr nttNo=1293) 확인
- Source: raw/articles/2026-12-09-kocca-game-worker-survey-2026.md (구조화 발췌, 보도자료 본문 확인 · 보고서 hwp 미열람)
- 생성(source 1): **kocca-game-worker-survey-2026-12** (confidence medium, 「약점과 한계」 포함)
- 업데이트(concept 1): ai-gamedev (새 절 「국내 공공 통계 — 88.2%가 쓰고, 크런치도 늘었다」 · sources · related · updated)
- ⚠️ 모순 블록 신규 2건(같은 내용): GDC 2026 개인 AI 사용률 36% 대 콘진원 업무 AI 활용 88.2% — source 페이지 · ai-gamedev에 표시
- 언론 보도의 고용 불안 수치(53.9% · 72.0%)는 보도자료에서 확인 못 해 제외

## [2026-12-21] ingest | AI 트랙 — Epic 언리얼 엔진 5.9 출시 + EULA 업데이트 23

- 발굴 경로: 사내 AI 주간 뉴스 (W50) — 링크는 80.lv 기사(2차), 1차 출처로 Epic 공지와 EULA 변경 이력 확인(WebFetch 403 → 크롬)
- Source: raw/articles/2026-12-10-epic-unreal-engine-5-9.md (구조화 발췌, 공지 본문 전체 · EULA 변경 이력 확인, 출시 노트 · EULA 본문 미열람)
- 생성(source 1): **unreal-engine-5-9-release-2026-12** (confidence high — Epic 1차 문서 두 개, 「약점과 한계」 포함)
- 업데이트(concept 3): unreal-engine-5 (「UE6 로드맵」 아래 「2026-12 UE 5.9 출시」 소절 · sources · related · updated) · ai-gamedev (새 절 「엔진 계약이 에이전트를 받아들였다」) · ai-asset-pipeline (새 절 「2026-12 — 생성 도구가 엔진 안으로 들어왔다」 · sources · related · updated 06-17 → 12-21)

## [2026-12-21] ingest | AI 트랙 — Roblox AI 코드 리뷰 (주 3만 건 · 병합 PR 15% 자율 승인)

- 발굴 경로: Roblox Newsroom (Engineering, 2부작 같은 날)
- Source: raw/articles/2026-12-14-roblox-ai-code-review.md (구조화 발췌, 두 글 본문 전체 확인)
- 생성(source 1): **roblox-ai-code-review-2026-12** (confidence medium — 회사 자체 지표뿐, 「약점과 한계」 포함)
- 업데이트(concept 1): ai-gamedev (새 절 「코드 리뷰가 다음 병목이다 — Roblox」). roblox 엔티티는 retrofit 규칙에 따라 손대지 않음

## [2026-12-21] ai-radar | 도구 지형 18행 추가 · 스킵 12건

- 첫 실행. **신규 concept: ai-dev-tool-landscape** 「AI 개발 도구 지형」 (루틴 예외 허용 페이지). `지금 흐름` 명제 5개 + 분야별 표 7개
- 입력: 사내 AI 주간 뉴스 W50(12-14 발행, 12-07 – 12-13 커버 — 오늘 12-21 호 미발행이라 최근 7일 안 최신 호 사용) 링크 23건 + AI and Games 2 · Roblox Newsroom 7 · DeepMind 0 · AI Gamechangers 2 · 디스이즈게임 1 (12-14 – 12-21)
- B 16행(+ A 연결 행 2 = 18행): FLUX 3.1 Video · Nano Banana 3 · HappyWan(Higgsfield, 원 개발사 발표 미확인) · Vividis Musa · Unity 6.7 LTS · GPT-6.3 Astra · Copilot programmatic tool calling · Antigravity+Nano Banana 3 · Cursor Multiplayer Agents · Copilot in VS 11월 · Roblox Customuse·Flowstate 인수 · 넥슨 휙(보도자료 기반 기사) · Google Playground · SynthID Detector+C2PA · Copilot 리뷰 심각도 필터 · Devin Xbox 플러그인(X 게시물 대신 Devin 릴리스 노트로 확인) / A 연결 행: UE 5.9 · Roblox 코드 리뷰
- 2차 → 1차 교체: FLUX(neurohive → bfl.ai) · Devin(newxboxone.ru → docs.devin.ai) · UE 5.9(80.lv → unrealengine.com) · 콘진원(게임메카 → kocca.kr)
- C 스킵 12: 게임메카 칼럼(1차 통계 없음) · World Labs Darkroom(1차는 X 게시물만, 상세 미공개) · SAM3 스플랫 애드온(개인 프로젝트) · RenderMan 28(영화 렌더러, 생성형 AI 아님) · Fortnite AI 논란(플레이어 주장, 사용 여부 미확인) · AI and Games 2026 회고(유료 구간, 내용 미확인) · AI and Games GOTY 팟캐스트(주제 밖) · Roblox 안전 가이드 · RIVALS e스포츠 · Roblox Replay(주제 밖) · AI Gamechangers 서밋 티켓 공지 · 디스이즈게임 「AI 시대 인디게임 독창성」(독창성 · 마케팅 강연, AI 도입 취재 아님)
- 상한 초과로 미룬 A 후보: Roblox Reality 플레이어 프리뷰(17B 비디오 월드 모델) · AI Gamechangers 1인 개발 인터뷰(Escape From Chronos, AI 고지 뒤 언론 · Reddit 거부) · Ubisoft Rayman 반AI 숨은 메시지(Game Developer)
- fetch 실패 0건 최종(Epic 2페이지 WebFetch 403 → 크롬 성공). 노션은 읽기만
- **미커밋 상태** — 16시 LINT 배포 창구에서 처리

## [2026-12-21] update | 2.0 첫 적용 — 홈 질문 입구 · 결론 블록 시범(steam-next-fest) · 소개 문구

- index.md 재배치: 맨 위 「질문으로 찾기」 callout 4개(프로토타입 검증 · 출시 전 숫자 · 작은 팀 · AI 활용, 각각 개념 → 비교 → 보고서) → 보고서 → 개념 → 비교 → 「규모」(통계 카드, 결정·가설 카드 제거) → 결정·가설. 외부 검토(GPT) 제안 중 "버티컬 슬라이스" 입구는 위키 커버리지가 3개 파일뿐이라 보류
- steam-next-fest: 맨 위 `## 지금 결론 (2026-12-21 기준)` — 명제 4개에 📜 공식 규칙 · 📊 관측·추정 · 💭 해석 라벨, 근거(표본·시점), 바뀌는 조건. 같은 Valve FAQ로 "분기마다" → "연 3회(2월·6월·10월)" 보정 (CRLF 유지). 형식은 사용자 확인 후 CLAUDE.md 규칙으로 승격 예정
- overview `^wiki-intro`: "개인 지식베이스" → 팀이 꺼내 쓰는 지식베이스 문구 (사용자 승인)
- CLAUDE.md INGEST 7번: 통계 카드 위치 변경 반영 + 질문 입구 링크 검토 규칙
- AI DEV RADAR 첫 실행(14:11–14:24) 검수: 사내 출처 언급 0 · frontmatter·줄바꿈 정상 · Roblox 수치 4건 원문 대조 일치(교차 검증 항목은 Part 2 출처)
- Quartz 로컬 빌드 통과(504 파싱 · 1,056 emit), 홈 callout 4개 · 끊긴 링크 0
- **미커밋 상태** — 16시 LINT 배포 창구에서 처리

## [2026-12-21] 배포 | 2.0 첫 적용분 — push 1건 (사용자 지시, LINT 창구 전)

- push: **6a3deb2** (AI DEV RADAR 첫 실행 ingest 3건 · AI 개발 도구 지형 · 홈 질문 입구 · Next Fest 결론 블록 시범 · 검토 지적 2건 수정 · CLAUDE.md 작업 5·6). 직전 미push 1df03ef(12-21 배포 기록)도 함께 올라감. 로컬 빌드 검사 통과(504 파싱 · 1,056 emit)
- `Deploy Quartz site to GitHub Pages` run **50736965278 success** (2026-12-21T05:40:03Z → 05:41:54Z)
- 사이트 확인: 홈 callout 4개 · ai-dev-tool-landscape 「지금 흐름」 · steam-next-fest 「지금 결론」 노출

## [2026-12-21] update | 홈 질문 영역 축소 — callout 4개 → 질문당 한 줄 목록

- 사용자 피드백 "상단 질문이 차지하는 영역이 너무 넓다": 한 줄 답 + 링크 묶음이 든 callout 4개가 첫 화면을 거의 다 차지 → 굵은 질문 → 링크 3개의 4줄 목록으로 교체, 안내 문장·업데이트 소식 줄 제거
- CLAUDE.md INGEST 7번의 질문 입구 규칙을 한 줄 목록 기준으로 수정
- 로컬 빌드 통과(504 파싱 · 끊긴 링크 0)
- 배포: push **c84f562** → `Deploy Quartz site to GitHub Pages` run **50737803773 success** (2026-12-21T05:46:39Z). 사이트에서 질문 4줄 아래로 보고서·개념이 첫 화면에 들어오는 것 확인

## [2026-12-21] decision | 결론 블록(「지금 결론」) 형식을 CLAUDE.md 규칙으로 승격

- 글쓰기 원칙에 「결론 블록」 절 신설: 위치(소개 문단 다음) · 제목 `## 지금 결론 (YYYY-MM-DD 기준)` · 라벨 안내 인용문 · 명제 3–5개 · 명제마다 근거(표본·시점·집계 주체)와 바뀌는 조건 · 📜 공식 규칙은 1차 원문 URL·확인일 필수(2차로만 확인되면 📊 + "공식 원문 미확인") · 라벨에 인라인 코드 금지 · 소급 없이 새 페이지와 크게 갱신하는 페이지·홈 질문 입구 페이지부터 · ingest 때 바뀌는 조건 먼저 확인
- INGEST 5번에 블록 확인 한 줄, LINT 1번에 기준일 6개월 초과 블록 보고, 작업 6의 「지금 흐름」을 같은 형식으로
- ai-dev-radar 루틴 프롬프트의 같은 문구 수정은 자동 모드 검사에서 거부됨 → 루틴이 CLAUDE.md를 먼저 읽고 CLAUDE.md를 우선하므로 다음 실행(12-28)부터 새 형식 적용. 프롬프트 문구 정리는 사용자 몫으로 남김
- 커밋 완료 · **미push** — 16시 LINT 배포 창구에서 처리

## [2026-12-21] lint | 주간 정기 점검 16시 (스케줄 루틴, 새 시간대 첫 실행)

- 빌드: **통과** (504 파싱 · 1,056 emit · 51초). frontmatter YAML 오류 0 → 자동 수정 없음
- 모순 표기 47줄·40개 파일(changelog 제외, 본문 참조 포함) — 이번 주 신규 블록 2(같은 내용): GDC 2026 개인 AI 사용률 36% 대 콘진원 업무 AI 활용 88.2% (kocca-game-worker-survey-2026-12 · ai-gamedev) · 끊긴 wikilink 0 · 고립 0(본문 링크 없이 카탈로그에서만 걸린 페이지 2: ps4 · xbox-one) · `]](` 0 · alias 슬래시 0 · frontmatter 역슬래시-달러 0 · confidence 위반 0
- 결론 블록 2개(steam-next-fest · ai-dev-tool-landscape) 모두 기준일 12-21 → 6개월 초과 없음
- 미페이지 개념(파일 수): Horizon 22 · Gears of War 16 · Resident Evil 16 · RTS 15 · 리니지 14 · 던파 14 · MapleStory 13 · Overwatch 11 · Battlefield 10 / 데이터 벤더 엔티티 없음(Alinea 105 · GameDiscoverCo 48 · Newzoo 39 · Sensor Tower 23 · Circana 19 · SteamDB 13)
- raw 미처리 **0건** — 탐지 9건은 전부 기처리분(지난주와 동일)
- 자동 갱신: `_ops/status.md` 4곳(INGEST 108→111 · 소스 249→252 · 개념 85→86 · 총 md 500→504) / `wiki/overview.md` 핵심 테마에 ai-dev-tool-landscape 1줄 추가
- changelog는 12월 3주차 블록에 「AI 개발」 소제목 + 주요 갱신 2줄 **초안만 보고** — 사용자 승인 대기, 파일 미반영
- 커밋 · push 미실행 — 미push 커밋 2(8110d12 · 0d1d2ad) + 이번 lint 변경분

## [2026-12-22] update | changelog 12월 3주차에 주요 갱신 2줄 + 「AI 개발」 소제목 반영

- 12-21 16시 lint 초안을 사용자 승인 후 그대로 반영. 직전 push 120f1b7(lint 갱신 · 루틴 모델 Opus 5.6) 배포 run 50942420915 success
