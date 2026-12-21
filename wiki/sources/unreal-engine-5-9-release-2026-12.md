---
title: "Epic — 언리얼 엔진 5.9 출시: 에디터에 AI 에이전트를 붙이고 EULA가 에이전트 사용을 허용"
type: source-summary
source_url: "https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available"
source_author: "Epic Games"
source_published: 2026-12-10
sources: []
related: ["[[unreal-engine-5|Unreal Engine 5]]", "[[epic-games|Epic Games]]", "[[ai-gamedev|게임 개발에서의 생성형 AI]]", "[[ai-asset-pipeline|AI 게임 에셋 산업화 파이프라인]]", "[[ai-dev-tool-landscape|AI 개발 도구 지형]]", "[[unreal-engine-6-blueprints-update-2026-11]]"]
created: 2026-12-21
updated: 2026-12-21
confidence: high
---

**원문**: [언리얼 엔진 5.9가 출시되었습니다!](https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available) — Epic Games, 2026-12-10. 라이선스 변경은 [EULA 변경 이력](https://www.unrealengine.com/eula-change-log/unreal) 업데이트 23 · 22에서 가져왔다

11월 Epic이 "UE6용 AI 도구를 UE 5.9부터 넣는다"고 한 약속([[unreal-engine-6-blueprints-update-2026-11]])이 실제로 나왔다. 기능과 계약이 같은 날 함께 바뀌었다.

## 1. 에디터 안의 AI 에이전트

- **Unreal Assistant** — 옛 Epic Developer Assistant. 에디터 안에서 Claude Code · Codex · Cursor · OpenCode를 바로 쓴다. 에이전트가 머티리얼이나 블루프린트를 고치면 바뀐 노드로 바로 이동하는 링크를 준다
- **Unreal MCP (실험)** — 에디터와 함께 켜지고 재시작해도 세션이 이어진다. 에이전트가 뷰포트 스크린샷을 보면서 렌더링 · 성능 측정 · 게임플레이 디버깅과 테스트 · 레벨 제작을 한다. Python API가 오디오부터 애니메이션까지 넓어져 에이전트가 같은 API를 쓴다
- **FabToolset** — 에이전트가 Fab 카탈로그를 찾아 무료 · 구매 에셋을 프로젝트에 넣는다
- **Lore 플러그인 (실험)** — Epic의 오픈소스 버전 관리를 에디터에서 쓰고, 소스 컨트롤 작업을 에이전트에 맡긴다

## 2. 에디터 안의 생성 도구

- **Unreal Canvas (실험)** — 콘셉트 아트 · 이미지 · 3D 메시 · 영상을 에디터에서 만들고 프로젝트로 바로 가져온다. 구도와 카메라를 유지하며 반복하고, 프롬프트와 생성 그래프로 과정을 남긴다. **모델은 사용자가 자기 API 키로 고른다**
- **Guided Animation (실험)** — 시퀀서에서 텍스트 · 경로 · 키 포즈로 애니메이션을 생성한다. 첫 모델은 NVIDIA Kimodo, 자체 모델도 붙일 수 있다
- MetaHuman Animator 처리(촬영본 임포트 → 애니메이션 적용)를 에이전트나 Python으로 자동화

## 3. EULA — 2년 만에 금지에서 허용으로

| 시점 | EULA | AI 관련 내용 |
|---|---|---|
| 2024-10 | 업데이트 20 | 엔진을 생성형 AI 학습 · 프롬프트 입력으로 쓰는 것을 명시적으로 금지 |
| 2025-06 | 업데이트 21 | MetaHuman을 AI에 쓰는 것도 제한 |
| 2026-10-30 | 업데이트 22 | 위 두 제한 삭제 |
| 2026-12-10 | 업데이트 23 | **AI 에이전트를 통한 엔진 사용 허용 — 에이전트의 행위는 라이선시 책임** |

같은 업데이트 23에서 AI 밖의 변화도 크다. 엔진 소스를 계약서를 붙여 누구에게나 배포할 수 있고, **Seat 구독이 필요한 매출 기준이 \$100만에서 \$1,000만으로** 올랐다. 반면 로열티 계산에 라이선시가 직접 호스팅하는 환경의 매출까지 넣었다.

> 💡 **핵심 인사이트:** 엔진 회사가 "에이전트가 한 일은 당신 책임"이라고 계약에 적었다. 스튜디오는 이제 *쓸지 말지*보다 **누가 어떤 권한으로 에이전트를 돌리고 결과를 누가 검수하는지**를 먼저 정해야 한다. Canvas가 모델을 사용자 API 키로 붙이게 한 것도 같은 방향이다 — 어떤 모델로 무엇을 만들었는지의 책임이 스튜디오에 남는다.

## 약점과 한계 (비판적 읽기)

- **핵심 기능 대부분이 실험 단계다.** MCP · Canvas · Guided Animation · Lore · 웹 빌드 모두 그렇고, Epic도 실제 제작에 맞지 않을 수 있다고 적었다
- **효과를 보여 주는 숫자가 없다.** 에이전트가 레벨 제작이나 디버깅을 얼마나 잘하는지, 시간을 얼마나 줄이는지 사례 · 수치가 공지에 없다
- **EULA는 변경 이력 요약만 읽었다.** 본문 조항, 특히 "에이전트 행위 책임"의 범위와 로열티 대상 매출 확대의 세부는 확인하지 않았다. Epic 스스로 요약이 모든 변경을 담지 않는다고 적었다
- **Epic은 당사자다.** UE6 이전 비용을 AI로 낮추겠다는 회사가 자기 AI 도구를 소개하는 글이다
- 2차 보도(80.lv)가 적은 일부 세부(MetaHuman 자동화 범위 등)는 Epic 원문 기준으로만 옮겼다

## 기존 위키 연결

- [[unreal-engine-5]] — 「UE6 로드맵」 아래 UE 5.9 소절 추가
- [[ai-gamedev]] — 엔진 계약이 에이전트 사용을 명시한 사례
- [[ai-asset-pipeline]] — 엔진 안으로 들어온 생성 도구(Canvas · Guided Animation)
- [[ai-dev-tool-landscape]] — 엔진 통합 표
