---
source: "https://www.unrealengine.com/news/an-update-on-blueprints-and-the-path-to-ue6"
author: "Marcus Wassmer (Epic Games)"
published: 2026-11-20
title: "Epic — 블루프린트 지원과 UE6 전환 계획 업데이트 (UE6에서 Blueprint · Actor 프레임워크 제외) + Game Developer 보도"
---

> 2026-11-30 작성. 2026-11-30 source radar 추천 4번, 사용자 지정 ingest. 구조화 발췌.
> 저작권 보호를 위해 원문 전문 대신 사실·수치·논지 요약으로 보존.
> 접근 메모: Epic 공식 글은 크롬으로 한국어판 본문 전체 확인(6월 로드맵 글은 자동 fetch 403이었음). Game Developer 기사도 본문 전체 확인.
> 발굴 경로: source radar 직접 스캔(Game Developer) + 파사본 위클리 11/27 호의 원문 링크(GamesIndustry.biz판). 메일 본문은 쓰지 않음.

## 출처 목록

| # | 글 | 필자 | 날짜 |
|---|---|---|---|
| A | [블루프린트 지원과 UE6 전환 계획 업데이트](https://www.unrealengine.com/news/an-update-on-blueprints-and-the-path-to-ue6) (Epic 공식) | Marcus Wassmer | 2026-11-20 |
| B | [Epic Games no longer plans to include Blueprints or Actor Gameplay Framework in Unreal Engine 6](https://www.gamedeveloper.com/programming/unreal-engine-6-to-remove-blueprints-and-actor-gameplay-framework-from-the-beginning) (Game Developer) | Imran Khan | 2026-11-24 |
| 참고 | [Unreal Engine 6 won't include Blueprints or Actor Gameplay Framework](https://www.gamesindustry.biz/unreal-engine-6-wont-include-blueprints-or-actor-gameplay-framework) (GamesIndustry.biz, 11-25) | — | 제목만 확인, 본문 미열람 |

## A. Epic 공식 글

**무엇이 바뀌나**
- UE6에는 **얼리 액세스 버전부터** Blueprint와 Actor 게임플레이 프레임워크가 들어가지 않는다. 게임플레이는 새 Scene Graph 프레임워크 위에서 Verse로 만든다
- 6월에는 Scene Graph가 다듬어지는 동안 UE5 프로젝트를 단계적으로 올릴 수 있게 UE6 얼리 액세스와 6.0에서 Blueprint와 Actor를 함께 지원한다고 했다. 이를 바꾼다
- 이유: AI가 UE5 프로젝트를 UE6로 바꾸는 일을 크게 돕거나 전부 자동으로 할 수 있다고 본다. 그래서 설계 목표(새 데이터 모델 · Verse 중심 구조 · 모듈성 · AI가 엔진을 다룰 수 있는 구조)를 지키면서 UE6를 예정대로 또는 더 일찍 낼 수 있다
- 언리얼 페스트 도쿄에서 먼저 발표된 내용이라고 밝힘

**UE5 프로젝트에 대한 Epic의 근거 둘**
1. AI로 같은 일을 하는 비용이 해마다 전년의 **13분의 1**로 내려왔다. 게임 변환의 복잡도는 크게 달라지지 않으므로 UE 6.0이 나올 무렵에는 적은 비용으로 변환할 수 있다고 예상
2. 2주 전 AI로 Fortnite 배틀로얄의 모든 Blueprint를 Verse로 바꾸는 실험을 했다. 몇 년 걸릴 것으로 봤던 일인데 Blueprint **2만 개 이상**을 옮겨 Verse 코드 약 **300만 줄**짜리 프로토타입이 실제로 돈다. 성능 · 메모리 사용량 · 구조는 **지금 검증 중**이다

**UE5에 남는 선택**
- UE5에 남을지는 개발자가 고른다. AI 도구를 쓰려고 UE6를 기다릴 필요는 없다
- UE 5.9 메가잼 프리뷰부터 UE6용 AI 도구를 UE5에 넣는다: Python 스크립팅 범위 확대, MCP 연결 개선(원하는 모델을 에디터에 붙임), 웹을 대상 플랫폼으로 지원, Unreal Canvas(에셋 생성 · 참고 자료 · 피드백을 한곳에)
- UE 5.9 개발의 상당 부분, 특히 웹 플랫폼 작업 대부분에 AI 에이전트를 썼다
- UE6 개발 중에도 UE5의 "특정 기능" 개발 · 수정 · 지원은 이어간다(범위와 기한은 적지 않음)

**글에 없는 것**
- UE6 얼리 액세스 · 정식 출시 날짜, 변환 도구 제공 시점과 가격, UE5 지원 종료 시점, C++의 지위

## B. Game Developer 보도

- 6월에는 Blueprint와 Actor 프레임워크를 시간을 두고 없애되 UE6에는 선택지로 남긴다고 했다가 계획을 바꿨다고 정리
- Verse를 Epic 전용 언어, Scene Graph를 계층 구조 시스템으로 설명하고 둘 다 AI에 크게 기댄다고 평가
- Blueprint에 크게 기대는 스튜디오에는 큰 타격이라고 평가. 예: Clair Obscur: Expedition 33은 개발사 Sandfall이 "95%를 Blueprint로" 만들었다고 밝힌 게임
- 전 Valve 작가 Chet Faliszek(소셜 미디어, 기사가 풀어 전함): 이 변경으로 직군 사이 협업이 어려워진다. 자기 팀은 UE5에 남는다. 지금은 직군마다 개발의 일부를 직접 쥘 수 있는데 프롬프트 방식으로 가면 그것이 손에서 떠난다
- 필자 평가: Epic이 AI 우선 사업 모델을 밝힌 뒤의 일이다. AI에 기대지 않는 기능을 쓰던 개발자들은 UE5에 남는 것으로 보이고 Epic은 이를 바꿀 뜻이 없어 보인다
- 기사에 UE6 일정 · 채택 수치는 없다

## 다른 매체가 덧붙인 것 (확인 수준 낮음)

- Game Dev Report(11-29, 애그리게이터): C++는 밑단에 그대로 있고 게임플레이만 Verse와 Scene Graph로 옮겨 간다고 설명. Epic 글에서는 확인되지 않는 표현이다
