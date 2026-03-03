---
name: example-test-runner
description: Run tests for changed files and report results
user-invocable: true
allowed-tools: Read, Grep, Glob, Bash
---

## Test Runner Skill

현재 변경된 파일에 대해 관련 테스트를 자동으로 찾아 실행합니다.

### 프로세스

1. `git diff --name-only`로 변경 파일 목록 확인
2. 변경 파일에 대응하는 테스트 파일 탐색
   - `tests/test_<module>.py` (Python)
   - `__tests__/<module>.test.ts` (TypeScript)
3. 테스트 실행 및 결과 리포트

### 현재 상태
- 브랜치: !`git branch --show-current`
- 변경 파일: !`git diff --name-only`

### 실행
$ARGUMENTS가 있으면 해당 파일/경로만 테스트, 없으면 변경 파일 전체 테스트.
