---
title: "AI 개발 도구 지형"
type: concept
sources: ["[[unreal-engine-5-9-release-2026-12]]", "[[roblox-ai-code-review-2026-12]]"]
related: ["[[ai-gamedev|게임 개발에서의 생성형 AI]]", "[[ai-asset-pipeline|AI 게임 에셋 산업화 파이프라인]]", "[[ai-disclosure-player-sentiment|AI 디스클로저 플레이어 정서]]", "[[unreal-engine-5|Unreal Engine 5]]", "[[unity-engine|Unity 엔진]]", "[[roblox|Roblox]]"]
created: 2026-12-21
updated: 2026-12-21
confidence: medium
---

게임을 만드는 데 쓰는 AI 도구 — 엔진에 들어오는 에이전트, 코딩 에이전트, 아트 생성기, QA · 빌드 자동화 — 의 출시 소식을 분야별로 모은 표다. 매주 갱신하고, 맨 위 「지금 흐름」에 표에서 읽히는 방향을 먼저 적는다. 산업 · 조직 · 노동 쪽 이야기는 [[ai-gamedev|게임 개발에서의 생성형 AI]], 아트 파이프라인 설계는 [[ai-asset-pipeline|AI 게임 에셋 산업화 파이프라인]]에서 다룬다.

## 지금 흐름 (2026-12-21 기준)

1. **엔진이 코딩 에이전트의 작업대가 됐다.** UE 5.9와 Unity 6.7 LTS가 같은 주에 에이전트를 에디터와 CLI로 불러들였다. Epic은 계약에 "에이전트가 한 일은 라이선시 책임"이라는 조항까지 넣었다 ([[unreal-engine-5-9-release-2026-12|UE 5.9 출시]])
2. **에이전트는 더 오래, 여럿이 함께 일한다.** Codex는 요청 하나를 하루 넘게 붙잡고, Cursor는 팀이 같은 에이전트를 채팅방에서 함께 조종하게 했다. 사람이 할 일은 한 줄씩 시키는 것에서 범위와 권한을 정하는 쪽으로 옮겨 간다
3. **병목이 리뷰와 검증으로 옮겨 간다.** Roblox는 병합 PR의 15% 이상을 에이전트가 스스로 승인하게 했고([[roblox-ai-code-review-2026-12|Roblox AI 코드 리뷰]]), Copilot은 리뷰 지적을 심각도로 거르게 했으며, Devin은 Xbox 빌드 뒤 무엇을 어디서 검증했는지 보고한다
4. **생성은 "참조로 맞추기"와 "바로 쓸 수 있는 형태"로 간다.** 레이어 분리 · 투명 배경 · SVG 출력, 참조 수십 개를 받는 영상 모델, 사진에서 타일링 PBR 머티리얼. 생성 뒤 손으로 고치는 단계를 줄이려는 방향이다
5. **출처 표시가 기본값이 돼 간다.** Google은 새 이미지 모델의 모든 출력에 워터마크와 C2PA 자격증명을 넣고, 이를 확인하는 도구도 냈다. 플레이어 쪽 반응은 [[ai-disclosure-player-sentiment|AI 디스클로저 플레이어 정서]] 참조

## 아트 — 이미지 · 영상 · 3D

| 날짜 | 도구 · 발표 | 무엇이 바뀌나 | 원문 |
|---|---|---|---|
| 2026-12-09 | FLUX 3.1 Video (Black Forest Labs) | 이미지 · 영상 · 오디오 참조를 한 요청에 섞어 소리 있는 5–20초 영상을 만든다. 영상 편집 모드 포함. Design Arena 참조 → 영상 부문 1위는 벤더 발표 | <a href="https://bfl.ai/blog/flux-3-1-video">출처</a> |
| 2026-12-08 | Nano Banana 3 (Google) | 이미지를 배경 · 객체 · 텍스트 레이어로 나누고 투명 배경으로 뽑는다. API에서는 SVG 출력, 4K · 8K 업스케일. 모든 출력에 SynthID 워터마크와 C2PA 자격증명 | <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/">출처</a> |
| 2026-12-07 | HappyWan (Higgsfield 입점) | 2–45초 영상, 참조 이미지 50 · 영상 10 · 오디오 10개, 기존 영상 고치기와 이어 붙이기. 유통 플랫폼의 글이며 모델 개발사의 원 발표는 확인하지 못했다 | <a href="https://higgsfield.ai/blog/happy-wan-on-higgsfield">출처</a> |

