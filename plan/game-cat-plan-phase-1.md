# Phase 1 — 캐주얼 솔로 모드 프로토타입

> 과거 완료 기록: 아래 옛 공격·콤보·E 리셋 사양은 #28에서 폐기 예정이다. 현행 요구사항은 [ADR-012](adr-012-좌클릭-반복-공격으로-입력을-통합)·[ADR-013](adr-013-공통-체력과-파손-이벤트로-리셋을-처리)을 따른다. 과거 QA 결과는 #28의 검증 근거가 아니다.

> 최초 작성일: 2026-09-24 (완료 후 소급 작성)

**목표**: 3모드 중 캐주얼(주인 없음, 순수 파손 샌드박스) 하나를 거실 1개 규모로 끝까지 플레이 가능하게 구현한다.

## 이 Phase에서 볼 문서

- [요구사항 — 고양이 액션](game-cat-requirements#고양이-액션품종로드아웃) FR-GC-010, [맵 구조](game-cat-requirements#맵-구조허브-앤-스포크) FR-GC-030, [승리조건·점수 배점](game-cat-requirements#승리조건점수-배점) FR-GC-041~042
- [아키텍처 — 레벨 구성 방식](game-cat-architecture#레벨-구성-방식절차적-부트스트랩), [콜라이더·트리거 설계](game-cat-architecture#콜라이더트리거-설계)
- [ADR-003](adr-003-절차적-레벨-부트스트랩), [ADR-004](adr-004-비주얼-메쉬와-콜라이더-분리)

## 작업 항목

**agentdesk 런 `20260924-122350`(스펙+프로토타입)**
- [x] 콘셉트 문서 기반으로 기획자가 캐주얼 솔로 모드 스펙 확정(범위: 거실 1개, 1인칭, 추격전/멀티 요소 전부 비범위)
- [x] `CatController`(1인칭 이동/점프/등반/틈 축소), `CatInteraction`(할퀴기/긁기/물어뜯기/리셋 상호작용, 레이캐스트)
- [x] `BreakableObject`(즉시/채널링/내구도, 2상태), `ScoreManager`(점수·콤보·PlayerPrefs 최고기록)
- [x] `RoomManager`/`ResetButton`(리셋 — 오브젝트만 복원, 점수 유지), `ClimbableSurface`/`NarrowGapVolume`
- [x] `LevelBootstrap`이 거실 전체(벽+캣플랩 틈, 소파+밑 틈, 3단 등반 스텝, 화분·액자·리모컨·전선·리셋버튼, 플레이어)를 절차적으로 구성
- [x] QA FAIL 1회 → 수정: 좁은 틈 트리거가 Player에 Rigidbody가 없어 전혀 발동하지 않던 버그(`CharacterController`만으로는 `OnTrigger*` 미발생) — kinematic Rigidbody 추가 + skinWidth 0.02로 축소
- [x] QA 재검증 PASS

**agentdesk 런 `20260924-134508`(가구 비주얼)**
- [x] Blender MCP로 로우폴리 가구 5종(Sofa, SofaCushion, PlantPot, PictureFrame, Remote) 모델링·FBX 내보내기
- [x] 기존 프리미티브의 렌더러만 끄고 FBX를 자식으로 붙이는 방식으로 교체([ADR-004](adr-004-비주얼-메쉬와-콜라이더-분리))
- [x] Blender Z-up → Unity Y-up 회전 보정, 비유니폼 스케일 축 어긋남(`HostScaleAlong`) 수정
- [x] QA PASS — SofaUnderGap 크롤 공간 유지 확인, 골든 패스 회귀 없음

## 완료 기준

- 골든 패스(거실 진입 → 걷기/달리기 → 할퀴기·긁기·물어뜯기 각 1회 → 등반 → 틈 통과 2곳 → 콤보 → 리셋 → 재시작 후 최고기록 유지)가 끊김 없이 1회 완주된다 — QA 2회(초기 구현, 가구 비주얼) 모두 PASS로 확인됨
- 컴파일 에러 0, `git status` clean
