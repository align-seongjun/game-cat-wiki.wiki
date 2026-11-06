# #28 attack-health 진행 기록

> 최초 작성일: 2026-11-06

- 2026-11-06 #28 단계 1: 입력·공통 체력·파손 이벤트 리셋·검증 대체 ADR과 선행 위키를 정합화. 구현·Play 검증은 미수행, 컴파일 에러 0은 Unity MCP 연결 부재로 미확인.
- 2026-11-06 #28 단계 2: `BreakableObject`에 `maxHealth`(기본 3·최소 1)·`CurrentHealth`·`Health01`·`ApplyDamage(int)`와 `Broken` 이벤트 추가(파손 상태 확정 → 점수 한 번 지급 → 이벤트 순). `ResetState`가 체력도 복원. 구 API(`TryInstantBreak`/`TickScratch`)는 같은 파손 경로로 합류시켜 임시 유지(3단계에서 제거 예정). `ScoreManager`·`GameHUD`의 콤보 제거. Play 검증과 컴파일 에러 0 확인은 미수행(Unity MCP 연결 부재).
- 2026-11-06 #28 단계 3: `CatInteraction`을 좌클릭 유지 반복 공격(`attackInterval`, 기본 0.25초·최소 0.05초, 첫 공격 즉시·프레임당 최대 1회·몰아서 실행 없음)으로 전환하고 `AttackAttempted`·`HitApplied` 이벤트와 `IsAttacking` 프로퍼티를 추가. 우클릭 긁기·F 물어뜯기·E 리셋 입력 제거. `BreakableObject`에서 `BreakType`·`scratchChannelDuration`·`ScratchProgress01`·`TickScratch`·`ResetScratchProgress`·`TryInstantBreak` 제거(참조처 grep으로 잔존 없음 확인). `ResetButton.Press()`는 4단계 제거 대상이라 유지. Play 검증과 컴파일 에러 0 확인은 미수행(Unity MCP 연결 부재).
- 2026-11-06 #28 단계 3 정정: QA 지적에 따라 `CatInteraction` 수정. 최소 0.05초는 `[Min]`과 같은 상수(`MinAttackInterval`)를 실행 시 비교값에도 `Mathf.Max(attackInterval, MinAttackInterval)`로 적용해 직렬화 값이 0.05 미만이거나 런타임에 더 작은 값이 대입돼도 보장. `IsAttacking`을 매 프레임 `Mouse.current.leftButton.isPressed`로 갱신해 같은 프레임 누름·해제, 컴포넌트 재활성화·포커스 복귀 중 버튼 유지 상태에서도 실제 공격 가능 상태와 일치시킴. 위 "참조처 grep으로 잔존 없음"은 C# 코드 범위로 한정 — `CasualSolo.unity`에는 파손 대상 5개의 `breakType`·`scratchChannelDuration` 직렬화 YAML이 남아 있음(제거된 필드라 Unity가 무시, 씬 정리는 #25). 컴파일 에러 0 확인은 여전히 미수행(Unity MCP 연결 부재).
