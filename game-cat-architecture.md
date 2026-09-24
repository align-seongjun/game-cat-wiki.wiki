# game-cat — 아키텍처

> 최초 작성일: 2026-09-24
> **참조 문서** — 처음부터 다 읽지 않는다. 지금 Phase 계획의 "이 Phase에서 볼 문서"가 가리키는 절만 연다. 결정 이유는 [ADR](adr-index).

**목차**: [엔진·플랫폼](#엔진플랫폼) · [개발 도구(Unity MCP·Blender MCP)](#개발-도구unity-mcpblender-mcp) · [레벨 구성 방식(절차적 부트스트랩)](#레벨-구성-방식절차적-부트스트랩) · [콜라이더·트리거 설계](#콜라이더트리거-설계)

---

## 엔진·플랫폼

Unity 6000.6.2f1(Apple Silicon), 1인칭, PC 타겟 우선. 결정 이유는 [ADR-001](adr-001-unity-엔진-선택).

레포: `game-cat-unity`(private, 로컬 전용 — 아직 GitHub remote 없음). 브랜치는 GitHub Flow(`RULES.md` 4장) — `main` 아래 `chore/*`·`feature/*`가 순차로 쌓여 있다(`chore/unity-mcp-setup` → `feature/casual-solo-mode` → `feature/furniture-visuals` → `main`).

## 개발 도구(Unity MCP·Blender MCP)

- **Unity MCP**: `com.ivanmurzak.unity.mcp` 0.93.0(OpenUPM). 플러그인 기본값은 `ai-game.dev` 클라우드 릴레이지만, 이 프로젝트는 **완전 로컬**로 전환해 사용한다(`localhost:26597`, streamableHttp, 인증 없음) — 씬/코드 데이터가 외부로 나가지 않고 OAuth도 불필요하다. 이유는 [ADR-002](adr-002-unity-mcp-로컬-연결).
  - 설정 파일: `game-cat-unity/.mcp.json`(프로젝트 루트, git 추적) + `UserSettings/AI-Game-Developer-Config.json`(로컬 전용, gitignore됨)
  - agentdesk 파이프라인의 developer/qa 역할이 이 MCP로 Unity Editor에 직접 접속해 씬 조작·스크립트 실행·스크린샷·플레이모드 검증까지 수행한다(파일만 보고 코드를 짜는 게 아니라 실제로 구동해서 확인).
- **Blender MCP**: PM(오케스트레이션 세션)이 가구 등 소품을 로우폴리로 직접 모델링할 때 사용. 캐릭터(고양이) 리깅·애니메이션은 절차적 생성 품질이 낮아 에셋 스토어 소싱으로 방침을 잡았다([가이드라인](game-cat-development-guidelines#비주얼-애셋-제작-방침) 참조).

## 레벨 구성 방식(절차적 부트스트랩)

방(거실 등)의 지오메트리·오브젝트 배치를 `.unity` 씬 파일에 직접 만들어두지 않고, `Assets/Scripts/LevelBootstrap.cs`가 씬 로드 시 런타임에 코드로 생성한다(벽·바닥·가구·트리거·플레이어까지 전부). 씬 파일(`CasualSolo.unity`)에는 Bootstrap 컴포넌트 하나만 존재한다. 이유는 [ADR-003](adr-003-절차적-레벨-부트스트랩).

- 장점: 좌표·크기 조정이 코드 리뷰 가능한 diff로 남고, Unity MCP의 `script-execute`로 Play 모드 중 직접 오브젝트를 만들고 검증하기 쉽다.
- 단점: 씬 에디터로 손으로 배치하는 워크플로우와는 안 맞는다 — 방이 늘어나면(Phase 3+) 이 방식이 유지될지 재검토 필요(미결, 아래 참조).

**미결**: 6방 전체로 확장할 때도 이 절차적 방식을 유지할지, 씬 에디터 배치로 전환할지 — Phase 3(추격전, 방 확장) 착수 시 결정.

## 콜라이더·트리거 설계

**비주얼 메쉬와 게임플레이 콜라이더를 분리한다** — 가구 등 오브젝트는 `CreateBox`/`CreateCylinder`로 만든 기존 프리미티브(Collider·Rigidbody·BreakableObject 등 컴포넌트 보유)의 **렌더러만 끄고**, 별도로 임포트한 모델을 렌더링 전용 자식으로 붙인다(`AttachVisual`/`HideRenderer` 헬퍼). 즉 "어떻게 보이는가"와 "어떻게 부딪히는가"가 코드에서부터 독립적이다. 이유는 [ADR-004](adr-004-비주얼-메쉬와-콜라이더-분리).

좁은 틈 통과(`NarrowGapVolume`)는 `OnTriggerEnter/Exit`에 의존하는데, Unity는 트리거 겹침 판정에 최소 한쪽의 Rigidbody를 요구한다 — `CharacterController`만으로는 트리거가 전혀 발동하지 않는다. Player에 kinematic `Rigidbody`를 추가하고, 사람 크기 기준인 기본 `skinWidth`(0.08)를 고양이 스케일에 맞게 0.02로 줄여서 해결했다([Phase 1 진행](game-cat-plan-phase-1) 참조).
