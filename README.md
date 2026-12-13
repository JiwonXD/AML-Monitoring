# 자금세탁 의심거래 모니터링 서비스 (AML RADAR)

날짜별 거래 원장을 받아 그래프 모델로 의심 거래를 찾고, 자금 흐름 단위로 묶은 Alert를 조사자가 검토하고 판정하는 모니터링 서비스입니다.

- 구분: 팀 프로젝트 (AI 개발자 양성 과정, 인공지능사관학교), 5인
- 기간: 2026.08 ~ 2026.12
- 담당: 설계, 백엔드, QA
- 이 저장소는 제가 맡은 부분을 정리한 공개용 정리본입니다. 팀 저장소는 비공개이며 요청 시 코드 열람이 가능합니다.

## 시연 영상

[시연 영상 보기 (2분 38초)](docs/demo/aml_radar_demo.mp4)

배포한 서비스의 실제 화면으로 조사 흐름을 보여주는 시연 영상입니다.

## 화면

실제 배포한 운영 사이트에서 찍은 화면입니다. 화면 설계와 UI는 팀원 담당이고, 저는 화면이 쓰는 API와 데이터를 만들었습니다.

| 화면 | 설명 |
|---|---|
| ![전체 대시보드](docs/screens/01_admin_dashboard.png) | 전체 대시보드. 미처리 Alert, 우선 처리 큐, AI 요약 종합 위험지수 |
| ![개인 대시보드](docs/screens/02_staff_dashboard.png) | 직원 개인 대시보드. 내 담당 업무와 처리 흐름 |
| ![Alert 목록](docs/screens/07_alert_board.png) | Alert 목록. 처리 전, 처리 중, 처리 완료 칸 |
| ![Alert 개요](docs/screens/08_alert_overview.png) | Alert 개요. AI 요약, 거래 시각별 모델 점수, 룰 적중, 자금 흐름 |
| ![Alert 그래프](docs/screens/09_alert_graph_gather_scatter.png) | Alert 자금 흐름 그래프. 가로는 홉, 세로는 시간 순서 |
| ![관련 Alert](docs/screens/10_alert_related.png) | 계좌를 공유하는 연관 Alert 후보 |
| ![Episode 개요](docs/screens/12_episode_overview.png) | 계좌를 공유하는 Alert 2건을 묶은 Episode |
| ![Episode 그래프](docs/screens/13_episode_graph.png) | Episode 자금 흐름 그래프. 두 Alert의 공유 계좌 표시 |
| ![판정](docs/screens/14_episode_judgment.png) | 정상 또는 의심 판정 입력 |
| ![AI 보고서](docs/screens/16_ai_report.png) | 의심 판정 뒤 미리 만들어지는 AI 분석 보고서. 문장마다 근거 사실 번호 |
| ![거래 탐색](docs/screens/06_ledger.png) | 소유주, 계좌, 거래 탐색 |
| ![룰엔진](docs/screens/03_rules.png) | 룰엔진 목록과 백테스트 (팀원 담당 기능) |

## 서비스 흐름

1. 관리자가 거래 기준일 하루치 원장 CSV의 업로드 URL을 발급받아 S3에 올리고 완료를 알립니다.
2. 서버가 파일 크기와 SHA-256을 확인하고, 모든 행이 검사를 통과하면 원장에 적재합니다. 원문 계좌번호와 이름은 암호화해 따로 둡니다.
3. 매일 컷오프에 일별 분석 작업이 시작됩니다.

| 순서 | 단계 | 하는 일 | 실행 위치 |
|---|---|---|---|
| 1 | 적재 완료 대기 | 컷오프까지 받은 파일의 적재를 기다림 | Spring |
| 2 | 분석 입력 고정 | 이번 실행이 읽을 거래 집합을 고정 (재시도해도 같은 입력) | Spring |
| 3 | 모델 입력 준비 | 모델과 무관한 재료 파일 작성 | Python 워커 |
| 4 | 이진 모델 추론 | S3에 입력 게시, 추론 서버에 요청, 상태 확인 | Python 워커, 추론 서버 |
| 5 | 점수 저장 | 결과 검증 후 거래별 점수 저장 | Python 워커 |
| 6 | Alert 구성 | 의심 거래를 자금 흐름 단위로 묶고 주변 거래를 붙여 Alert 계획 작성 | Python 워커 |
| 7 | Alert 유형 판정 | Alert마다 6가지 자금 흐름 유형 확률을 추론 서버에서 받음 | Python 워커, 추론 서버 |
| 8 | Alert 공개 | 계획 검증 후 점수와 Alert를 한 트랜잭션으로 공개 | Spring |

