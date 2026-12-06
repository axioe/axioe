# 안녕하세요, 신입 백엔드 개발자 김영현입니다 👋

**API 구현부터 DB 설계, AWS 배포까지 경험한 Spring Boot 백엔드 개발자입니다.**
팀장·PL로서 팀의 기준을 세우고, "코드가 있다"가 아니라 "실행해서 동작을 확인했다"까지 책임지는 서버를 만듭니다.

## Core Competencies

- **Backend** · Spring Boot·JPA로 포인트 적립·상점·환불 API 구현 (Sinjo)
- **Database** · JPA·MySQL로 보스 기록 테이블 3개 설계, 선택 상태 서버 저장 (My Maplestory) / MariaDB → PostgreSQL 이관 (MealFit)
- **Test** · JUnit5·MockMvc·Playwright로 실행 검증 요구사항 8건 -> 34건 확대 (Sinjo)
- **CI/CD** · GitHub Actions·Docker로 테스트 통과 시 EC2 자동 배포 (MealFit)
- **Frontend** · React·Zustand 전역 상태로 권한별 화면 제어 (Running Crew)

## Tech Stack

| 구분 | 기술 |
| --- | --- |
| Backend | Java, Spring Boot, Spring Security, Spring Data JPA, JWT |
| Database | MySQL, PostgreSQL |
| Infra / CI·CD | Docker, AWS EC2·S3, NGINX, GitHub Actions |
| Frontend | JavaScript, React, Zustand |
| Data / AI | Python, Pandas, Scikit-Learn, TensorFlow |
| Collaboration | Git, GitHub, Jira, Swagger UI |

## Projects

| 프로젝트 | 역할 | 핵심 성과 |
| --- | --- | --- |
| [Sinjo](https://github.com/axioe/Sinjo) · 신조어·밈 AI 번역 서비스 (4인) | 팀장 · 백엔드 | JWT 인증, STT, 게임·포인트 구현. 테스트 자동화로 실행 검증 요구사항 8건 -> 34건 |
| [MealFit](https://github.com/axioe/MealFit) · 식단·운동 추천 서비스 (6인) | PL | PRD·TRD·SDD 작성, 백엔드·프론트 공통 구조, PostgreSQL 이관, CI/CD·AWS 배포, 코드 리뷰 |
| [My Maplestory](https://github.com/axioe/mymaplestory) · 보스 일정·수익 관리 웹 서비스 (1인) | 기획·개발·배포 | 테이블 3개 설계로 선택 상태 서버 저장, Docker Compose로 EC2 배포 완료 |

**그 외**
- [Running Crew](https://github.com/axioe/RunningCREW) · 공공 데이터 기반 러닝 크루 매칭 플랫폼 (3인, 팀장)
- [SKAB 펌프 이상탐지](https://github.com/axioe/SKABDeeplearning) · LSTM 오토인코더, 기준선 비교로 F1 착시 검증
- [영통구 인구 유출 예측](https://github.com/axioe/yeongtong-outflow-predictor) · 테스트 ROC-AUC 0.648, Streamlit 앱

## Working Style

- 요구사항 ID와 Jira 이슈를 1:1로 연결해 추적하고, feature -> develop -> main 브랜치 규칙과 커밋 컨벤션을 정합니다.
- 테스트 통과 없이는 배포되지 않도록 CI 검사를 먼저 설계합니다.
- 문서와 코드가 다르면 코드를 기준으로 문서를 정정합니다.
