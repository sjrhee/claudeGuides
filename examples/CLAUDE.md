# Example Project

FastAPI + React 기반 웹 애플리케이션 예시

## Commands

| 명령어 | 설명 |
|--------|------|
| `npm run dev` | 프론트엔드 개발 서버 (port 3000) |
| `uvicorn app.main:app --reload` | 백엔드 개발 서버 (port 8000) |
| `pytest -x --tb=short` | 백엔드 테스트 |
| `npm test` | 프론트엔드 테스트 |
| `docker compose up -d` | 전체 서비스 시작 |

## Architecture

```
project/
├── app/                # FastAPI 백엔드
│   ├── main.py         # 진입점, CORS, 라우터 등록
│   ├── routers/        # API 엔드포인트
│   ├── models/         # SQLAlchemy 모델
│   ├── schemas/        # Pydantic 스키마
│   └── services/       # 비즈니스 로직
├── frontend/           # React 프론트엔드
│   ├── src/
│   │   ├── components/ # React 컴포넌트
│   │   ├── hooks/      # 커스텀 훅
│   │   ├── services/   # API 호출
│   │   └── types/      # TypeScript 타입
│   └── package.json
├── tests/              # pytest 테스트
├── docker-compose.yml
└── CLAUDE.md
```

## Code Style

- Python: PEP 8, type hints 필수, dataclass 선호
- TypeScript: strict mode, function 키워드 사용
- import 순서: stdlib → 외부 → 내부 → 상대경로
- 컴포넌트: PascalCase, 훅: useCamelCase

## Environment

- Python 3.11+, Node.js 20+
- `DATABASE_URL` 환경변수 필수
- `.env.example`을 `.env`로 복사 후 값 설정

## Gotchas

- DB 마이그레이션: `alembic upgrade head` 반드시 실행 후 테스트
- 프론트엔드 빌드 시 `VITE_API_URL` 환경변수 확인
- Docker 빌드 캐시 이슈 시 `--no-cache` 사용
- `app/models/`에서 새 모델 추가 시 `__init__.py`에 import 추가 필수
