# 스킬 & 플러그인 가이드

## 스킬 (Skills)

패키지화된 전문 워크플로우. `.claude/skills/<name>/SKILL.md`에 정의.

### 디렉토리 구조

```
.claude/skills/my-skill/
├── SKILL.md          # 필수: 메인 지침
├── template.yaml     # 선택: 적용할 템플릿
├── scripts/          # 선택: 실행할 스크립트
└── examples/         # 선택: 참조 예시
```

### SKILL.md 프론트매터

```yaml
---
name: skill-name
description: 스킬 설명과 사용 시점
disable-model-invocation: true   # 사용자만 호출 가능 (배포 등 부작용 있는 경우)
user-invocable: false            # Claude만 자동 호출 (배경 지식)
allowed-tools: Read, Grep, Glob  # 도구 접근 제한
context: fork                    # 격리된 서브에이전트에서 실행
agent: Explore                   # fork 시 에이전트 유형
---
```

### 호출 방식

| 설정 | 호출 방법 |
|------|----------|
| 기본값 | 사용자 `/skill-name` + Claude 자동 |
| `disable-model-invocation: true` | 사용자 `/skill-name`만 |
| `user-invocable: false` | Claude 자동만 |

### 동적 컨텍스트 주입

백틱으로 라이브 데이터 삽입:
```markdown
## 현재 상태
- 브랜치: !`git branch --show-current`
- 상태: !`git status --short`
```

### 인자 전달

스킬 본문에서 `$ARGUMENTS`로 사용자 인자 수신:
```markdown
파일 분석: $ARGUMENTS
```

### 유용한 스킬 패턴

| 패턴 | 구성 |
|------|------|
| API 문서화 | SKILL.md + openapi-template.yaml |
| DB 마이그레이션 | SKILL.md + validate-migration.sh, `disable-model-invocation: true` |
| 테스트 생성 | SKILL.md + unit-test.ts 예시 + integration-test.ts 예시 |
| 컴포넌트 스캐폴딩 | SKILL.md + .tsx.template 파일들 |
| PR 리뷰 | SKILL.md + checklist.md, `context: fork` |
| 프로젝트 컨벤션 | `user-invocable: false`로 Claude가 자동 적용 |

---

## 플러그인 (Plugins)

스킬, 커맨드, 에이전트, 훅의 설치 가능한 번들.

### 관리 명령어

```bash
/plugin install <plugin-name>    # 설치
/plugin list                     # 목록
/plugin info <plugin-name>       # 상세 정보
```

### 추천 플러그인

| 카테고리 | 플러그인 | 용도 |
|---------|---------|------|
| 개발 도구 | plugin-dev | Claude Code 플러그인 개발 |
| 코드 품질 | code-review | 멀티에이전트 자동 리뷰 |
| 코드 품질 | code-simplifier | 리팩토링/단순화 |
| 개발 | feature-dev | E2E 기능 개발 워크플로우 |
| Git | commit-commands | /commit, /commit-push-pr |
| 자동화 | hookify | 대화에서 훅 자동 생성 |
| 프론트엔드 | frontend-design | 프로덕션급 UI 개발 |
| 보안 | security-guidance | 편집 시 보안 경고 |
| LSP | typescript-lsp 등 | 언어별 LSP 통합 (11개) |

### 플러그인 vs 직접 설정

| 상황 | 추천 |
|------|------|
| 여러 관련 기능이 한꺼번에 필요 | 플러그인 설치 |
| 팀 표준화 | 플러그인 |
| 특정 프로젝트 맞춤 | 직접 에이전트/스킬 작성 |
| 처음 셋업 | 플러그인으로 시작 → 커스터마이징 |
