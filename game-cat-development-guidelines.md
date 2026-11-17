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

### 기존 씬 영향과 #25 인계 완료

#28 단계 7 당시 `CasualSolo`에는 제거된 YAML 필드와 리셋 오브젝트의 `BreakableObject` 누락이 있었다. 이 기록은 당시 정적 검토이며 Play 관찰이 아니다. #25에서 CatDen에 새로 배선했고, Unity `01f41fc`에서 `CasualSolo.unity`와 `.meta`를 삭제했다. 빌드 설정의 유일한 활성 씬은 `Assets/Scenes/CatDen.unity`다. 과거 씬은 Git 이력으로 확인한다.

## CatDen 확인용 씬 (2026-11-17)

개발자가 이동·공격·표시를 반복 확인하는 씬이다. [ADR-015](adr-015-catden을-확인용-진입-씬으로-전환)에 결정과 구현 근거를 기록한다. 구현됨과 검증됨을 구분하며, 검증 상태의 원본은 [ADR-014의 #25 확인 기록](adr-014-검증을-코드-유닛-테스트와-사람-플레이-확인으로-분리)이다.

### 구성과 사용 순서

`Assets/Scenes/CatDen.unity`를 열고 사람이 Play에서 아래 순서로 조작한다. 이는 확인 방법이며 각 세부 항목의 실행 통과를 선언하는 목록은 아니다.

| 스테이션 | 조작·확인 방법 |
|---|---|
| 1 시작 (`START`) | 마우스로 시선을 돌리고 WASD로 이동, Shift로 달린다. |
| 2 오르기 (`CLIMB`) | Space로 계단을 올라 위의 액자를 공격한다. |
| 3 좁은 틈 (`SQUEEZE`) | C로 웅크려 `CatFlapGap`을 통과한다. 소파 밑 틈은 막혀 있으며 포복 방향은 #35 후속이다. |
| 4 공격 (`ATTACK`) | 크로스헤어로 대상을 조준하고 좌클릭해 HP 표시와 피격 반응을 본다. |
| 5 연속 공격 (`HOLD`) | 좌클릭을 홀드해 반복 타격·파손·점수를 확인한다. |
| 6 리셋 (`RESET`) | 빨간 큐브를 공격해 파손시키고 물체 복원과 점수 유지를 확인한다. |

`AimHealthDisplay`·`RoomManager`·`ScoreManager`는 각각 1개다. `SofaSeat`·`LampWire`·`PictureFrame`·`Remote`·`SofaCushion`·`PlantPot`·`ResetButton`에 `BreakableObject`와 `HitFeedback`이 각각 붙어 있다. 리셋은 HP 1·점수 0이다. 현재 대상 배치에는 흔들림 후보 자식이 없어 흔들림은 생략된다(QA 정적 검토 근거).

### 좌표 평면 격자와 거울

- 바닥·벽의 `WorldGrid.shader`는 월드 좌표 기준이다. **0.4m=1U**, 다섯 칸인 **2m마다 굵은 선**을 그린다. 바닥은 XZ, 벽은 법선에 따라 ZY 또는 XY 평면을 사용한다. 바닥의 숫자 18개는 **미터 좌표**이며 U 개수가 아니다. 원점 축은 X축 빨강·Z축 파랑이다. 숫자 간격의 어긋남은 사람이 수용했으며 정밀 눈금 품질 보증은 아니다. [ADR-017](adr-017-확인용-격자를-월드-좌표로-표시)
- 동쪽 벽 `Mirror_EastWall`은 자세와 이동을 관찰하는 **개발용 도구**다. 반사 카메라로 전신을 보여 주며 가구용 거울의 제품 사양으로 삼지 않는다. 가구용 방식은 #40에서 별도로 정한다.
- `MirrorFrame_East`는 충돌체 없는 테두리다. `MirrorBumper_East`는 Renderer 없는 비트리거 BoxCollider이며 두께 0.37이다. 접근 제한은 구현됐지만 Play 적합성은 #41 접시형 충돌 적용 뒤 재확인한다. #38 머리 보정은 채택하지 않았다. [ADR-016](adr-016-개발용-거울과-접근-한계-콜라이더)

### 후속 안건

모든 번호는 [game-cat-unity #25](https://github.com/align-seongjun/game-cat-unity/issues/25)의 후속 이슈다. 아래 내용은 구현 완료를 뜻하지 않는다.

| 이슈 | 후속 내용 |
|---|---|
| [#26](https://github.com/align-seongjun/game-cat-unity/issues/26) | 파괴 애니메이션과 Blender 원본·부품 분리 작업 |
| [#31](https://github.com/align-seongjun/game-cat-unity/issues/31) | 점수 귀속 |
| [#34](https://github.com/align-seongjun/game-cat-unity/issues/34) | 영어·한국어 문구 |
| [#35](https://github.com/align-seongjun/game-cat-unity/issues/35) | 포복 |
| [#36](https://github.com/align-seongjun/game-cat-unity/issues/36) | 점프 단위 |
| [#37](https://github.com/align-seongjun/game-cat-unity/issues/37) | 충전 점프(#36 선행) |
| [#38](https://github.com/align-seongjun/game-cat-unity/issues/38) | 머리 관통 보류 |
| [#40](https://github.com/align-seongjun/game-cat-unity/issues/40) | 가구용 거울 |
| [#41](https://github.com/align-seongjun/game-cat-unity/issues/41) | 접시형 충돌. 적용 뒤 거울 접근 한계 재확인 |

## Blender 대응과 관리 (2026-11-17)

#26 담당자가 원본을 추적하기 위한 기록이다. 근거는 읽기 전용 조사 `.relay/artifacts/2026-11-10/001448-cat-den-3-development.md`(워크스페이스 기준), 아래 #26 조사 자료 및 2026-11-17 사용자 결정이다. 원본 분리와 관리 작업은 **#25에서 분리 실행하지 않고 #26으로 넘긴다**. 별도 Git 저장소를 만들지 않고 `game-cat-blend/`를 유지한다. 조사 보고서의 `Source/` 분리 경로는 제안일 뿐 확정 구조가 아니다.

### 원본 대응표

가구 후보는 `game-cat-blend/Untitled.blend`다. 조사 당시 크기 114,532 bytes, SHA-256 `0d1e4c895a5e81d8bdbe4953d6e4dbe3e0502e38a3739fec83dbf86b20acc96e`이며 이후 상태를 보증하지 않는다. FBX 경로는 Unity `Assets/Models/` 기준이다.

| FBX | 원본 후보·오브젝트 | 판정 |
|---|---|---|
| `Furniture/Sofa.fbx` | `Untitled.blend` / `Sofa` | 대응 추정 |
| `Furniture/SofaCushion.fbx` | `Untitled.blend` / `SofaCushion` | 대응 추정 |
| `Furniture/Remote.fbx` | `Untitled.blend` / `Remote` | 대응 추정 |
| `Furniture/PictureFrame.fbx` | `Untitled.blend` / `PictureFrame` | 대응 추정 |
| `Furniture/PlantPot.fbx` | `Untitled.blend` / `PlantPot` | 대응 추정 |
| `Cat/Cat.fbx` | `game-cat-assets/Animal Pack Vol.2 by @Quaternius/Blends/Cat.blend` | 유력(본 24개 대응). 이름·부모 구조 일치, 파일 단위 동일 원본 증명은 아님 |

가구는 오브젝트·메시명과 재질이 대응하지만 내보내기 당시 원본 해시와 정점·UV 비교 자료가 없어 동일 원본이라고 단정하지 않는다. 조사한 `Untitled.blend`에는 Cat이 없다. Cat 후보의 위치와 본 대응은 아래 #26 조사에서 보완했으며, 동일 원본이라는 증명은 아직 없다. 각 가구 내부는 한 메시이며 부품 경계·UV·원점 적합성은 미확인이다. 무손실 자동 분리가 가능하다고 가정하지 않는다.

### #26 공격 애니메이션: 팩·리그 조사와 최종 제작 결과

**근거와 관찰 범위(2026-11-17)**: 워크스페이스 기준 조사 보고서 `.relay/artifacts/2026-11-17/150456-cat-attack-anim-1-development.md`는 FBX·Unity 코드의 읽기 전용 조사다. 당시 `*_for_cli`는 실행 파일을 찾지 못해 `.blend` 내부 조사가 막혔다. 이후 메인 세션이 Blender 5.2.1을 배경 모드(`-b`, 저장 없음)로 직접 실행한 읽기 전용 관찰값을 전달했으며, 아래 `.blend` 관찰은 이 후속 근거다. 이 문서 호출에서 Blender나 Unity를 실행한 결과는 아니다.

#### 관찰: 클립과 재활용 범위

| 출처 | 관찰 | 채택·용도 |
|---|---|---|
| `Blends/Cat.blend` | Action은 `Idle`, `Walking` 두 개뿐. 각각 0~40프레임, fcurve 240개, 본 24개, fake user. fps 24 | 메시·리그·스키닝과 기존 이동 클립 재활용. Idle은 자세·복귀 참고, Walking은 이동 유지용이며 공격으로 직접 쓰지 않음 |
| `Blends/Dog.blend`, `Blends/Wolf.blend` | 각각 `Idle`, `Walking` | 고양이 앞발 공격으로 재사용할 클립 없음 |
| `Blends/Eagle.blend` | `Flying`, `Idle` | 고양이 앞발 공격으로 재사용할 클립 없음 |
| `Blends/Piranha.blend` | `Bite`, `Swimming`. 본 9개 물고기 리그 | Bite는 타이밍 참고만 가능하며 Cat 앞발 리그에 직접 재사용 불가 |
| Unity `Jump`, `Squeeze`, `Crouch` | 기존 `CatClipBuilder`가 Unity 에디터 코드로 만드는 정적 자세 클립 | 공격 제작에 그대로 사용 불가. 기존 생성 메뉴는 실행하지 않음 |

조사한 팩 전체에 고양이 앞발 공격으로 재사용할 수 있는 클립은 없다. 신규 제작 범위는 오른쪽 앞발의 준비·후려치기·복귀 한 동작이다. 최종 제작에서는 기본 반복 주기와 같은 0.25초 Attack 클립을 새로 만들었다. 구현 근거와 남은 품질 확인은 아래 공격 애니메이션 절을 따른다.

#### 관찰: 원본 대응과 앞발

- Cat 원본 후보 SHA-256: `e9836027dc8591fd2da03e6d8d6575972bc5c7aebaa17a0762b82f7bc37264de`. 오브젝트는 `Cat`(MESH)·`CatArmature`(ARMATURE)이며 둘 다 스케일 1·회전 0이다.
- Unity `Assets/Models/Cat/Cat.fbx`와 팩 `FBX/Cat.fbx`의 SHA-256은 `24d03762bcbcdf5414516354b0d80c6580a0ffd7b5abe4d8edd26ad7bf7a0db5`로 같다. **두 FBX 파일 내용의 동일성**은 확인됐지만 `.blend`와 FBX의 파일 단위 동일 원본 증명은 아니다.
- Cat.blend의 본 24개는 Unity Cat.fbx와 이름·부모 구조가 같다: `Bone`, `Bone.001`~`Bone.019`, `IKFrontRight`, `IKFrontLeft`, `IKBackRight`, `IKBackLeft`. 이 근거로 원본 대응을 **유력**으로 판정한다.
- 오른쪽 앞발은 `Bone.014 → Bone.015 → Bone.016`이며 y=-0.4로 `IKFrontRight`와 같은 쪽이다. 왼쪽은 `Bone.017 → Bone.018 → Bone.019`, y=+0.395다. 두 체인 모두 `Bone/Bone.001` 아래이고 `IKFront*` 본으로도 구동된다.
- 1단계 조사 당시 Unity `CatAnimator.controller`는 `Base Layer` 하나에 `Locomotion`·`Jump`·`Squeeze`·`Crouch`가 있다. 파라미터는 `Speed`(Float), `Grounded`·`Narrow`·`Crouch`(Bool), 아바타는 Generic이다. 당시 공격 상태·레이어는 없었으며, 최종 구현에서 별도 Attack 레이어를 추가했다.
- Idle·Walking은 앞발 회전 곡선을 이미 사용하고 Walking은 앞다리 상부 위치 곡선도 사용한다. 공격용 마스크 레이어만으로 자세 충돌이 해결된다고 보장하지 않는다. 최종 제작 후 메인 세션이 두 FBX를 같은 방식으로 불러 오브젝트 변환·본 위치가 같음을 관찰했다. 이동 중 혼합 품질은 사람 확인 대기다.

#### 제작 경로 비교와 사용자 결정

| 경로 | 조사에 따른 판단 | 채택 상태 |
|---|---|---|
| A. 팩 클립 직접 재활용 | 대응하는 고양이 공격 클립이 없어 불가 | 미채택 |
| B. Blender 신규 제작·별도 FBX 내보내기 | 기존 리그를 쓰며 궤적·보간을 조정할 수 있음. IK 베이크·내보내기 대응은 메인 세션이 후속 관찰 | 사용자 채택·제작: Blender 라이브 세션 |
| C. Unity 에디터 코드로 곡선 생성 | 현재 FBX 경로를 쓸 수 있으나 기존 생성기는 정적 자세뿐이므로 새 생성 로직 필요 | 대안으로 기록 |

**사람의 승인 사실**: 사용자는 2026-11-17 오른쪽 앞발을 들어 후려치는 한 가지 동작과 B 경로를 선택했다. 이는 제작 방향 승인으로, 완성 동작의 화면 관찰이나 Unity 회귀 검증 통과를 뜻하지 않는다.

#### Cat 작업 사본과 제작 주체

작업 사본은 `game-cat-blend/Cat/Cat.blend`이며 출처·복사 직후 해시와 제작 후 사본·FBX SHA-256은 `game-cat-blend/Cat/PROVENANCE.txt`에 기록한다. 이 파일의 15:12 KST 기록은 복사 직후 상태이고, 15:20 KST 추가 기록은 Attack 제작 후 상태다. 팩 원본과 `Untitled.blend`는 메인 세션이 해시 불변을 확인했다고 전달했다. `.blend`와 기존 FBX가 동일 원본이라는 증명으로 확대하지 않는다. `game-cat-blend/`는 Git 관리 밖이며 위키 커밋에 작업 사본은 포함되지 않는다.

modeler(codex)는 Unity 레포 밖 `game-cat-blend`에 쓰지 못해 제작을 시작하지 못했다(`relay-workflow #244`, 단계 2 개발 보고서). 메인 세션이 라이브 Blender에서 Blender MCP로 직접 제작·저장·내보내기를 수행했다. 이후 사용자가 `.relay/agents.json`의 modeler `repos`에 `game-cat-blend`를 등록하게 했으나 실제 호출로 쓰기 가능 여부를 시험하지는 않았다.

### 백업·내보내기 기록 권장 항목

아래는 권장안이며 백업 생성이나 복원 검증 완료 기록이 아니다. 조사 도구가 보고한 백업은 없고 외부 백업 존재 여부도 미확인이다.

- 변경 전에 원본과 외부 의존 파일을 보존한다. 상대 경로·바이트 수·SHA-256·백업 시각과 시간대를 기록하고 복사본 해시 일치·복원 가능성을 확인한 뒤 기존 백업을 교체한다.
- 대응표에 자산 ID, 원본 경로·해시, Collection/Object/Mesh, FBX 경로·해시, Unity `.meta` GUID, 판정·근거를 기록한다. 대응이 확인되기 전에는 기존 파일·메시명을 임의로 바꾸지 않는다.
- 내보내기마다 Blender·FBX exporter 버전, 선택 대상, 단위·배율, Forward/Up, 변환·모디파이어 적용, 삼각화·법선·스무딩, UV·색상, 재질·텍스처 포함 방식, 리그·애니메이션 범위를 남긴다.
- 원점 변경 시 조립 기준 변환, 부품 분리 시 재질 슬롯·면 할당과 절단면 UV를 기록한다. 조사에서 관찰한 FBX `UnitScaleFactor=100`, X 회전 약 -90도, Unity `globalScale=1`만으로 내보내기 옵션 전체를 복원하지 않는다.

## #26 공격 애니메이션 (2026-11-17)

공격 클립을 다시 만들거나 Unity 연결을 유지하는 개발자를 위한 절이다. 구조적 결정은 [ADR-018](adr-018-공격-모션을-마스크된-override-레이어와-이벤트-재생으로-처리)을 따른다. 아래 구현은 Unity `feature/cat-attack-anim`의 `8191e86`·`87f0e88`·`9cc1a2f` 기준이며 사람의 모션 품질 승인은 남아 있다.

### 구조와 알림 흐름

| 요소 | 구현된 구성 |
|---|---|
| 클립 | `Assets/Models/Cat/CatAttack.fbx`의 `Attack`: 24fps, 0~6프레임, 0.25초, 루프 없음. 최대 휘두름 0.125초이며 처음·끝 자세는 동일 |
| 마스크 | `Assets/Animation/CatAttackRightPaw.mask`: `CatArmature/Bone/Bone.001/Bone.014`와 그 아래 `Bone.015`, `Bone.016`만 활성. 나머지 경로는 비활성 |
| 레이어 | `CatAnimator.controller`의 `Attack`: Override, 가중치 1, 위 마스크 적용. 기본 상태 `Empty`, `Attack → Empty`는 종료 시간 1·전환 시간 0 |
| 컴포넌트 | CatDen `Player`의 `CatAttackAnimator`: Player의 `CatInteraction`과 `Cat_Visual`의 Animator 참조 |

`CatInteraction.AttackAttempted → CatAttackAnimator → Animator.Play(Attack, Attack 레이어, 0f)` 순으로 대상 유무와 관계없이 매 공격 시도마다 처음부터 재생한다. 반복 주기는 기존 `attackInterval`이 정하며 새 컴포넌트에는 Update 폴링·반복 타이머·피해·Physics 호출이 없다. `OnEnable`에서 구독하고 `OnDisable`에서 해제한 뒤 Empty로 복귀한다. 좌클릭을 놓아 추가 알림이 없으면 재생 중인 클립은 종료 후 Empty로 돌아간다. 기존 Base Layer·파라미터·Crouch는 변경하지 않았다.

### 클립을 다시 만드는 절차

1. 팩 원본 대신 `game-cat-blend/Cat/Cat.blend` 작업 사본을 열고 Action `Attack`을 선택한다. 팩의 Cat에는 Idle·Walking만 있어 공격 클립 직접 재활용은 불가능했다.
2. 오른쪽 앞발의 `Bone.015`에 있는 IK 제약(체인 길이 2, 타깃 `IKFrontRight`)을 유지하고, 타깃의 위치 키를 프레임 0·1·2·3·5·6에서 조정한다. 24fps·0~6프레임 범위와 처음·끝 자세를 유지한다. 원본·Idle·Walking을 덮어쓰지 않는다.
3. Blender 5.2.1의 `export_scene.fbx`로 `CatArmature`와 `Cat`만 선택해 ARMATURE·MESH를 내보낸다. `bake_anim=True`, `bake_anim_use_all_bones=True`, `bake_anim_use_nla_strips=False`, `bake_anim_use_all_actions=False`(Attack만), `bake_anim_force_startend_keying=True`, `bake_anim_step=1.0`, `bake_anim_simplify_factor=0`이며 나머지는 당시 기본값이다. 산출물은 `Assets/Models/Cat/CatAttack.fbx`다. 다른 Blender 버전의 기본값까지 같다고 가정하지 않는다.
4. Unity 임포트에서 클립 이름 `Attack`, 루프 없음, Generic 리그, Avatar Definition `Copy From Other`와 기존 `CatAvatar`를 다시 적용한다. 기존 Cat.fbx와 같은 방식으로 불러 오브젝트 변환·본 위치를 비교한다. 출처 기록에 사본·FBX 해시와 내보내기 조건을 갱신한다.
5. Attack 상태의 클립과 마스크를 다시 연결한다. 활성 경로는 `CatArmature/Bone/Bone.001/Bone.014`, 그 하위 `Bone.015`, 그 하위 `Bone.016`뿐이다. Empty 기본 상태와 종료·전환 시간을 유지하고, 사람에게 아래 모션·회귀 확인을 요청한다.

### 검증 근거와 남은 확인

| 구분 | 확인 범위 |
|---|---|
| 구현됨 | `8191e86`: FBX·임포트, `87f0e88`: 컴포넌트, `9cc1a2f`: 마스크·레이어·CatDen 연결 |
| 코드 검토(qa) 통과 | `.relay/artifacts/2026-11-17/152731-cat-attack-anim-3-qa.md`는 IsAttacking 연결만 미충족. 2026-11-17 사용자 승인 기준 변경 뒤 `153050-cat-attack-anim-3-qa.md`에서 코드·YAML 6개 점검 충족, 새 문제 없음. 유닛 테스트·Unity 실행 검증은 미수행 |
| 메인 세션이 MCP·Blender로 확인 | 전달된 관찰: 컴파일 에러 0, 같은 방식으로 불러온 두 FBX의 오브젝트 변환·본 위치 일치. 편집 모드 Animator.Update 평가 중 Bone.014·Bone.015만 변하고 왼쪽 앞발·등은 유지, 0.25초 뒤 Empty 복귀. 재시작 시 정규화 시간은 0.1초 후 0.40에서 0.000으로 돌아감. 클립에서 움직이는 본은 Bone.014(최대 58도)·Bone.015(최대 124도)뿐. 이는 이 문서 호출의 실행 검증이나 사람 Play 확인 결과가 아님 |
| 사람 확인 대기 | Relay #2: Blender Attack Action의 준비·휘두름·복귀 모양. Relay #3: CatDen 거울에서 좌클릭 첫 공격·유지 반복·해제·빠른 재클릭·빈 공간 공격의 모양과 복귀. Relay #4: 이동·점프·앉기 전환 중 공격과 비활성화 후 복귀, 피해·흔들림·파티클 중복 없음 |

### 알려진 한계

1인칭에서는 본체가 숨겨져 공격 모션은 CatDen 거울에서 확인한다. 앞발은 오른쪽 한 가지로 고정한다. 클립 길이를 바꾸면 `attackInterval`과 다시 맞춰야 한다. 현재 0.25초 클립과 기본 간격이 같다는 판단을 모든 간격 설정의 품질 보증으로 삼지 않는다. 이동·점프·앉기와의 시각적 혼합 품질 및 실제 조작 회귀는 위 사람 확인 전까지 미확인이다.
