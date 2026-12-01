# 경쟁사 모니터링 Agent

[![CI](https://github.com/SkyWith628/competitor-monitoring-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/SkyWith628/competitor-monitoring-agent/actions/workflows/ci.yml)

SPA 의류 브랜드 4곳(스파오, 에잇세컨즈, 무신사 스탠다드, 유니클로)의 상품 가격, 뉴스, SNS를 매일 모아 바뀐 것을 찾고, 매주 월요일 아침 비교 리포트를 슬랙과 메일로 보내는 4인 팀 프로젝트입니다.

![주간 리포트 메일 예시](docs/images/weekly-report-email.png)

샘플 데이터(`python -m app seed --demo`)로 그린 주간 리포트 메일입니다. `[샘플]` 표시도 샘플 데이터에 들어 있는 그대로입니다.

## Overview

마케팅 담당자가 경쟁 브랜드를 보려면 공식몰, 뉴스, 인스타그램을 매일 따로 돌아봐야 합니다. 이 에이전트는 그 일을 매일 새벽 대신 하고, 사람은 월요일 아침에 "무엇이 바뀌었고, 무엇이 화제이고, 그래서 우리는 무엇을 할지"만 읽으면 되게 했습니다. 수집과 변화 감지는 일반 코드로, 변화의 분류와 주간 인사이트는 LLM으로 나눴습니다.

| | |
| --- | --- |
| 기간 | 2026.11 ~ (4주 일정) |
| 팀 | 4인, 본인은 PM과 플랫폼 담당 (아래 Team 참고) |
| 결과 | pytest 348개, GitHub Actions 정기 실행(매일·매주), 분류 골든셋 50건, 팀원 전용 웹 대시보드 |

## Features

- **매일 06:00 수집**: 네이버 쇼핑 검색 API로 상품·가격, 네이버·Google 뉴스, 인스타그램·유튜브 게시물을 모으고 전날과 비교해 신상품, 가격 변동, 반응 급증을 찾습니다.
- **분류**: 찾은 변화를 Claude(Haiku)가 카테고리와 중요도로 나눕니다. 중요도 5는 리포트를 기다리지 않고 바로 슬랙으로 알립니다.
- **매주 월요일 08:00 리포트**: 브랜드별 요약, 네 브랜드 비교 인사이트, 할 일 제안을 Claude(Opus)로 만들어 슬랙과 메일로 보냅니다.
- **운영 경고와 점검**: 수집 실패, 파싱 0건, 미분류 이벤트, 발송 실패를 운영 채널로 알리고, `doctor`가 빠진 설정을 알려줍니다.
- **웹 대시보드**: 팀원만 이메일 링크로 로그인해 지난 리포트와 현황을 봅니다(Next.js, Supabase, Vercel).

## Tech Stack

| 영역 | 사용 기술 |
| --- | --- |
| Backend | Python, Pydantic, SQLAlchemy (SQLite 로컬 / PostgreSQL 운영) |
| AI | Claude API (분류 Haiku, 주간 인사이트 Opus) |
| 수집 | 네이버 쇼핑·뉴스 검색 API, Google News RSS, Instagram Graph API, YouTube Data API |
| 알림 | Slack Incoming Webhook, SMTP 메일 |
| Web | Next.js, Supabase Auth, Vercel |
| Infra | GitHub Actions (CI, daily, weekly), CODEOWNERS, main 브랜치 보호 규칙 |

## Getting Started

API 키 없이 샘플 데이터로 대시보드까지 만들 수 있습니다.

```bash
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -e ".[dev]" -c constraints.txt
touch .env                                            # 비워 두면 로컬 SQLite(data/monitor.db)만 씁니다
python -m app init-db
python -m app seed --demo       # 데모 샘플 저장: 이벤트 236건, 수집 항목 52건, 리포트 1건
python -m app dashboard         # data/dashboard.html 생성
pytest -q                       # 348 passed, 7 skipped (PostgreSQL 전용 테스트)
```

실제 키를 넣고 수집·분류·발송을 돌리는 명령과 팀 협업 규칙은 [docs/guides/dev.md](docs/guides/dev.md)에 있습니다. 운영 설정(Secrets, 운영 DB)은 [app/infra/README.md](app/infra/README.md)에 있습니다.

## Architecture

```mermaid
flowchart LR
    subgraph daily[매일 06:00]
      A[상품·가격 수집<br/>A] --> DIFF[전일 대비 변화 감지]
      B[뉴스·SNS 수집<br/>B] --> DIFF
      DIFF --> CLS[분류·중요도<br/>LLM, C]
    end
    CLS --> DB[(PostgreSQL)]
    CLS -- 중요도 5 --> URG[긴급 알림]
    DB --> W[주간 리포트<br/>LLM, C]
    subgraph weekly[매주 월 08:00]
      W --> SEND[슬랙 · 메일 발송<br/>D]
    end
    DB --> WEB[팀원용 웹<br/>D]
```

네 사람이 데이터 흐름의 한 구간씩 맡고, 구간 사이는 `app/core/`의 데이터 계약(`RawItem` → `ChangeEvent` → `WeeklyReport`)으로만 주고받습니다. 전체 설계는 [DESIGN.md](DESIGN.md)에 있습니다.

## Design Decisions

**1. 폴더를 역할로 나누고, 사이는 데이터 계약으로만 잇게 했습니다.**
네 명이 동시에 같은 파일을 고치면 충돌과 리뷰 누락이 생깁니다. 폴더마다 담당자를 CODEOWNERS로 지정하고, 다른 구간이 필요하면 `app/core/`의 모델과 `repo.py` 함수만 쓰게 했습니다. `main`은 PR, 코드 오너 승인, CI 통과 없이는 병합되지 않습니다. 대신 데이터 계약을 바꿀 때는 네 명 모두의 승인이 필요해서 느립니다. GitHub는 코드 오너 한 명의 승인만 강제하므로, 전원 승인은 팀 약속으로 지킵니다.

**2. 공식몰을 긁지 않고 네이버 쇼핑 검색 API로 바꿨습니다.**
1주차에 네 브랜드 공식몰의 robots.txt와 약관을 확인해 보니 모두 일반 봇 수집을 금지하거나 막고 있었습니다. 그래서 상품·가격은 네이버 쇼핑 검색 API로 받습니다. 약관 위반 없이 안정적으로 받을 수 있게 된 대신, 품절이나 기획전처럼 공식몰에서만 보이는 정보는 놓칩니다.

**3. 발송은 채널마다 따로 성공하고, 다시 돌리면 실패한 채널만 보냅니다.**
슬랙이 실패했다고 메일까지 안 나가면 안 되고, 재실행했다고 이미 받은 사람에게 두 번 보내도 안 됩니다. 채널별 발송 기록(`report_sends`)을 남겨 재실행 때 실패한 채널만 다시 보내고, 슬랙은 일시적 실패(429, 5xx)만 최대 3번 재시도합니다. 운영 경고와 로그에서는 웹훅, API 키가 든 주소, DB 주소를 가립니다. 레포가 공개라서 리포트와 대시보드는 Actions 산출물로 올리지 않고, 로컬에서 만들어 봅니다.

## Testing

- pytest 348개(7개는 PostgreSQL이 있을 때만). 수집기, 변화 감지, 분류 파이프라인, 리포트 렌더링, 발송 재시도, 저장소, 웹 접근 정책(RLS)을 검사합니다.
- 모든 PR은 CI(ruff, pytest)를 통과해야 병합됩니다.
- 분류는 라벨을 붙인 골든셋 50건으로 카테고리 정확도, 중요도 정확도, '무관' 필터의 정밀도·재현율을 잽니다([app/analysis/README.md](app/analysis/README.md)).

## Team

| 역할 | 맡은 일 |
| --- | --- |
| A | 상품·가격 수집과 전일 대비 변화 감지 |
| B | 뉴스·SNS 수집, 중복 제거, 반응 급증 감지 |
| C | 분류·요약·인사이트 프롬프트와 골든셋 평가 |
| D (본인, PM) | 공통 데이터 계약, 저장소, 슬랙·메일 발송, CLI, CI와 정기 실행, 팀원용 웹 |

## Documentation

- [설계](DESIGN.md) · [팀 개발 가이드](docs/guides/dev.md) · [운영 설정](app/infra/README.md) · [웹](web/README.md)
- 역할별: [상품 수집](app/site_monitor/README.md) · [뉴스·SNS](app/media_monitor/README.md) · [분석](app/analysis/README.md)
