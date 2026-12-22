---
title: "위키 소개"
---

이 위키는 **게임 개발·시장 사례 연구**를 모아 둔 지식베이스입니다. GDC 강연, 개발사 인터뷰·포스트모템, IR 보고서, 업계 분석가 글 같은 1차 자료에서 되풀이되는 개발 방법론과 시장 패턴을 정리하고, 팀이 지금 내려야 할 판단에 바로 꺼내 쓸 수 있게 묶습니다. ^wiki-intro

raw 소스를 LLM으로 요약·구조화해 개념·엔티티·비교 분석으로 정리하고, 모든 페이지를 wikilink로 연결합니다. 핵심 가치 — 같은 자료를 두 번 읽지 않고, 출처와 인사이트가 항상 연결돼 있어 *"이 주장 어디서 봤더라"* 가 해소됩니다. 정리된 내용은 의사결정과 발표 자료([[reports/all|보고서]])로 재활용됩니다.

## 어떻게 읽나

- **[[index|전체 카탈로그]]** — 개념 · 비교 분석 · 보고서를 분류별로 훑어보기. 상단 통계 카드에서 규모·최신 개수를 확인할 수 있습니다.
- **분류별 목록** — 사이드바 "분류"에서 소스 · 엔티티 · 개념 · 비교 · 보고서 전체 목록으로.
- **[[changelog|업데이트 소식]]** — 매주 새로 추가·갱신된 내용을 요약.
- 아래 **현재 커버리지**와 **핵심 테마** — 지금 무엇을 얼마나 다루는지 한눈에.

각 페이지는 frontmatter(`type` · `sources` · `related` · `confidence`)로 구조화돼 있습니다. 중요한 통찰은 `> 💡` 블록으로, 자료 간 충돌은 `> ⚠️ 모순` 블록으로 표시하며, `confidence`(high · medium · low)는 그 페이지 내용의 확신도를 나타냅니다.

## 현재 커버리지
- **스튜디오·퍼블리셔 (55개)**: 팀 아소비, 라리안 스튜디오, 샌드폴 인터랙티브, 서커펀치, 민트로켓, 엠바크 스튜디오, 캡콤, 프롬소프트웨어, 너티독, 닌텐도, CD 프로젝트 레드, 코지마 프로덕션, 인섬니악, IO 인터랙티브, 소니 산타모니카, 소니 인터랙티브 엔터테인먼트(SIE), 베데스다, 탱고 게임웍스, 아이언 게이트, 록스타, 테이크투 인터랙티브, 아발란체 소프트웨어, 애로우헤드, 슈퍼자이언트, Remedy, Asobo Studio, BioWare, Obsidian Entertainment, Supercell, Hazelight Studios, Nexon, miHoYo/HoYoverse, Epic Games, Riot Games, Respawn Entertainment, Annapurna Interactive, Devolver Digital, Raw Fury, 펄어비스, 크래프톤, 반다이 남코, 마이크로소프트, Electronic Arts(EA), NCSoft(엔씨소프트), Unknown Worlds(언노운월즈), 코나미 디지털 엔터테인먼트, Cygames, TVT, 번지(Bungie), Game Science, Cold Symmetry, 텐센트(Tencent), Mojang, Paralives Inc., Flexus
- **미디어·플랫폼 (14개)**: IGN Entertainment, Valve, Xsolla(엑솔라), Xbox Game Pass, PlayStation Plus, Roblox, The Game Awards — 미디어·스토어·구독·UGC 플랫폼·시상식 / PlayStation 5, PlayStation 4, Xbox Series, Xbox One, Nintendo Switch, Nintendo Switch 2, PC — 하드웨어·플랫폼
- **인물·크리에이터 (2명)**: 미야모토 시게루, 사쿠라이 마사히로
- **게임 (55개)**: 아스트로봇, 발더스 게이트3, 클레르 옵스퀴르 33원정대, 고스트 오브 요테이, 데이브 더 다이버, 아크 레이더스, 다크 소울, 엘든링, 브레스 오브 더 와일드, 스카이림, 사이버펑크 2077, 위처3, 갓 오브 워, 고스트 오브 쓰시마, 더 라스트 오브 어스, 발하임, GTA5, Hi-Fi RUSH, 히트맨(2016), 발라트로, 호그와트 레거시, 레드 데드 리뎀션 2, 헬다이버스 2, 세키로, 데스 스트랜딩, 마블 스파이더맨 2, 알란 웨이크 2, A Plague Tale: Requiem, PEAK, 원신 Genshin Impact, Fortnite, League of Legends, Apex Legends, 아이온2, 붉은사막 Crimson Desert, Subnautica 2 서브노티카 2, 동키콩 바난자, SILENT HILL f, GRANBLUE FANTASY: Relink, Ratatan, Marathon, 엘든 링 나이트레인, Black Myth: Wukong, Mortal Shell 2, Paralives, Dear Passengers, Call of Duty, GTA 6, PUBG: 배틀그라운드, Wardogs, Control Resonant, Hades, Halo, Phantom Blade Zero, Minecraft
- **주요 출처**: GDC 2024·2025·2026 강연, 개발사 공식 인터뷰·포스트모템, 시장 분석 보고서(Newzoo·Sensor Tower·Matthew Ball·IGN Audience Insights), 상장 게임사 IR(캡콤 FY26/3 등), 일본·한국 개발자 블로그

