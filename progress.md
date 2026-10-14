# game-cat 진행 상태

> 현재 진행 상태를 스캔하는 **가벼운 인덱스**입니다 — 작업 완료 시 직접 갱신하는 가변 문서.
> "왜/어떻게"는 커밋 메시지·ADR·계획 문서가 정본이고, 여기서는 링크로 유도만 합니다.
> 한 항목 = 한 구절 + 링크. 타임스탬프는 분 단위(KST).

---

## 현재 상태

_2026-10-11 기준_

- **Phase 1** — 완료(에이전트 QA 기준, 사용자 수동 플레이 확인은 아직). [계획](game-cat-plan-phase-1)
- **Phase 2** — 완료(2026-10-14). 열린 이슈 없음, 마일스톤 닫음. [계획](game-cat-plan-phase-2)
  - 이슈 #1·#2: 완료(`718855f`·`e542e7b`). #5: 거울(`1defada`). #3: 속도 블렌드와 Jump/Squeeze 상태(`ea69dd4`·`366cf54`, 사용자 실입력 확인 완료 2026-10-14).
  - #6: 레벨을 씬에 베이크하고 `LevelBootstrap` 제거(`c3f7eed`, [ADR-005](adr-005-레벨을-씬에-베이크)).
  - #7: 이동 컨트롤러 상태머신(`2e72b5d`, 걷기 2.5/달리기 5.0 u/s, [ADR-006](adr-006-이동-컨트롤러-상태머신과-속도-체계)), 스크립트 폴더 분리(`5087131`), 소파 아래 통과·눈 높이(`fa951e0`), 카메라 벽 충돌(`c5460cb`), 본체 숨김(`a6774d1`, [ADR-007](adr-007-1인칭-카메라-본체-숨김과-벽-충돌)). Play 자동 검증 통과.
