# 에이전트 (Subagents) 가이드

## 개요

에이전트는 독립된 컨텍스트 윈도우에서 병렬 실행되는 특화된 Claude 인스턴스.
`.claude/agents/agent-name.md` 파일로 정의하며, 자동으로 감지됨.

## 파일 구조

```markdown
---
name: agent-name              # 소문자, 하이픈, 3-50자
description: "트리거 조건 설명 + 2-4개 예시 필수"
model: opus                   # inherit | opus | sonnet | haiku
color: blue                   # blue|cyan|green|yellow|magenta|red
tools: ["Read", "Grep"]       # 선택사항: 최소 권한 원칙
---

시스템 프롬프트 본문...
```

## 모델 선택 기준

| 모델 | 용도 | 비용 | 속도 |
|------|------|------|------|
| opus | 복잡한 아키텍처 판단, 마이그레이션, 보안 분석 | 최고 | 느림 |
| sonnet | 대부분의 리뷰/분석 작업 (기본 추천) | 중간 | 중간 |
| haiku | 단순/반복 체크, 포맷팅 검증 | 최저 | 빠름 |
| inherit | 부모 세션의 모델을 그대로 사용 | - | - |

## 색상 컨벤션

| 색상 | 용도 |
|------|------|
| blue/cyan | 분석, 탐색 |
| green | 코드 생성 |
| yellow | 검증, 주의 |
| red | 보안, 크리티컬 |
| magenta | 창의적 작업, 리팩토링 |

## 도구 접근 레벨

```
분석용 (읽기 전용):  Read, Grep, Glob
생성용 (쓰기 추가):  Read, Grep, Glob, Write
실행용 (전체 권한):  Read, Grep, Glob, Write, Bash
```

## 에이전트 유형별 시스템 프롬프트 패턴

### 1. 분석(Analysis) 에이전트
```
컨텍스트 수집 → 초기 스캔 → 심층 분석 → 종합 → 우선순위 → 리포트
출력: 요약, Critical/Major/Minor 이슈, 권장사항
```

### 2. 생성(Generation) 에이전트
```
요구사항 이해 → 컨텍스트 수집 → 구조 설계 → 생성 → 검증 → 문서화
출력: 생성된 아티팩트 + 구조 설명
```

### 3. 검증(Validation) 에이전트
```
기준 로드 → 대상 스캔 → 규칙 체크 → 위반 수집 → 심각도 평가 → PASS/FAIL
출력: 검증 결과 + 위반 카운트
```

### 4. 오케스트레이션(Orchestration) 에이전트
```
계획 → 준비 → 단계별 실행 → 모니터링 → 검증 → 리포트
출력: 실행 리포트 + 단계별 결과 + 다음 단계
```

## 프롬프트 작성 팁

- 2인칭 사용: "You are...", "You will..."
- 구체적으로: "SQL 인젝션 검사를 위해 모든 DB 쿼리의 파라미터화 확인" (O)
              "보안 이슈 확인" (X)
- 출력 포맷에 `file:line` 참조 포함
- 시스템 프롬프트 500-3,000자 권장, 최대 10,000자

## description이 가장 중요

description은 Claude가 에이전트를 **언제 자동 트리거할지** 결정하는 핵심 필드.
반드시 포함할 것:
- 트리거 조건: "Use this agent when..."
- 2-4개 구체적 예시 (다양한 표현 포함)
- 선제적(proactive) + 반응적(reactive) 트리거 모두

## 추천 에이전트 카테고리

| 카테고리 | 트리거 신호 |
|---------|------------|
| code-reviewer | 코드 변경이 많은 프로젝트 |
| security-analyzer | 인증/결제/사용자 데이터 코드 |
| test-generator | 테스트 커버리지가 낮을 때 |
| docs-generator | 새 공개 API 추가 시 |
| performance-analyzer | DB 집약적이거나 복잡한 알고리즘 |
| migration-helper | 프레임워크 업그레이드/마이그레이션 |
