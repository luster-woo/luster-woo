# 이윤우

백엔드 개발자입니다. 서버는 Java·Spring과 Django, 화면은 React로 만들어 봤습니다.
만든 기능이 정말 버티는지 일부러 장애를 만들어 보고, 바꾼 것은 같은 조건으로 다시 재서 남깁니다.

생명과학을 전공하다 컴퓨터학부를 복수전공했고, 삼성청년SW·AI아카데미 15기를 2026년 12월에 수료합니다.

[홈페이지](https://luster-woo.github.io) · [포트폴리오 PDF](https://luster-woo.github.io/portfolio.pdf) · leeyw001013@naver.com

## 한눈에

| 프로젝트 | 기간 | 인원 | 맡은 일 | 숫자로 보면 |
|---|---|---|---|---|
| [AudiSay](https://github.com/luster-woo/AudiSay/blob/main/PORTFOLIO.md) | 2026.10–11 | 6명 | Spring 백엔드 | 브로커 장애 중 메시지 유실 50/50 → 0 |
| [FinFit](https://github.com/luster-woo/FinFit) | 2026.05–06 | 2명 | 팀장, Django 백엔드 전체 | 상품 조회 평균 4.5초 → 80ms |
| [SSabway](https://github.com/luster-woo/SSabway) | 2026.07–08 | 6명 | 프론트엔드, 관리자 앱 전담 | 관리자 API 9종 · 프로젝트 우수상(팀) |
| [SOBI](https://github.com/luster-woo/Sobi/blob/develop/PORTFOLIO.md) | 2026.08–10 | 6명 | 프론트엔드 파트장 | 화면 22개 중 14개 · 프로젝트 우수상(팀) |

숫자는 전부 직접 잰 값이고, 잰 방법은 각 저장소 문서에 적어 두었습니다.

## 프로젝트

### AudiSay · 시각장애인용 AI 화면해설

<img src="https://github.com/luster-woo/AudiSay/raw/main/docs/portfolio/audisay_chat.png" width="480" alt="AudiSay 재생 화면과 음성 챗봇">

영상 해설을 듣다가 "방금 누가 골 넣었어?" 하고 물으면 답해 주고 그 장면으로 옮겨 주는 서비스입니다. 해설 생성 작업 흐름, 해설 조회, 음성 챗봇, 인증 서류 OCR 쪽 Spring 서버를 맡았습니다.

- **메시지 유실** — 해설 작업을 RabbitMQ로 주고받게 만들다가, 브로커를 40초 멈춰 보니 API는 정상인데 메시지 50개가 전부 사라졌습니다. 같은 트랜잭션에 저장 후 발행하는 Outbox로 바꾸자 같은 실험에서 0개
- **느린 조회** — 해설 조회가 p95 562ms였습니다. N+1을 의심했지만 원인은 음성 주소 서명 계산이었고, 서명 주소만 캐시해 61ms
- **챗봇 비용** — 말 한 번마다 LLM을 부르면 비용과 지연이 쌓여서, 평가 문항 192개를 먼저 만들고 규칙이 먼저 처리하게 했습니다. 의도 분류 95.5% → 99.1%, 분류 비용 −77%

로컬 측정이고 실사용자 데이터는 없습니다. [자세히 보기](https://github.com/luster-woo/AudiSay/blob/main/PORTFOLIO.md)

### FinFit · 금융성향 기반 상품 추천

<img src="https://github.com/luster-woo/FinFit/raw/master/screenshots/thumb/13_test_result.png" width="480" alt="FinFit 금융성향 검사 결과와 추천">

금융성향 검사 결과로 예·적금, 주식, 카드를 추천해 주는 서비스입니다. 2인 팀의 팀장으로 Django 백엔드 전체를 맡았습니다.

- **느린 상품 목록** — 목록을 열 때마다 금융감독원 API를 불러 평균 4.5초가 걸렸습니다. 관리자 수집 API가 DB에 저장하고 사용자는 DB만 읽게 나눠 80ms (로컬, 전후 각 20회)
- **AI 장애** — AI 추천이 실패하면 다른 모델, 그다음 점수 계산으로 넘어가게 해 둬서, 발표 이틀 전 사용량 한도가 바닥났을 때도 추천은 결과가 나왔습니다
- **배포** — 기간 안에 못 한 배포를 석 달 뒤 EC2에 Docker Compose로 직접 했고, 막힌 네 군데를 [배포 문서](https://github.com/luster-woo/FinFit/tree/master/deploy)에 정리했습니다. 지금은 인스턴스를 내려 접속 주소는 없습니다

### SSabway · 지하철 실내 길안내와 화상 상담

<img src="https://github.com/luster-woo/SSabway/raw/main/assets/%EC%98%AC%EB%A6%B4%EC%82%AC%EC%A7%84_SSabway/thumb-admin-consult.png" width="480" alt="SSabway 관리자 앱 화상 상담">

역 안 표지판을 찍으면 길을 알려 주고, 필요하면 역무원과 화상으로 연결해 주는 서비스입니다. 프론트엔드에서 관리자 앱을 전담했습니다.

- **API 지연** — 백엔드 API가 사흘가량 늦어져 화면 작업이 멈출 뻔했습니다. 요청을 가로채는 MSW를 제안해 화면 9개를 먼저 만들고, API가 나온 뒤 실제 호출로 바꿨습니다
- **서로 다른 화면** — 휴대폰마다 화면 비율이 0.46~0.56으로 달라 상담원과 사용자가 다른 화면을 봤습니다. 접속할 때 실제 비율을 재서 주고받게 해 팀원과 함께 고쳤습니다

### SOBI · 소상공인 정책자금 플랫폼

<img src="https://github.com/luster-woo/Sobi/raw/develop/docs/screenshots/%EC%98%AC%EB%A6%B4%EC%82%AC%EC%A7%84_Sobi/thumb-10_dashboard.png" width="480" alt="SOBI 대시보드">

소상공인에게 맞는 정책자금과 대출을 찾아 주고 신청 서류를 돕는 플랫폼입니다. 프론트엔드 파트장으로 인증, 대시보드, 마이페이지, 프론트 보안을 맡았습니다.

- **뒤집힌 기반** — 첫날 올린 기반 위에 MR 하나로 파일 96개가 들어와 일정이 이틀 밀렸습니다. 공통 구조 → 공용 UI → 기능 순서로 나누고 MR 전에 화면을 같이 보기로 한 뒤로 되돌린 병합은 없었습니다
- **이유 없는 로그아웃** — 화면에 들어가면 가끔 로그아웃됐습니다. 동시 요청마다 토큰 재발급을 불러 폐기된 토큰을 보낸 게 원인이었고, 첫 재발급을 공유하게 바꿔 재발급이 한 번만 나갑니다

[자세히 보기](https://github.com/luster-woo/Sobi/blob/develop/PORTFOLIO.md)

## AI와 일하는 방식

코드 초안과 반복 작업은 AI에게 맡기고, 무엇을 만들지와 결과가 맞는지는 제가 판단합니다.

- **틀린 순간을 잡아 규칙으로 막습니다** — Claude가 토큰을 `localStorage`에 넣는 코드를 제안한 걸 보안 점검 중 찾아 빼고, ESLint 규칙으로 다시 못 들어오게 막았습니다 (SOBI)
- **맡기기 전에 정답 기준부터 만듭니다** — 챗봇 평가 문항 192개와 채점 기준은 직접 쓰고, 설계를 바꿀 때마다 같은 문항으로 다시 쟀습니다 (AudiSay)
- **비용과 지연은 재서 줄입니다** — 모델 4개를 같은 문항으로 비교해 정답률이 같은 가벼운 모델을 골라 장면 찾기 비용 −84%, p95 3.09초 → 1.17초 (AudiSay)
- **반복되는 확인은 도구로 만듭니다** — 측정 스크립트와 자소서 수치를 기록과 대조하는 검사기를 Claude Code로 만들어 쓰고, MCP 도구를 연결해 활용합니다

## 기술

| | |
|---|---|
| 주로 씀 | Java, Spring Boot, JPA · Python, Django REST Framework · React, TypeScript · PostgreSQL, Redis, RabbitMQ |
| 해 봄 | Docker Compose, nginx, AWS EC2 배포(상시 운영 경험은 없음) · LLM API, RAG · JUnit, Mockito |
| 팀 환경에서 씀 | Jenkins, GitLab CI, Prometheus, Grafana (팀원이 구축) |
| 자격 | 정보처리기사 · SQLD · ADsP · 컴퓨터활용능력 1급 |

## 그 밖에

- [codetree](https://github.com/luster-woo/codetree) · 코드트리 585문제를 59일 동안 풀고 주제별로 정리
- [ssafy_gumi_study](https://github.com/luster-woo/ssafy_gumi_study) · 6명이 3.5개월 한 알고리즘 스터디, Fork와 PR로 제출하고 서로 리뷰
- [TIL](https://github.com/luster-woo/TIL) · 삼성청년SW·AI아카데미 1학기에 배운 것 정리
