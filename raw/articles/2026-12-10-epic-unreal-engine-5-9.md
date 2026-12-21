---
source: "https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available"
author: "Epic Games"
published: 2026-12-10
title: "Epic Games — 언리얼 엔진 5.9 출시 + EULA 업데이트 23"
---

> 2026-12-21 작성. AI DEV RADAR(작업 6) A 분류 ingest. 구조화 발췌.
> 저작권 보호를 위해 원문 전문 대신 사실 · 논지 요약으로 보존.
> 접근 메모: WebFetch 403 → 크롬으로 Epic 공지(한국어판) 본문 전체 확인. EULA 변경 이력 페이지(https://www.unrealengine.com/eula-change-log/unreal)도 크롬으로 확인. 출시 노트 전문과 EULA 본문은 읽지 않음.

## 1. AI · Python 워크플로

- Python API 범위 확대: 오디오 · 메타사운드 · 모델링 · 피직스 · 나이아가라 · 머티리얼 · PCG · 네트워킹 · UI · 시퀀서 · 애니메이션. 스크립트를 직접 쓰거나 Unreal MCP로 AI 에이전트가 같은 API를 쓰게 할 수 있음
- **Unreal MCP (실험 단계)**: 에디터와 함께 자동 실행, 에디터를 다시 켜도 에이전트 세션 유지. 에이전트가 뷰포트 스크린샷을 보고 씬 렌더링 · 성능 프로파일링 · 게임플레이 디버깅과 테스트 · 레벨 제작을 함
- **Unreal Assistant**: 기존 Epic Developer Assistant(EDA)의 새 이름. 에디터 안에서 Claude Code · Codex · Cursor · OpenCode를 바로 씀. MCP에 연결하면 에이전트가 에디터 툴과 씬 맥락에 접근. 에이전트가 머티리얼 · 블루프린트를 고치면 딥 링크로 바뀐 노드로 이동
- **Unreal Canvas (실험 단계)**: 에디터에서 콘셉트 아트 · 이미지 · 3D 메시 · 영상 생성. 텍스트 · 레퍼런스 이미지 · 직접 만든 씬에서 시작, 구도와 카메라 시점 유지하며 반복. 뷰포트 · 시퀀스 · 에셋과 연결돼 결과를 프로젝트로 바로 가져옴. 프롬프트와 생성 그래프로 과정 추적. **사용자 자신의 API 키로 원하는 모델 연결**
- **FabToolset**(Unreal MCP): 에이전트가 Fab 카탈로그 검색, 사용자 라이브러리 탐색, 무료 · 구매 에셋을 프로젝트에 추가

## 2. 캐릭터 · 애니메이션

- MetaHuman Animator를 AI 에이전트나 Python으로 자동화 — 촬영 영상 임포트, 영상 · 뎁스 · 오디오 기반 퍼포먼스 처리, 애니메이션 익스포트. 예: "오늘 촬영한 테이크를 모두 처리해 이 메타휴먼에 적용해 줘"
- **Guided Animation 플러그인 (실험 단계)**: 시퀀서에서 AI 애니메이션 생성. 첫 포즈 생성 모델로 NVIDIA Kimodo 지원. 텍스트로 모션 스타일, 스플라인 경로, 키프레임 타깃 포즈 지정 → 생성 뒤 수작업으로 다듬음. 자체 모델 통합 가능
- 그 밖: 마커리스 모캡 기울기 보정, 스켈레탈 메시 폴리곤 유지, 애니메이션 툴 개선

## 3. 플랫폼 · 렌더링 · 버전 관리

- 웹 타깃(실험 단계): WebAssembly · WebGPU, 모바일 렌더러, 소스 빌드 · C++ 프로젝트 필요, Chrome 권장
- 가우시안 스플랫(실험 단계): PLY · SPZ 드래그로 가져오기, 클러스터 컬링 · 다이내믹 LOD, 나이아가라 지원
- 나나이트 컬링 개선, Dynamic Wind(실험 단계)
- **Lore 플러그인(실험 단계)**: Epic 오픈소스 버전 관리 Lore를 에디터에서. AI 에이전트로 변경 관리 · 소스 컨트롤 자동화
- Epic 공지 문장: 일부 기능은 베타 또는 실험 단계로 실제 제작에 맞지 않을 수 있음

## 4. EULA 업데이트 23 (2026-12-10, 변경 이력 페이지 기준)

- 엔진(Licensed Technology)을 소스 코드 형태로 누구에게나 배포 허용 — 계약서 사본 동봉 조건
- "Engine Tools" → "Engine Products", Epic 채널 밖 배포 허용(포크 고지 · Release Form 조건)
- 공개 배포한 수정 코드는 Epic에 라이선스(기존 "Contributions" 대체)
- **Seat 구독 매출 기준 \$1,000,000 → \$10,000,000**. "Non-Engine Products" → "Linear Products", 이것만 만드는 사용자는 Seat 예외
- 로열티 계산 대상 매출 확대(라이선시 자체 호스팅 환경 매출 포함), "Ports" 정의 확대
- "Launch Everywhere with Epic" 조항 삭제, Epic 로열티 감면 프로그램 조건으로 대체
- **AI 에이전트를 통한 엔진 사용 허용 — 에이전트의 행위 책임은 라이선시**

## 5. 바로 앞 EULA 업데이트 (같은 변경 이력 페이지)

- 업데이트 22 (2026-10-30): 엔진을 생성형 AI의 학습 · 프롬프트 입력으로 쓰는 것을 막던 6(e) 제한 삭제. MetaHuman 캐릭터 · 애니메이션 커브로 데이터베이스를 만들거나 AI · ML을 학습 · 시험하는 것을 막던 제한도 삭제
- 업데이트 21 (2025-06-03): MetaHuman을 AI 등에 쓰는 제한 추가 / 업데이트 20 (2024-10-01): 생성형 AI 학습 · 프롬프트 입력 금지 명문화 — 즉 2년 만에 금지 → 해제 → 에이전트 사용 명시 허용으로 돌아섬

## 6. 2차 보도 (확인용)

- 80.lv 2026-12-11 기사(https://80.lv/articles/unreal-engine-5-9-is-here-with-ai-tools-browser-builds-new-license)가 같은 내용을 다룸. 사실 확인은 Epic 원문으로만 함
