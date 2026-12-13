# 자금세탁 의심거래 모니터링 서비스 (AML RADAR)

**여러 은행의 거래 원장을 한곳에서 분석**해, 은행 경계를 넘는 세탁 흐름을 찾고 조사하는 서비스입니다.

| 구분 | 내용 |
|---|---|
| 프로젝트 | 팀 프로젝트, 5인 (AI 개발자 양성 과정, 인공지능사관학교) |
| 기간 | 2026.08 ~ 2026.12 |
| 담당 | **설계, 백엔드, QA**<br>Alert 생성기 **설계와 구현** |

> [!NOTE]
> 제가 맡은 부분을 정리한 **공개용 정리본**입니다.<br>
> 팀 저장소는 비공개이며, 요청 시 열람할 수 있습니다.

<br>

## 🎬 시연 영상

▶ **[시연 영상 보기 (2분 38초)](docs/demo/aml_radar_demo.mp4)**

Alert 조사 → Episode 묶기 → 판정 → AI 보고서

<br>

## 1. 한눈에 보기

```mermaid
flowchart LR
    B1[은행 A] --> C
    B2[은행 B] --> C
    B3[은행 C] --> C
    C["중앙 분석<br/>거래별 의심 점수"] --> G["Alert 생성기<br/>자금 흐름 단위로 묶기"]
    G --> R["조사자<br/>검토, 묶기, 판정"]
    R --> AI["AI 분석 보고서"]
```

> [!TIP]
> **핵심 결과**
> - 하루 분석 시간 **1,025분 → 93분** (같은 9일, DB 사양 그대로)
> - 패턴 세탁 탐지 **51% → 75%** (모델 교체, 같은 데이터)
> - 은행 경계를 넘는 흐름 포착 **한 은행 67% → 통합 Alert 85%**

<br>

## 2. 하루 분석 순서

```mermaid
flowchart LR
    A[원장 적재] --> B["입력 고정"]
    B --> C[모델 입력 준비]
    C --> D["이진 추론"]
    D --> E[점수 저장]
    E --> F["Alert 구성"]
    F --> G["Alert 유형 판정"]
    G --> H["Alert 공개"]
    style F fill:#2f6bff,color:#fff
```

- **실패하면** 실패한 단계부터 이어서
- **재시도해도** 같은 입력으로 계산
- **공개는** 한 트랜잭션으로

<br>

## 3. 전체 여정

```mermaid
gantt
    title 프로젝트 여정 (2026)
    dateFormat YYYY-MM-DD
    axisFormat %m-%d
    section 1부 시작
    목업, 데이터 함정            :2026-08-12, 2026-08-31
    원장 수집, 첫 전체 왕복       :2026-09-01, 2026-10-08
    section 2부 알고리즘
    Alert 생성기 재설계          :2026-10-09, 2026-10-23
    생성기 평가와 근본 고찰       :2026-10-25, 2026-11-06
    유형 분류, 모델 교체          :2026-10-17, 2026-12-04
    section 3부 처리 시간
    입력 장부, 구조 정리         :2026-10-14, 2026-10-20
    바뀐 거래만 보내기            :2026-10-20, 2026-11-01
    누적 처리시간 최적화          :2026-11-15, 2026-11-19
    데이터 전체로 키우기          :2026-11-25, 2026-11-27
    section 4부 화면 기준
    서빙 층 재구성              :2026-11-21, 2026-11-24
    사용성 검수, 조회 시간        :2026-11-27, 2026-12-04
    section 5부 마무리
    운영 배포                  :2026-11-29, 2026-12-06
    시연 준비, 목표 검증          :2026-12-04, 2026-12-07
    최종 발표 (팀장 발표)         :milestone, 2026-12-12, 0d
```

<br>

## 4. 목표를 검증한 지표

> [!IMPORTANT]
> **질문**: 여러 은행을 한곳에서 보면, 경계를 넘는 세탁 흐름을 잡을 수 있는가?

같은 세탁 패턴을 **두 시야**로 비교했습니다.

| 시야 | 담은 몫 |
|---|---:|
| 한 은행이 볼 수 있는 최대 | 67.04% |
| **통합 Alert 하나** | **84.52%** |

- 이득이 큰 유형: **RANDOM +55.5%p**, **CYCLE +45.0%p** (여러 은행을 도는 흐름)
- 조건: dev 전체 데이터, 패턴 302개, 판정 거래 기준