## DCC · 툴

| 날짜 | 도구 · 발표 | 무엇이 바뀌나 | 원문 |
|---|---|---|---|
| 2026-12-08 | Musa (Vividis) | 사진 한 장에서 4K 타일링 PBR 머티리얼(베이스 컬러 · 러프니스 · 노멀 · 하이트 · AO)을 만든다. Cinema 4D · Blender · 3ds Max 플러그인과 Unreal용 단독판. 로컬 실행은 RTX 8GB 이상, \$249 | <a href="https://musa.vividis.net/">출처</a> |

## 엔진 통합

| 날짜 | 도구 · 발표 | 무엇이 바뀌나 | 원문 |
|---|---|---|---|
| 2026-12-10 | Unreal Engine 5.9 | 에디터 안에서 Claude Code · Codex · Cursor를 쓰고, MCP로 에이전트가 레벨 제작 · 디버깅을 한다. Canvas로 이미지 · 메시 · 영상 생성(실험). EULA가 에이전트 사용을 허용하고 책임은 라이선시에게. 상세 [[unreal-engine-5-9-release-2026-12]] | <a href="https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available">출처</a> |
| 2026-12-09 | Unity 6.7 LTS | Unity CLI로 코딩 에이전트가 프로젝트 안에서 직접 작업한다. 학습 모델로 텍스처를 압축하는 Neural Texture Compression. Unity 6의 마지막 LTS(2년 지원), CoreCLR 기반 Unity 7은 2027년 초 | <a href="https://unity.com/blog/unity-6.7-lts-is-now-available">출처</a> |

## 코딩 · 개발 에이전트

| 날짜 | 도구 · 발표 | 무엇이 바뀌나 | 원문 |
|---|---|---|---|
| 2026-12-11 | GPT-6.3 Astra · Codex persistent mode (OpenAI) | 요청 하나를 몇 시간에서 하루 넘게 혼자 이어 간다. 소개 예시에 셰이더를 DirectX · Vulkan에서 Metal로 옮기는 도구, 플레이스루 수천 번 시뮬레이션이 나온다. API 가격은 그대로. 벤치마크 수치는 벤더 발표 | <a href="https://openai.com/index/introducing-gpt-6-3-astra/">출처</a> |
| 2026-12-10 | GitHub Copilot — Programmatic tool calling (프리뷰) | 모델이 짧은 JavaScript를 써서 도구 호출을 묶어 실행한다. 반복과 큰 출력 거르기를 한 번에 처리하고, 권한 · 샌드박스 설정은 그대로 적용 | <a href="https://github.blog/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/">출처</a> |
| 2026-12-08 | Google Antigravity + Nano Banana 3 | 코딩 에이전트가 이미지 서브에이전트를 불러 투명 배경 2D 게임 스프라이트 · 아이콘을 프로젝트 폴더에 바로 만든다 | <a href="https://antigravity.google/blog/nano-banana-3/">출처</a> |
| 2026-12-07 | Cursor — Multiplayer Agents | Slack · Teams · GitHub PR에서 팀원들이 같은 클라우드 에이전트를 함께 조종한다. 팀 서비스 계정으로 돌고 개인 시크릿 · 파일은 불러오지 않는다 | <a href="https://cursor.com/changelog/multiplayer-slack">출처</a> |
| 2026-12-07 | Copilot in Visual Studio 11월 업데이트 | 크래시 덤프를 AI로 분석하고, Git 충돌을 근거와 함께 자동 해결하며, 큰 PR을 묶음으로 나눠 보여 준다. Visual Studio 2026 필요 | <a href="https://github.blog/changelog/2026-12-07-github-copilot-in-visual-studio-november-update-2/">출처</a> |

