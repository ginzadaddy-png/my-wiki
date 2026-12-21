# Game Dev Wiki

Last updated 2026-12-21

![[overview#^wiki-intro]]

## 질문으로 찾기

자주 나오는 질문에서 출발해 *개념 → 비교 → 보고서* 순서로 따라가면 됩니다.

> [!question] 프로토타입에서 무엇을 검증할까?
> 재미가 있는지를 짧은 주기로 확인하고, 통과한 것만 키운다 — 팀 아소비는 2주마다 프로토타입을 돌려 아이디어의 약 10%만 남긴다.
> - 개념: [[rapid-prototyping|빠른 프로토타이핑과 반복 개발]] · [[playtesting|플레이테스팅 방법론]]
> - 비교: [[iteration-cycles|반복 개발 주기]] · [[player-feedback|플레이어 피드백 수집 전략]]
> - 보고서: [[reports/how-small-teams-ship-big-games|소규모 팀은 어떻게 대작을 만드는가]]

> [!question] 출시 전 어떤 숫자를 믿을까?
> 겉으로 보이는 관심(조회수·디스코드 인원)보다 행동으로 남는 숫자를, 비율보다 절대량을 본다.
> - 개념: [[launch-metrics|흥행 예측 지표]] · [[steam-next-fest|Steam Next Fest]]
> - 비교: [[forecasting-vs-launch-metrics|예측 vs 측정]] · [[data-vendor-estimates|데이터 벤더 추정치 비교]]
> - 보고서: [[reports/steam-launch-strategy|스팀 신규 게임 출시의 성공 방정식]]

> [!question] 작은 팀으로 큰 게임을 어떻게 만드나?
> 인원수보다 한 결정에 몇 명을 맞춰야 하는지가 속도를 가른다 — 역할을 나누고, 도구를 만들고, 범위를 자른다.
> - 개념: [[small-team-development|소규모 팀 개발 전략]] · [[designer-empowerment|디자이너 도구화]]
> - 비교: [[small-studio-goty|소규모 스튜디오 대작 전략]] · [[aaa-scaling-strategy|중소 스튜디오의 AAA 도전 전략]]
> - 보고서: [[reports/how-small-teams-ship-big-games|소규모 팀은 어떻게 대작을 만드는가]]

> [!question] AI를 개발에 어떻게 쓰나?
> 엔진과 코딩 도구가 에이전트를 직접 받아들이기 시작했고, 병목은 만들기에서 검증으로 옮겨 가는 중이다. 도구 지형은 매주 갱신한다.
> - 개념: [[ai-dev-tool-landscape|AI 개발 도구 지형]] · [[ai-gamedev|게임 개발에서의 생성형 AI]] · [[ai-asset-pipeline|AI 게임 에셋 산업화 파이프라인]]
> - 비교: [[ai-disclosure-player-sentiment|AI 디스클로저 플레이어 정서]] — 플레이어 쪽 반응
> - 보고서: [[reports/ai-asset-pipeline-2026-report|AI 게임 에셋 산업화 파이프라인 분석]]

새로 들어온 자료와 갱신은 매주 [[changelog|업데이트 소식]]에 정리합니다.

---

## 보고서 (Reports)

위키 소스를 재구성한 발표 deck·분석 보고서·소스 기반 아티클. 전체 카탈로그는 [[reports/all|보고서 카탈로그]] 참조.

<div class="pill-grid">

- [[reports/steam-launch-strategy|스팀 신규 게임 출시의 성공 방정식 — Pre·Launch·Post funnel · 8 driver 정량 모델]]
- [[reports/studio-risk-defense|스튜디오 리스크 방어 — 정리해고·자원 잠식·인재 유실을 차단하는 5축 메커니즘]]
- [[reports/ai-asset-pipeline-2026-report|AI 게임 에셋 산업화 파이프라인 — 분석 보고서: 표준·생성·조직 세 계층 + Light AI·Embark 파이프라인 심층 프로파일]]
- [[reports/how-small-teams-ship-big-games|소규모 팀은 어떻게 대작을 만드는가 — 의사결정 비용·정렬 표면·5메커니즘·반례]]
- [[reports/pc-console-pricing-playbook|PC·콘솔 패키지 게임 기준 가격 결정 가이드 — 가격 결정력·포지션·실수령 검산·의사결정 순서도]]
- [[reports/nexon-ir-2q26-analysis|넥슨 FY2026 2분기 IR 분석 — 메이플 확장 +63%·ARC Raiders 서구 돌파·특별배당 3,240억엔]]
- [[reports/nexon-ir-3q26-analysis|넥슨 FY2026 3분기 IR 분석 — 클래식이 올린 메이플 +72%·서구 비중 10%로 후퇴·던파 확장 신작 2027년 연기]]

</div>

---

## 개념 (Concepts)

### 개발 방법론

<div class="pill-grid">

- [[rapid-prototyping|빠른 프로토타이핑과 반복 개발 — 팀 아소비·라리안·서커펀치 공통 철학]]
- [[small-team-development|소규모 팀 개발 전략 — 반복 구조·도구화·범위 통제·잘라내기]]
- [[designer-empowerment|디자이너 도구화 — 프로그래머가 도구·디자이너가 콘텐츠 (샌드폴)]]
- [[vision-statement|비전 선언문과 반짝임 — 서커펀치]]
- [[playtesting|플레이테스팅 방법론 — 내부 테스트·외부 베타·반짝임 검증]]
- [[early-access-strategy|얼리 액세스 전략 — 라리안·하데스·발하임 피드백 루프]]
- [[dev-org-structure|개발 조직 구조 — 팀 구성·유동 배치·스크럼]]
- [[dev-talent-pipeline|개발 인재 파이프라인 — 연 100명·세대 혼합·R&D 인프라·Gen AI (캡콤 12년 모델)]]
- [[producer-role|프로듀서 역할 — Force Multiplier·정렬·함정 3종·마인드셋 전환]]
- [[design-documentation|디자인 문서화 — 원페이지 디자인, 데이터 공통 언어, 한 문장 압축, 배포 우선]]
- [[psychological-safety|심리적 안전 — 처벌 두려움 없는 의견 표현, 고성과 팀 1순위 요인]]
- [[multi-project-development|멀티 프로젝트 동시 개발 전략과 위험]]
- [[art-pipeline-design|아트 파이프라인 설계 — Houdini·USD·kit-bash·late lock-down·90:10 도구화 (Embark·Asobo·Sandfall)]]
- [[proprietary-engine-strategy|독자 엔진 전략 — RE ENGINE vs 서드파티 무수정]]
- [[unreal-engine-5|Unreal Engine 5 — Nanite·Lumen·MetaHuman·Blueprint 95% (33원정대)]]
- [[unity-engine|Unity 엔진 — 개량·하이브리드·소팀 기본값 3패턴, UE5와 갈리는 지점은 미수집]]
- [[innersource|이너소스 — 오픈소스 방식의 사내 기술 공유 모델]]
- [[ai-gamedev|게임 개발에서의 생성형 AI — 정서 데이터·도입 원칙·역할 변화]]
- [[ai-asset-pipeline|AI 게임 에셋 산업화 파이프라인 — 단점 생성 한계·포맷 통일·경험 침전·노드 캔버스 (텐센트 Light AI)]]
- [[ai-disclosure-player-sentiment|AI 디스클로저 플레이어 정서 — 구매자는 AI보다 불투명성에 반응·무관심 43%·신뢰 17%·조건부 수용 51%]]
- [[ai-dev-tool-landscape|AI 개발 도구 지형 — 엔진 에이전트·코딩 에이전트·아트 생성·QA 자동화 출시 표, 매주 갱신]]
- [[constraint-driven-creativity|제약 기반 창의성 — 한계가 깊이를 만든다, 미야모토의 조각 퍼즐 밀도]]

</div>

### 출시·마케팅

<div class="pill-grid">

- [[marketing-strategy|마케팅 전략 — 스팀·통합 채널·트레일러·PR·크리에이터]]
- [[steam-next-fest|Steam Next Fest — 위시리스트 티어·알고리즘·데모 타이밍·friendslop]]
- [[festival-showcase-strategy|페스티벌·쇼케이스 노출 전략 — 서드파티 페스티벌 470개 지형·쇼케이스 5문·참가 통화 3종·노출과 판매의 분리]]
- [[launch-metrics|흥행 예측 지표 — 가짜 신호 vs. 행동 기반 지표]]
- [[data-driven-development|데이터 기반 개발 의사결정 — 3일 버스트·바구니 시스템]]
- [[indie-business-strategy|인디 비즈니스 전략 — 창업·마케팅·생존]]
- [[game-market-trends|게임 시장 트렌드 — 저가 프리미엄 부상, 세분화]]
- [[game-pricing-strategy|게임 가격 전략 — 가격대 지형, 지역 차등화, 세일 타이밍, 비즈니스 모델]]
- [[console-retail-strategy|콘솔 리테일·유통 전략 — 디스크 vs 디지털 단위 경제, 패키지 비중 편차, 에디션 티어링, 진입 사다리]]
- [[coop-play|협동 플레이 — 개인이 아니라 친구 무리에게 판다·발견 경로·가격·트레일러·테스트가 혼자 하는 게임과 다르게 움직이는 축·friendslop 포함]]
- [[catalog-economics|카탈로그 이코노믹스 — 시리즈 IP의 장기 매출 모델, 캡콤 카탈로그 84%]]
- [[evergreen-ip|에버그린 IP — 라이브서비스형·시리즈 반복형·카탈로그 롱테일형 3갈래]]
- [[long-tail-survival-economics|롱테일 생존 경제학 — Top 20 밖 게임의 생존 조건·PC Rank 21+ ▲44%·progression 깊이·백카탈로그]]
- [[mid-price-sweet-spot|중가 프리미엄 스위트스폿 — $30–50 밴드 전 플랫폼 최고 성장·양극단 사이 회귀]]
- [[remaster-rerelease-strategy|구작 재발매·리마스터 전략 — 이식·리마스터·리메이크 3층, 노후도의 창, 가격 진입 스위치, 롱테일 할인]]
- [[steam-revenue-forecasting|Steam 매출 예측 모델 — 8 driver sensitivity, sub-genre conversion 매트릭스, ZR Forecaster]]
- [[publisher-deal-structures|퍼블리셔 딜 구조 — Rev share·Recoup-first·MG·Marketing fee 5종 비교·stress test]]
- [[mobile-gamedev|모바일 게임 개발 — 4대 현장 벽, 상업 성립 4요소, 원신 쇼크의 역설]]
- [[free-to-play|F2P·부분유료 모델 — 배틀패스·가챠·외형, F2P를 떠난 사례와 장르가 진 불신, 서구 시장 약세]]
- [[monetization-regulation|게임 수익화 규제 — 사후 벌금에서 설계 요건으로·EU Digital Fairness Act 제안·루트박스·가상 화폐·접속 유도 장치]]
- [[gacha-battle-pass|가챠·배틀패스 — 가챠는 확률에, 배틀패스는 시간에 돈을 걸게 한다·규제도 서로 다른 문으로 들어온다]]
- [[mmorpg|MMO·MMORPG — 수십 년 운영하는 사업 구조, 바닥은 되지만 천장은 안 된다, 클래식 서버]]
- [[genre-tag-taxonomy|장르 태그 분류 체계 — 태그는 마케팅 산물·관행 변화와 장르 이동의 미분리·렌즈 격차가 드러내는 단가]]
- [[audience-discovery-systems|오디언스 발견 시스템 — Intent vs Algorithm, Seek→Feed, 표면 alignment 함정]]
- [[audience-age-segmentation|연령대별 발견 경로 — 평탄한 채널 vs 기울어진 채널·숏폼 53.5%→20.2%·전통 미디어 21.2%→42.5%]]
- [[subscription-economy-gaming|구독 경제와 게이밍 — 소유→액세스 전환, discovery engine, Residency Premium]]
- [[creator-economy-trust|크리에이터 경제와 신뢰 — Earned·Validated·Built in real time 3-tier 모델]]
- [[game-utility-systems|게임 유틸리티 시스템 — Map vs Manual, Resident 인프라, 90% 유틸리티 사용]]
- [[webshop-direct-monetization|웹샵·D2C 직접 수익화 — 플랫폼 30% 회피·하이브리드·발견·락인 분담]]
- [[hit-driven-strategy|홈런 전략 — 신작 대히트 한 발이 회사를 떠받친다, 손익분기 거부 (닌텐도)]]
- [[audience-expansion|오디언스 확장 — 바깥 원을 넓혀야 안쪽도 산다·블루오션·게임 인구 확대]]

</div>

### 게임 디자인

<div class="pill-grid">

- [[combat-design|전투 디자인 — 판타지 계약, HP 인플레이션, 애니메이션 철학]]
- [[open-world-design|오픈월드 설계 — 자유와 방향, 시각적 유도, 세계 구조]]
- [[level-design-principles|레벨 디자인 원칙 — 공간 문법, 내러티브, 비선형 패턴]]
- [[player-guidance-design|플레이어 유도 설계 — SDT·필드 삼각형·비선형 레이아웃]]
- [[quest-narrative-design|퀘스트·내러티브 디자인 — 스토리 상수, 감정 목표, 팀 협업]]
- [[mda-framework|MDA 프레임워크 — 메카닉→다이나믹→에스테틱 인과 연쇄]]
- [[game-balance|게임 밸런싱 — 트레이드오프·카운터·패리 밸런싱]]
- [[emergent-systems-design|창발적 시스템 설계 — 규칙이 자유를 만든다 (닌텐도 TotK)]]
- [[extraction-genre-design|익스트랙션 장르 설계 — 진입장벽 완화 공식]]
- [[environmental-storytelling|환경 스토리텔링 — 공간이 내러티브를 전달하는 방법]]
- [[cinematic-production|시네마틱 제작 — 파이프라인·카메라·편집]]
- [[ai-navigation|AI 내비게이션 — 복잡 지형 경로탐색 (데스 스트랜딩)]]
- [[dlc-expansion-design|DLC·확장팩 설계 — 테마·장르·감정 리듬 (CDPR)]]
- [[ip-adaptation-design|IP 적응 설계 — 팬·게이머 이중 타겟 설계]]
- [[community-management|커뮤니티 운영 — 채널별 전략, 개발자 직접 소통, 신뢰 적립]]
- [[studio-culture|스튜디오 문화 — 원칙·가치·의사결정 방식]]
- [[player-trust-design|플레이어 신뢰 설계 — 신뢰를 통화처럼 운용하는 설계 프레임워크]]
- [[accessibility-design|접근성 설계 — 난이도 자기조절 레버·조력 AI 겸용·청각 채널·신뢰 적립 (Relink·Celeste·Spirit Ashes·오버워치)]]
- [[companion-design|동반자(Companion) 설계 — RPG 동반자의 세 패턴과 신뢰 구축]]
- [[combat-companion-ai|전투·조력 AI 동반자 설계 — 짐이 아닌 자산·투명화·어그로 분산·지능 착시 (Elizabeth·엘리·Spirit Ashes·F.E.A.R.·Halo)]]
- [[design-sense|디자인 감각 개발 — 더 갭, 4가지 요소, 취향과 기술의 차이]]
- [[game-trailer-design|게임 트레일러 설계 — 유형별 전략, 캔버스별 접근, 킬러 샷]]
- [[soulslike|소울라이크 — 공정한 가혹함·죽음 루프·방법론적 전투의 장르 문법]]
- [[roguelike|로그라이크 — 절차적 생성·런 기반·메타 진행성, 발라트로·하데스의 healthy 시장 분포]]
- [[sound-design|사운드·음악 디자인 — 적응형 음악·미들웨어·공간·절차적 오디오·믹싱·접근성 (젤다·Hades·Celeste·Returnal)]]
- [[gameplay-feedback-audio|게임플레이 피드백 오디오 — 소리를 1차 전투 입력 채널로, 주파수 위계·소닉 검증 (오버워치·세키로)]]
- [[live-service-design|라이브 서비스 설계 — 비약탈적 모델·게임 마스터·F2P 탈출 교훈]]
- [[player-retention|플레이어 리텐션 — D1·D7·D30·classic vs rolling·DAU·MAU stickiness·벤치마크 함정]]
- [[engagement-loop|인게이지먼트 루프 — core·mid·meta 네스팅·스킬 아톰·Hook 모델·윤리 vs 약탈 경계선]]
- [[game-essence|게임의 본질 — 사쿠라이의 리스크·리워드 + 긴장완화 사이클이라는 재미의 보편 구조]]
- [[risk-and-reward|리스크 앤 리워드 — 위험을 감수해야 보상이 의미를 갖는 재미의 핵심 엔진]]
- [[game-feel|게임 필 — 히트스톱·버튼 무게감·점프 곡선, 프레임 단위 조작감 설계]]
- [[aesthetic-emotion-design|미적 감정 설계 — 심리적 거리·혼합 감정·가상 감정, 슬픔과 여백이 쾌감이 되는 구조]]

</div>

---

## 비교 분석 (Comparisons)

<div class="pill-grid">

- [[iteration-cycles|반복 개발 주기 — 팀 아소비·서커펀치·라리안·샌드폴]]
- [[small-studio-goty|소규모 스튜디오 대작 전략 — 팀 아소비·샌드폴·민트로켓]]
- [[player-feedback|플레이어 피드백 수집 전략 — 팀 아소비·서커펀치·라리안·민트로켓]]
- [[combat-philosophy|전투 철학 — GoT·GoW·TLOU·히트맨]]
- [[open-world-guidance|오픈월드 유도 철학 — BotW·엘든링·GTA5·유비식]]
- [[studio-org-structure|스튜디오 조직 구조 — 프롬소프트웨어·캡콤·베데스다·Scrum]]
- [[marketing-channels|인디 마케팅 채널 전략 — PR·크리에이터·유료·스팀·커뮤니티 채널별 비교]]
- [[mission-level-structure|미션·레벨 구조 설계 철학 — 히트맨·사이버펑크·알란웨이크2·TLOU2·Hi-Fi RUSH]]
- [[leadership-production|게임 개발 리더십 스타일 — 캡콤·인섬니악·슈퍼자이언트·밸브·CDPR 비교]]
- [[companion-philosophy|RPG 동반자 설계 철학 — BioWare·Larian·CD Projekt·Obsidian·Naughty Dog]]
- [[aaa-scaling-strategy|중소 스튜디오의 AAA 도전 전략 — 샌드폴·엠바크·애로우헤드·Avalanche·팀 아소비]]
- [[forecasting-vs-launch-metrics|예측 vs 측정 — Steam 매출 예측 모델과 흥행 메트릭의 시간축 짝 관계]]
- [[proprietary-engine-vs-ue5|자체 엔진 vs UE5 의사결정 매트릭스 — 규모·타이틀 다양성·장르 정체성 3축 ROI 분기]]
- [[catalog-economics-3-publishers|카탈로그 이코노믹스 3사 — 캡콤·닌텐도·Take-Two 재발매·가격유지·서비스 3모델 비교]]
- [[platform-fees-vs-direct-sales|플랫폼 수수료 vs 직접 판매 — Steam·모바일 30% vs D2C 웹샵 채널 분담]]
- [[pcg-pure-vs-hybrid|완전 절차생성 vs 하이브리드 — 무작위↔수공예 스펙트럼·공정성 보장 장치 (Spelunky·Dead Cells·Hades·Returnal)]]
- [[sekiro-vs-melee-combat-audio|세키로 vs 검술 액션 전투 효과음 — 소리로 전투를 읽는 설계 (세키로·엘든링·고스트 오브 쓰시마·MGR·인왕)]]
- [[hit-driven-vs-catalog-economics|홈런 전략 vs 카탈로그 이코노믹스 — 신작 대히트(닌텐도) vs 기존작 long-tail(캡콤)]]
- [[studio-acquisition-outcomes|스튜디오 인수·통합의 사후 성적 — MS·소니·EA·크래프톤·펄어비스 인수 16건의 결과 5분류와 갈린 5개 지점]]
- [[physical-retail-retention|물리 유통 잔존율 3층 — 플랫폼 매출 7% vs 타이틀 48%·닌텐도 63% vs PS 32%·공급 차단 vs 유인 부착]]
- [[project-cycle-length|프로젝트 사이클 길이 — 초고속 출시(4–12개월) vs 장기 AAA(3–6년)의 손익 기준선·실패 비용·파이프라인 리스크]]
- [[price-distribution-middle-vs-barbell|가격 분포 — 미싱 미들 vs 양끝 확산 — 밴드 매출 성장과 히트작 중앙값이 동시에 참인 이유]]
- [[data-vendor-estimates|데이터 벤더 추정치 비교 — 누가 무엇을 어디까지 재나·GTA 6 숫자 여러 벌 읽는 법·수치 옮기기 전 가를 일곱 가지·출시 편수 집계 기준]]

</div>

---

## 규모

<div class="wiki-stats">
  <div class="stat-card"><a href="sources/all.md" class="internal"><span class="stat-label">소스</span><span class="stat-num">252</span></a></div>
  <div class="stat-card"><a href="entities/all.md#스튜디오" class="internal"><span class="stat-label">스튜디오</span><span class="stat-num">55</span></a></div>
  <div class="stat-card"><a href="entities/all.md#게임" class="internal"><span class="stat-label">게임</span><span class="stat-num">55</span></a></div>
  <div class="stat-card"><a href="concepts/all.md" class="internal"><span class="stat-label">개념</span><span class="stat-num">86</span></a></div>
  <div class="stat-card"><a href="comparisons/all.md" class="internal"><span class="stat-label">비교 분석</span><span class="stat-num">23</span></a></div>
  <div class="stat-card"><a href="reports/all.md" class="internal"><span class="stat-label">보고서</span><span class="stat-num">7</span></a></div>
</div>

---

## 결정·가설 (Decisions)

내가 내린 판단과 검증한 가설을 쌓아두는 곳. 그때의 근거를 그대로 남겨두고, 시간이 지난 뒤 사후 검증 항목에 실제 결과를 채운다. 전체 카탈로그는 [[decisions/all|결정·가설 카탈로그]] 참조.

<div class="pill-grid">

- [[decisions/2026-08-03-console-retail-arpu-focus|콘솔 물리 유통 폐지는 옳은가 — 늘어난 이용자가 매출로 이어지는가]]

</div>
