# 안녕하세요, 장승민입니다 👋

🎓 세종대학교 컴퓨터공학과

데이터를 모으고, 저장하고, 서비스로 내보내는 **백엔드와 인프라** 작업을 주로 합니다.
공공 API에서 데이터를 꾸준히 모으는 수집기부터 API 서버, 배포, 운영 알림까지 한 서비스의 뒷단 전체를 직접 만들고 운영해 봤습니다.
캡스톤 프로젝트 **EV Flow**에서는 이 부분을 맡아 App Store 출시까지 함께했습니다.

<details>
<summary>English</summary>

I'm a backend and infrastructure developer studying Computer Science and Engineering at Sejong University.
I like building the whole path from raw data to a running service: collectors that pull public APIs on a schedule, API servers, deployment, and the alerts that keep it all healthy.
In the EV Flow capstone project I owned the backend, infrastructure and data collection, and we shipped the app to the App Store.

</details>

## 🙋 이렇게 일합니다

- **작게 나눠 자주 합칩니다.** EV Flow에서 2026년 9월부터 12월까지 PR 88개를 머지했습니다(브랜치 동기화 PR 제외).
- **만든 뒤의 운영까지 챙깁니다.** 수집이 실패하면 Discord로 알림이 오게 하고, 하루 요약을 받고, 운영 절차를 문서로 남겼습니다.
- **느려지면 원인을 찾아 고칩니다.** 느려진 운영자 대시보드를 인덱스 추가, Redis 집계 저장, 응답 캐시로 개선했습니다.
- **다른 팀과 기준을 맞춥니다.** AI 팀과 연동 계약 예시를 만들어, 백엔드 테스트와 AI 팀 검사가 같은 예시를 기준으로 돌게 했습니다.

## 🛠 Tech Stack

| 분야 | 기술 |
|---|---|
| Backend | Python (FastAPI, SQLAlchemy, Alembic), C# (ASP.NET Core, EF Core, Blazor), TypeScript (NestJS, Prisma) |
| Database | PostgreSQL, Redis, Supabase |
| Infra / DevOps | AWS EC2, Docker Compose, Nginx, Let's Encrypt, GitHub Actions |
| Frontend | React, Next.js, Blazor |

## 📌 Featured Projects

### [EV Flow](https://github.com/2026-Capstone4/ev-flow) — 전기차 충전소 혼잡 예측과 추천

서울 마포구 급속 충전소의 30분 후 혼잡도를 예측해, 기다릴 가능성이 가장 낮은 충전소를 추천하는 서비스입니다.
2026 캡스톤디자인 4인 팀 프로젝트로, iOS 앱을 [App Store](https://apps.apple.com/kr/app/id6838172836)에 출시했고 웹은 [evflowkr.app](https://evflowkr.app)에서 운영하고 있습니다.

**맡은 일:** 백엔드, 인프라, 데이터 수집 (`backend/`, `infra/`)

**데이터 수집**
- 공공 API에서 충전기 상태를 5분 간격으로 모으는 수집기를 만들어 EC2에서 운영했습니다.
- 수집 범위를 마포구에서 서울 전체 실시간 수집, 전국 고속도로 휴게소 충전기 2천여 기까지 넓혔고, 휴게소마다 노선과 방향을 매핑했습니다.
- 회차마다 실행 이력을 남기고, 실패한 회차는 결측으로 처리했습니다. 3회 연속 실패하거나 15분 동안 성공이 없으면 Discord로 알림이 옵니다.
- 공공 API 타임아웃 조정, 504 응답 재시도, 중단된 회차 정리로 수집이 멈추지 않게 했습니다.

**API 서버 (FastAPI)**
- 충전소 목록과 상세, 휴게소 충전기 현황 조회 API를 만들었습니다.
- 추천 API는 탭별 Top 3를 이동 시간과 점유율로 채점하는 데서 시작해, AI 팀의 추천 모듈 채점 함수로 순위를 매기도록 바꿨습니다.
- 길찾기 API에는 IP별 호출 제한과 하루 호출 예산을 둬서 외부 길찾기 API 비용이 넘치지 않게 했습니다.
- 운영자 대시보드용으로 로그인, 서울 구별 이용률, 충전기 목록, 수집 상태, 결측 현황 API를 만들었습니다.

**AI 팀과의 연동**
- ML 컨테이너는 운영 DB를 읽기 전용 뷰와 역할로만 읽게 했습니다.
- 수집 회차마다 예측용 체크포인트를 갱신하는 producer 서버를 만들고, AI 패키지로 혼잡도와 대기 시간 예측을 실행해 저장했습니다.

**인프라와 성능**
- Docker Compose와 Nginx로 EC2에 배포하고, Let's Encrypt로 HTTPS를 적용했습니다.
- GitHub Actions에 백엔드 PR 검사와 Ruff 린트를 넣었습니다.
- 운영자 대시보드가 느려졌을 때 인덱스를 추가하고, 시간대별 집계를 Redis에 저장하고, gzip 응답을 캐시해서 개선했습니다.
- DB 백업 전에 디스크 공간을 검사해 디스크가 가득 차는 일을 막았습니다.

`FastAPI` `SQLAlchemy` `Alembic` `PostgreSQL` `Redis` `Docker Compose` `Nginx` `AWS EC2` `GitHub Actions`

### [STIN](https://github.com/TEAM-STIN/stin) — 피부타입 맞춤 스킨케어 루틴 추천

피부타입에 맞는 스킨케어 루틴을 단계별로 추천하고, 상품별 사용자 리뷰를 보여주는 서비스입니다. pnpm 모노레포로 웹과 API를 함께 관리하는 팀 프로젝트입니다.

**맡은 일**
- Prisma 마이그레이션을 실행하고, 성분을 함께 써도 되는지 판단하는 병용 규칙의 시드 데이터를 작성했습니다.
- 랜딩 페이지와 3단계 온보딩 화면을 구현했습니다.

`Next.js` `NestJS` `Prisma` `PostgreSQL` `pnpm workspace`

### [SmartBin](https://github.com/jangseungmin-dev/smartbin-web) — 스마트 쓰레기통 관제 대시보드

쓰레기통 적재율과 수거 트럭을 모니터링하고, Unity WebGL 시뮬레이션을 대시보드 안에 띄워 보여주는 웹 애플리케이션입니다. 팀 프로젝트에서 Supabase 연동과 화면 기능 구현을 맡았습니다.

**맡은 일**
- Supabase를 연동하고 대시보드, 쓰레기통, 수거 트럭 목록과 상세 페이지를 만들었습니다.
- Unity WebGL 화면을 iframe 하나로 유지해 페이지를 옮겨도 시뮬레이션 상태가 그대로 남게 했고, 상세 페이지에 들어가면 해당 쓰레기통이나 트럭으로 카메라가 이동하게 했습니다.
- 적재율이 70%나 90%를 넘으면 알림을 만들고, 읽지 않은 알림 수를 사이드바에 보여주는 알림 센터를 구현했습니다.

`ASP.NET Core 8` `Blazor` `C#` `Supabase` `Unity WebGL`
