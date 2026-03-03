# CLAUDE.md 작성 가이드

## 개요

CLAUDE.md는 프로젝트별 Claude Code 지침서. 새 세션이 시작될 때마다 자동 로드됨.

## 파일 위치와 범위

| 위치 | 범위 | 공유 |
|------|------|------|
| `프로젝트루트/CLAUDE.md` | 프로젝트 전체 | git 커밋 (팀 공유) |
| `프로젝트루트/CLAUDE.local.md` | 프로젝트 개인 | .gitignore |
| `서브디렉토리/CLAUDE.md` | 해당 디렉토리 하위 | git 커밋 |
| `~/.claude/CLAUDE.md` | 전역 (모든 프로젝트) | 개인 |

## 품질 평가 기준 (100점 만점)

| 기준 | 배점 | 최고점 요건 |
|------|------|-----------|
| 명령어/워크플로우 | 20 | 필수 명령어 + 컨텍스트 설명 |
| 아키텍처 명확성 | 20 | 주요 디렉토리, 모듈 관계, 진입점, 데이터 흐름 |
| 비자명 패턴 | 15 | 주의사항, 우회법, 엣지 케이스, "왜 이렇게 하는지" |
| 간결성 | 15 | 불필요한 내용 없음, 각 줄에 가치 |
| 최신성 | 15 | 명령어 동작 확인, 파일 참조 정확 |
| 실행 가능성 | 15 | 복사-붙여넣기 가능, 경로 실제 존재 |

## 레드 플래그 (피해야 할 것)

- 실행 시 실패하는 명령어 (잘못된 경로, 누락된 의존성)
- 삭제된 파일/폴더 참조
- 오래된 기술 스택 버전
- 템플릿에서 복사 후 커스터마이징 안 한 것
- 프로젝트에 특화되지 않은 일반적인 조언
- 완료되지 않은 "TODO" 항목
- 여러 CLAUDE.md 파일에 중복된 내용

## 추천 섹션 (필요한 것만 사용)

### 필수

```markdown
## Commands
| 명령어 | 설명 |
|--------|------|
| `npm run dev` | 개발 서버 시작 |
| `npm test` | 테스트 실행 |
| `npm run build` | 프로덕션 빌드 |

## Architecture
```
src/
├── components/   # React 컴포넌트
├── hooks/        # 커스텀 훅
├── services/     # API 호출
├── utils/        # 유틸리티
└── types/        # TypeScript 타입
```
```

### 권장

```markdown
## Code Style
- 함수 선언: `function` 키워드 사용 (arrow 함수 X)
- 네이밍: camelCase (변수/함수), PascalCase (컴포넌트/클래스)
- import 순서: 외부 → 내부 → 상대경로

## Gotchas
- `config.py`의 DB URL은 환경변수에서 가져옴 — 하드코딩 금지
- 테스트에서 `asyncio.run()` 대신 `pytest-asyncio` 사용
- Docker 빌드 시 `--no-cache` 필수 (캐시 이슈)
```

### 선택

```markdown
## Environment
- Python 3.11+
- Node.js 20+
- `DEV_DB_URL` 환경변수 필수

## Testing
- pytest + pytest-asyncio
- `pytest -x --tb=short` 로 빠른 피드백
- 테스트 파일: `tests/test_<module>.py`

## Workflow
1. 브랜치 생성: `git checkout -b feature/xxx`
2. 구현 + 테스트
3. `npm run lint && npm test`
4. PR 생성
```

## 템플릿 유형

### 최소 (소규모 프로젝트)

```markdown
# Project Name
한 줄 설명

## Commands
| 명령어 | 설명 |
|--------|------|

## Architecture
디렉토리 트리 + 설명

## Gotchas
- 주의사항 1
- 주의사항 2
```

### 모노레포

```markdown
# Monorepo Name

## Packages
| 패키지 | 경로 | 설명 |
|--------|------|------|

## Commands
전역 명령어 테이블

## Cross-Package Patterns
- 공유 타입: `packages/shared/types`
- 의존성 방향: core → shared → app
```

## 업데이트 원칙

1. **구체적**: 실제 경로와 명령어 사용
2. **최신**: 코드베이스와 대조 검증
3. **간결**: 한 줄에 한 개념
4. **유용**: "새 Claude 세션에 도움이 되는가?"
