# game-cat 진행 상태

> 현재 진행 상태를 스캔하는 **가벼운 인덱스**입니다 — 작업 완료 시 직접 갱신하는 가변 문서.
> "왜/어떻게"는 커밋 메시지·ADR·계획 문서가 정본이고, 여기서는 링크로 유도만 합니다.
> 한 항목 = 한 구절 + 링크. 타임스탬프는 분 단위(KST).

---

## 현재 상태

_2026-10-06 00:16 기준_

- **Phase 1** — 완료(에이전트 QA 기준, 사용자 수동 플레이 확인은 아직). [계획](game-cat-plan-phase-1)
- **Phase 2** — 진행 중. PR #10 병합 완료(`ce02237`, #1·#2·#5·#6·#7 종료). 남은 이슈: #3(실입력 확인)·#4(비주얼/사운드 방향)·#8(점프 정점)·#9(소파 옆 부작용). 앉기 키 작업은 `feature/crouch-key`에서 진행 중이다. [계획](game-cat-plan-phase-2)
  - 이슈 #1·#2: 완료(`718855f`·`e542e7b`). #5: 거울(`1defada`). #3: 속도 블렌드와 Jump/Squeeze 상태(`ea69dd4`·`366cf54`, 실입력 확인 대기).
  - #6: 레벨을 씬에 베이크하고 `LevelBootstrap` 제거(`c3f7eed`, [ADR-005](adr-005-레벨을-씬에-베이크)).
  - #7: 이동 컨트롤러 상태머신(`2e72b5d`, 걷기 2.5/달리기 5.0 u/s, [ADR-006](adr-006-이동-컨트롤러-상태머신과-속도-체계)), 스크립트 폴더 분리(`5087131`), 소파 아래 통과·눈 높이(`fa951e0`), 카메라 벽 충돌(`c5460cb`), 본체 숨김(`a6774d1`, [ADR-007](adr-007-1인칭-카메라-본체-숨김과-벽-충돌)). Play 자동 검증 통과.
- **중단 — 앉기(Crouch) 키, 작업 단위를 다시 정의하는 중**: 이슈 [#11](https://github.com/align-seongjun/game-cat-unity/issues/11), 브랜치 `feature/crouch-key`(미push, 미커밋 없음), 결정은 [ADR-008](adr-008-앉기-키-도입과-가구-밑-자동-엎드림-폐지). 코드 층별 단위(입력·속도·캐스트·씬)로 진행하다 사용자 시나리오 검증이 마지막으로 밀려, **앉은 상태 이동이 열린 공간에서도 거의 멈추는 버그**(원인 미확인, 가설 `stepOffset` 0.3 대 앉은 캡슐 0.48)를 단위 5에서야 만나 중단했다. 커밋된 것: `712e269` 입력·자세·콜라이더·눈높이, `cc5a93b` 앉은 속도 1.5·앉은 점프 ×1.5(임시), `200242f` 자세 HUD, `96136c8` 천장 캐스트, `4eb199b` 씬에서 `SofaUnderGap` 제거. 모두 실제 키보드 입력·실제 이동량으로는 미검증이다. **합의된 새 단계(구현 → QA → 다음 단계)**: 1단계 C 키 바인딩·앉은 상태 구현·서기 복귀, 2단계 앉은 상태 이동(속도, 이동 중 상태 변경), 이후 소파 밑 통과·앉은 점프. 미결 항목은 인계 문서(`agentdesk-artifacts/20261005-231034/handoff-slicing-crouch.md`)에 있다. #9는 전제가 사라져 #11 완료 후 해소 확인하고 닫는다. 폐기한 로컬 브랜치 `fix/sofa-under-squeeze-speed`는 삭제 확인 대기.
  - 작업 환경 개선(별도 세션): AgentDesk 개선안(산출물 유실 방어·단계별 QA 게이트·변경 파일 자동 목록 등)을 `agentdesk-artifacts/20261005-231034/handoff-agentdesk-improvements.md`로 정리했다. 이전 개선(호출 분할·진행 가시성·타임아웃)은 반영돼 있다.
- **다음**: 사용자 실입력 확인 — 점프(정점이 이론값 0.9 대신 0.83인 이유 확인, 필요 시 `jumpSpeed`), 소파 아래 통과, 소파 옆에서 몸이 낮아지는 부작용, 아래를 볼 때 자기 발이 안 보이는 점(필요하면 `PlayerBody` 레이어 해제). 이슈 #4(비주얼/사운드 방향)는 달리기 클립 선택과 함께(발 미끄러짐은 Walking 클립 보폭 한계).

---

## Phase 진행 현황

| 인지 | 대응 | 확인 | Phase | 계획 | 비고 |
|------|------|------|-------|------|------|
| [x] 2026-09-24 | [x] `dc668e2` 2026-09-24 | [ ] | 0 — 프로젝트 셋업 | [계획](game-cat-plan-phase-0) | |
| [x] 2026-09-24 | [x] `ea8ae53` 2026-09-24 | [ ] | 1 — 캐주얼 솔로 모드 프로토타입 | [계획](game-cat-plan-phase-1) | QA 2회(초기 구현·가구 비주얼) 모두 PASS |
| [x] 2026-09-24 | [ ] | [ ] | 2 — 고양이 캐릭터 에셋 확보 | [계획](game-cat-plan-phase-2) | PR #10 병합(`ce02237`) — #3·#4·#8·#9 남음 |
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
