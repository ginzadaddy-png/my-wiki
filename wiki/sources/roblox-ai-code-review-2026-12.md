---
title: "Roblox — AI가 주 3만 건 코드 리뷰, 병합 PR의 15%는 스스로 승인"
type: source-summary
source_url: "https://about.roblox.com/newsroom/2026/12/how-roblox-uses-ai-to-review-30000-code-changes-a-week"
source_author: "Kushan Mehta · Andrew Swerdlow · Sepideh Setayeshfar · David Rahn (Roblox)"
source_published: 2026-12-14
sources: []
related: ["[[roblox|Roblox]]", "[[ai-gamedev|게임 개발에서의 생성형 AI]]", "[[ai-dev-tool-landscape|AI 개발 도구 지형]]", "[[dev-org-structure|개발 조직 구조]]"]
created: 2026-12-21
updated: 2026-12-21
confidence: medium
---

**원문**: [How Roblox Uses AI to Review 30,000 Code Changes a Week](https://about.roblox.com/newsroom/2026/12/how-roblox-uses-ai-to-review-30000-code-changes-a-week) · [Part 2: How We Build, Verify, and Scale the Code Review Agent](https://about.roblox.com/newsroom/2026/12/part-2-how-we-build-verify-and-scale-the-code-review-agent) — Roblox Engineering, Kushan Mehta 외 3인, 2026-12-14

[[roblox|Roblox]]가 사내 코드 리뷰를 AI 에이전트에 맡긴 결과를 숫자로 공개했다. 출발점은 이렇다 — **코딩 에이전트로 코드 쓰기가 싸지자 병목이 "어떤 변경을 믿을지"로 옮겨 갔다.**

## 수치 (회사 내부 지표)

| 지표 | 값 |
|---|---|
| 주간 리뷰 | 3만 건 이상 (저장소 수천 개) |
| 누적 | PR 40만 건 이상 |
| 스스로 승인해 병합된 PR | 지난 한 달 병합 PR의 **15% 이상** |
| 엔지니어가 지적을 받아 고친 비율 | 출시 때 24% → **77%** |
| "깨끗하다" 판정이 뒤집히지 않은 비율 | 92% |
| 리뷰당 비용 · 중앙값 지연 | 86% 넘게 감소 · 3배 개선 |
| PR당 리뷰 코멘트 | 전년 대비 59% 증가, 실행할 만한 지적의 약 3분의 2가 에이전트 몫 |

## 어떻게 믿게 만들었나

- **규칙을 한 파일에 몰지 않는다.** 엔지니어가 "이런 코드 패턴 → 이런 장애"를 자연어로 적고, 맞는 규칙마다 따로 도는 서브에이전트가 검사한다. 규칙 수십 개를 한 프롬프트에 넣으면 모델 주의가 흩어진다는 이유
- **다른 회사 모델 둘 이상이 교차 검증한다.** 코드를 쓴 세션과 분리해, 서로 다른 제공사 모델 최소 2개가 후보 지적을 확인한다. "자기 출력을 리뷰하는 모델은 같은 맹점을 물려받는다"
- **자율 승인은 좁게 시작했다.** 7월 저위험 변경부터, 저장소가 직접 선택. 정책 범위 안 · 테스트 통과 · 미해결 지적 0 · 신뢰도와 위험 기준 충족을 모두 만족해야 한다. 정책 · 브랜치 보호 · 즉시 차단 스위치는 모델 밖의 결정적 코드가 지킨다
- **바꾸기 전에 시험한다.** 모델 교체나 프롬프트 수정마다 과거 PR 600건 이상(결함 약 500 · 깨끗한 변경 100 이상)으로 먼저 평가한다

> 💡 **핵심 인사이트:** 코딩 에이전트를 들인 팀이 다음에 막히는 곳은 리뷰다. Roblox의 답은 사람을 더 넣는 것이 아니라 **"무엇을 기계가 혼자 통과시켜도 되는지"를 팀이 코드로 정해 두는 것**이었다. 77%라는 수용률보다 눈여겨볼 것은 24%에서 출발했다는 점이다 — 출시 초기에는 지적 네 개 중 셋을 사람이 받아들이지 않았다. 규칙과 평가 세트를 쌓는 데 시간이 들었다는 뜻이다.

## 약점과 한계 (비판적 읽기)

- **모든 수치가 회사 자체 측정이다.** 외부 검증이 없고, 지표마다 기간이 다르다(주간 · 한 달 · 석 달). 오탐률과 사고 사례는 내놓지 않았다
- **"92%"는 나중에 아무도 못 찾은 비율이다.** 사람 · 다른 에이전트 · 자동화가 문제를 찾지 못했다는 뜻이지 문제가 없었다는 뜻은 아니다
- **비교 대상이 비어 있다.** 상용 도구보다 낫다고 하지만 점수도 도구 이름도 없다. 쓰는 모델과 제공사도 밝히지 않았다
- **게임 제작 코드가 아니다.** 플랫폼 백엔드 · 서비스 코드 리뷰이고 크리에이터용 Studio 도구가 아니다. 게임 클라이언트 · 엔진 코드나 아트 에셋 검수에 그대로 옮길 수 있는지는 알 수 없다
- **채용 · 홍보 성격의 엔지니어링 블로그다.** 같은 주 Roblox는 AI 회사 인수 소식도 냈다

## 기존 위키 연결

- [[ai-gamedev]] — 「코드 리뷰가 다음 병목이다」 절 추가
- [[roblox]] — 플랫폼 운영 쪽 AI 도입 사례
- [[ai-dev-tool-landscape]] — QA · 빌드 · 운영 흐름
