# game-cat 진행 상태

> 현재 진행 상태를 스캔하는 **가벼운 인덱스**입니다 — 작업 완료 시 직접 갱신하는 가변 문서.
> "왜/어떻게"는 커밋 메시지·ADR·계획 문서가 정본이고, 여기서는 링크로 유도만 합니다.
> 한 항목 = 한 구절 + 링크. 타임스탬프는 분 단위(KST).

---

## 현재 상태

_2026-10-05 21:10 기준_

- **Phase 1** — 완료(에이전트 QA 기준, 사용자 수동 플레이 확인은 아직). [계획](game-cat-plan-phase-1)
- **Phase 2** — 진행 중. 이슈 #1·#2 완료(`718855f`·`e542e7b`), #3 구현 완료·실입력 확인 대기(`ea69dd4`·`366cf54`, 브랜치 `feature/cat-character-assets`). Quaternius Animal Pack Vol.2 고양이 + Idle/Walk/Run(Walking 2배속)/Jump/Squeeze 상태. #5 거울 구현 완료(`1defada`, 동쪽 벽). #6 런타임 생성 레벨을 씬에 베이크 완료(`c3f7eed`, `LevelBootstrap` 제거, 골든 패스 통과). #7 이동 컨트롤러 상태머신 재작성(motion-lab 참조) 구현 완료(`5087131` 폴더 Cat/Room/Game 분리, `2e72b5d` 컨트롤러·상태 클래스, 걷기 2.5/달리기 5.0 u/s). 걷기·달리기 템포는 사용자 실입력으로 확인, Play 자동 검증 통과(걷기 2.5·달리기 5.0 수렴, 정지 0.21s, 점프 체공 0.60s·정점 약 0.83, 턱에서 0.21s 뒤 낙하·코요테 안 점프 수락·코요테 이후 점프 거부). 소파 아래 통과: 트리거 확대로 전환이 접촉 전에 끝나게 하고 좁은 틈에서 카메라 높이를 낮춤(`fa951e0`, 각도 5종×걷기·달리기 통과). [계획](game-cat-plan-phase-2)
- **다음**: 점프·소파 아래 통과 실입력 확인(카메라에 머리가 안 보이는지, 소파 옆에서 몸이 낮아지는 부작용)점프 정점이 0.9 대신 0.83인 이유 확인(필요 시 jumpSpeed 조정)(발 미끄러짐은 클립 보폭 한계 — 달리기 클립은 #4 에셋 결정과 함께)(Unity 포커스 상태에서 달리기·점프·틈 통과, 거울로 전신·애니메이션 확인), 이슈 #4(비주얼/사운드 방향), 위키 ADR(1인칭+전신 렌더링, ADR-003 대체: 씬 베이크)·architecture/glossary/Phase 1 계획의 LevelBootstrap 서술 갱신·PR

---

## Phase 진행 현황

| 인지 | 대응 | 확인 | Phase | 계획 | 비고 |
|------|------|------|-------|------|------|
| [x] 2026-09-24 | [x] `dc668e2` 2026-09-24 | [ ] | 0 — 프로젝트 셋업 | [계획](game-cat-plan-phase-0) | |
| [x] 2026-09-24 | [x] `ea8ae53` 2026-09-24 | [ ] | 1 — 캐주얼 솔로 모드 프로토타입 | [계획](game-cat-plan-phase-1) | QA 2회(초기 구현·가구 비주얼) 모두 PASS |
| [x] 2026-09-24 | [ ] | [ ] | 2 — 고양이 캐릭터 에셋 확보 | [계획](game-cat-plan-phase-2) | |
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
