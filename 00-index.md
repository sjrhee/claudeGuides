# Claude Code 환경 가이드 INDEX

> 세션 경험 + 공식 마켓플레이스 레퍼런스 기반 정리 (2026-03)

## 가이드 목록

| # | 파일 | 내용 | 핵심 주제 |
|---|------|------|----------|
| 01 | [01-agents.md](01-agents.md) | 에이전트(Subagents) | 파일 구조, 모델 선택, 프롬프트 패턴, 유형별 템플릿 |
| 02 | [02-skills-plugins.md](02-skills-plugins.md) | 스킬 & 플러그인 | 스킬 구조, 동적 컨텍스트, 플러그인 카탈로그, 선택 기준 |
| 03 | [03-settings.md](03-settings.md) | 설정(Settings) | 파일 계층, 권한 패턴, 정리 원칙, MCP 서버 |
| 04 | [04-hooks-workflow.md](04-hooks-workflow.md) | 훅 & 워크플로우 | 자동 포맷팅, 보호, 알림, Hookify 규칙, 자동화 계층 |
| 05 | [05-claude-md.md](05-claude-md.md) | CLAUDE.md 작성 | 품질 기준, 템플릿, 섹션 구성, 업데이트 원칙 |

## 빠른 참조

### 디렉토리 구조
```
~/.claude/
├── settings.json           # 전역 설정 (권한, 디렉토리)
├── settings.local.json     # 전역 로컬 설정 (MCP 등)
├── agents/                 # 커스텀 에이전트
│   ├── architect-conductor.md
│   ├── modular-code-architect.md
│   ├── code-simplifier.md
│   └── code-reviewer.md
├── guides/                 # ← 이 가이드 모음
├── plugins/                # 설치된 플러그인
│   └── marketplaces/
├── projects/<project>/
│   └── memory/             # 프로젝트별 자동 메모리
│       └── MEMORY.md
└── plans/                  # 실행 계획 파일들
```

### 핵심 원칙

1. **최소 권한**: 에이전트/스킬에 필요한 도구만 부여
2. **설정 계층**: 전역 < 프로젝트 < 로컬 (좁은 범위가 우선)
3. **정기 정리**: permissions.allow에 쌓이는 일회성 항목 제거
4. **CLAUDE.md는 구체적으로**: 복사-붙여넣기 가능한 명령어, 실제 경로
5. **에이전트 description이 핵심**: 자동 트리거를 위한 2-4개 구체적 예시

### 현재 활성 에이전트

| 에이전트 | 모델 | 워크플로우 단계 |
|---------|------|---------------|
| architect-conductor | opus | 1. 설계 |
| modular-code-architect | opus | 2. 구현 |
| code-reviewer | opus | 3. 리뷰 |
| code-simplifier | opus | 4. 정리 |

### 자동화 계층 (위에서 아래로)
```
MCP 서버 → 외부 서비스 연결
훅 (Hooks) → 도구 사용 시 자동 실행
Hookify → 패턴 매칭 메시지 주입
스킬 → 반복 워크플로우 패키지
에이전트 → 복잡한 자율 멀티스텝 작업
```

---

## 실전 예시 파일 (`examples/`)

| 경로 | 설명 |
|------|------|
| [`examples/agents/`](examples/agents/) | 커스텀 에이전트 4종 (architect-conductor, modular-code-architect, code-reviewer, code-simplifier) |
| [`examples/settings/settings.json`](examples/settings/settings.json) | 정리된 전역 설정 (권한 패턴 예시) |
| [`examples/settings/settings.local.json`](examples/settings/settings.local.json) | 로컬 설정 (MCP 서버 활성화 예시) |
| [`examples/memory/MEMORY.md`](examples/memory/MEMORY.md) | 자동 메모리 파일 예시 |
| [`examples/CLAUDE.md`](examples/CLAUDE.md) | 프로젝트 CLAUDE.md 작성 예시 (FastAPI + React) |
| [`examples/.mcp.json`](examples/.mcp.json) | MCP 서버 설정 예시 (GitHub, Postgres, context7) |
| [`examples/skills/SKILL.md`](examples/skills/SKILL.md) | 커스텀 스킬 예시 (테스트 러너) |
| [`examples/hooks/`](examples/hooks/) | Hookify 규칙 예시 (위험 명령 경고, 시크릿 차단) |
