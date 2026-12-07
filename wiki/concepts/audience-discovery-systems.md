---
title: "오디언스 발견 시스템 — Intent vs Algorithm"
type: concept
sources: ["[[ign-generations-in-play-2026]]", "[[carless-dear-passengers-wishlists-2026-07]]", "[[roblox-retention-algorithm-tradeoff-2026-08]]", "[[carless-discovery-by-age-2026-09]]", "[[carless-steam-daily-deals-end-2026-10]]", "[[carless-coop-habits-survey-2026-11]]", "[[alinea-steam-discoverability-crisis-2026-12]]"]
related: ["[[audience-age-segmentation|연령대별 발견 경로]]", "[[marketing-strategy|마케팅 전략]]", "[[creator-economy-trust|크리에이터 경제와 신뢰]]", "[[subscription-economy-gaming|구독 경제와 게이밍]]", "[[community-management|커뮤니티 운영]]", "[[launch-metrics|흥행 예측 지표]]", "[[steam-next-fest|Steam Next Fest]]", "[[player-retention|플레이어 리텐션]]", "[[coop-play|협동 플레이]]"]
created: 2026-05-12
updated: 2026-12-07
confidence: high
---

오디언스가 게임·영화·콘텐츠를 *어떻게 발견하는가*는 세대별로 다른 운영 체제(operating system)에 따라 작동한다. 동일한 콘텐츠를 같이 좋아해도 *어떻게 찾고, 신뢰하고, 결정하는가*는 정반대일 수 있다. ([[ign-generations-in-play-2026|IGN Generations In Play 2026]])

## Seek → Feed 패러다임 반전

| 세대 | 발견 모드 | 특징 |
|---|---|---|
| Gen X "Intent Generation" | 목적지 지향 수동 검색 | 카테고리 비디오 검색 +10%, AI 큐레이션 회의 -38% |
| Millennials "Bridge" | Search + Feed 혼용 | 마지막 Google 세대, 최초 YouTube 채택 |
| Gen Z "Feed-First" | 알고리즘에 발견 위임 | YouTube 추천 브라우징 +10%, 채널 구독 +16% |

핵심 변화는 *발견의 노동을 누가 지는가*다. Gen X는 사용자, Gen Z는 플랫폼. Millennials는 둘 다 능숙하지만 부담은 진다.

## 게임·영화·TV 발견 채널 순위 (Gen Z 기준)

1. Social Media
2. Streaming Services
3. Personal Recs + Social Media

뉴스 소스: **Gen Z 85%가 소셜 미디어를 latest news로 사용**.

## 표면 alignment, 행동 divergence (핵심 발견)

같은 카테고리·관심사 지표가 동일해도 *engagement 방식*은 정반대일 수 있다. 마케팅·콘텐츠 설계 시 표면 alignment를 행동 alignment로 착각하면 미스타겟팅이 발생한다.

| 카테고리 | Gen X (이벤트/방송) | Gen Z (크리에이터/라이프스타일) |
|---|---|---|
| 골프 | PGA 일요일 결승전 | Good Good·Bryson DeChambeau YouTube |
| 테니스 | 윔블던·US Open 결승 | "Tenniscore" 인플루언서, 비하인드 vlog |
| NASCAR | Daytona 500 라이브 | 시뮬레이션 레이싱, Cleetus McFarland |
| Fallout (게임+TV) | 게임 가이드, 구조화된 맵 | 셀럽 인터뷰, 비하인드 |
| Resident Evil | 인스티튜션 리뷰 | 개발자 리액션 콘텐츠 |
| The Game Awards | 결과·역사적 의의 | 라이브 리액션, "hang-out" |

## 채널별 콘텐츠 비중 (Gaming vs Entertainment)

오디언스는 동일 매체 내에서도 채널마다 다른 인텐트로 접근한다 ([[ign-entertainment]] 자체 분석):

| 채널 | Gaming | Entertainment |
|---|---|---|
| 전체 사이트 | 95% | 5% |
| Non-help | 67% | 33% |
| IGN.com | 54% | 46% |
| YouTube | 72% | 28% |
| **Social** | **40%** | **60%** |

→ 검색·유틸리티(IGN.com)는 게이밍 중심, **소셜은 영화·TV 중심**으로 전환. 채널 = 인텐트의 함수다.

## 두 엔진 구조 (IGN 모델)

- **Utility Engine** (IGN.com, YouTube): Gen X "Intent" — 외과적 검색 (Fallout 가이드 등)
- **Discovery Engine** (Social): Gen Z "Feed-First" — 알고리즘 발견

같은 IP라도 Gen X는 utility로 들어와 "마스터"하고, Gen Z는 social로 들어와 "참여"한다. 단일 채널·단일 메시지 전략은 두 모드를 동시에 잡을 수 없다.

