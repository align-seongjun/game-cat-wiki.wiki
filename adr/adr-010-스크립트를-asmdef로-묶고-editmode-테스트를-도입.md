# ADR-010: 스크립트를 asmdef로 묶고 EditMode 테스트를 도입

> 일자: 2026-10-14 · 상태: Superseded by ADR-014

## 맥락

검증은 지금까지 `CatHarness.cs`(Play 모드 구동 하네스)로만 해 왔다. AgentDesk 역할 규칙은 개발·QA가 에디터를 Play로 구동하지 않고 검증 코드를 프로젝트 테스트 프레임워크에 남기라고 한다. 이 프로젝트에는 테스트가 없었다. 또 `.asmdef`가 하나도 없어 모든 스크립트가 기본 `Assembly-CSharp`에 있었고, 커스텀 테스트 어셈블리는 이 기본 어셈블리를 참조할 수 없다.

## 결정

- `Assets/Scripts`를 `GameCat.Runtime.asmdef`(Any Platform, `Unity.InputSystem` 참조)로 묶는다. 이로써 `Assembly-CSharp`는 더 이상 존재하지 않는다. `CatHarness.cs`는 `#if UNITY_EDITOR` 안에서 `UnityEditor` API를 쓰는데, 에디터 컴파일에서는 Any Platform asmdef도 문제없이 컴파일되어 Editor 전용 어셈블리로 분리하지 않았다.
- `Assets/Tests/EditMode/GameCat.EditMode.Tests.asmdef`(Editor 전용)를 두고 `Packages/manifest.json`에 `com.unity.test-framework`를 직접 선언한다. builtin 패키지라 선언 버전(1.1.33)과 상관없이 에디터 내장 버전(1.8.0)으로 해석된다.
- **EditMode 테스트로 남길 것**: 점수·콤보 로직(`ScoreManager`), 씬 정적 구조(방 이음새·개구부 비겹침·이름·머티리얼, `CasualSolo`를 Additive로 열어 읽고 닫는다). 이동·점프처럼 프레임·물리가 필요한 동작은 EditMode로 검증하지 않고 사람 확인(또는 별도 결정이 있을 PlayMode)으로 둔다.
- `CatHarness`는 이 결정에서 건드리지 않는다.

## 근거

- Play 구동 없이 개발·QA가 자동으로 재실행할 수 있어 역할 규칙과 맞는다.
- 테스트가 없던 정적 구조 검증(#20에서 임시 스크립트로 하던 것)을 회귀 테스트로 남길 수 있다.

## 트레이드오프로 받아들인 것

- EditMode에서는 `AddComponent`로 `Awake`가 호출되지 않아 `ScoreManager` 테스트가 `Awake`를 리플렉션으로 직접 1회 호출한다. 콤보 윈도 만료는 `Time.time`이 진행되지 않아 EditMode로 검증하지 않았다(사람 확인으로 확인).
- 테스트 러너는 EditMode 실행 시 씬을 저장·복원한다. 테스트가 원래 씬 목록을 복원하려는 시도는 이와 충돌해 `tests-run`이 끝나지 않고 Unity MCP의 "진행 중" 락이 고착됐다. 씬은 `Additive`로 열고 그 씬만 `CloseScene`으로 닫는 방식만 쓴다. 락이 걸리면 Unity 재시작 외에 해제 수단이 없다.
- Unity MCP `tests-run`은 `testNamespace`와 `testClass`를 함께 주면 `testClass`를 무시하고 네임스페이스 전체를 실행한다.
- `.slnx`가 asmdef 구성에 맞게 재생성되어 이 변경과 함께 커밋됐다.

## 재검토 조건

PlayMode 테스트가 필요해지면(이동·물리 회귀를 자동화할 때) 별도 asmdef와 실행 규칙을 정하고, 에이전트가 PlayMode 테스트를 실행해도 되는지는 그때 사용자가 정한다. `CatHarness`를 처리할 때(#21)도 이 결정을 기준으로 한다.

## 후속 결정 (2026-11-06)

[ADR-014](adr-014-검증을-코드-유닛-테스트와-사람-플레이-확인으로-분리)로 대체한다. 위 본문과 과거 결과는 당시 기록으로 보존한다.