4. 조사자는 웹 화면에서 Alert를 검토하고, 관련 Alert를 Episode로 묶고, 정상 또는 의심으로 판정합니다.
5. 의심 판정이 저장되면 서버가 의심거래보고 작성용 AI 분석 보고서를 미리 만들어 둡니다.

## 아키텍처

```mermaid
flowchart LR
    user[조사자 브라우저]
    admin[관리자 조작 도구]

    subgraph aws[AWS]
        subgraph pub[퍼블릭]
            front[프론트 EC2<br/>Nginx + 웹 화면]
        end
        subgraph pri[프라이빗]
            api[백엔드 EC2<br/>Nginx + Spring API + Python 워커]
            rds[(RDS PostgreSQL)]
        end
        s3[(S3<br/>원장 파일, 추론 입출력)]
    end

    subgraph gpu[네이버 클라우드 GPU 서버]
        inf[추론 서버<br/>이진 모델, Alert 유형 모델]
    end

    claude[Claude API]

    user --> front
    front -->|/api/ 요청만 전달| api
    admin -->|업로드 URL 발급, 완료 통지| front
    admin -->|서명 URL로 직접 PUT| s3
    api --> rds
    api --> s3
    api -->|HTTPS + 토큰<br/>요청, 상태 확인, 취소| inf
    inf -->|서명 URL로 읽기, 쓰기| s3
    api -->|AI 요약, 보고서| claude
```

- 프론트 EC2만 외부에 열려 있고, 백엔드 EC2와 RDS는 내부에서만 접근합니다.
- Nginx가 `/api/`로 시작하는 요청만 백엔드로 넘기고 나머지는 웹 화면으로 보냅니다.
- 추론 서버는 DB에 접속하지 않습니다. 입력과 결과는 S3 서명 URL로만 주고받습니다.
- 추론 서버는 처음에 KubeSphere 파드에서 실행했고, 이후 네이버 클라우드 GPU 서버(T4)로 옮겼습니다. 개발과 운영은 같은 서버에서 프로세스와 설정을 나눠 실행합니다.
- 접속 정보, 토큰, API 키는 저장소에 두지 않고 AWS Parameter Store에서 배포 시점에 읽습니다.

## API 구분

| 구분 | 경로 | 용도 |
|---|---|---|
| 원장 수집 | `/api/v1/ledger-uploads` | 업로드 URL 발급, 완료 통지, 적재 상태 |
| 분석 작업 | `/api/v1/batch-jobs/...` | 일별 분석 상태 조회, 실패 작업 재개 |
| 조사 | `/api/v1/review/...`, `/api/v1/alerts` | Alert, Episode, 판정, 거래 빼기와 옮기기, 업무 요청 |
| 대시보드 | `/api/v1/dashboard/...` | 집계 조회 |
| AI | `/api/v1/ai-summary/...`, `/api/v1/ai-reports/...` | 대시보드와 Alert 요약, 판정별 분석 보고서 |
| 룰엔진 (팀원 담당) | `/api/v1/rules`, `/api/v1/rule-backtests` | 룰 관리, 백테스트 |
| 시연 제어 | `/api/v1/demo/...` | 업무 시계, 초기화 (개발 환경 전용) |
| 추론 | `/api/v1/inference-requests/{id}/rounds/{n}` | 추론 서버 쪽 API. 요청, 상태 확인, 취소 |

- 인증은 서버 세션 방식이고, 관리자와 직원 권한을 나눕니다.
- 목록은 공통 페이지 형식, 오류는 ProblemDetail과 오류 코드로 응답합니다.
- 조사 화면은 board 응답 하나로 목록, 카드, 대시보드를 그리고, 변경 표식만 15초마다 확인해 바뀐 경우에만 다시 받습니다.

## 기술

| 영역 | 사용 기술 |
|---|---|
| API 서버 | Java 21, Spring Boot 4, Spring Security, Flyway, springdoc |
| 워커, 추론 서버 | Python 3.13, psycopg, pyarrow, httpx, boto3 |
| AI 요약, 보고서 | Anthropic Claude API (Java SDK) |
| DB | PostgreSQL 17 (역할별 스키마 분리, 분석 전용 계정) |
| 테스트 | JUnit, Testcontainers(PostgreSQL), unittest |
| 인프라 | AWS EC2, RDS, S3, ECR, Parameter Store, Nginx, Docker Compose, GitHub Actions |
| 프론트 (팀원 담당) | React, TypeScript, Vite |

## 내 역할

