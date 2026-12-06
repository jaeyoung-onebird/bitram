# CLAUDE.md — BITRAM v1 (bitram.co.kr)

업비트 전용 노코드 자동매매 봇 빌더 + 트레이더 커뮤니티 플랫폼의 **1세대 저장소**. 지표 조합 전략 빌더, 백테스트, Claude 전략 생성, 마켓플레이스, 커뮤니티·실시간 채팅, 포인트·퀘스트, 트레이딩 대회가 있다. 현재 개인 자동매매 서버는 후속 저장소 `bitram2`(FastAPI 단일 서버)에서 개발한다 — 새 작업이면 어느 저장소인지 먼저 확인한다.

> 이 저장소는 **공개(public)** 저장소다. `.env`, API 키, 서버 정보를 커밋하지 않는다.

## 디렉터리 — 먼저 알아 둘 것

- **CI·배포가 쓰는 것은 최상위 `backend/` 와 `frontend/` 다** (`.github/workflows/ci.yml`, `deploy.yml`).
- `bitram/` 아래에 저장소 전체의 **중첩 사본**(backend, frontend, docs, scripts, compose, 자체 .github)이 있고 최상위와 내용이 갈라져 있다 (예: `bitram/backend/api/chat.py`, `creator.py` 는 중첩 쪽에만 있다). GitHub 는 중첩 `.github` 를 실행하지 않는다. 어느 쪽을 고칠지 불분명하면 사용자에게 확인한다.
- `README.md` 의 Quick Start 는 `cd bitram/bitram` 기준으로 쓰여 있다.
- `polymarket-bot/` 은 별개의 Polymarket 트레이딩 봇(파이썬, 자체 tests·config.yaml)이다.

## 명령어

```bash
# 백엔드 (FastAPI + SQLAlchemy async + Alembic + Celery)
cd backend && python -m venv venv && source venv/bin/activate && pip install -r requirements.txt
uvicorn main:app --reload --port 8000            # API 문서 http://localhost:8000/docs
alembic upgrade head
celery -A tasks.celery_app worker -l info -c 4
celery -A tasks.celery_app beat -l info
python -m unittest discover -s tests -p "test_*.py"   # CI 와 같은 테스트
python -m compileall main.py api                       # CI 컴파일 검사

# 프런트엔드 (Next.js 15 standalone + React 19 + Tailwind 4 + Zustand)
cd frontend && npm ci && npm run dev             # http://localhost:3000
npx tsc --noEmit                                 # CI 타입 검사
npm run build                                    # postbuild 가 standalone 에 static 복사

docker compose up -d                             # PostgreSQL(TimescaleDB) + Redis + 서비스 (개발)

cd polymarket-bot && pip install -r requirements.txt && pytest
```

## 구조

```
backend/main.py, config.py   FastAPI 진입점·설정
backend/api/                 라우터 (auth, oauth, bots, strategies, marketplace, communities, follows, points, attendance …)
backend/core/                비즈니스 로직 (전략 엔진, AI, 트위터 등)
backend/db/                  models.py (SQLAlchemy 모델), session.py
backend/tasks/               Celery 작업·스케줄
backend/telegram_module/     텔레그램 봇
backend/alembic/             마이그레이션
frontend/src/app/(auth), (dashboard)/…   로그인·대시보드·전략·봇·커뮤니티·마켓플레이스·채팅·대회
frontend/src/lib/            API 클라이언트, 스토어
```

## 규칙

- 실거래(업비트 주문) 경로를 바꿀 때는 사용자의 업비트 키로 실제 주문이 나간다는 점을 전제로 한다. 백테스트·모의 경로와 실거래 경로를 섞지 않는다.
- 전략 엔진을 고치면 `backend/tests/test_strategy_engine.py` 를 함께 고치고 돌린다.
- DB 스키마 변경은 Alembic 마이그레이션으로 한다.

## 배포

`main` 에 push → CI 성공 시 `deploy.yml` 이 프런트 standalone 빌드와 백엔드를 서버 `~/onebird/` 에 rsync 하고 `bitram-backend`, `bitram-frontend`, `bitram-celery` systemd 서비스를 재시작한다. **bitram.co.kr 계열 서비스는 2026-09-27 폐기됐다는 기록이 다른 저장소(open4m)에 있다** — main 에 올리기 전에 이 배포가 아직 필요한지 사용자에게 확인한다.
