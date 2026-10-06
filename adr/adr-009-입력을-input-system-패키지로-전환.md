# ADR-009: 입력을 레거시 Input Manager에서 Input System 패키지로 전환

> 일자: 2026-10-07 · 상태: Accepted

## 맥락

입력은 레거시 Input Manager(`Input.GetKeyDown` 등)로 읽고 있었다. 이건 결정한 적이 없는 상태다 — 프로젝트를 batchmode로 생성(`dc668e2`)하면서 기본 설정이 그대로 남았고, Phase 0~1 기록 어디에도 입력 방식을 고른 흔적이 없다. 레거시 입력은 스크립트로 키를 누른 것처럼 만들 수 없다. 그래서 Play 모드 자동 검증은 `CatController.inputSource`로 입력 읽기 자체를 건너뛰어 왔고, 키 바인딩은 한 번도 검증되지 않았다. 이슈 #11(앉기)은 실제 C 키를 누르지 않은 채 커밋 다섯 개가 쌓인 뒤에야 사용자 실플레이에서 버그가 드러났다.

## 결정

- `com.unity.inputsystem` 패키지를 설치하고 Active Input Handling을 Input System Package로 바꾼다.
- `CatController`(이동·달리기·점프·앉기·마우스 시점)와 `CatInteraction`(클릭·F·E)의 입력 읽기를 장치 API(`Keyboard.current`·`Mouse.current`)로 옮긴다. 키 배치는 바꾸지 않는다.
- Play 모드 자동 검증은 가상 장치 입력(Input System의 상태 이벤트 주입)으로 키를 눌러, 실제 키보드와 같은 읽기 경로를 거친다.
- `inputSource`는 남긴다. 아날로그 값을 정확히 넣어야 하는 이동 물리 측정에 쓸 수 있다. 키 바인딩 검증에는 쓰지 않는다.
- 마우스 시점은 레거시 축 값과 같은 감도가 되도록 환산한다.

## 근거

- 검증이 실제 입력 경로를 타야 "코드는 맞는데 키가 안 먹는" 종류의 버그를 자동으로 잡는다.
- Input Actions 에셋 대신 장치 API를 고른 이유: 기존 코드와 1:1로 바뀌어 변경이 두 파일·열 줄 남짓으로 끝난다.

## 트레이드오프로 받아들인 것

- 패키지 의존성이 하나 늘고, 설정을 바꿀 때 에디터를 재시작해야 한다.
- 장치 API는 게임패드·키 리바인딩·로컬 멀티 입력을 다루지 않는다.
- 마우스 감도 환산은 사용자 체감으로만 확인할 수 있다.

## 재검토 조건

게임패드, 키 리바인딩, 한 PC에서 여러 명이 하는 입력 중 하나라도 필요해지면 Input Actions 에셋(`PlayerInput`)으로 옮긴다.

## 관련

이슈 #12. 이슈 #11의 0단계로 같은 브랜치에서 진행한다. [아키텍처 — 이동](game-cat-architecture)의 `inputSource` 설명은 이 ADR에 따라 검증 용도가 좁아진다.
