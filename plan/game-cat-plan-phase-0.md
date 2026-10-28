# Phase 0 — 프로젝트 셋업

> 최초 작성일: 2026-09-24 (완료 후 소급 작성 — 위키 스캐폴드보다 코드가 먼저 나간 순서 위반 사례, [outofdate.md](outofdate) 변경 로그 참조)

**목표**: Unity 프로젝트 스캐폴드 + 로컬 Unity MCP 연결까지 끝내서, 이후 Phase가 agentdesk(기획→개발→QA) 파이프라인으로 돌아갈 수 있는 상태를 만든다.

## 이 Phase에서 볼 문서

- [아키텍처 — 엔진·플랫폼](game-cat-architecture#엔진플랫폼), [개발 도구](game-cat-architecture#개발-도구unity-mcpblender-mcp)
- [ADR-001](adr-001-unity-엔진-선택), [ADR-002](adr-002-unity-mcp-로컬-연결)

## 작업 항목

- [x] Unity Hub CLI로 Unity 6000.6.2f1(Apple Silicon) 설치
- [x] `game-cat-unity` 프로젝트 배치모드 생성
- [x] `com.ivanmurzak.unity.mcp` 0.93.0 설치(OpenUPM scoped registry, 의존성 `extensions.unity.playerprefsex` 스코프 누락 문제 해결)
- [x] Unity MCP 연결을 Cloud(ai-game.dev 릴레이)에서 Custom(로컬 `localhost:26597`)으로 전환 — [ADR-002](adr-002-unity-mcp-로컬-연결)
- [x] git 레포 초기화, Unity 표준 `.gitignore` + `Library/mcp-server/` 추가
- [x] `claude mcp list`로 프로젝트 MCP 연결 확인

## 완료 기준

- `claude mcp list`에서 `ai-game-developer` 서버가 `http://localhost:...`로 연결됨(ai-game.dev 아님)
- `git status` clean, 첫 커밋 완료
