---
name: block-env-secrets
enabled: true
event: file
action: block
conditions:
  - field: file_path
    operator: regex_match
    pattern: \.(env|secret|credential)
  - field: new_text
    operator: regex_match
    pattern: (API_KEY|SECRET|PASSWORD|TOKEN)\s*=\s*\S+
---

**민감 파일 수정 차단**

- `.env`, `.secret`, `.credential` 파일에 실제 시크릿 값을 직접 쓰지 마세요
- 환경변수 또는 시크릿 매니저를 사용하세요