## 게임플레이 AI · UGC

| 날짜 | 도구 · 발표 | 무엇이 바뀌나 | 원문 |
|---|---|---|---|
| 2026-12-18 | Roblox — Customuse · Flowstate 인수 | AI 3D 에셋 플랫폼 Customuse의 에이전트 워크플로를 Studio · Build에 MCP로 붙일 예정. 상위 100개 게임 제작자의 80% 이상이 AI 도구를 쓴다는 것은 회사 발표 | <a href="https://about.roblox.com/newsroom/2026/12/roblox-expands-ai-capabilities-through-acquisition-of-customuse-and-flowstate">출처</a> |
| 2026-12-11 | 넥슨 메이플스토리 월드 「휙」 국내 시범 | 기획 · 개발 · 리소스 · 테스트를 맡은 AI 팀장 4종에게 메신저로 지시해 게임과 웹툰을 만든다. 시범 기간 제작은 선정 크리에이터만, 2027년 4월 전체 개방 예정. 회사 보도자료 기반 기사 | <a href="https://www.inven.co.kr/webzine/news/?news=324511">출처</a> |
| 2026-12-10 | Google Playground 확대 | 설명만으로 게임을 만드는 브라우저 도구가 30개국 이상 · 40개 이상 언어로 넓어졌다. 링크 공유와 리더보드 지원 | <a href="https://blog.google/innovation-and-ai/technology/ai/playground-expansion/">출처</a> |

## 사운드 · 보이스 · 로컬라이즈

| 날짜 | 도구 · 발표 | 무엇이 바뀌나 | 원문 |
|---|---|---|---|
| — | 이번 주 해당 없음 | — | — |

## QA · 빌드 · 운영

| 날짜 | 도구 · 발표 | 무엇이 바뀌나 | 원문 |
|---|---|---|---|
| 2026-12-14 | Roblox AI 코드 리뷰 | 사내 코드 리뷰 주 3만 건 이상, 지난 한 달 병합 PR의 15% 이상을 에이전트가 스스로 승인. 수치는 회사 자체 측정. 상세 [[roblox-ai-code-review-2026-12]] | <a href="https://about.roblox.com/newsroom/2026/12/how-roblox-uses-ai-to-review-30000-code-changes-a-week">출처</a> |
| 2026-12-10 | SynthID Detector + C2PA (Google) | 이미지 · 영상 · 오디오의 SynthID 워터마크와 C2PA 자격증명을 함께 확인한다. 이미지용 Verify AI API 정식 출시. AI 에셋 출처를 점검하는 수단 | <a href="https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/">출처</a> |
| 2026-12-09 | Copilot 코드 리뷰 — 심각도 필터 정식 | 전체 · 중간 이상 · 높음만 중 골라 사소한 리뷰 지적을 줄인다. 저장소 관리자 설정 | <a href="https://github.blog/changelog/2026-12-09-filter-comments-by-severity-in-copilot-code-review-ga/">출처</a> |
| 2026-12-08 | Devin — Xbox Development 플러그인 (Cognition) | Xbox · GDK 프로젝트의 설정 · 빌드 · 테스트 · 문제 해결을 에이전트 스킬로 묶었다. 원 발표는 X 게시물이라 Devin 릴리스 노트로 확인 | <a href="https://docs.devin.ai/release-notes/overview">출처</a> |

## 이 표를 읽을 때

- 출시 소식을 모은 표라 **실제로 쓸 만한지는 따로 시험해야 한다.** 벤더가 낸 벤치마크와 사용자 수는 그대로 옮기고 "벤더 발표"로 표시했다
- 실험 · 프리뷰 단계 기능이 많다. 날짜는 원 발표일 기준
- 표는 최근 6개월만 남기고, 오래된 행은 「지금 흐름」에 접어 넣는다