[자세히 →](docs/story/05_wrapup.md)

<br>

## 5. 문제 해결 기록

사건마다 **문제 → 원인 → 해결 → 결과** 순서입니다.<br>
<sub>회색 글씨(배제)는 검토했지만 고르지 않은 선택지입니다.</sub>

### 1부. 시작
![1부](docs/cards/part1.png)
<sub>자세히: [1부 문서](docs/story/01_start.md)</sub>

### 2부. 핵심 알고리즘 다시 짓기
![2부](docs/cards/part2.png)
<sub>자세히: [2부 문서](docs/story/02_algorithm.md)</sub>

### 3부. 쌓일수록 느려지는 문제
![3부](docs/cards/part3.png)
<sub>자세히: [3부 문서](docs/story/03_throughput.md)</sub>

### 4부. 쓰는 사람 기준으로
![4부](docs/cards/part4.png)
<sub>자세히: [4부 문서](docs/story/04_serving.md)</sub>

### 5부. 마무리
![5부](docs/cards/part5.png)
<sub>자세히: [5부 문서](docs/story/05_wrapup.md)</sub>

<br>

**부록**
- 📏 [어떻게 검증했나](docs/story/appendix_a_verification.md)
- 🤝 [AI 코딩 도구와 일한 방식](docs/story/appendix_b_ai_collab.md)
- 📝 [문서화와 팀 소통](docs/story/appendix_c_docs.md)

<br>

## 6. 화면

<sub>운영 사이트 실제 화면. 화면 설계와 UI는 팀원, API와 데이터는 제 담당입니다.</sub>

| 화면 | 설명 |
|---|---|
| ![전체 대시보드](docs/screens/01_admin_dashboard.png) | **전체 대시보드**<br>미처리 Alert, 우선 처리 큐, 종합 위험지수 |
| ![개인 대시보드](docs/screens/02_staff_dashboard.png) | **개인 대시보드**<br>내 업무와 처리 흐름 |
| ![Alert 목록](docs/screens/07_alert_board.png) | **Alert 목록**<br>처리 전, 중, 완료 |
| ![Alert 개요](docs/screens/08_alert_overview.png) | **Alert 개요**<br>AI 요약, 모델 점수, 룰 적중 |
| ![Alert 그래프](docs/screens/09_alert_graph_gather_scatter.png) | **자금 흐름 그래프**<br>가로 홉, 세로 시간 순서 |
| ![관련 Alert](docs/screens/10_alert_related.png) | **연관 Alert 후보**<br>계좌를 공유하는 Alert |
| ![Episode 개요](docs/screens/12_episode_overview.png) | **Episode**<br>Alert 2건을 묶음 |
| ![Episode 그래프](docs/screens/13_episode_graph.png) | **Episode 그래프**<br>공유 계좌 표시 |
| ![판정](docs/screens/14_episode_judgment.png) | **판정**<br>정상 또는 의심 |
| ![AI 보고서](docs/screens/16_ai_report.png) | **AI 분석 보고서**<br>문장마다 근거 번호 |
| ![거래 탐색](docs/screens/06_ledger.png) | **거래 탐색**<br>소유주, 계좌, 거래 |
| ![룰엔진](docs/screens/03_rules.png) | **룰엔진**<br>(팀원 담당) |

<br>

## 7. 코드 지도

```
backend/
├── api-server/
│   ├── src/        Spring API 서버, 초기 스키마
│   ├── worker/     Python 분석 워커 (단계 순서대로)
│   └── demo/       시연 조작 도구
└── inference-server/   추론 서버의 서빙 부분
```

| 경로 | 하는 일 | 사건 |
|---|---|---|
| `api/ingest/` | 업로드, 원장 적재 | 3, 19 |
| `api/analysis/` | 일별 분석 작업 제어 | 14 |
| `api/analysis/freeze/` | **분석 입력 고정** | 13, 18 |
| `api/review/` | 조사 API (board, Alert, Episode) | 20, 21 |
| `api/dashboard/` | 집계와 조회 분리 | 4-2 |
| `api/ai/` | 사실 목록, AI 요약과 보고서 | 24 |
| `worker/alerts/` | **Alert 생성기** | 5 ~ 9 |
| `worker/alert_types/` | Alert 유형 판정 | 10 |
| `worker/models/` | 모델 폴더와 등록표 | 11 |
| `worker/features/` | 모델 입력 재료 | 15, 18 |
| `worker/inference/` | 추론 요청, 재개 | 14-1 |
| `inference-server/inference_worker/` | 원장 사본, 요청 관리 | 14-1, 15 |

