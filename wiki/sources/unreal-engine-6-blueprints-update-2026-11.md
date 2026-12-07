---
title: "Epic — UE6에서 Blueprint·Actor 프레임워크 제외, 변환은 AI에 맡긴다 (2026-11)"
type: source-summary
source_url: "https://www.unrealengine.com/news/an-update-on-blueprints-and-the-path-to-ue6"
source_author: "Marcus Wassmer (Epic Games)"
source_published: 2026-11-20
sources: []
related: ["[[unreal-engine-5|Unreal Engine 5]]", "[[epic-games|Epic Games]]", "[[designer-empowerment|디자이너 도구화]]", "[[proprietary-engine-vs-ue5|자체 엔진 vs UE5 의사결정 매트릭스]]", "[[proprietary-engine-strategy|독자 엔진 전략]]", "[[ai-gamedev|게임 개발에서의 생성형 AI]]", "[[clair-obscur-expedition-33|클레르 옵스퀴르: 33원정대]]", "[[sandfall-interactive|샌드폴 인터랙티브]]", "[[fortnite|Fortnite]]", "[[unreal-engine-6-roadmap-2026-06]]"]
created: 2026-11-30
updated: 2026-11-30
confidence: medium
---

**원문**: [블루프린트 지원과 UE6 전환 계획 업데이트](https://www.unrealengine.com/news/an-update-on-blueprints-and-the-path-to-ue6) — Epic Games, Marcus Wassmer, 2026-11-20. 업계 반응은 [Game Developer 기사](https://www.gamedeveloper.com/programming/unreal-engine-6-to-remove-blueprints-and-actor-gameplay-framework-from-the-beginning) (Imran Khan, 2026-11-24)에서 가져왔다

6월 로드맵([[unreal-engine-6-roadmap-2026-06]])을 다섯 달 만에 고친 글이다. 6월에는 Blueprint와 Actor 프레임워크를 **UE6 초기에는 남겨 두고 천천히 없앤다**고 했다. 이번에는 **얼리 액세스부터 아예 넣지 않는다**고 한다.

## 1. 무엇이 바뀌었나

| | 6월 로드맵 | 11월 업데이트 |
|---|---|---|
| Blueprint · Actor | UE6 얼리 액세스와 6.0에서 함께 지원, 이후 폐기 | **얼리 액세스부터 미포함** |
| 게임플레이 구현 | Verse가 주 언어, 기존 방식 병행 | Scene Graph 위에서 Verse만 |
| UE5 → UE6 이전 | 단계적으로 올림, 변환 도구 제공 | **AI가 변환** — 크게 돕거나 전부 자동 |
| 일정 | 2027년 말 얼리 액세스 | "예정대로, 또는 더 일찍" |

## 2. Epic이 댄 근거 둘

1. **AI 비용이 내려간다.** 같은 일을 AI로 하는 비용이 해마다 전년의 13분의 1로 떨어져 왔다. 게임을 변환하는 일의 복잡도는 그대로이므로 UE 6.0이 나올 무렵에는 싸게 변환할 수 있다는 예상이다
2. **Fortnite로 해 봤다.** 2주 전 AI로 배틀로얄의 Blueprint 2만 개 이상을 Verse로 옮겼다. 몇 년 걸릴 것으로 봤던 일이다. Verse 코드 약 300만 줄짜리 프로토타입이 돌아가고, **성능 · 메모리 · 구조는 지금 검증하는 중**이다

## 3. UE5에 남는 길

- UE5에 남을지는 개발자가 고른다고 적었다
- UE6용 AI 도구를 UE 5.9부터 UE5에 넣는다 — Python 스크립팅 범위 확대, MCP 연결 개선(원하는 모델을 에디터에 붙임), 웹을 대상 플랫폼으로 지원, Unreal Canvas
- Epic은 UE 5.9 개발의 상당 부분, 특히 웹 플랫폼 작업 대부분에 AI 에이전트를 썼다고 밝힌다
- UE6 개발 중에도 UE5의 "특정 기능"은 계속 개발 · 수정 · 지원한다. 범위와 기한은 없다

## 4. 업계 반응 (Game Developer)

- [[sandfall-interactive|Sandfall]]이 "95%를 Blueprint로" 만들었다고 밝힌 [[clair-obscur-expedition-33|33원정대]]가 타격을 받는 쪽의 예로 다시 불려 나왔다
- 전 Valve 작가 Chet Faliszek: 직군마다 개발의 일부를 직접 쥘 수 있던 것이 프롬프트 방식에서는 손을 떠난다. 자기 팀은 UE5에 남는다
- 필자 평가: AI에 기대지 않는 기능을 쓰던 개발자들은 UE5에 남는 분위기이고 Epic은 이를 바꿀 뜻이 없어 보인다

> ⚠️ 모순: 위키의 6월 소스([[unreal-engine-6-roadmap-2026-06]])는 "초기 UE6엔 유지 — 즉시 제거 아님"이라고 적었다. 이 글이 그 계획을 공식으로 뒤집었다. [[unreal-engine-5|UE5]] 페이지가 장기 우려로 적어 둔 "Blueprint 95% 모델의 폐기"가 UE6 첫 버전의 사실이 됐다.

> 💡 **핵심 인사이트 — 없어지는 것은 도구 하나가 아니라 "프로그래머가 아닌 사람이 로직을 직접 고치는 길"이다.** [[designer-empowerment|디자이너 도구화]]가 Blueprint에서 본 가치는 디자이너가 프로그래머를 기다리지 않고 눈으로 보며 고친다는 점이었다. Epic의 답은 그 자리를 Verse와 AI가 메운다는 것이다. Faliszek의 반론은 정확히 여기를 찌른다 — 프롬프트로 시키는 것과 노드를 직접 잇는 것은 **누가 결과를 쥐고 있는가**가 다르다. 한편 Epic은 UE5에도 같은 AI 도구를 넣겠다고 했으므로, 스튜디오가 당장 골라야 하는 것은 "AI를 쓰느냐"가 아니라 **"Blueprint로 쌓은 것을 들고 언제까지 UE5에 머무느냐"**다.

## 약점과 한계 (비판적 읽기)

- **근거가 된 실험이 끝나지 않았다.** Fortnite 프로토타입은 "돌아간다"까지만 확인됐다. 성능 · 메모리 · 구조 검증은 진행 중이라고 Epic 스스로 적었다. 계획을 바꾼 근거가 2주 된 실험이다
- **Fortnite는 가장 유리한 사례다.** Epic이 엔진과 게임을 모두 만들었고 Verse와 UEFN을 여러 해 써 온 팀이다. 엔진을 고치지 않고 쓰는 외부 스튜디오, 특히 마켓플레이스 플러그인과 C++가 섞인 프로젝트에서 같은 결과가 나올지는 보여 주지 않았다
- **"13분의 1"은 출처 없는 수치다.** 무엇의 비용을 어떻게 쟀는지 없다. 그 추세가 이어진다는 것은 가정이다
- **빠진 것이 많다.** 변환 도구가 언제 나오고 얼마인지, UE5를 언제까지 지원하는지, "특정 기능"이 무엇인지, C++가 어떻게 되는지가 글에 없다. C++가 밑단에 남는다는 설명은 2차 매체에만 있고 Epic 글에서 확인되지 않는다
- **다섯 달 만에 뒤집었다.** 6월 계획을 보고 일정을 짠 스튜디오가 있었을 것이다. 이번 계획도 다시 바뀔 수 있다는 뜻이므로 이 글의 약속을 그대로 일정에 넣기 어렵다
- **업계 반응은 두 사람이다.** Sandfall은 이번 발표에 한 말이 아니라 과거 발언을 기사가 끌어온 것이고, Faliszek은 소셜 미디어 글을 기사가 풀어 옮겼다. UE5에 남는 스튜디오가 얼마나 되는지 수치는 없다
- **Epic은 당사자다.** AI 우선 사업 모델을 밝힌 회사가 자기 엔진의 전환 비용을 낙관하는 글이다
- GamesIndustry.biz의 같은 날 보도는 제목만 확인했다

## 기존 위키 연결

- [[unreal-engine-6-roadmap-2026-06]] — 이 글이 고친 6월 로드맵
- [[unreal-engine-5]] — 「UE6 로드맵」 절 갱신
- [[designer-empowerment]] — Blueprint에 기댄 도구화 모델의 앞날
- [[proprietary-engine-vs-ue5]] — 서드파티 엔진의 "남이 방향을 바꾼다"는 위험이 실제로 일어난 사례
- [[ai-gamedev]] — 엔진 회사가 이전 비용을 AI에 맡기겠다고 한 첫 사례
