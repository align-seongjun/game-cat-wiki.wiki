# #28 attack-health 진행 기록

> 최초 작성일: 2026-11-06

- 2026-11-06 #28 단계 1: 입력·공통 체력·파손 이벤트 리셋·검증 대체 ADR과 선행 위키를 정합화. 구현·Play 검증은 미수행, 컴파일 에러 0은 Unity MCP 연결 부재로 미확인.
- 2026-11-06 #28 단계 2: `BreakableObject`에 `maxHealth`(기본 3·최소 1)·`CurrentHealth`·`Health01`·`ApplyDamage(int)`와 `Broken` 이벤트 추가(파손 상태 확정 → 점수 한 번 지급 → 이벤트 순). `ResetState`가 체력도 복원. 구 API(`TryInstantBreak`/`TickScratch`)는 같은 파손 경로로 합류시켜 임시 유지(3단계에서 제거 예정). `ScoreManager`·`GameHUD`의 콤보 제거. Play 검증과 컴파일 에러 0 확인은 미수행(Unity MCP 연결 부재).
