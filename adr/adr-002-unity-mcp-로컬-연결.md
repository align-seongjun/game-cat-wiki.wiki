# ADR-002: Unity MCP를 로컬 연결로 전환

> 일자: 2026-09-24 · 상태: Accepted

## 맥락

`com.ivanmurzak.unity.mcp`(0.93.0)를 설치하고 Unity 에디터 안 "AI Game Developer" 창에서 Claude Code용으로 Configure하면, 기본값은 **Cloud 모드**다 — 로컬 서버(`gamedev-mcp-server`, `localhost:26597`)는 그대로 띄우지만, Claude Code가 실제로 접속하는 `.mcp.json`의 엔드포인트는 `https://ai-game.dev/mcp/p/<id>`(클라우드 릴레이)로 생성된다. OAuth 로그인도 요구한다.

## 결정

에디터의 Connection 설정을 **Custom**으로 바꾸고 Reconfigure해서, `.mcp.json`이 `http://localhost:26597/...`를 직접 가리키도록 한다.

## 근거

- Cloud 모드는 씬·코드 정보가 로컬에서 실행 중인 서버를 거쳐 `ai-game.dev`라는 제3자 서비스를 왕복한다 — 개인 프로젝트 데이터를 불필요하게 외부로 내보낼 이유가 없다.
- 로컬 서버 자체는 이미 `localhost`에 바인딩돼 있어(`MCP_BIND=loopback` 기본값) 클라우드 릴레이 없이도 완전히 동작한다.
- OAuth 로그인 없이 바로 연결 가능해 셋업이 더 단순하다.

## 결과

- `.mcp.json`이 `http://localhost:26597/p/<id>`를 가리키도록 재생성됨, `claude mcp list`에서 정상 연결 확인.
- `UserSettings/AI-Game-Developer-Config.json`(로컬 전용 설정, gitignore 대상)에 `connectionMode`가 저장되며, Unity 에디터가 이 파일을 기준으로 `.mcp.json`을 재생성하므로 **`.mcp.json`을 직접 손으로 고쳐도 에디터가 재시작/Reconfigure 시 되돌려놓는다** — 항상 에디터 UI에서 모드를 바꿔야 한다.
