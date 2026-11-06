# game-cat — 개발 가이드라인

> 최초 작성일: 2026-09-24
> **참조 문서** — 커밋·브랜치 등 전역 규칙은 재진술하지 않는다. 이 프로젝트만의 예외·규칙만 적는다.

---

## 비주얼 애셋 제작 방침

- **소품·가구**(화분, 액자, 소파, 리모컨 등): Blender MCP로 로우폴리 직접 모델링해서 `Assets/Models/<카테고리>/`에 FBX로 둔다. 절차적 생성으로 충분히 그럴듯한 결과가 나오고, 에셋 조달 비용이 0이다.
- **캐릭터**(고양이, 향후 주인): 절차적 모델링으로는 토폴로지·리깅·애니메이션 품질이 안 나온다 — Unity Asset Store에서 무료/저가 로우폴리 캐릭터 팩을 소싱한다(사람이 직접 브라우징·구매, 자동화 불가).
- **아트 스타일**: 평면 텍스처(단색 머티리얼) 로우폴리로 통일한다(2026-10-14 확정). 셰이딩 톤을 새로 정하지 않고 기존 에셋과 같은 방식으로 맞춘다.
- FBX를 씬 오브젝트에 붙일 때는 [ADR-004](adr-004-비주얼-메쉬와-콜라이더-분리)대로 렌더링과 게임플레이 콜라이더를 분리한다 — 기존에 QA를 통과한 Collider/Rigidbody/스크립트가 있는 오브젝트는 렌더러만 교체하고, 새로 만드는 오브젝트만 콜라이더를 같이 설계한다.

---

## 사운드 에셋 방침

사운드 방향(장르·조달처)은 정하지 않았고, 필요해질 때 사용자가 직접 채운다. 코드 슬롯은 만들지 않는다 — 재생이 필요한 이벤트가 정해지면 그때 만든다.

- 클립은 `Assets/Audio/<카테고리>/`에 둔다. 카테고리는 `SFX`(효과음)·`BGM`·`Voice`(야옹 등)로 시작하고 필요하면 늘린다.
- 파일명은 `<대상>_<동작>`을 소문자 스네이크로 쓴다(예: `vase_break.wav`, `cat_meow.ogg`).
- 새 클립을 쓰기 시작하면 이 절에 라이선스 출처를 한 줄 적는다.


## #28 공격·체력 사용 및 씬 구성 (2026-11-07)

씬을 구성하는 개발자를 위한 안내다. 근거는 `game-cat-unity`의 `feature/attack-health`, Unity 커밋 `a564d9c`의 `BreakableObject`·`CatInteraction`·`ResetButton`·`AimHealthDisplay`·`HitFeedback` 및 `CatController`·`RoomManager`, `CasualSolo.unity`다. 아래는 코드와 YAML을 읽어 확인한 구성·동작 경로이며 실행 검증 결과가 아니다. 미확인 항목은 [ADR-014 확인표](adr-014-검증을-코드-유닛-테스트와-사람-플레이-확인으로-분리)에 모은다.

### 사용법

- 좌클릭을 누르면 즉시 한 번 공격하고, 홀드하면 기본 0.25초 간격으로 반복한다. `CatInteraction.attackInterval`은 실행 시에도 최소 0.05초로 제한한다. 프레임당 최대 1회이며 지연된 공격을 몰아서 실행하지 않는다.
- 매 공격은 현재 크로스헤어 대상에 피해 1을 준다. 홀드 중 시선을 옮기면 새 대상이 공격 대상이 된다. `eye` 카메라 기준 `interactRange`의 기본값은 2.5다.
- C 웅크리기 전환, WASD/방향키 이동, 왼쪽 Shift 달리기, Space 점프, 마우스 시선 조작은 유지한다. C 전환은 지상에서만 처리하고 일어설 공간이 없으면 웅크리기를 유지한다.
- 우클릭 긁기·F 물어뜯기·E 리셋 입력은 제거됐다. 리셋도 리셋 오브젝트를 공격해 파손시키는 방식이다.

### 설정 방법

1. 파손 대상 GameObject에 Collider와 `BreakableObject`를 둔다. `maxHealth` 기본값은 3이며 `Awake`에서 최소 1로 보정한다. `scoreValue` 기본값은 10이고 물체별 파손 점수로 설정한다. 체력 0에서 한 번만 파손·점수 지급하며, `ResetState`는 체력과 초기 위치·회전을 복원한다.
2. 피격 반응을 받을 물체마다 같은 GameObject에 `HitFeedback`을 붙인다. 자기 `BreakableObject.Damaged`만 구독하며 단일 인스턴스 제한이나 전체 방출 예산은 없다. `minInterval` 기본값은 0.1초이고 간격 내 일반 피격 효과는 생략하지만 파손 피격은 한 번 방출한다. 흔들림은 루트가 아닌 자식 렌더러 중 자신과 모든 자손에 Collider·Rigidbody가 없는 후보에만 적용하며, 후보가 없으면 생략한다.
3. 활성 GameObject에 `AimHealthDisplay`를 붙인다. 활성 `CatInteraction`을 자동 탐색하므로 별도 인스펙터 참조는 없다. `CatInteraction.eye`에는 조준 카메라를 연결한다. 체력 UI는 공유된 `AimTarget`을 읽고 공격·피격 이벤트를 구독한다. 체력 막대·현재/최대 값, 피격 0.15초 점멸, 파손 후 최대 0.15초 유지, 공격 중 표시와 해제 후 0.1초 잔상을 코드로 구성한다. 대상 전환 시 즉시 교체하며 일반 조준 이탈 시 숨긴다(방금 파손된 대상은 유지 시간 예외).
4. 리셋 오브젝트에는 Collider·`BreakableObject`·`ResetButton`을 함께 둔다. `ResetButton.Awake`가 `scoreValue`를 인스펙터 값과 무관하게 0으로 강제한다. 자기 파손 이벤트의 중복 요청을 합쳐 다음 프레임 `RoomManager.Instance?.ResetAll()`을 호출하며 비활성화하면 대기 요청을 취소한다. 활성 `RoomManager`와 점수 처리용 `ScoreManager`를 구성해야 한다. `BreakableObject.Start`에서 등록된 리셋 오브젝트 자신도 복원 대상이며 `ResetAll`은 점수를 초기화하지 않는다.

### 기존 씬 영향과 #25 인계

- `CasualSolo.unity`의 기존 파손 대상 5개에는 제거된 `breakType`·`scratchChannelDuration` YAML이 남아 있다. 현행 C#에는 이 필드가 없다. 기존 씬의 새 `maxHealth` 역직렬화 결과는 에디터에서 확인하지 않았다.
- 기존 `ResetButton` 오브젝트에는 Transform·MeshFilter·MeshRenderer·BoxCollider·ResetButton만 있고 `BreakableObject`가 없다. 따라서 현재 구성 그대로 실행하면 `ResetButton.Awake`의 `GetComponent<BreakableObject>()`가 null이고 `breakable.scoreValue = 0`에서 `NullReferenceException`이 발생하는 코드 경로다. 이는 Play 관찰 결과가 아니며 `[RequireComponent]` 선언만으로 기존 YAML이 보완됐다고 간주하지 않는다.
- 실제 씬 배선은 #25의 `CatDen` 구성이 담당한다. 리셋 오브젝트의 두 컴포넌트 구성, 활성 오브젝트의 `AimHealthDisplay`, 물체별 `HitFeedback`, 카메라·관리자 연결을 인계한다. `CasualSolo` 삭제는 #25 마지막 커밋에서 수행한다. #28 단계 7에서는 씬을 수정하거나 삭제하지 않았다.