> 💡 **핵심 인사이트:** 발견 시스템은 *플랫폼이 결정하지 않는다* — 세대의 운영 체제가 결정한다. 같은 플랫폼(예: YouTube)에서도 Gen X는 검색 후 본다, Gen Z는 추천을 받아 본다. 마케팅 KPI를 "노출"이 아닌 "어떤 인텐트 모드를 활성화했는가"로 재설계할 필요.

## 숏폼 바이럴 디스커버리 — 위시리스트:팔로워 배수 ([[carless-dear-passengers-wishlists-2026-07]])

Feed-First 발견의 극단 사례. [[dear-passengers|Dear Passengers]]는 클리퍼블 트레일러 하나로 **3일 만에 위시리스트 100만**을 기록 — 숏폼 알고리즘 증폭이 전통적 위시리스트 축적을 압도하는 신작 발견의 1차 드라이버로 부상.

- **위시리스트:팔로워 배수가 실행 리스크 신호**: 35배(Dear Passengers)=폭발적이나 검증 안 된 캐주얼 관심 / 11.8배(Rogue Carrier)=확신된 팬층. 절대 위시리스트량보다 *배수*가 전환 품질을 예고
- **클리퍼블 트레일러 설계**: "스트리머 사운드얼라이크" + 진짜 게임플레이처럼 느껴지는 순간 → 자연 공유
- **friendslop 부상**: "친구와 공유 세계에서 어울려 노는" 저가 소셜 게임이 2026 Steam 유닛 top 20 중 5개. 플레이어가 단일 타이틀 정착 대신 저가 소셜 게임을 로테이션 ([[steam-next-fest]] 개념도 friendslop 언급, [[carless-meccha-chameleon-breakout]]이 또 다른 사례)

## 알고리즘의 목적함수가 곧 생태계의 매출 구조 ([[roblox-retention-algorithm-tradeoff-2026-08]])

발견을 알고리즘에 맡긴 환경에서는 **플랫폼이 무엇을 최대화하도록 설정했는지가 그 위 창작자 전체의 수입 구조를 결정한다.** [[roblox|Roblox]]가 2026 Q2에 이를 실측으로 보여줬다.

- 추천 시스템 목적함수를 **시간당 매출 → 장기 리텐션**으로 변경
- 결과: 리텐션 높은 게임의 노출이 늘고, 수익화율 높은 바이럴 타이틀의 노출이 줄었다
- 플랫폼 수익화가 가이던스 대비 2% 미달, Q3 부킹 가이던스 전년 대비 14–18% 감소
- 회사는 부진을 *"대형 바이럴 신작이 안 나와서"*로 설명했지만, **플레이어를 그런 타이틀에서 밀어낸 것은 플랫폼 자신**이다

> 💡 **핵심 인사이트:** 위 Seek→Feed 논의가 *이용자가 발견의 노동을 플랫폼에 넘겼다*는 이야기였다면, 이건 그 다음 이야기다 — **넘겨받은 쪽이 목적함수를 바꾸면 창작자는 아무것도 안 했는데 매출이 바뀐다.** 플랫폼 위에서 게임을 운영한다면 트래픽은 자산이 아니라 *임차물*이고, 임대 조건은 예고 없이 바뀐다. Steam·모바일 스토어·Roblox 어디든 같은 구조이며, [[creator-economy-trust|크리에이터 경제]]에서 크리에이터가 채널 의존을 분산하는 이유와 정확히 같다.

**개발사 관점 대응**: 단일 플랫폼 추천에 유입의 대부분을 의존하고 있다면, 목적함수 변경은 대응 가능한 리스크가 아니라 *사업 모델 리스크*다. 알고리즘 밖 경로(커뮤니티·크리에이터·D2C)의 비중을 관리 지표로 둘 것 → [[community-management]], [[webshop-direct-monetization]]

## Steam 할인 노출도 알고리즘으로 ([[carless-steam-daily-deals-end-2026-10]])

Steam이 2027년 초부터 모두에게 같은 Daily·Weekend Deals를 없애고 Discounts & Events 영역을 플레이어별 추천으로 바꾼다. **사람이 골라 모두에게 보여 주는 노출에서 알고리즘이 골라 사람마다 다르게 보여 주는 노출로** 바뀐다는 점에서, 위 Seek → Feed 전환이 스토어 안에서 한 칸 더 진행되는 셈이다.

- Valve 시험: 하루에 보여 준 게임 수 10배, 방문·위시리스트·장바구니 증가
- 시험 중 CRPG 팬에게는 *80% 할인 중인 무관한 게임* 대신 *작지만 평 좋은 CRPG*가 보였다
- 위 Roblox 사례처럼 **알고리즘이 무엇을 최적화하느냐가 누가 돈을 버는지를 정한다.** Valve가 밝힌 목표는 방문·위시리스트·장바구니이고, 그 기준이면 장르 팬층이 뚜렷한 게임이 유리하다

## 연령축으로 다시 본 채널 비중 ([[carless-discovery-by-age-2026-09]])

