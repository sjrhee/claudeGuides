# Claude Code Environment Guides

Claude Code 환경 설정과 활용을 위한 실전 가이드 모음입니다.

공식 마켓플레이스 레퍼런스 + 실제 운영 경험을 기반으로 정리했습니다.

## Guides

| # | 파일 | 주제 |
|---|------|------|
| 00 | [00-index.md](00-index.md) | 종합 INDEX + 빠른 참조 |
| 01 | [01-agents.md](01-agents.md) | 에이전트 — 파일 구조, 모델 선택, 프롬프트 패턴 |
| 02 | [02-skills-plugins.md](02-skills-plugins.md) | 스킬 & 플러그인 — 구조, 카탈로그, 선택 기준 |
| 03 | [03-settings.md](03-settings.md) | 설정 — 파일 계층, 권한 패턴, MCP 서버 |
| 04 | [04-hooks-workflow.md](04-hooks-workflow.md) | 훅 & 워크플로우 — 자동화, Hookify, 계층 구조 |
| 05 | [05-claude-md.md](05-claude-md.md) | CLAUDE.md — 품질 기준, 템플릿, 작성 원칙 |

## Examples

`examples/` 디렉토리에 바로 사용할 수 있는 실전 파일이 포함되어 있습니다.

```
examples/
├── agents/                  # 커스텀 에이전트 4종
│   ├── architect-conductor.md
│   ├── modular-code-architect.md
│   ├── code-reviewer.md
│   └── code-simplifier.md
├── settings/
│   ├── settings.json        # 전역 설정 (권한 패턴)
│   └── settings.local.json  # 로컬 설정 (MCP 활성화)
├── memory/
│   └── MEMORY.md            # 자동 메모리 템플릿
├── hooks/
│   ├── hookify.warn-dangerous-rm.local.md
│   └── hookify.block-env-secrets.local.md
├── skills/
│   └── SKILL.md             # 커스텀 스킬 (테스트 러너)
├── CLAUDE.md                # 프로젝트 가이드 예시
└── .mcp.json                # MCP 서버 설정 예시
```

## Quick Start

```bash
# 에이전트 복사
cp examples/agents/*.md ~/.claude/agents/

# 설정 참고 (직접 복사 대신 내용을 확인 후 병합)
cat examples/settings/settings.json

# 자동 메모리 활성화
mkdir -p ~/.claude/projects/<your-project>/memory/
cp examples/memory/MEMORY.md ~/.claude/projects/<your-project>/memory/

# MCP 서버 설정 (프로젝트 루트에 복사)
cp examples/.mcp.json /path/to/your/project/.mcp.json
```

## Agent Workflow

가이드에 포함된 4개 에이전트는 설계부터 정리까지 자연스러운 파이프라인을 구성합니다.

```
architect-conductor → modular-code-architect → code-reviewer → code-simplifier
     설계                    구현                   리뷰              정리
```

## License

MIT
