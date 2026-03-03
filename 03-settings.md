# 설정 (Settings) 가이드

## 설정 파일 계층

| 파일 | 범위 | 위치 |
|------|------|------|
| `~/.claude/settings.json` | 전역 (모든 프로젝트) | 홈 디렉토리 |
| `~/.claude/settings.local.json` | 전역 로컬 (git 무시) | 홈 디렉토리 |
| `.claude/settings.json` | 프로젝트 (팀 공유) | 프로젝트 루트 |
| `.claude/settings.local.json` | 프로젝트 로컬 (git 무시) | 프로젝트 루트 |

**우선순위**: 프로젝트 로컬 > 프로젝트 > 전역 로컬 > 전역

## permissions.allow 작성법

### 기본 문법

```json
{
  "permissions": {
    "allow": [
      "Bash(command-prefix:*)",    // Bash 명령어 허용
      "Read(//path/to/dir/**)",    // 파일 읽기 허용
      "WebFetch(domain:example.com)", // 웹 도메인 허용
      "mcp__server__tool_name"     // MCP 도구 허용
    ]
  }
}
```

### 권한 패턴

```
Bash(docker:*)           # docker로 시작하는 모든 명령
Bash(git status:*)       # git status + 모든 인자
Read(//home/user/**)     # 해당 경로 하위 전체
WebFetch(domain:*.com)   # 해당 도메인
```

### 정리 원칙

1. **범용 규칙 우선**: `Bash(git:*)` > `Bash(git status:*)` + `Bash(git log:*)` + ...
2. **Read 통합**: `Read(//home/user/**)` 하나로 하위 경로 모두 커버
3. **일회성 제거**: 세션 중 자동 추가된 임시 스크립트 경로 정기 삭제
4. **깨진 규칙 제거**: `Bash(1:*)`, `Bash(break)`, `Bash(fi)` 등 쉘 구문 오류

### 추천 기본 권한 세트

```json
{
  "permissions": {
    "allow": [
      "Bash(docker:*)",
      "Bash(git:*)",
      "Bash(sudo:*)",
      "Bash(ls:*)",
      "Bash(ps:*)",
      "Bash(grep:*)",
      "Bash(curl:*)",
      "Bash(make:*)",
      "Bash(bash:*)",
      "Bash(echo:*)",
      "Bash(chmod:*)",
      "Bash(python3:*)",
      "Bash(node:*)",
      "Bash(npm:*)",
      "Bash(npx:*)",
      "Bash(pip:*)",
      "Read(//home/user/**)",
      "Read(//etc/systemd/system/**)"
    ]
  }
}
```

## additionalDirectories

작업 디렉토리 추가. `/home/user`가 기본이면 하위 경로는 불필요.

```json
{
  "permissions": {
    "additionalDirectories": [
      "/tmp"
    ]
  }
}
```

**주의사항**:
- 상위 경로가 이미 있으면 하위 경로 중복 추가 금지
- glob 패턴 (`{css,js}`) 사용 불가 — 정확한 경로만

## MCP 서버 설정

### settings.local.json에서 활성화

```json
{
  "enableAllProjectMcpServers": true,
  "enabledMcpjsonServers": ["server-name"]
}
```

### .mcp.json (프로젝트 루트, git 커밋 권장)

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-name"],
      "env": { "KEY": "value" }
    }
  }
}
```

## 추천 MCP 서버

| 카테고리 | 서버 | 트리거 신호 |
|---------|------|------------|
| 문서 | context7 | React, Vue, FastAPI 등 사용 시 |
| 브라우저 | Playwright MCP | E2E 테스트, 시각적 검증 |
| DB | PostgreSQL MCP | 직접 Postgres 사용 시 |
| VCS | GitHub MCP | GitHub 원격 저장소 |
| 모니터링 | Sentry MCP | @sentry/* 의존성 |
| 컨테이너 | Docker MCP | docker-compose.yml 존재 |

**디버깅**: `claude --mcp-debug`
