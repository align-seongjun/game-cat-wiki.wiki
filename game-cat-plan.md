# game-cat — 개발 계획

> 최초 작성일: 2026-09-24
> 현재 Phase는 [진행 상태](progress)가 알려준다.

## Phase 목록

| Phase | 제목 | 목표 |
|---|---|---|
| 0 | [프로젝트 셋업](game-cat-plan-phase-0) | Unity 프로젝트 스캐폴드 + 로컬 Unity MCP 연결까지, 이후 Phase가 agentdesk(기획→개발→QA) 파이프라인으로 돌아갈 수 있는 상태 만들기 |
| 1 | [캐주얼 솔로 모드 프로토타입](game-cat-plan-phase-1) | 3모드 중 캐주얼(주인 없음) 하나를 거실 1개 규모로 끝까지 플레이 가능하게 구현 |
| 2 | [고양이 캐릭터 에셋 확보](game-cat-plan-phase-2) | 프리미티브 캡슐로 서 있는 플레이어를 실제 고양이 모델/애니메이션으로 교체 |
| 3 | [추격전 모드](game-cat-plan-phase-3) | 주인 AI 추가, 맵을 6방 허브앤스포크로 확장 |
| 4 | [멀티플레이](game-cat-plan-phase-4) | 주인을 AI에서 사람으로 교체, 네트워킹 |

## 주요 기술 리스크

| 리스크 | 내용 | 대응 |
|---|---|---|
| 절차적 레벨 생성이 6방 규모에서도 유지 가능한가 | [ADR-003](adr-003-절차적-레벨-부트스트랩) 미결 항목 — 코드 한 파일이 비대해질 수 있음 | Phase 3 착수 시 씬 에디터 배치 전환 여부 재검토 |
| 멀티플레이 네트워킹 방식 미정 | P2P vs 서버, 플랫폼 타겟 모두 미결([요구사항](game-cat-requirements#전체-개요모드-구조)) | Phase 4 착수 시 확정 |
| 고양이 캐릭터 에셋의 리깅이 커스텀 액션(등반·좁은 틈 축소)과 맞는가 | 기존 CharacterController 기반 로직(높이 축소 등)과 에셋의 애니메이션 리그가 충돌할 수 있음 | Phase 2에서 에셋 선정 시 검증 |

## 패키지·디렉토리 구조

```
game-cat-unity/
  Assets/
    Scripts/         # 게임플레이 코드 (LevelBootstrap, CatController 등)
    Scenes/           # CasualSolo.unity — Bootstrap 컴포넌트만 존재
    Models/<카테고리>/ # Blender 제작 FBX (Furniture 등)
    Plugins/NuGet/    # Unity MCP 패키지 의존성
  Packages/manifest.json  # com.ivanmurzak.unity.mcp (OpenUPM)
  .mcp.json           # Claude Code용 Unity MCP 연결 설정 (로컬)
```
