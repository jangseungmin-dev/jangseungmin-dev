<div align="center">

# Seungmin Jang

<img src="https://readme-typing-svg.demolab.com/?font=Noto+Sans+KR&weight=700&size=28&duration=2800&pause=1200&color=0EA5E9&center=true&vCenter=true&width=640&height=70&lines=Backend%20%26%20Infra%20Developer;%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%88%98%EC%A7%91%EB%B6%80%ED%84%B0%20%EB%B0%B0%ED%8F%AC%EA%B9%8C%EC%A7%80;%EC%84%9C%EB%B9%84%EC%8A%A4%EA%B0%80%20%EB%A9%88%EC%B6%94%EC%A7%80%20%EC%95%8A%EA%B2%8C" alt="Backend &amp; Infra Developer, 데이터 수집부터 배포까지, 서비스가 멈추지 않게" />

</div>

<br/>

## About

세종대학교에서 컴퓨터공학을 공부했습니다.<br>
캡스톤 프로젝트 **EV Flow**에서 백엔드, 인프라, 데이터 수집을 맡아 iOS 앱 출시까지 함께했습니다.<br>
공공 API에서 데이터를 모으는 수집기부터 API 서버, 배포, 운영 알림까지 서비스의 뒷단을 직접 만들고 운영하고 있습니다.

만든 다음의 운영까지 챙기는 편입니다. 수집이 실패하면 바로 알 수 있게 알림을 붙이고, 느려지면 원인을 찾아 고칩니다.
다른 팀과 일할 때는 같은 기준으로 확인할 수 있게 연동 규칙을 맞춥니다.

<br/>

## Projects

### <img src="assets/ev-flow-icon.png" width="32" align="top" /> EV Flow — AI 전기차 충전소 추천 앱

실시간 충전기 상태로 15분, 30분 뒤 혼잡도를 예측해서, 지금 가면 덜 기다리는 충전소를 추천합니다.

| | |
|---|---|
| **형태** | 캡스톤 팀 프로젝트 (백엔드 1명, 프론트엔드 1명, AI 2명), 2026.09 ~ |
| **역할** | 백엔드, 인프라, 데이터 수집 |
| **상태** | iOS App Store 출시, 웹 서비스 운영 중 |
| **Stack** | Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL, Redis, Docker Compose, Nginx, AWS EC2, GitHub Actions |
| **Links** | [App Store](https://apps.apple.com/kr/app/id6838172836), [Web](https://evflowkr.app), [Repository](https://github.com/2026-Capstone4/ev-flow) |

**서비스**
- 서울 마포구 급속 충전소 66곳(충전기 176기)의 상태를 5분 간격으로 모아 XGBoost로 혼잡도와 대기 시간 예측
- 이동 시간과 예측 결과를 합쳐 충전소 Top 3 추천, 마포구 밖 서울은 지금 상태 기준으로 추천
- 전국 고속도로 휴게소 충전소 조회, 운영자 웹 대시보드(서울 구별 이용률, 충전기 목록)

**내가 한 일**
- 공공 API에서 충전기 상태를 5분 간격으로 모으는 수집기를 만들어 EC2에서 운영, 서울 급속 충전기 약 3,500기(지도 실시간 표시용)와 전국 고속도로 휴게소까지 수집 범위 확대
- 수집 회차마다 실행 이력을 남기고 실패 회차는 결측 처리, 3회 연속 실패하거나 15분 동안 성공이 없으면 Discord 알림
- FastAPI로 충전소 조회, 추천, 길찾기, 운영자 대시보드 API 구현, 길찾기는 IP별 호출 제한과 하루 예산으로 외부 API 비용 관리
- AI 팀 모델 연동: 수집 회차마다 예측용 체크포인트를 갱신하는 producer 서버, ML 컨테이너의 읽기 전용 DB 접근, 백엔드 테스트와 AI 팀 검사가 함께 쓰는 연동 계약 예시
- Docker Compose와 Nginx로 EC2 배포, Let's Encrypt로 HTTPS 적용, GitHub Actions로 백엔드 PR 검사
- 느려진 운영자 대시보드를 인덱스 추가, Redis 집계 저장, gzip 응답 캐시로 개선
- 2026년 9월부터 12월까지 PR 88개 머지 (브랜치 동기화 PR 제외)

<br/>

### 🗑️ SmartBin — 스마트 쓰레기통 관제 대시보드

쓰레기통 적재율과 수거 트럭을 모니터링하고, Unity WebGL 시뮬레이션을 대시보드 안에 띄워 보여주는 웹 애플리케이션입니다.

| | |
|---|---|
| **형태** | 팀 프로젝트, 2026.05 |
| **역할** | 웹 기능 구현 (Supabase 연동, WebGL 연동, 알림 센터) |
| **Stack** | C#, ASP.NET Core 8 (Blazor), Supabase, Unity WebGL |
| **Links** | [Repository](https://github.com/jangseungmin-dev/smartbin-web) |

**내가 한 일**
- Supabase를 연동하고 대시보드, 쓰레기통, 수거 트럭 목록과 상세 페이지 구현
- Unity WebGL 화면을 iframe 하나로 유지해 페이지를 옮겨도 시뮬레이션 상태가 남게 하고, 상세 페이지에 들어가면 해당 쓰레기통이나 트럭으로 카메라 이동
- 적재율이 70%나 90%를 넘으면 알림을 만들고 읽지 않은 알림 수를 사이드바에 표시하는 알림 센터 구현

<br/>

## Tech Stack

| | |
|---|---|
| **Backend** | <img src="https://skillicons.dev/icons?i=python,fastapi,cs,dotnet" height="40"/> &nbsp; SQLAlchemy, Alembic, ASP.NET Core, EF Core |
| **Database** | <img src="https://skillicons.dev/icons?i=postgres,redis,supabase" height="40"/> |
| **Infra** | <img src="https://skillicons.dev/icons?i=aws,docker,nginx,githubactions" height="40"/> &nbsp; EC2, Docker Compose, Let's Encrypt |
| **써본 적 있음** | <img src="https://skillicons.dev/icons?i=react,ts" height="40"/> |
| **Collaboration** | <img src="https://skillicons.dev/icons?i=git,github,discord" height="40"/> |

<br/>

## Now

- EV Flow 백엔드와 서버 운영

<br/>

## Links

<a href="https://apps.apple.com/kr/app/id6838172836"><img src="https://img.shields.io/badge/EV_Flow_App_Store-0D96F6?style=for-the-badge&logo=appstore&logoColor=white"/></a>
<a href="https://evflowkr.app"><img src="https://img.shields.io/badge/EV_Flow_Web-0F766E?style=for-the-badge&logoColor=white"/></a>
