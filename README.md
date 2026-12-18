<div align="center">

# Seungmin Jang

<img src="https://readme-typing-svg.demolab.com/?font=Noto+Sans+KR&weight=700&size=28&duration=2800&pause=1200&color=0EA5E9&center=true&vCenter=true&width=640&height=70&lines=Backend%20%26%20Infra%20Developer;%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%88%98%EC%A7%91%EB%B6%80%ED%84%B0%20%EB%B0%B0%ED%8F%AC%EA%B9%8C%EC%A7%80;%EC%84%9C%EB%B9%84%EC%8A%A4%EA%B0%80%20%EB%A9%88%EC%B6%94%EC%A7%80%20%EC%95%8A%EA%B2%8C" alt="Backend &amp; Infra Developer, 데이터 수집부터 배포까지, 서비스가 멈추지 않게" />

</div>

## 소개

서비스의 뒷단을 만드는 백엔드 개발자입니다. 세종대학교에서 컴퓨터공학을 공부했습니다.

- **수집**: 공공 API에서 데이터를 꾸준히 모으는 수집기를 만듭니다.
- **서버**: FastAPI로 API를 만들고, 느려지면 인덱스와 캐시로 고칩니다.
- **운영**: Docker와 Nginx로 배포하고, 실패하면 바로 알 수 있게 알림을 붙입니다.

지금은 캡스톤 프로젝트 **EV Flow**의 서버를 운영하고 있습니다.

## 프로젝트

### [EV Flow](https://github.com/2026-Capstone4/ev-flow)

<img src="assets/ev-flow-icon.png" width="88" align="left" alt="EV Flow 앱 아이콘" />

`2026.09 ~` `캡스톤 4인 팀` `백엔드, 인프라, 데이터 수집 담당`

공공 API의 충전기 상태를 5분마다 모아 혼잡도를 예측하고, 덜 기다리는 충전소를 추천하는 서비스입니다.
iOS 앱은 App Store에, 웹은 evflowkr.app에 출시했습니다.
저는 데이터가 들어와서 앱에 닿기까지의 뒷단 전체를 맡았습니다.

[![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/id6838172836) [![웹](https://img.shields.io/badge/evflowkr.app-0EA5E9?style=flat-square&logo=googlechrome&logoColor=white)](https://evflowkr.app) [![GitHub 저장소](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/2026-Capstone4/ev-flow)

<br clear="left"/>

**만든 것**

- **수집기**: 예측 대상인 마포구 급속 충전소 66곳, 지도에 실시간으로 보여주는 서울 급속 충전기 약 3,500기, 전국 고속도로 휴게소 충전기의 상태를 모아 PostgreSQL에 저장
- **API 서버**: FastAPI로 충전소 조회, 추천, 길찾기, 운영자 대시보드 API 구현
- **예측 연동**: 수집 회차마다 체크포인트를 갱신하는 producer를 만들고, AI 팀 모델(XGBoost)의 예측 결과를 Redis에 저장해 API가 바로 읽게 함
- **배포**: Docker Compose와 Nginx로 AWS EC2에 배포, Let's Encrypt로 HTTPS 적용, GitHub Actions로 PR 검사

**부딪힌 문제와 해결**

| 문제 | 해결 |
|---|---|
| 공공 API가 늦게 응답하거나 504를 돌려줘 수집이 실패하는 회차가 생김 | 타임아웃을 10초에서 30초로 늘리고 504면 한 번 재시도. 실패한 회차는 결측으로 기록하고, 3회 연속 실패하거나 15분 동안 성공이 없으면 Discord로 알림 |
| 운영자 대시보드가 느림 | 로그 테이블에 수집 시각 인덱스를 추가하고 집계 쿼리를 수정. 지난 시간대 집계는 Redis에 저장해 진행 중인 시간대만 DB에서 계산 |
| 충전소 목록을 요청마다 새로 만들고 Nginx가 매번 압축함 | 같은 수집 회차면 30초 동안 응답과 gzip 압축본을 캐시해 재사용 |
| 외부 길찾기 API 호출이 늘면 무료 사용량을 넘을 수 있음 | IP별 호출 제한과 하루 호출 예산을 두고, 팀과 함께 무료 사용량이 더 큰 카카오모빌리티로 옮김 |
| DB 백업이 서버 디스크를 가득 채울 수 있음 | 덤프 전에 정리하고 남은 공간을 검사하도록 백업 방식을 바꿈 |
| AI 팀 패키지를 바꿀 때마다 주고받는 값이 어긋날 수 있음 | 연동 계약 예시를 만들어 백엔드 테스트와 AI 팀 검사가 같은 예시로 확인 |

2026년 9월부터 12월까지 PR 88개를 머지했습니다(브랜치 동기화 PR 제외).

### [SmartBin](https://github.com/jangseungmin-dev/smartbin-web)

`2026.05` `팀 프로젝트` `웹 기능 담당`

스마트 쓰레기통의 적재율과 수거 트럭을 모니터링하는 관제 대시보드입니다.
ASP.NET Core Blazor로 만들고 Supabase에서 데이터를 읽으며, Unity WebGL 시뮬레이션을 화면 안에 띄웁니다.

[![GitHub 저장소](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/jangseungmin-dev/smartbin-web)

- Supabase를 연동하고 대시보드, 쓰레기통, 수거 트럭 목록과 상세 페이지 구현
- 페이지를 옮겨도 Unity가 다시 로드되지 않도록 iframe 하나를 앱 전체에서 유지하고 페이지마다 위치만 옮겨 붙임. 상세 페이지에 들어가면 해당 쓰레기통이나 트럭으로 카메라 이동
- 5초마다 적재율을 확인해 70%나 90%를 넘으면 알림을 만들고, 읽지 않은 알림 수를 사이드바에 표시

## 기술

- **서버** &nbsp; ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) ![Alembic](https://img.shields.io/badge/Alembic-4B5563?style=flat-square) ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![EF Core](https://img.shields.io/badge/EF_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
- **데이터** &nbsp; ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
- **인프라** &nbsp; ![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![Let's Encrypt](https://img.shields.io/badge/Let%27s_Encrypt-003A70?style=flat-square&logo=letsencrypt&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
- **그 밖에** &nbsp; ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