- API 서버: 원장 수집과 적재, 일별 분석 작업 제어(단계 진행, 실행 소유권, 재시도, 재개), 조사와 대시보드 API, DB 스키마
- Python 워커: 모델 입력 준비, 추론 요청과 결과 수집, 점수 저장, Alert 구성, Alert 유형 판정 요청과 거래 편집 뒤 재판정
- 추론 서버의 서빙 부분: 요청 접수와 상태 저장, 취소, 모델 실행 프로세스 관리, 원장 사본 관리
- 모델 연결: 팀원이 만든 이진 모델과 Alert 유형 모델을 추론 서버 계약에 맞춰 연결하고 교체
- AI 기능: 대시보드 종합 위험지수와 요약, Alert와 Episode 요약, 의심 판정별 분석 보고서 API. 사실 목록을 서버가 만들고 Claude는 그 사실만으로 문장을 씁니다
- 배포: 추론 서버 연결 대상 전환 설정, 개발 DB 재생성 도구, 개발 서버 처리 시간 측정과 개선
- 프론트: 화면이 쓰는 API 연결 (화면 설계와 UI는 팀원 담당)
- 통합 검증: 시연 제어 도구로 원장 전송부터 Alert 공개까지 반복 실행

팀원 담당: 모델 설계와 학습, 룰엔진, 프론트 화면, AWS 인프라 구성과 CI/CD.

## 설계에서 신경 쓴 점

- 같은 날짜 분석은 한 번만 실행됩니다. 실패하면 실패한 단계부터 이어서 실행합니다.
- 같은 단계가 같은 오류로 3회 연속 실패하면 자동 재시도를 멈추고 조치 필요로 표시합니다.
- 분석 입력을 실행마다 고정해, 재시도해도 같은 거래와 같은 값으로 계산합니다.
- 원문 계좌번호와 이름은 암호화해 별도 스키마에 두고, 분석 계정은 가명 식별값만 읽습니다.
- 모델을 바꿔도 백엔드와 추론 서버가 주고받는 형식은 그대로입니다. 모델 폴더와 등록표만 바꿉니다.
- 의심 판정 기준값은 모델 설정 한 곳에만 둡니다.
- AI 요약과 보고서는 서버가 DB에서 만든 사실 목록만 Claude에 주고, 각 문장에 근거 사실 번호를 붙여 돌려줍니다.

## 문제 해결 사례

- 추론 서버로 매일 전체 거래 이력을 보내던 방식을 바뀐 거래만 보내도록 바꿨습니다. 추론 서버가 원장 사본을 유지하고, 사본 위치가 맞지 않으면 전체를 다시 받습니다.
- 개발 DB에서 날짜가 쌓일수록 일별 분석이 느려졌습니다. 원인을 디스크 버스트 소진과 매일 전체 이력을 다시 읽는 쿼리로 좁히고, 읽는 범위를 줄이도록 쿼리를 고쳤습니다.
- 업로드 URL 발급 응답이 유실되면 재시도가 업로드를 건너뛰어 검증에 실패했습니다. 같은 파일의 재요청에는 같은 URL을 다시 내주도록 고쳤습니다.
- 계산 도중 추론 서버가 꺼지면 요청이 멈춘 채 남았습니다. 계산 프로세스의 잠금 해제를 확인한 뒤 실패로 바꿔, 백엔드가 다음 회차를 보낼 수 있게 했습니다.
- 데이터가 쌓이자 시연 초기화 전 확인 API가 테이블 전체를 세다 시간 초과가 났습니다. DB 통계의 추정 행 수를 쓰도록 바꿨습니다.

## 아직 끝나지 않은 것

- 원장 업로드는 관리자 조작 도구로만 합니다. 금융기관 직원용 업로드 화면과 실제 기관 인증은 범위 밖입니다.
- 운영 환경의 분석은 시연 모드로만 동작합니다.
- AI 분석 보고서의 문서 내보내기와 편집은 구현하지 않았습니다.

## 코드

`backend` 폴더에 제가 작성한 백엔드 코드를 팀 저장소와 같은 구조로 담았습니다.

| 폴더 | 내용 |
|---|---|
| `backend/api-server/src` | Spring API 서버와 테스트, 초기 스키마 |
| `backend/api-server/worker` | Python 분석 워커와 테스트 |
| `backend/api-server/demo` | 시연 제어 도구 (업무 시계, 파일 전송, 초기화) |
| `backend/api-server/API.md`, `ERD.md` | API 계약과 DB 구조 문서 |
| `backend/inference-server` | 추론 서버의 서빙 부분과 테스트 |

- 키, 접속 정보, 환경 설정 파일, 서버 주소, 데이터 파일은 포함하지 않았습니다. 주소와 시연용 비밀번호는 자리표시 값으로 바꿨습니다.
- 팀원이 작성한 모델 코드와 가중치, 룰엔진, 화면 코드, 인프라 배포 코드는 포함하지 않았습니다.
- 설정 파일과 팀원 코드가 빠져 있어 이 저장소만으로는 실행되지 않습니다. 동작은 위 시연 영상과 화면으로 확인할 수 있고, 전체 코드는 요청 시 열람할 수 있습니다.
