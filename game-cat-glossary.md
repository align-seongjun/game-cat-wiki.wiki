# game-cat 용어 사전

> 최초 작성일: 2026-09-24
> **참조 문서** — 모르는 용어가 나오면 연다.

## 도메인 용어

| 용어 | 설명 |
|------|------|
| 캐주얼 모드 | 1인, 주인 없음, 승패 없이 파손 점수만 쌓는 튜토리얼 겸 샌드박스. [FR-GC-001](game-cat-requirements#전체-개요모드-구조) |
| 추격전 모드 | 1인 + 주인 AI. [FR-GC-001](game-cat-requirements#전체-개요모드-구조) |
| 멀티플레이 모드 | N명 비대칭(고양이팀 vs 사람 주인). [FR-GC-001](game-cat-requirements#전체-개요모드-구조) |
| 할퀴기(Swipe) | 즉시 판정 파손 액션. |
| 긁기(Scratch) | 지속 판정(채널링) 파손 액션. |
| 물어뜯기(Chew) | 소음 적은 파손 액션(전선·잎사귀 등). |
| 경계 게이지 | 파손 속도가 임계치를 넘으면 발동하는 주인 버프 — 캐치업 밸런스 장치. [FR-GC-025](game-cat-requirements#주인-감지이동포획) |
| 위험 보너스 | 주인 감지범위 내에서 파손하면 붙는 점수 배수(x1.5~2). 캐주얼 모드에는 없음. [FR-GC-041](game-cat-requirements#승리조건점수-배점) |
| SofaUnderGap | 소파 다리 밑 크롤 공간 트리거 이름(코드상 오브젝트 이름과 동일). |

## 기술 용어

| 용어 | 설명 |
|------|------|
| LevelBootstrap | 씬 로드 시 방의 모든 오브젝트를 코드로 생성하는 컴포넌트. [ADR-003](adr-003-절차적-레벨-부트스트랩) |
| Unity MCP | `com.ivanmurzak.unity.mcp` — Claude Code가 Unity 에디터에 직접 접속해 씬 조작·스크립트 실행이 가능하게 하는 MCP 서버. [ADR-002](adr-002-unity-mcp-로컬-연결) |
| NarrowGapVolume | 좁은 틈(캣플랩 등) 트리거 컴포넌트 — 진입 시 CharacterController 높이를 축소한다. |