- **완료 — 앉기(Crouch) 키·Input System 전환**: PR [#14](https://github.com/align-seongjun/game-cat-unity/pull/14) 병합(`e7b71c4`, #9·#11·#12 종료). 0~4단계 모두 QA PASS, 실제 키보드 C 조작은 사용자가 확인했다([ADR-008](adr-008-앉기-키-도입과-가구-밑-자동-엎드림-폐지)·[ADR-009](adr-009-입력을-input-system-패키지로-전환)). 앉은 점프로 소파에 올라탈 수 있으나 앉지 않아도 오를 수 있어 허용, 점프 배율은 인스펙터에서 조정한다.
  - 작업 환경 개선(별도 세션): AgentDesk 개선안(산출물 유실 방어·단계별 QA 게이트·변경 파일 자동 목록 등)을 `agentdesk-artifacts/20261005-231034/handoff-agentdesk-improvements.md`로 정리했다. 이전 개선(호출 분할·진행 가시성·타임아웃)은 반영돼 있다.
- **완료 — #13 앉은 채 단차 넘기**: `feature/crouch-step`에서 앉은 자세 `stepOffset`을 머리 위 여유에 따라 동적으로 조절(`125cb8f`)하고 `crouchstep` 하네스 시나리오 추가(`302c9dc`). 1단계 QA PASS(PM 표본 재실행 일치). 사용자 C키 실입력 확인 완료, PR [#15](https://github.com/align-seongjun/game-cat-unity/pull/15) 병합(`adeb2fd`, #13 종료).
- **다음**: Phase 2.5 이슈 #17 주방 오브젝트 → #18 버티컬 루트·#19 회귀 확인. 구현 완료(PR은 Phase 완료 때): #20 방 구조(`3323944`), #22 EditMode 테스트(`b2a2b63`·`64d03a2`, [ADR-010](adr-010-스크립트를-asmdef로-묶고-editmode-테스트를-도입)), #16 침실 오브젝트(`104a458`·`6c091ea`·`5cbdeed`, [ADR-011](adr-011-가구-손상을-조각-파괴가-아닌-텍스처-교체로-표현)). **#16 사람 확인(Play)**: 침대·화장대 긁기는 정상(오른쪽 버튼 5초 유지). **보류·미확인**: 화장대 위 소품은 가까이서 왼쪽 클릭이 무반응(눈높이 0.45m·화장대 0.8m, 이슈 #24로 이월), 침대 위 점프·침대 밑 통과(서서 막힘/앉아 통과)·침실 동선·조명 밝기는 회신이 없어 미확인, 기존 골든 패스 하네스 회귀도 수치 미확인(#19). 새 안건: #23 긁기 진행 표시, #24 소품 겨냥 불가, #21 CatHarness.cs 분리 검토. 사람 Play 확인 인계: [handoff-phase-2-5-play-checks](handoff-phase-2-5-play-checks).

---

## Phase 진행 현황

| 인지 | 대응 | 확인 | Phase | 계획 | 비고 |
|------|------|------|-------|------|------|
| [x] 2026-09-24 | [x] `dc668e2` 2026-09-24 | [ ] | 0 — 프로젝트 셋업 | [계획](game-cat-plan-phase-0) | |
| [x] 2026-09-24 | [x] `ea8ae53` 2026-09-24 | [ ] | 1 — 캐주얼 솔로 모드 프로토타입 | [계획](game-cat-plan-phase-1) | QA 2회(초기 구현·가구 비주얼) 모두 PASS |
| [x] 2026-09-24 | [x] 2026-10-14 | [ ] | 2 — 고양이 캐릭터 에셋 확보 | [계획](game-cat-plan-phase-2) | 이슈 전부 종료, 마일스톤 닫음 |
| [x] 2026-10-14 | [ ] | [ ] | 2.5 — 튜토리얼 맵 완성 | [계획](game-cat-plan-phase-2-5) | 계획 확정, 이슈 #16~#20 |
| [x] 2026-09-24 | [ ] | [ ] | 3 — 추격전 모드 | [계획](game-cat-plan-phase-3) | |
| [x] 2026-09-24 | [ ] | [ ] | 4 — 멀티플레이 | [계획](game-cat-plan-phase-4) | |

- **인지**: `[x] YYYY-MM-DD` — Phase 계획 수립 완료, 세부 작업 항목 정의
- **대응**: `[x] {커밋해시} YYYY-MM-DD` — 구현 완료, 최종 커밋
- **확인**: `[x] YYYY-MM-DD` — 사용자가 수동으로 동작 확인 완료
- **계획**: 해당 Phase의 세부 작업 항목이 정의된 계획 문서 링크

---

## 문서 작업 현황

| 인지 | 대응 | 확인 | 문서 | 비고 |
|------|------|------|------|------|
| [x] 2026-09-24 | [x] 2026-09-24 | [ ] | 위키 전체(요구사항·아키텍처·ADR 4건·가이드라인·계획·Phase 0~4) | Phase 0~1 완료 후 소급 작성 — 순서 위반 사례, 아래 변경 로그 참조 |

- **인지**: `[x] YYYY-MM-DD` — 문서 작성 필요성 인지
- **대응**: `[x] YYYY-MM-DD` — 문서 작성 완료 (문서는 커밋 해시 대신 날짜만 기록)
- **확인**: `[x] YYYY-MM-DD` — 사용자가 수동으로 내용 검토 완료

---

## 변경 로그

행마다 `분 단위 시각 | 한 구절 | 참조`. 무엇을 했는지 한 줄, 왜·어떻게는 참조가 정본.

| 일시 | 내용 | 참조 |
|------|------|------|
| 2026-09-24 16:19 | 위키 스캐폴드 생성 | — |
| 2026-09-24 22:50 | Phase 0~1 소급 작성(코드가 위키보다 먼저 나간 순서 위반을 이 시점에 바로잡음), 요구사항·아키텍처·ADR 4건·가이드라인·Phase 0~4 계획 작성 | [game-cat-plan](game-cat-plan) |
| 2026-10-05 18:43 | Phase 2 #1: Quaternius Animal Pack Vol.2 고양이 모델 채택·임포트 | `718855f`, [#1](https://github.com/align-seongjun/game-cat-unity/issues/1) |
| 2026-10-05 18:55 | Phase 2 #2: 1인칭 유지 + 전신 모델 렌더링(멀티플레이 대비), 카메라는 머리 안쪽, 콜라이더는 캡슐 유지 | `e542e7b`, [#2](https://github.com/align-seongjun/game-cat-unity/issues/2) |
| 2026-10-05 19:30 | Phase 2 #3: 속도 블렌드(Idle/Walk/Run)와 Jump/Squeeze 상태 연결. Jump·Squeeze는 2본 풀이로 만든 정적 자세(임시 품질), 상태머신만 검증하고 실입력 경로는 미확인 | `ea69dd4`, `366cf54`, [#3](https://github.com/align-seongjun/game-cat-unity/issues/3) |
| 2026-10-05 19:45 | Phase 2 #5: 전신 확인용 벽 거울(반사 카메라 + 스크린 공간 셰이더) 추가, 동쪽 벽 z=-1.5. 방향 정면에서는 고양이가 가는 윤곽으로 보여 비스듬히 서야 몸이 보임 | `1defada`, [#5](https://github.com/align-seongjun/game-cat-unity/issues/5) |
| 2026-10-05 20:10 | Phase 2 #6: LevelBootstrap이 Play 때 코드로 만들던 방·소품·거울·플레이어를 에디터 씬에 베이크하고 클래스 제거(에디터에서 Hierarchy 확인·수정 가능). ADR-003 대체·관련 문서 갱신은 후속 | `c3f7eed`, [#6](https://github.com/align-seongjun/game-cat-unity/issues/6) |
| 2026-10-05 20:25 | Phase 2 #7 일부: 스크립트 11개를 Cat/Room/Game 폴더로 분리(내용 변경 없음, GUID 유지). 상태머신 컨트롤러는 검증 전이라 미커밋 | `5087131`, [#7](https://github.com/align-seongjun/game-cat-unity/issues/7) |
| 2026-10-05 20:35 | Phase 2 #7: 이동 컨트롤러를 Locomotion/Airborne 상태머신으로 재작성(가속·감속, 실제 속도 기반 애니메이션, 코요테 0.2s, 공중 가속 조향, `inputSource` 이음새). 걷기 2.5/달리기 5.0 u/s·클립 ×6/×10, 템포는 사용자 실입력 확인. 점프·코요테 자동 검증은 미실시 | `2e72b5d`, [#7](https://github.com/align-seongjun/game-cat-unity/issues/7) |
| 2026-10-05 20:50 | Phase 2 #7 검증: `inputSource`로 Play 자동 구동 — 속도 수렴·정지·점프·턱 낙하·코요테 점프 통과. 코요테 이후 점프 거부는 검증 스크립트 설계 오류(1.2m 낙하가 0.35s라 이미 착지)로 재검증 대기 | `2e72b5d`, [#7](https://github.com/align-seongjun/game-cat-unity/issues/7) |
| 2026-10-05 20:55 | Phase 2 #7 검증 완료: 코요테 이후(0.25s) 점프 거부 재검증 통과(상승 0.00·낙하 0.40). 자동 검증 전 항목 통과 | `2e72b5d`, [#7](https://github.com/align-seongjun/game-cat-unity/issues/7) |
| 2026-10-05 21:10 | Phase 2 #7: 소파 아래 통과가 접근 각도에 따라 갈리던 원인(좁은 틈 전환이 시트 접촉선보다 늦음) 수정 — `SofaUnderGap` 3.0×2.0(0.5 여유), 좁은 틈에서 카메라 0.14 하강. 60fps 고정 검증 10종 통과 | `fa951e0`, [#7](https://github.com/align-seongjun/game-cat-unity/issues/7) |
| 2026-10-05 21:25 | Phase 2 #7: 벽·물체에 닿을 때 카메라가 뚫고 들어가던 문제 수정 — 눈이 몸 축에서 0.25 앞인데 몸 반지름은 0.15라서 생김. 스피어캐스트 스프링암(`eyeClearance` 0.13)으로 즉시 당기고 천천히 복귀. 눈썹처럼 보이는 요소는 아이들 상태 렌더·삼각형 스캔에서 재현 안 되어 사진 확인 대기 | `c5460cb`, [#7](https://github.com/align-seongjun/game-cat-unity/issues/7) |
| 2026-10-05 21:40 | Phase 2 #7: 시점 카메라에 고양이 메시 일부(수염·귀 같은 가는 면)가 보이던 문제 수정 — 메시 on/off 렌더 비교로 아이들 72프레임 중 71프레임 확인 후, Cat_Visual을 PlayerBody 레이어로 옮기고 CatEye 컬링 마스크에서 제외. 거울 반사 카메라는 전 레이어를 그려 전신 유지. 대가: 아래를 봐도 자기 발은 안 보임(ADR 후보: 1인칭 본체 숨김) | `a6774d1`, [#7](https://github.com/align-seongjun/game-cat-unity/issues/7) |
| 2026-10-05 21:55 | Phase 2 PR 준비: ADR-005(레벨 씬 베이크, ADR-003 대체)·006(이동 상태머신·속도 체계)·007(1인칭 카메라 본체 숨김·벽 충돌) 작성, architecture/plan/glossary/Phase 2 계획의 LevelBootstrap 서술 갱신 | [adr-index](adr-index) |
| 2026-10-05 22:10 | Phase 2 PR #10 병합(`ce02237`): #1·#2·#5·#6·#7 종료. 마일스톤은 #3·#4·#8·#9가 열려 있어 유지 | [PR #10](https://github.com/align-seongjun/game-cat-unity/pull/10) |
| 2026-10-05 23:00 | Phase 2 #9: 소파 아래 정면 통과 멈춤 수정이 미커밋 상태로 중단(원인 가설만 있고 미검증), 앉기 키 도입 제안이 결정 대기 — 새 세션 인계용 기록 | [#9](https://github.com/align-seongjun/game-cat-unity/issues/9) |
| 2026-10-05 23:35 | Phase 2 #11: 앉기(Crouch) 키 도입 착수 — ADR-008 작성(소파 밑 자동 엎드림 폐지, Squeeze는 좁은 틈 전용으로 분리), 단위 2 구현(C 토글·`IsCrouching`·콜라이더 0.48·눈 드롭 0.09·Crouch 클립/상태). Play 검증: 서기↔앉기 height 0.8↔0.48, Squeeze 단독 경로 회귀 없음 | `712e269`, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11), [ADR-008](adr-008-앉기-키-도입과-가구-밑-자동-엎드림-폐지) |
| 2026-10-05 23:41 | Phase 2 #11: 단위 3 — 앉은 이동 속도 1.5 고정(run 무시), 앉은 점프 배율 1.5(임시). Play 검증: 서서 점프 정점 0.85/체공 0.583s vs 앉아서 1.95/0.883s, 서서 걷기 2.5·달리기 5.0 회귀 없음. 1인칭 자세 UI(3b)를 범위에 추가 | `cc5a93b`, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11) |
| 2026-10-05 23:43 | Phase 2 #11: 단위 3b — 1인칭 자세 UI. `GameHUD` 하단 중앙에 `STAND`/`CROUCH` 표시. Play 검증: C 토글 전후 화면 캡처로 STAND→CROUCH→STAND 확인, 콘솔 에러 0 | `200242f`, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11) |
| 2026-10-05 23:48 | Phase 2 #11: 단위 4 — 일어서기 전 천장 캐스트(`HasHeadroomToStand`). Play 검증: 열린 곳 서기 성공, 낮은 박스·소파 좌석 아래에서는 C를 눌러도 앉은 채 유지, 자기 콜라이더 명시 제외·트리거 무시, 콘솔 에러 0 | `96136c8`, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11) |
| 2026-10-06 00:04 | Phase 2 #11: 단위 5 — 씬에서 `SofaUnderGap` 제거(자동 엎드림 폐지), 새 필드 직렬화. 소파 밑 통과 검증은 900초 타임아웃으로 중단(앉은 이동이 열린 공간에서도 막히는 버그 발견). 검증 중 Player 시작 위치가 씬에 저장된 부작용은 되돌림 | `4eb199b`, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11) |
| 2026-10-06 00:16 | Phase 2 #11: 앉기 작업 중단 — 앉은 이동 버그를 단위 5에서 발견해 3c 진단을 멈추고 단위 정의를 사용자 시나리오 단계(구현 → QA → 다음)로 재정의하기로 함. 코드 변경 없음, 인계 문서 2건(game-cat 세션용, AgentDesk 개선용) 작성 | [#11](https://github.com/align-seongjun/game-cat-unity/issues/11) |
| 2026-10-07 00:32 | Phase 2 #12: 앉기 재개 0단계 — Input System 1.20.1 설치, Active Input Handling 전환, `CatController`·`CatInteraction` 입력 1:1 이식(마우스 감도 20°/100px 유지). Play 3초 구동 입력 예외 0, 씬 부작용 없음. 단계 재정의(0~4)와 ADR-009 작성 | `929c247`, [#12](https://github.com/align-seongjun/game-cat-unity/issues/12) |
| 2026-10-07 01:31 | Phase 2 #12: 0단계 검증 하네스(`CatHarness`, 에디터 전용, Input System 가상 장치 주입). 기준선 걷기 2.500·달리기 5.000 u/s, 점프 정점 0.85, 시점 20.0°/100px, C 홀드 토글 1회, 위치 튐 0. 측정 호출 3회 타임아웃(포커스 상실로 프레임 정지) 뒤 runInBackground·고정 1/60으로 전환 | `b523f37`, [#12](https://github.com/align-seongjun/game-cat-unity/issues/12) |
| 2026-10-07 01:36 | Phase 2 #12: 0단계 하네스 interact — 가상 좌클릭·F로 파손(점수 0→20→31), 가상 E로 리셋(파손 2→0) | `11bddaf`, [#12](https://github.com/align-seongjun/game-cat-unity/issues/12) |
| 2026-10-07 16:01 | Phase 2 #12: 0단계 QA PASS — 하네스로 이동·시점·C 1회 토글·파손/리셋 독립 재측정, 레거시 입력 잔존 0. 연속 시나리오에서 조준 상태가 이어지는 하네스 문제 발견(1단계 첫 호출에서 수정) | [#12](https://github.com/align-seongjun/game-cat-unity/issues/12) |
| 2026-10-07 16:07 | Phase 2 #12: 사용자 확인 — 마우스 감도 이상 없음, 앉은 이동 너무 느림(2단계에서 처리). 세션 마무리 | [#12](https://github.com/align-seongjun/game-cat-unity/issues/12), [#11](https://github.com/align-seongjun/game-cat-unity/issues/11) |
| 2026-10-07 16:27 | Phase 2 #11: 1단계 개발 — 하네스 Recenter가 pitch도 초기화, Play 중 재컴파일로 상태 기계가 null일 때 즉시 실패하는 가드 추가. 게임 코드는 그대로 두고 C 토글·유지·복귀·낮은 천장(0.55) 측정 12항목이 기준 안. QA 대기 | `790db11`, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11) |
| 2026-10-07 16:50 | Phase 2 #11: 1단계 QA PASS — C 토글·2초 유지·서기 복귀·낮은 천장·CROUCH/STAND 캡처 독립 재측정, 0단계 회귀 통과. 첫 QA 호출은 MCP 브리지 지연과 Unity 비포커스(프레임 2에서 정지)로 타임아웃, 포커스 확보 후 재호출 | `790db11`, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11) |
| 2026-10-07 17:15 | Phase 2 #11: 2단계 호출 1 — 앉은 이동 정지 원인 확정(`minMoveDistance` 0.001, `stepOffset` 가설 반증) 후 `Awake`에서 0으로 수정. 앉은 걷기 평균 1.5000·변위 3.0 두 지점 PASS, 서서 걷기 2.5·달리기 5.0 회귀 없음. 하네스가 고정 dt·앉은 자세 잔존으로 이 버그를 가리던 문제도 수정 | `e5f7db4`, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11), [#8](https://github.com/align-seongjun/game-cat-unity/issues/8) |
| 2026-10-07 17:40 | Phase 2 #11: 2단계 호출 2 — 공중에서 누른 C를 버리도록 수정. 앉은 Shift 1.5·달리다 앉기 1.5·이동 중 서기 2.5·서서 걷기/달리기 회귀 0.0% 차이 측정 통과. 점프 정점은 고정 dt 0.850, 실제 dt 0.90 근처로 #8 단서 | `58bd8b8`, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11), [#8](https://github.com/align-seongjun/game-cat-unity/issues/8) |
| 2026-10-07 18:05 | Phase 2 #11: 2단계 QA PASS — 앉은 이동 두 지점 1.5000, Shift·달리다 앉기·이동 중 서기·공중 C 버리기·서서 이동 회귀 통과, `minMoveDistance` 0.001/0 A/B 재현(0.0166 대 1.5000). 앉은 이동 체감 확인 대기 | `e5f7db4`, `58bd8b8`, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11) |
| 2026-10-08 09:40 | Phase 2 #11: 앉은 속도 1.5→0.5 u/s(사용자 실플레이 판단, [ADR-008](adr-008-앉기-키-도입과-가구-밑-자동-엎드림-폐지) 갱신). 코드 기본값·씬 직렬화 값·하네스 기대값 변경. Unity MCP 서버가 꺼져 있어 측정 못 했고 사용자가 검증 생략 승인 | `39807f7`, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11) |
| 2026-10-08 20:00 | Phase 2 #11: 3단계 개발 — 앉아서 소파 밑 통과가 막히던 원인을 `stepOffset` 0.3의 PhysX 상향 스윕으로 확정(앉은 캡슐을 그대로 쓸면 충돌 0, 0.3만큼 들어올려 쓸면 `SofaSeat` @0.35)하고 자세별 `stepOffset`(앉으면 0.02)으로 수정. 서서 막힘 z 1.3300·앉아 통과 z 2.8001·소파 밑 C 유지 0.480·소파 옆 자세 불변(#9 해소)·통과 후 서기 0.800 5항목 통과. 앉은 이동 0.5000 두 지점, 서서 2.5/5.0, 1단계 자세 측정 회귀 통과 | 미커밋, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11), [#9](https://github.com/align-seongjun/game-cat-unity/issues/9) |
| 2026-10-08 20:40 | Phase 2 #11: 3단계 QA PASS — 서서 접근 z 1.3300 막힘, 앉아서 통과 z 2.8001(정체 0.111s), 소파 밑 C 유지 0.480, 소파 옆 자세 불변(#9), 통과 후 서기 0.800, 앉은 이동 0.5000·서서 2.5/5.0·점프 0.8985 회귀 통과. 앉은 채 단차 넘기 한계는 #13으로 분리 | [#11](https://github.com/align-seongjun/game-cat-unity/issues/11), [#13](https://github.com/align-seongjun/game-cat-unity/issues/13) |
| 2026-10-09 19:00 | Phase 2 #11: 4단계 호출 1/2 — 착지(Airborne→Locomotion) 시 `HasHeadroomToStand`로 자동 서기. 서서 정점 0.8500·앉은 정점 1.9500(+1.10)·공중 height 0.480 유지·착지 후 0.017s 내 0.800·공중 C 무시(개발 측정, QA 전) | `5ec65c1`, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11) |
| 2026-10-09 19:20 | Phase 2 #11: 4단계 호출 2/2 — 소파 밑 착지 height 0.480 유지·저천장(1.0) 앉은 점프 정점 0.4300(`CollisionFlags.Above`)·벽 상단 3.000. 앉은 점프로 소파 좌석에 올라탐(착지 y 1.103) — 배율/차단 여부는 의뢰인 판단 항목(개발 측정, QA 전) | `f6a9007`, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11) |
| 2026-10-09 19:40 | Phase 2 #11: 4단계 QA PASS — 서서 정점 0.8500·앉은 1.9500·공중 0.480·착지 후 0.017s 내 0.800·소파 밑 착지 0.480 유지·저천장 정점 0.4300. PM이 ceiling 재실행해 일치 확인. 앉은 점프 소파 등반은 사용자 판단으로 허용 | `f6a9007`, [#11](https://github.com/align-seongjun/game-cat-unity/issues/11) |
| 2026-10-09 21:00 | Phase 2: 앉기 키(#11)·Input System 전환(#12)·소파 옆 자세(#9) PR #14 병합, 3개 이슈 종료 | `e7b71c4`, [PR #14](https://github.com/align-seongjun/game-cat-unity/pull/14) |
| 2026-10-11 18:55 | Phase 2 #13: 앉은 `stepOffset` 동적 조절 + `crouchstep` 시나리오. 개발 측정 `crouchstep`·`sofa`·`ceiling` 통과(소파 밑 0.030→벗어나면 0.300, crouch-pass stall 0.100s), QA 전 | `125cb8f`, `302c9dc`, [#13](https://github.com/align-seongjun/game-cat-unity/issues/13) |
| 2026-10-11 19:50 | Phase 2 #13: 1단계 QA PASS — crouchstep climb z 0.6056·stall 0.100s, transition stepOffset 소파 밑 0.030→벗어나면 0.300·z 4.7056, sofa/ceiling 회귀 없음. PM이 crouchstep 재실행해 일치 확인. C키 실입력 확인 대기 | `125cb8f`, `302c9dc`, [#13](https://github.com/align-seongjun/game-cat-unity/issues/13) |
| 2026-10-11 20:10 | Phase 2 #13: C키 실입력 확인 완료, PR #15 생성(병합 대기) | [PR #15](https://github.com/align-seongjun/game-cat-unity/pull/15) |
| 2026-10-11 20:30 | Phase 2 #13: PR #15 병합, 이슈 종료 | `adeb2fd`, [PR #15](https://github.com/align-seongjun/game-cat-unity/pull/15) |
| 2026-10-11 20:50 | Phase 2 #8: 점프 정점 0.85의 원인은 코드 오차가 아닌 고정 dt semi-implicit Euler 이산화 오차로 판명(모델 0.8500·1.9500 = 실측). 코드·수치 미변경, QA PASS, ADR-006에 기록 | [ADR-006](adr-006-이동-컨트롤러-상태머신과-속도-체계), [#8](https://github.com/align-seongjun/game-cat-unity/issues/8) |
| 2026-10-14 | Phase 2 #3: 걷기/달리기/점프/틈 통과 애니메이션 전환을 사용자가 실입력으로 확인(정상 구동) | [#3](https://github.com/align-seongjun/game-cat-unity/issues/3) |
| 2026-10-14 | Phase 2 #4: 아트 스타일(평면 텍스처 로우폴리)·사운드 폴더 규칙 확정, 가이드라인·요구사항 미결 표 반영(사운드 코드 슬롯은 만들지 않음) | [가이드라인](game-cat-development-guidelines#사운드-에셋-방침), [#4](https://github.com/align-seongjun/game-cat-unity/issues/4) |
| 2026-10-14 | Phase 2 완료: #3·#4 종료, 마일스톤 닫음 | [#3](https://github.com/align-seongjun/game-cat-unity/issues/3), [#4](https://github.com/align-seongjun/game-cat-unity/issues/4) |
| 2026-10-14 | Phase 2.5 계획 문서 초안 작성(튜토리얼 맵: 방 2~3개 확장). 미결 항목 확정 전이라 이슈·마일스톤 미생성 | [계획](game-cat-plan-phase-2-5) |
| 2026-10-14 | Phase 2.5 계획 확정(거실+주방+침실, 개구부만, `CasualSolo` 확장)·레이아웃 추가, 마일스톤과 이슈 #16~#20 생성 | [계획](game-cat-plan-phase-2-5) |
| 2026-10-14 | Phase 2.5 #20: 주방·침실 구조물(바닥·벽·개구부·상인방·문턱) 구현(`3323944`, agentdesk run 20261014-184400). 정적 수치 QA PASS, 사용자 직접 조작으로 왕복·밝기 확인. 하네스 수치·기존 골든 패스 회귀는 미확인 | [#20](https://github.com/align-seongjun/game-cat-unity/issues/20), [#21](https://github.com/align-seongjun/game-cat-unity/issues/21) |
| 2026-10-14 | Phase 2.5 #22: EditMode 테스트 도입 — `Assets/Scripts`를 `GameCat.Runtime.asmdef`로 묶음, 점수 테스트 11개·씬 구조 테스트 48개(59/59 PASS), QA PASS. 사용자 Play 확인: 기본 조작 이상 없음, 콤보 리셋은 부분 확인. `tests-run` 락 사고 2회(Unity 재시작 2회) | `b2a2b63`, `64d03a2`, [ADR-010](adr-010-스크립트를-asmdef로-묶고-editmode-테스트를-도입), [#22](https://github.com/align-seongjun/game-cat-unity/issues/22) |
| 2026-10-15 | Phase 2.5 #16: 침실 오브젝트(침대·화장대·소품·스탠드·빨래바구니)와 가구 손상 텍스처 교체 구현, EditMode 104/104·QA PASS(Codex 개발 역할 첫 적용). 사람 확인은 긁기만 정상 확인, 소품 겨냥 불가는 #24로 이월, 나머지 미확인. 도중 `tests-run` 락·씬 파일 외부 수정으로 Unity 재시작·reload 필요 | `6c091ea`, `5cbdeed`, [ADR-011](adr-011-가구-손상을-조각-파괴가-아닌-텍스처-교체로-표현), [#16](https://github.com/align-seongjun/game-cat-unity/issues/16), [#23](https://github.com/align-seongjun/game-cat-unity/issues/23), [#24](https://github.com/align-seongjun/game-cat-unity/issues/24) |