<sub>`api/` = `api-server/src/main/java/com/moneylaundry/api/`, `worker/` = `api-server/worker/`</sub>

> [!WARNING]
> **이 저장소만으로는 실행되지 않습니다.**<br>
> 설정 파일과 팀원 코드(모델, 룰엔진, 화면, 인프라)를 뺐습니다.

<details>
<summary><b>제거된 설계, 팀원 줄이 섞인 파일</b></summary>

- **제거된 설계**: 은행별 보고 매칭과 거래 통합 단계는 사건 19에서 원장 직접 적재로 바꾸며 지웠습니다.
- **팀원 줄이 일부 섞인 파일**
  - 룰 엔진 담당 팀원: `LedgerQueryService.java`, `CaseSummary.java`, `alert_pipeline.py`, `LedgerFilterTests`, `API.md` 룰 절
  - 인프라 담당 팀원: `PythonAnalysisExecutor.java`, `model_publication.py`의 인증서 검증 몇 줄
- 키, 주소, 데이터 파일은 넣지 않았고, 시연용 값은 자리표시로 바꿨습니다.

</details>

<br>

## 8. 아키텍처

```mermaid
flowchart LR
    user[조사자] --> front["프론트 EC2<br/>Nginx + 화면"]
    front -->|/api/ 만| api["백엔드 EC2<br/>Spring + Python 워커"]
    api --> rds[(RDS PostgreSQL)]
    api --> s3[(S3)]
    api -->|요청, 상태, 취소| inf["추론 서버<br/>네이버 클라우드 GPU"]
    inf -->|서명 URL| s3
    api -->|요약, 보고서| claude[Claude API]
```

- 외부에 열린 것은 **프론트 EC2뿐**
- 추론 서버는 **DB에 접속하지 않음** (S3 서명 URL로만)
- 비밀 값은 저장소 밖, 배포 시점에 읽음
- 인프라 구성과 CI/CD는 **인프라 담당 팀원**

<details>
<summary><b>API 구분</b></summary>

| 구분 | 경로 |
|---|---|
| 원장 수집 | `/api/v1/ledger-uploads` |
| 분석 작업 | `/api/v1/batch-jobs/...` |
| 조사 | `/api/v1/review/...`, `/api/v1/alerts` |
| 대시보드 | `/api/v1/dashboard/...` |
| AI | `/api/v1/ai-summary/...`, `/api/v1/ai-reports/...` |
| 룰엔진 (팀원) | `/api/v1/rules`, `/api/v1/rule-backtests` |
| 시연 제어 | `/api/v1/demo/...` |
| 추론 서버 | `/api/v1/inference-requests/{id}/rounds/{n}` |

</details>

<details>
<summary><b>기술</b></summary>

| 영역 | 기술 |
|---|---|
| API 서버 | Java 21, Spring Boot 4, Spring Security, Flyway |
| 워커, 추론 서버 | Python 3.13, psycopg, pyarrow, httpx, boto3 |
| AI | Anthropic Claude API (Java SDK) |
| DB | PostgreSQL 17 |
| 테스트 | JUnit, Testcontainers, unittest |
| 인프라 | AWS EC2, RDS, S3, ECR, Parameter Store, Nginx, Docker Compose, GitHub Actions |
| 프론트 (팀원) | React, TypeScript, Vite |

</details>

<br>

## 9. 내 역할

| 영역 | 한 일 |
|---|---|
| **API 서버** | 원장 수집, 분석 작업 제어, 조사와 대시보드 API, DB 스키마 |
| **Python 워커** | 모델 입력, 추론 요청, 점수 저장, **Alert 구성**, 유형 판정 |
| **추론 서버** | 요청 관리, 취소, 원장 사본 |
| **모델 연결** | 모델 팀 모델을 계약에 맞춰 연결하고 교체 |
| **AI 기능** | 종합 위험지수, 요약, 분석 보고서 |
| **성능, 검증** | 처리 시간 개선, 반복 통합 검증, 사용성 검수 |

<sub>팀원 담당: 모델 설계와 학습, 룰엔진, 화면 설계와 UI, 인프라와 CI/CD</sub>
