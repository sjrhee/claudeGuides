---
name: warn-dangerous-rm
enabled: true
event: bash
action: warn
pattern: rm\s+-rf
---

**rm -rf 감지됨**

- 삭제 대상 경로가 정확한지 다시 확인하세요
- 대안: 임시 디렉토리로 이동 후 확인 삭제
