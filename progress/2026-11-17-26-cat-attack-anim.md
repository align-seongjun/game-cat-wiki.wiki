# #26 cat-attack-anim 진행 기록

> 최초 작성일: 2026-11-17

- 2026-11-17 #26 단계 1(팩·리그 조사): [개발 가이드라인의 Blender 대응과 관리](../game-cat-development-guidelines#blender-대응과-관리-2026-11-17)에 조사 보고서 `.relay/artifacts/2026-11-17/150456-cat-attack-anim-1-development.md`와 메인 세션의 Blender 5.2.1 배경 모드 읽기 전용 후속 관찰을 구분 기록. 재사용 가능한 공격 클립 없음, Cat 원본 대응 유력(본 24개 대응), 오른쪽 앞발 체인·기존 곡선 충돌 가능성 및 A 불가·B 채택·C 대안을 정리. 사용자의 오른쪽 앞발 후려치기·B 라이브 세션 제작 선택(2026-11-17)과 `game-cat-blend/Cat/Cat.blend` 작업 사본·출처 기록·복사 직후 해시 일치를 기록. 공격 제작·내보내기·Unity 적용·사람 동작 확인은 미완료이며 이번 호출은 문서만 변경, 유닛 테스트 미수행.

- 2026-11-17 #26 단계 2(공격 클립): modeler는 game-cat-blend 쓰기 범위 제한으로 제작하지 못했고(relay-workflow #244), 메인 세션이 라이브 Blender MCP로 작업 사본에 IKFrontRight 위치 키 6개의 Attack(24fps·0.25초)을 제작·내보내기. Unity 8191e86에 CatAttack.fbx와 임포트 설정 반영. PROVENANCE.txt에 제작 후 사본·FBX 해시 기록, 팩 원본·Untitled.blend 해시 불변은 메인 세션 전달 관찰. Blender 모션 모양은 Relay #2 사람 확인 대기.
- 2026-11-17 #26 단계 3(연결·QA): Unity 87f0e88·9cc1a2f에 이벤트 재시작 컴포넌트·오른쪽 앞발 마스크·Attack Override 레이어·CatDen Player 연결 구현. 사용자 승인으로 IsAttacking 연결 대신 이벤트 방식 허용 후 `.relay/artifacts/2026-11-17/153050-cat-attack-anim-3-qa.md`에서 코드·YAML 6개 점검 충족, 새 문제 없음(앞선 152731 보고서의 IsAttacking 미충족 해소). QA 유닛 테스트·Unity 실행 미수행; 메인 세션의 컴파일 에러 0·편집 모드 본 변화·Empty 복귀·재시작 관찰은 별도 근거이며 CatDen 실제 조작·회귀는 Relay #3·#4 사람 확인 대기.
- 2026-11-17 #26 단계 4(문서화): [개발 가이드](game-cat-development-guidelines#26-공격-애니메이션-2026-11-17)의 조사 결과를 최종 제작 상태에 맞추고 구조·재제작 절차·검증 근거·한계를 기록. [ADR-018](adr-018-공격-모션을-마스크된-override-레이어와-이벤트-재생으로-처리)과 ADR 인덱스 추가. 구현됨·QA 정적 검토 충족·메인 세션 MCP·Blender 관찰·사람 확인 대기를 구분했으며 문서만 변경, 유닛 테스트 미수행. Relay #2·#3·#4는 계속 사람 확인 대기.
