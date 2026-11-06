# game-cat — 아키텍처

> 최초 작성일: 2026-09-24
> **참조 문서** — 처음부터 다 읽지 않는다. 지금 Phase 계획의 "이 Phase에서 볼 문서"가 가리키는 절만 연다. 결정 이유는 [ADR](adr-index).

**목차**: [엔진·플랫폼](#엔진플랫폼) · [개발 도구(Unity MCP·Blender MCP)](#개발-도구unity-mcpblender-mcp) · [레벨 구성 방식(씬 베이크)](#레벨-구성-방식씬-베이크) · [콜라이더·트리거 설계](#콜라이더트리거-설계) · [이동 컨트롤러·1인칭 카메라](#이동-컨트롤러1인칭-카메라)

---

## 엔진·플랫폼

Unity 6000.6.2f1(Apple Silicon), 1인칭, PC 타겟 우선. 결정 이유는 [ADR-001](adr-001-unity-엔진-선택).

레포: `game-cat-unity`(private, 로컬 전용 — 아직 GitHub remote 없음). 브랜치는 GitHub Flow(`RULES.md` 4장) — `main` 아래 `chore/*`·`feature/*`가 순차로 쌓여 있다(`chore/unity-mcp-setup` → `feature/casual-solo-mode` → `feature/furniture-visuals` → `main`).

## 개발 도구(Unity MCP·Blender MCP)

- **Unity MCP**: `com.ivanmurzak.unity.mcp` 0.93.0(OpenUPM). 플러그인 기본값은 `ai-game.dev` 클라우드 릴레이지만, 이 프로젝트는 **완전 로컬**로 전환해 사용한다(`localhost:26597`, streamableHttp, 인증 없음) — 씬/코드 데이터가 외부로 나가지 않고 OAuth도 불필요하다. 이유는 [ADR-002](adr-002-unity-mcp-로컬-연결).
  - 설정 파일: `game-cat-unity/.mcp.json`(프로젝트 루트, git 추적) + `UserSettings/AI-Game-Developer-Config.json`(로컬 전용, gitignore됨)
  - 에이전트의 실행 검증은 코드 기반 유닛 테스트까지다. Play 조작·표시·효과·씬 연결은 사람이 확인한다. Unity MCP `tests-run(EditMode)`은 사용하지 않는다. [ADR-014](adr-014-검증을-코드-유닛-테스트와-사람-플레이-확인으로-분리) 참조.
- **Blender MCP**: PM(오케스트레이션 세션)이 가구 등 소품을 로우폴리로 직접 모델링할 때 사용. 캐릭터(고양이) 리깅·애니메이션은 절차적 생성 품질이 낮아 에셋 스토어 소싱으로 방침을 잡았다([가이드라인](game-cat-development-guidelines#비주얼-애셋-제작-방침) 참조).

## 레벨 구성 방식(씬 베이크)

방(거실 등)의 오브젝트는 `Assets/Scenes/CasualSolo.unity`에 저장된 오브젝트가 원본이다. 에디터에서 Play 없이 Hierarchy로 보고 고친다. 처음에는 `LevelBootstrap`이 Play 때 코드로 만들었으나 눈으로 배치를 조정할 수 없어서 씬에 저장하는 방식으로 바꿨다. 이유는 [ADR-005](adr-005-레벨을-씬에-베이크)(ADR-003 대체).

- `Managers` 오브젝트에 `ScoreManager`·`RoomManager`·`GameHUD`가 있다.
- 좌표·크기 변경은 씬 diff로 남는다. 씬을 코드로 고치는 자동 검증은 Unity MCP `script-execute`로 여전히 가능하다.
- 방이 늘어나는 Phase 3+에서는 방 단위 씬/프리팹으로 확장한다.

## 콜라이더·트리거 설계

**비주얼 메쉬와 게임플레이 콜라이더를 분리한다** — 가구 등 오브젝트는 `CreateBox`/`CreateCylinder`로 만든 기존 프리미티브(Collider·Rigidbody·BreakableObject 등 컴포넌트 보유)의 **렌더러만 끄고**, 별도로 임포트한 모델을 렌더링 전용 자식으로 붙인다(`AttachVisual`/`HideRenderer` 헬퍼). 즉 "어떻게 보이는가"와 "어떻게 부딪히는가"가 코드에서부터 독립적이다. 이유는 [ADR-004](adr-004-비주얼-메쉬와-콜라이더-분리).

좁은 틈 통과(`NarrowGapVolume`)는 `OnTriggerEnter/Exit`에 의존하는데, Unity는 트리거 겹침 판정에 최소 한쪽의 Rigidbody를 요구한다 — `CharacterController`만으로는 트리거가 전혀 발동하지 않는다. Player에 kinematic `Rigidbody`를 추가하고, 사람 크기 기준인 기본 `skinWidth`(0.08)를 고양이 스케일에 맞게 0.02로 줄여서 해결했다([Phase 1 진행](game-cat-plan-phase-1) 참조).

## 이동 컨트롤러·1인칭 카메라

스크립트는 역할별 폴더로 나눈다: `Scripts/Cat/`(`CatController`, `CatMovementStates`, `CatInteraction`), `Scripts/Room/`(파손물·트리거·거울·리셋 버튼 등), `Scripts/Game/`(점수·HUD).

- **이동**: `CatController`가 입력·시점·애니메이션 파라미터·좁은 틈 크기 변경을 맡고, 이동 규칙은 `LocomotionState`(가속·감속, 코요테 점프)와 `AirborneState`(가속 조향)가 맡는다. 입력은 `inputSource`로 교체할 수 있다. 과거 Play 모드 자동 검증에 사용했으며 현재 검증 범위는 ADR-014를 따른다. 걷기 2.5 / 달리기 5.0 u/s. 이유와 발 미끄러짐 한계는 [ADR-006](adr-006-이동-컨트롤러-상태머신과-속도-체계).
- **카메라**: 눈은 머리 안쪽(몸 중심축 앞 0.25)에 있다. 고양이 비주얼은 `PlayerBody` 레이어라 시점 카메라에는 안 보이고 거울 반사 카메라만 그린다. 좁은 틈에서는 눈이 내려가고, 벽·물체에 닿으면 스피어캐스트로 안쪽으로 당겨진다. 이유는 [ADR-007](adr-007-1인칭-카메라-본체-숨김과-벽-충돌).

## #28 전환 경계 (2026-11-06)

`CasualSolo`는 폐기 예정이며 #25에서 삭제하고 기능 테스트 씬 `CatDen`을 구성한다. 위 씬 설명은 기존 구조 기록이다. #28은 씬을 수정하지 않고 영향을 기록한다.

리셋 오브젝트 소속 컴포넌트가 파손 이벤트를 구독해 중복 요청을 합치고 다음 프레임에 한 번 `RoomManager.ResetAll()`을 호출한다. 고양이와 맵 관리자에 리셋 입력 코드를 두지 않는다. 자신을 포함한 상태는 복원하고 점수는 유지한다([ADR-013](adr-013-공통-체력과-파손-이벤트로-리셋을-처리)).
