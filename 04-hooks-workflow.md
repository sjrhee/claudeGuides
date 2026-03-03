# 훅 & 워크플로우 가이드

## 훅 (Hooks)

Claude Code 이벤트에 자동 반응하는 명령어. `settings.json`에 설정.

### 훅 구조

```json
{
  "hooks": {
    "EventType": [
      {
        "matcher": "패턴",
        "hooks": [
          {
            "type": "command",
            "command": "실행할 명령"
          }
        ]
      }
    ]
  }
}
```

### 이벤트 타입

| 이벤트 | 시점 | 용도 |
|--------|------|------|
| PreToolUse | 도구 실행 전 | 차단, 검증 |
| PostToolUse | 도구 실행 후 | 자동 포맷팅, 테스트 |
| Notification | 알림 발생 시 | 사운드, 데스크톱 알림 |

### 실전 훅 패턴

#### 자동 포맷팅 (PostToolUse - Edit/Write 후)

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{
          "type": "command",
          "command": "prettier --write $CLAUDE_FILE_PATH"
        }]
      }
    ]
  }
}
```

**언어별 포맷터**:
| 언어 | 포맷터 | 트리거 파일 |
|------|--------|------------|
| JS/TS | Prettier | `.prettierrc` |
| Python | Black/Ruff | `pyproject.toml` |
| Go | gofmt | `go.mod` |
| Rust | rustfmt | `Cargo.toml` |

#### 보호 (PreToolUse - 차단)

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{
          "type": "command",
          "command": "echo $CLAUDE_FILE_PATH | grep -qE '\\.(env|secret|credential)' && echo 'BLOCK: 민감 파일 수정 차단' && exit 1 || exit 0"
        }]
      }
    ]
  }
}
```

**차단 추천 대상**:
- `.env`, `credentials.json`, `secrets.yaml` — 민감 파일
- `package-lock.json`, `yarn.lock`, `Cargo.lock` — 패키지 매니저가 관리

#### 알림 (Notification)

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "idle_prompt",
        "hooks": [{
          "type": "command",
          "command": "notify-send 'Claude Code' '입력 대기 중'"
        }]
      }
    ]
  }
}
```

| matcher | 상황 |
|---------|------|
| `idle_prompt` | 60초 이상 입력 대기 |
| `permission_prompt` | 권한 승인 요청 |
| `auth_success` | 인증 성공 |

---

## Hookify 규칙

패턴 매칭으로 메시지를 주입하는 마크다운 규칙 파일.
`.claude/hookify.<rule-name>.local.md`에 저장 (`.gitignore`에 추가).

### 최소 규칙

```markdown
---
name: warn-dangerous-rm
enabled: true
event: bash
pattern: rm\s+-rf
---

**경고**: `rm -rf` 사용이 감지되었습니다.
- 삭제 대상이 정확한지 확인하세요
- 대안: `trash-put` 또는 임시 디렉토리 이동
```

### 이벤트별 매칭 필드

| 이벤트 | 매칭 가능 필드 |
|--------|--------------|
| bash | `command` |
| file | `file_path`, `new_text`, `old_text`, `content` |
| stop | (완료 체크리스트용) |
| prompt | `user_prompt` |

### 고급: 다중 조건

```yaml
conditions:
  - field: file_path
    operator: regex_match
    pattern: \.env$
  - field: new_text
    operator: contains
    pattern: API_KEY
```

**연산자**: `regex_match`, `contains`, `equals`, `not_contains`, `starts_with`, `ends_with`

### 실전 규칙 예시

| 규칙 이름 | 이벤트 | 패턴 | 동작 |
|----------|--------|------|------|
| warn-dangerous-rm | bash | `rm\s+-rf` | warn |
| block-console-log | file | `console\.log\(` | block |
| warn-eval | file | `eval\(` | warn |
| block-innerhtml | file | `innerHTML\s*=` | block |
| warn-sudo | bash | `sudo\s+` | warn |
| check-deploy | prompt | `deploy.*production` | warn (체크리스트) |

---

## 워크플로우 최적화

### 자동화 계층 구조

```
MCP 서버     → 외부 서비스 연결 (DB, GitHub, Slack 등)
  ↓
훅 (Hooks)   → 도구 사용 시 자동 실행 (포맷팅, 차단)
  ↓
Hookify 규칙 → 패턴 매칭으로 메시지 주입
  ↓
스킬 (Skills) → 반복 가능한 워크플로우 패키지
  ↓
에이전트      → 복잡한 자율 멀티스텝 작업
```

### 추천 워크플로우

**코드 작성 사이클**:
```
architect-conductor (설계)
  → modular-code-architect (구현)
    → code-reviewer (리뷰)
      → code-simplifier (정리)
```

**자동 메모리 활용**:
```
~/.claude/projects/<project>/memory/
├── MEMORY.md          # 항상 로드됨 (200줄 제한)
├── debugging.md       # 디버깅 노하우
├── patterns.md        # 프로젝트 패턴
└── decisions.md       # 아키텍처 결정 기록
```
