# 이윤우

풀스택 개발자입니다. 프론트엔드부터 백엔드, AI 연동과 배포까지 서비스 개발 전반을 경험했습니다.
백엔드에서는 메시지 유실·조회 지연 같은 문제를 직접 재현하고 개선 전후를 측정했고, 프론트엔드에서는 React·TypeScript로 관리자 앱과 서비스 화면을 만들어 실제 API를 연동했습니다.

생명과학을 전공하다 컴퓨터학부를 복수전공했고, 삼성청년SW·AI아카데미 15기를 2026년 12월에 수료합니다.

[홈페이지](https://luster-woo.github.io) · [포트폴리오 PDF](https://luster-woo.github.io/portfolio.pdf) · leeyw001013@naver.com

## 한눈에

| 프로젝트 | 기간 | 인원 | 맡은 일 | 숫자로 보면 | 대표 코드 |
|---|---|---|---|---|---|
| [AudiSay](https://github.com/luster-woo/AudiSay/blob/main/PORTFOLIO.md) | 2026.10–11 | 6명 | Spring 백엔드 | 브로커 장애 중 메시지 유실 50/50 → 0 | [OutboxRelay](https://github.com/luster-woo/AudiSay/blob/main/backend/src/main/java/com/audisay/global/messaging/outbox/OutboxRelay.java) |
| [FinFit](https://github.com/luster-woo/FinFit) | 2026.05–06 | 2명 | 팀장, Django 백엔드 전체 | 상품 조회 평균 4.5초 → 80ms | [recommendation_service](https://github.com/luster-woo/FinFit/blob/master/BE/financial_tests/services/recommendation_service.py) |
| [SSabway](https://github.com/luster-woo/SSabway) | 2026.07–08 | 6명 | 프론트엔드, 관리자 앱 전담 | 관리자 API 9종 · 프로젝트 우수상(팀) | [useViewportAspect](https://github.com/luster-woo/SSabway/blob/main/frontend/src/shared/webrtc/useViewportAspect.ts) |
| [SOBI](https://github.com/luster-woo/SOBI/blob/develop/PORTFOLIO.md) | 2026.08–10 | 6명 | 프론트엔드 파트장 | 화면 22개 중 14개 · 프로젝트 우수상(팀) | [dashboard](https://github.com/luster-woo/SOBI/blob/develop/frontend/src/features/dashboard/model/dashboard.ts) |

숫자는 전부 로컬에서 직접 잰 값이고, 잰 조건은 각 저장소 문서에 적어 두었습니다.

## 프로젝트

### AudiSay · 시각장애인용 AI 화면해설

<img src="https://github.com/luster-woo/AudiSay/raw/main/docs/portfolio/audisay_chat.png" width="480" alt="AudiSay 재생 화면과 음성 챗봇">

영상 해설을 듣다가 "방금 누가 골 넣었어?" 하고 물으면 답해 주고 그 장면으로 옮겨 주는 서비스입니다. 해설 생성 작업 흐름, 해설 조회, 음성 챗봇, 인증 서류 OCR 쪽 Spring 서버를 맡았습니다.

- **메시지 유실**: 해설 작업을 RabbitMQ로 주고받게 만들다가, 브로커를 40초 멈춰 보니 API는 정상인데 메시지 50개가 전부 사라졌습니다. 같은 트랜잭션에 저장 후 발행하는 Outbox로 바꾸자 같은 재현 실험에서 0개. 중복 처리의 최종 기준은 DB 상태(작업 행 잠금)이고 Redis 기록은 빠른 건너뛰기용입니다
- **느린 조회**: 해설 조회가 p95 562ms였습니다. N+1을 의심했지만 원인은 음성 주소 서명 계산이었고, 서명 주소만 캐시해 61ms ([AudioUrlResolver](https://github.com/luster-woo/AudiSay/blob/main/backend/src/main/java/com/audisay/global/external/s3/AudioUrlResolver.java))
- **챗봇 비용**: 말 한 번마다 LLM을 부르면 비용과 지연이 쌓여서, 평가 문항 192개를 먼저 만들고 규칙이 먼저 처리하게 했습니다. 의도 분류 112문항에서 정확도 95.5% → 99.1%(111/112), 그중 77.7%를 LLM 없이 처리, 분류 비용 −77%

로컬 측정이고, 비율은 직접 만든 평가 문항 기준이라 실사용자 데이터는 없습니다. [자세히 보기](https://github.com/luster-woo/AudiSay/blob/main/PORTFOLIO.md)

### FinFit · 금융성향 기반 상품 추천

<img src="https://github.com/luster-woo/FinFit/raw/master/screenshots/thumb/13_test_result.png" width="480" alt="FinFit 금융성향 검사 결과와 추천">

금융성향 검사 결과로 예·적금, 주식, 카드를 추천해 주는 서비스입니다. 2인 팀의 팀장으로 Django 백엔드 전체를 맡았습니다.

- **느린 상품 목록**: 목록을 열 때마다 금융감독원 API를 불러 평균 4.5초가 걸렸습니다. 외부 API 호출을 사용자 조회 경로에서 떼어 관리자 수집 API가 DB에 저장하고 사용자는 DB만 읽게 해 80ms (로컬, 전후 각 20회, 개선 전은 외부 API 대기 포함)
- **AI 장애**: AI 추천이 실패하면 다른 모델, 그다음 점수 계산으로 넘어가게 해 둬서, 발표 이틀 전 사용량 한도가 바닥났을 때도 추천은 결과가 나왔습니다
- **배포**: 기간 안에 못 한 배포를 석 달 뒤 EC2에 Docker Compose로 직접 했고, 막힌 네 군데를 [배포 문서](https://github.com/luster-woo/FinFit/tree/master/deploy)에 정리했습니다. 지금은 인스턴스를 내려 접속 주소는 없습니다

### SSabway · 지하철 실내 길 안내와 화상 상담

<img src="https://github.com/luster-woo/SSabway/raw/main/assets/%EC%98%AC%EB%A6%B4%EC%82%AC%EC%A7%84_SSabway/thumb-admin-consult.png" width="480" alt="SSabway 관리자 앱 화상 상담">

역 안 표지판을 찍으면 길을 알려 주고, 필요하면 역무원과 화상으로 연결해 주는 서비스입니다. 프론트엔드에서 관리자 앱을 전담했습니다.

- **API 지연**: 백엔드 API가 사흘가량 늦어져 화면 작업이 멈출 뻔했습니다. 요청을 가로채는 MSW를 제안해 화면 9개를 먼저 만들고, API가 나온 뒤 실제 호출로 바꿨습니다
- **서로 다른 화면**: 휴대폰마다 화면 비율이 0.46~0.56으로 달라 상담원과 사용자가 다른 화면을 봤습니다. 접속할 때 실제 비율을 재서 주고받게 해 팀원과 함께 고쳤고, 기기 5대로 확인했습니다

### SOBI · 소상공인 정책자금 플랫폼

<img src="https://github.com/luster-woo/SOBI/raw/develop/docs/screenshots/%EC%98%AC%EB%A6%B4%EC%82%AC%EC%A7%84_Sobi/thumb-10_dashboard.png" width="480" alt="SOBI 대시보드">

소상공인에게 맞는 정책자금과 대출을 찾아 주고 신청 서류를 돕는 플랫폼입니다. 프론트엔드 파트장으로 인증, 대시보드, 마이페이지, 프론트 보안을 맡았습니다.

- **대시보드 집계**: 신청 가능 건수가 전체 상품 수와 같게 나왔습니다. 서버 요약 대신 목록 API 4개의 실제 건수로 프론트엔드에서 다시 집계해 네 상태의 합이 전체와 맞게 했고, 판정 조회가 실패해도 나머지 카드는 보이게 했습니다
- **뒤집힌 기반**: 첫날 올린 기반 위에 MR 하나로 파일 96개가 들어와 일정이 이틀 밀렸습니다. 공통 구조 → 공용 UI → 기능 순서로 나누고 MR 전에 화면을 같이 보기로 한 뒤로는 구조 변경 재작업 없이 마감을 지켰습니다
- **이유 없는 로그아웃**: 화면에 들어가면 가끔 로그아웃됐습니다. 동시 요청마다 토큰 재발급을 불러 폐기된 토큰을 보낸 게 원인이었고, 첫 재발급을 공유하게 바꿔 재발급이 한 번만 나갑니다

[자세히 보기](https://github.com/luster-woo/SOBI/blob/develop/PORTFOLIO.md)

## AI와 일하는 방식

- **맡기기 전에 정답 기준부터 만듭니다**: 챗봇 평가 문항 192개와 채점 기준은 직접 쓰고, 설계를 바꿀 때마다 같은 문항으로 다시 쟀습니다 (AudiSay)
- **틀린 제안은 규칙으로 막습니다**: Claude가 토큰을 `localStorage`에 넣는 코드를 제안한 걸 보안 점검 중 찾아 빼고, ESLint 규칙으로 다시 못 들어오게 막았습니다 (SOBI)

## 기술

| 분류 | 기술 | 쓴 곳 |
|---|---|---|
| Frontend | React, TypeScript · TanStack Query, Zustand, MSW | SOBI 화면 14/22·API 34/56 연동, SSabway 관리자 앱 전담 |
| Backend | Java, Spring Boot, JPA · Python, Django REST Framework | AudiSay 해설 생성 작업·조회 API·음성 챗봇 · FinFit 백엔드 전체 |
| Database | PostgreSQL, pgvector · MySQL | AudiSay 저장·장면 검색, FinFit 배포 DB · 전공 과제(조인·인덱스 실험) |
| Messaging·Cache | RabbitMQ, Redis | AudiSay 작업 큐, 중복 처리 방지, 캐시 |
| AI | LLM API, Resilience4j · 키워드+벡터 검색, ONNX Runtime | AudiSay 챗봇, LLM 서킷 브레이커, 장면 검색, 서버 안 OCR |
| Infra | AWS EC2, Docker Compose, nginx, gunicorn | FinFit 배포(컨테이너 4개), 상시 운영 경험은 없음 |
| Test | JUnit, Mockito · WireMock · k6 | 단위 테스트 · 외부 API 응답 흉내 · 해설 조회 부하 측정 |
| 자격 | 정보처리기사 · SQLD · ADsP · 컴퓨터활용능력 1급 | |

팀 환경에서 쓴 Jenkins, GitLab CI, Prometheus, Grafana는 팀원이 구축했습니다.

## 그 밖에

- [codetree](https://github.com/luster-woo/codetree) · 코드트리 585문제를 59일 동안 풀고 주제별로 정리
- [ssafy_gumi_study](https://github.com/luster-woo/ssafy_gumi_study) · 6명이 3.5개월 한 알고리즘 스터디, Fork와 PR로 제출하고 서로 리뷰
- [TIL](https://github.com/luster-woo/TIL) · 삼성청년SW·AI아카데미 1학기에 배운 것 정리