위 세대 OS 논의가 *어떻게 찾고 신뢰하고 결정하는가*라는 행동 양식이었다면, Steam 플레이어 16,000명 이상 설문은 같은 이야기를 **채널별 퍼센트**로 확인해 준다. 전체 순위는 롱폼 영상 57% · Steam 자체 55.8% · 입소문 44.9% · 숏폼 37.5% · 라이브스트리밍 35.2%.

| 채널 | 18세 미만 | 45–54세 |
|---|---|---|
| 숏폼 영상 | **53.5%** | **20.2%** |
| 전통 게임 미디어 | 21.2% | **42.5%** |
| 입소문 | 약 45% | 약 45% |
| Steam 자체 | 약 55% | 약 55% |

Gen Z의 Feed-First 성향이 "18세 미만 숏폼 53.5%"로 재현된다. 서로 다른 표본·방법의 두 자료가 같은 결론에 닿는다.

**실무 함의는 채널을 두 부류로 나누는 것**이다 — 입소문·스토어 페이지는 연령 무관하게 평탄한 *바닥*, 숏폼·전통 미디어는 타깃 연령에 따라 두 배 이상 조정하는 *변동 예산*. 상세와 한계는 [[audience-age-segmentation|연령대별 발견 경로]] 참조.

## 친구 무리 — 검색도 피드도 아닌 경로 ([[carless-coop-habits-survey-2026-11]])

협동 게임은 Seek도 Feed도 아닌 길로 퍼진다. 함께 하는 친구가 데려온다. GameDiscoverCo가 Steam 이용자 5,500명 남짓에게 물은 결과다.

| 누구와 하나 | 비율 |
|---|---|
| 늘 똑같은 친구들 | 37% |
| 핵심 멤버는 같고 일부가 바뀜 | 25.9% |
| 여러 친구 무리를 오감 | 17.5% |
| 주로 매칭으로 만난 사람 | 19.6% |

- 63%가 고정된 무리와 한다. 이 경로에서 설득할 상대는 개인이 아니라 **무리**이고, 무리에는 이미 하던 게임이 있다
- 새 게임으로 옮기지 못하는 이유로는 가격보다 일정이 더 많이 꼽혔다. 싼 게임은 가장 내키지 않는 사람의 문턱을 낮춘다
- 작은 협동 게임([[peak|PEAK]] · R.E.P.O.)이 관심을 오래 붙들고, 사람들은 끊임없이 갈아타지 않는다

알고리즘이 고르는 피드와 달리 이 경로는 플랫폼 바깥(메신저 · 음성 채팅)에서 결정된다. 가격·트레일러·테스트까지 이어지는 정리는 [[coop-play|협동 플레이]]에 있다. [[steam-next-fest|Steam Next Fest]]의 협동 게임이 플레이에 비해 위시리스트가 적게 쌓이는 현상과 맞닿는다. 표본이 적극 구매층이고, 누가 고르고 몇 명이 따라 사는지는 묻지 않았다는 한계가 있다.

## 공급이 심사를 넘었다 — 행사에서 추천으로 ([[alinea-steam-discoverability-crisis-2026-12]])

2026년 11월 Steam 출시 11,127건(게임 · 데모 · DLC 합산) 가운데 동시 접속 10명을 넘긴 것은 약 17%였다(Alinea 추정). [[valve|Valve]]는 심사 적체를 이유로 2027년 2월 [[steam-next-fest|Next Fest]]를 취소했고, 고치겠다고 한 것 가운데 하나가 추천 강화다. 위 "Steam 할인 노출도 알고리즘으로"와 같은 방향이다 — 사람이 날짜를 정해 여는 노출 자리가 줄고 개인별 추천이 그 몫을 가져간다. 분모에 데모와 DLC가 섞여 있어 17%는 실제보다 나쁘게 보이는 값이고, Valve 공지 원문은 확인하지 못했다.

## 시사 — 마케팅·런칭 전략 (참고: [[marketing-strategy|마케팅 전략]])

- **Match Creative to Moment**: High-intent 환경(검색·유틸리티)은 utility·specificity, Discovery 환경(소셜·피드)은 emotion·cultural relevance 요구
- **Presence Without Purpose Is Invisible**: 어디에나 있는 것 ≠ 효과. 인텐트 정렬이 도달보다 중요
- **Treat Entertainment Like a Service Layer**: binge(깊이)·scroll(호기심)·search(마찰) — 모드별 매체·메시지 분리

게임 측에서 적용:
- Steam 페이지·게임 가이드 = Intent 모드 (Gen X·Millennials 진입 채널)
- TikTok·YouTube Shorts·Reddit/Discord 컬처 콘텐츠 = Feed 모드 (Gen Z 진입 채널)
- 한 게임이 두 모드를 모두 잡으려면 *콘텐츠를 분기*해야 함. 동일 트레일러를 양쪽에 뿌리면 둘 다 약해진다.