## 핵심 테마
- [[rapid-prototyping|빠른 프로토타이핑]]: 짧은 반복 주기로 검증 — 2주 스프린트(팀 아소비) / 얼리 액세스(라리안·발하임)
- [[small-team-development|소규모 팀 전략]]: 역할 분리, 도구 투자, 범위 통제 — 인디부터 퍼스트파티까지 공통 원칙
- [[designer-empowerment|디자이너 도구화]]: 프로그래머가 도구를 만들면 팀 전체가 생산자가 된다
- [[design-sense|디자인 감각]]: 취향은 일찍 서고 첫 작품은 늘 그에 못 미친다 — 갭을 좁히는 것은 작업량이 아니라 방향
- [[open-world-design|오픈월드 유도 설계]]: 자유와 방향의 균형 — BotW·엘든링·GTA5의 서로 다른 접근
- [[marketing-strategy|마케팅·출시 전략]]: 스팀 넥스트 페스트, 크리에이터 중심, 커뮤니티 신뢰 축적, 가격 전략
- [[steam-next-fest|Steam Next Fest]]: 위시리스트 티어·알고리즘·데모 타이밍·friendslop — 위키에서 가장 많이 인용되는 단일 출시 이벤트 축
- [[festival-showcase-strategy|페스티벌·쇼케이스 노출 전략]]: 서드파티 페스티벌 470개 지형·쇼케이스 5문·참가 통화 3종 — 노출과 판매는 분리해서 본다
- [[indie-business-strategy|인디 비즈니스 전략]]: 창업·자금·마케팅·생존 — 위키에서 가장 널리 인용되는 실무 축 중 하나
- [[vision-statement|비전 선언문]]: 팀 전체가 같은 목표를 보게 만드는 한 문장 — 서커펀치·엠바크의 기둥 기반 의도 소통
- [[constraint-driven-creativity|제약이 만드는 창의]]: 각자 자기 분야에서 100점만 노리면 결과물이 어색해진다 — 요소를 잇는 흐름을 만드는 것이 제약의 일
- [[data-driven-development|데이터 기반 의사결정]]: 3일 버스트·바구니 시스템·UXR·계측 툴링 — 감이 아니라 관측으로 자르기
- [[emergent-systems-design|창발적 시스템 설계]]: 규칙이 자유를 만든다 — 젤다 TotK·동키콩 바난자의 두 증명
- [[player-guidance-design|플레이어 유도 설계]]: 시선 유도·환경 아트·랜드마크 — 야숨·엘든링·프롬소프트 계측 근거
- [[game-balance|게임 밸런스]]: 수치·난이도·플레이어 체감의 조정 원리
- [[community-management|커뮤니티 운영]]: 출시 전후 신뢰 축적과 위기 대응
- [[accessibility-design|접근성 설계]]: 난이도 자기조절 레버·조력 AI 겸용·청각 채널 — 전용 예산이 아니라 기존 시스템의 다른 출구로 뽑아내기
- [[ip-adaptation-design|IP 각색·확장 설계]]: 원작 팬과 신규 유입을 동시에 만족시키는 조건
- [[game-pricing-strategy|가격 전략]]: 가격대 지형, 지역 차등화, 세일 타이밍, 비즈니스 모델 — 마케팅과 분리된 독립 디스플린
- [[mid-price-sweet-spot|중가 프리미엄 스위트스폿]]: $30–50 밴드가 전 플랫폼에서 가장 빠르게 자란다 — 다만 히트작 가격 중앙값은 내려가는 중이라 재는 대상을 먼저 갈라야 하는 축
- [[long-tail-survival-economics|롱테일 생존 경제학]]: Top 20 밖에서 오래 버티는 조건 — 진입은 쉬워도 생존은 다른 문제
- [[steam-revenue-forecasting|스팀 매출 예측]]: 8 driver tornado sensitivity·서브장르 매트릭스·review tier multiplier·time distribution — ZR Forecaster + Carless·Zukowski 1차 데이터 결합
- [[publisher-deal-structures|퍼블리셔 딜 구조]]: Self-publish·Rev share·Recoup-first·MG·Marketing fee 5종 stress test로 본 indie 비즈니스 의사결정
- [[launch-metrics|런치 메트릭]]: 리뷰 tier multiplier·Year-1 38% 런치월 집중·회복률 0.156%·Demo+8%/Next Fest+4% conversion lift
- [[player-retention|플레이어 리텐션]]: D1·D7·D30 곡선과 DAU·MAU stickiness — 획득 이후를 재는 지표계, 설계는 인게이지먼트 루프·운영은 라이브 서비스와 짝
- [[engagement-loop|인게이지먼트 루프]]: 세션·일·시즌으로 시간축을 층지어 쌓는 설계 — 리텐션 지표가 가리키는 것을 실제로 만드는 쪽
- [[game-trailer-design|게임 트레일러 설계]]: 유형과 캔버스가 바뀌면 전략이 통째로 바뀐다 — 노출 채널별로 다른 물건을 만들어야 하는 축
- [[dev-org-structure|조직 구조]]: 유동 배치·스크럼·프로듀서-디렉터 분리·인섬니악식 멀티 프로젝트까지 다양한 모델
- [[producer-role|프로듀서 역할]]: 답을 주는 사람이 아니라 팀이 답을 만들 환경을 만드는 사람 — 디렉터와의 분업
- [[multi-project-development|멀티 프로젝트 개발]]: 인섬니악·엠바크·캡콤·CDPR 모델 — 카탈로그 IP·이너소스·인재 파이프라인 3축
- [[studio-culture|스튜디오 문화]]: 비전 선언문, 심리적 안전, 의사결정 방식이 결과물을 결정
- [[soulslike|소울라이크 문법]]: 공정한 가혹함·죽음 루프·보스 설계 — 프롬소프트웨어 중심 장르 분석
- [[level-design-principles|레벨 디자인 원칙]]: 공간 문법·비선형 패턴·내러티브 협업 — 히트맨·CDPR·TLOU·다크 소울 공통 토대
- [[playtesting|플레이테스팅 방법론]]: 내부 테스트·외부 베타·반짝임 검증 — 팀 아소비·서커펀치·라리안·하데스 공통 루틴
- [[quest-narrative-design|퀘스트·내러티브 디자인]]: 스토리 상수·감정 목표·팀 협업 — 위처3·사이버펑크·BG3·TLOU
- [[dlc-expansion-design|DLC·확장팩 설계]]: 테마와 장르가 생명 — 본편의 남은 재료를 파는 것과 새 이유를 만드는 것의 차이
- [[cinematic-production|시네마틱 제작]]: 게임플레이 hookup·다부서 의존·씬 로트 리스크 — 영화 제작과 다른 독자 규율
- [[early-access-strategy|얼리 액세스 전략]]: 라리안·하데스·발하임 피드백 루프 — 미완성 변명 아닌 검증 도구
- [[combat-design|전투 디자인]]: 판타지 계약·HP 인플레이션·애니메이션 철학 — GoT·GoW·세키로·TLOU
- [[live-service-design|라이브 서비스 설계]]: 비약탈적 모델, 헬다이버스2 게임 마스터, F2P 탈출 교훈, 모바일 4대 벽
- [[free-to-play|F2P·부분유료 모델]]: 과금 모델은 가격표가 아니라 설계 제약 — 위키 근거는 F2P를 떠난 사례 쪽으로 기울어 있고, 시장 수요는 줄지 않고 자리를 옮긴다
- [[mmorpg|MMO·MMORPG]]: 바닥은 되지만 천장은 안 된다 — 본편은 보합, 성장은 신작이나 같은 IP의 새 형태에서
- [[mobile-gamedev|모바일 게임 개발]]: 4대 현장 벽, 상업 성립 4요소, 원신 쇼크의 역설
- [[innersource|이너소스]]: 오픈소스 방식의 사내 기술 공유 — 인섬니악·캡콤 사례
- [[art-pipeline-design|아트 파이프라인 설계]]: Houdini·USD·Origins node·Edit-in-place·Batching·Cross-project 공유 — Embark 멀티 게임 포트폴리오 기술적 실체
- [[proprietary-engine-strategy|자체 엔진 전략]]: RE ENGINE·Northlight·Decima·Snowdrop·Frostbite — 인하우스 엔진의 멀티 게임 효율과 학습 곡선
- [[catalog-economics|카탈로그 이코노믹스]]: 시리즈 IP의 장기 매출 모델 — 캡콤 카탈로그 비중 84% 사례
- [[hit-driven-strategy|홈런 전략]]: 손익분기 방어가 아니라 대히트 조준 — 라이브서비스에 옮겨 쓰면 오용이 되는 논리
- [[evergreen-ip|에버그린 IP]]: 라이브서비스형·시리즈 반복형·카탈로그 롱테일형 3층 — 도달한 상태가 아니라 매년 다시 벌어야 하는 지위
- [[dev-talent-pipeline|개발 인재 파이프라인]]: 연간 100명+ 신규 채용·세대 혼합·R&D 인프라·Gen AI 결합 (캡콤 12년 모델)
- [[subscription-economy-gaming|구독 경제]]: 소유→액세스 전환, discovery engine, Residency Premium (Gen Z·M의 다른 OS)
- [[game-market-trends|시장 구조 변화]]: 미싱 미들 부상, 저가 프리미엄, 스웨덴 생태계, 서구 개발사 구조적 불이익
- [[webshop-direct-monetization|웹샵·D2C 직접 수익화]]: 플랫폼 30% 수수료 회피를 넘어 진성 유저 락인·데이터 내재화 — 발견(스토어)/락인(웹샵) 하이브리드
- [[roguelike|로그라이크]]: 절차적 생성·런 기반·메타 진행성 — 발라트로·하데스, Action Roguelike의 healthy 분포가 인디 진입을 부른다
- [[extraction-genre-design|익스트랙션 장르 설계]]: 핵심 루프(파밍·탈출·상실)는 그대로 두고 주변 진입 구조만 단계적으로 낮추기
- [[sound-design|사운드·음악 디자인]]: 적응형 음악·미들웨어·공간/절차적 오디오·다이내믹 믹싱·접근성 — 사운드를 설계 초기 제약으로 끌어올린 방식
- [[gameplay-feedback-audio|게임플레이 피드백 오디오]]: 소리를 시각보다 빠른 1차 전투 입력 채널로 — 주파수 위계·소닉 검증 (오버워치 Play by Sound·세키로 체간 청각 피드백)
- [[audience-discovery-systems|오디언스 발견 시스템]]: Intent vs Algorithm, Seek→Feed 전환, 표면 alignment 함정 — 알고리즘의 목적함수가 곧 생태계의 매출 구조
- [[audience-expansion|오디언스 확장]]: 바깥 원을 넓히지 않으면 안쪽의 핵심 팬도 결국 사라진다 — 닌텐도식 시장 키우기 사고
- [[creator-economy-trust|크리에이터 경제와 신뢰]]: Earned·Validated·Built in real time 3-tier 모델 — 크리에이터 수가 시청 시간보다 강한 흥행 예측자
- [[combat-companion-ai|전투·조력 AI 동반자 설계]]: 짐이 아닌 자산 — 투명화·어그로 분산·지능 착시 (Elizabeth·엘리·Spirit Ashes·F.E.A.R.·Halo)
- [[companion-design|동반자 설계]]: 에이전시가 실제로 없어도 있다고 믿게 만드는 기술이 설계의 핵심 질문
- [[unreal-engine-5|Unreal Engine 5]]: Nanite·Lumen·MetaHuman·Blueprint 95% — 소규모 팀이 AAA 비주얼에 도달하는 기본 경로
- [[mda-framework|MDA 프레임워크]]: 메카닉→다이나믹→에스테틱 인과 연쇄 — 위키 전반의 디자인 분석 공통 문법
- [[game-essence|게임의 본질]]: 리스크 감수 → 긴장 견딤 → 보상으로 풀림 — 사쿠라이 영상 대부분이 환원되는 한 축
- [[risk-and-reward|리스크 앤 리워드]]: 위험 없이 주는 보상은 무의미 — 무언가를 걸 때 선택에 무게가 실린다
- [[game-feel|게임 필]]: 히트 스톱·무게감·점프 곡선 — 감각이 아니라 계산된 프레임 조작물
- [[player-trust-design|플레이어 신뢰 설계]]: 신뢰를 통화처럼 적립·인출하는 프레임워크 — 가격·환불·라이브 서비스 판단의 공통 기준
- [[monetization-regulation|게임 수익화 규제]]: 사후 벌금에서 설계 요건으로 — EU Digital Fairness Act 제안이 루트박스·가상 화폐·접속 유도 장치를 설계 단계의 조건으로 끌어들이는 흐름
- [[environmental-storytelling|환경 스토리텔링]]: 공간이 내러티브를 전달하는 방법 — 레벨·퀘스트 설계와 맞물리는 축
- [[ai-gamedev|게임 개발에서의 생성형 AI]]: 정서 데이터·도입 원칙·역할 변화 — 에셋 파이프라인·인재 파이프라인 양쪽에 걸친 축
- [[ai-asset-pipeline|AI 에셋 산업화 파이프라인]]: 병목은 생성 능력이 아니라 단계 간 연결의 단절 — 생성→3D→리깅 검증을 하나의 생산 라인으로 잇는 문제
- [[ai-dev-tool-landscape|AI 개발 도구 지형]]: 엔진이 코딩 에이전트의 작업대가 되고 병목이 리뷰·검증으로 옮겨 간다 — UE 5.9·Unity 6.7·Roblox 코드 리뷰로 매주 갱신하는 출시 표
- [[console-retail-strategy|콘솔 리테일·유통 전략]]: 디스크 vs 디지털 단위 경제, 패키지 비중 편차, 에디션 티어링, 진입 사다리 논쟁
- [[remaster-rerelease-strategy|구작 재발매·리마스터 전략]]: 이식·리마스터·리메이크 3층 구분, 노후도의 창, 가격이 진입 스위치, 롱테일 할인 — 재발매 자격과 재발매 성공은 다른 문제
- [[design-documentation|디자인 문서화]]: 원페이지 디자인·데이터 공통 언어·한 문장 압축 — 판정 기준은 "읽는 사람이 그림을 그릴 수 있느냐" 하나
- [[coop-play|협동 플레이]]: 개인이 아니라 친구 무리에게 판다 — 발견 경로·가격·트레일러·테스트가 혼자 하는 게임과 다르게 움직이는 축
- [[gacha-battle-pass|가챠·배틀패스]]: 가챠는 확률에, 배틀패스는 시간에 돈을 걸게 한다 — 규제도 서로 다른 문으로 들어온다
