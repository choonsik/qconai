# Beyond the Prototype: Scaling Framework Agnostic AI Agent Infrastructure with Ray — 요약

**컨퍼런스**: QCon AI Boston 2026  
**발표자**: Deepak & Bhumik, Engineers at Apple (분산 시스템 전문)  
**발표일**: 2026년 6월

---

## 핵심 메시지

> "에이전트를 프로토타입에서 글로벌 프로덕션까지 끌어올리는 것은 AI 문제가 아니다 — 인프라 문제다."

**Ray Serve**를 활용하여 AI 에이전트를 로컬 FastAPI 앱에서 글로벌 멀티 리전 프로덕션 시스템으로 확장하는 전 과정을 트립 플래너(Trip Planner) 예제로 단계별 시연한다.

---

## 1. 에이전트 빌딩 블록 복습

에이전틱 런타임의 4가지 핵심 구성요소:

| 구성요소 | 역할 |
|---------|------|
| **LLM** | 요청 실행 라이프사이클 주도 — 계획, 툴 호출, 요약, 오케스트레이션 |
| **Tools** | 에이전트의 능력 부여 — 리소스 접근, 액션 수행 |
| **Memory** | 사용자 경험 개인화, 지식 저장 |
| **Prompt** | 페르소나 부여 + 사용자 의도 전달 + 오케스트레이션 지시문(rules/guidelines) |

**추가로 필요한 두 가지:**
- **Observability**: 추론 루프 트레이싱, 에이전트 행동 검증
- **Safety**: 요청 수신 → 계획 → 응답 전 단계 가드레일

---

## 2. 트립 플래너 에이전트 예제

### 구성

```
LLM (기반 모델)
  ├── Tool: Destination Search (계절 파라미터 기반 여행지 검색)
  ├── Tool: Weather Lookup (도시별 날씨 조회)
  └── Tool: Synthesizer (일자별 일정 종합 작성)
```

### 에이전트 실행 흐름

```
사용자: "3일짜리 겨울 여행 계획해줘"
    ↓
LLM이 툴 목록 확인 → Destination Search 호출
    ↓
결과 수신 → Weather Lookup 호출
    ↓
결과 수신 → Synthesizer로 일정 종합
    ↓
사용자에게 응답 반환
```

### 오케스트레이션 방식

| 방식 | 특징 | 장단점 |
|------|------|--------|
| **Static Graph** | 미리 정의된 실행 경로 | 결정론적, 예측 가능 |
| **LLM-driven** | LLM이 스스로 계획 | 유연하지만 비결정론적 |

---

## 3. 개발자 여정: Local → Kubernetes → Ray

### 1단계: 표준 Python + FastAPI

```python
# 1. 툴 구현
# 2. 그래프 구성 (LLM + Tools + Checkpointer)
# 3. FastAPI 앱으로 래핑
# 4. uvicorn으로 로컬 실행 → REST 쿼리 → 트레이스 검증
```

**한계**: 표준 Kubernetes 배포로 전환 시 멀티턴 스테이트풀 에이전트에서 확장 한계 봉착

### 2단계: Ray Serve로 전환

**3줄 코드로 FastAPI → Ray Serve 전환:**

```python
# 기존 FastAPI 앱을 Ray Serve 배포로 래핑
deployment = serve.deployment(
    TripPlannerApp,
    autoscaling_config={
        "min_replicas": 1,
        "max_replicas": 10,
        "target_ongoing_requests": 5,  # 이 숫자 초과 시 새 레플리카 추가
    },
    ray_actor_options={"num_cpus": 2, "num_gpus": 0}
)
```

**Ray Serve가 제공하는 것:**

| 기능 | 내용 |
|------|------|
| **오토스케일링** | 진행 중인 요청 수 기준 레플리카 자동 증감 |
| **백프레셔 제어** | 큐잉 또는 429 반환 (max_queued_requests 설정) |
| **FastAPI 네이티브 지원** | 기존 FastAPI 코드 그대로 사용 |
| **gRPC 지원** | gRPC 환경도 out-of-the-box |
| **SSE/스트리밍** | async generator → 점진적 응답 스트리밍 |
| **Ray Actors** | 백그라운드 비동기 작업 (딥 리서치 태스크 등) |
| **내장 대시보드** | 로컬/원격 동일 — CPU/메모리/QPS/지연시간/인플라이트 요청 가시화 |

### 3단계: Kubernetes (Ray Service CRD)

**Ray Service CRD 구조:**

```yaml
# Head Group Spec (클러스터 브레인)
headGroupSpec:
  # Ray 클러스터 상태 유지, 트래픽 관찰, 오토스케일링 결정

# Worker Group Spec (워커호스 — 에이전트 레플리카)
workerGroupSpec:
  minReplicas: 2
  maxReplicas: 20
  # CPU/GPU/메모리 리소스 정의

# Application Config
serveConfig:
  applications:
    - name: trip-planner
      importPath: "trip_planner:deployment"
      # 오토스케일링 knobs 오버레이

# Sidecar / Init Container
# 시크릿 마운트, 로그 수집, 메트릭 수집
```

**요청 흐름:**
```
사용자 요청
    → Kubernetes Ingress
    → Ray HTTP Proxy (레플리카 라우팅)
    → Agent Replica (Worker Pod × N)
    ↕ Heartbeat
    → Ray Head Pod (오토스케일링 결정)
```

---

## 4. 에이전트 컨트롤 플레인 + 데이터 플레인

에이전트가 수백~수천 개로 늘어날 때 개별 CRD 관리는 불가능 → **중앙화된 제어 레이어 필요**

### 컨트롤 플레인 (에이전트 생명주기 관리)

| 기능 | 내용 |
|------|------|
| **라이프사이클 API** | Create / Deploy / Delete / Get agent |
| **권한 관리** | Admin (변경 가능) vs User (쿼리만 가능) |
| **메타데이터 관리** | 버전, 배포 이력, 비즈니스 태그 |
| **리소스 할당** | Ray 클러스터, 큐, 리전 배포 관리 |

### 데이터 플레인 (각 요청에 공통 처리)

```
사용자 요청
    → Gateway Service
        1. Authentication (신원 확인)
        2. Authorization (이 에이전트 접근 권한 확인)
        3. Rate Limiting (요청 빈도 제한 적용)
        4. Trace ID Stitching (업스트림 트레이스 ID 연결)
        5. Route Discovery (올바른 Ray 클러스터 찾기)
    → 해당 Ray Cluster (에이전트 실행)
```

### 컨트롤 플레인 요청 흐름 (예: 레플리카 수 변경)

```
관리자 → Gateway → 인증/인가 → 컨트롤 플레인
    → History Service (변경 이력 기록)
    → Ray Service CRD 업데이트
    → Kuberay Operator 재조정
```

---

## 5. 멀티 리전 아키텍처

단일 리전 → 글로벌 확장 시 추가 컴포넌트:

```
[GSLB — Global Server Load Balancer]
        ↓ 지리적 위치 + 리전 헬스 기반 라우팅
[Region A: Control Plane + Data Plane + Ray Clusters]
[Region B: Control Plane + Data Plane + Ray Clusters]
[Region C: Control Plane + Data Plane + Ray Clusters]
```

**GSLB 역할:**
- 모든 데이터 플레인 요청의 진입점
- 지오로케이션 + 리전 헬스 기반 라우팅 결정

**리전별 컨트롤 플레인:**
- 리전마다 다른 프롬프트, 다른 설정 가능
- 관리자가 리전별 독립적으로 구성

---

## 6. 프로덕션 필수 체크리스트

### (1) Safety — 에이전트 SQL Injection 방어

| 위협 | 대응 |
|------|------|
| 악의적 사용자 쿼리 | 입력 검증 가드레일 |
| 무한 루프 (예: 365일 일정 요청) | 오케스트레이션 바운드 가드레일 — DDoS 방어와 유사 |
| 지시 불이행 응답 | 출력 검증 가드레일 |

> "365일 일정을 요청하면 무한 루프에 빠져 토큰을 태우고 다른 사용자를 굶긴다"

### (2) 프롬프트 버전 관리

```
초기 프롬프트: "툴을 사용해 여행 계획을 작성하라"
    ↓ 반복 개선
개선 프롬프트: "선택한 위치에 대한 이유를 설명하고 작성하라"
    ↓
프롬프트 v1.0 → v1.1 → v1.2 (버전 태그 + 롤백/롤포워드 지원)
```

**핵심**: 프롬프트 변경 = 에이전트 행동 변경 → 반드시 버전 관리

### (3) Evals — 에이전트 CI/CD의 새로운 게이트

> "단위 테스트가 통과해도 에이전트 행동은 달라질 수 있다."

**골든 데이터셋 구성:**
- **긍정 케이스**: "3일 겨울 여행 계획", "5일 보스턴 여름 여행"
- **부정 케이스**: 비관련 요청 → "여행 계획만 처리합니다" 응답 검증

**평가 지표:**
- Safety 점수
- Instruction Adherence (지시 준수율)
- LLM-as-a-Judge 기법 활용

**Eval 트리거 조건:**
- 프롬프트 변경 시
- LLM 모델 변경 시
- 주요 로직 변경 시

### (4) 에이전트 CI/CD 파이프라인

```
코드 변경
    → Unit Test + Functional Test + Integration Test
    → Eval (골든 데이터셋 실행 → 점수 게이트)
    → Smoke Test
    → 첫 번째 리전 배포 (몇 시간~며칠 관찰)
    → 전체 프로덕션 롤아웃
```

---

## 7. Ray 선택 이유 (Q&A)

| 이유 | 내용 |
|------|------|
| **ML 생태계 통합** | 학습/파인튜닝/추론이 이미 Ray 위에서 실행 — 에이전트도 같은 스택 |
| **Kubernetes 한계 극복** | 스테이트풀 멀티턴 에이전트에서 표준 K8s 배포 한계 |
| **MCP 서버 호환** | MCP 서버도 FastAPI → Ray Serve로 호스팅 가능 (공식 문서 확인) |
| **내장 관측성** | 별도 설정 없이 대시보드 + 메트릭 + 로그 제공 |

---

## 8. 핵심 시사점 요약

| 원칙 | 내용 |
|------|------|
| **에이전트 확장 = 인프라 문제** | FastAPI→K8s는 한계 명확 — Ray Serve가 에이전트 특화 확장 제공 |
| **Ray Serve 3줄 전환** | 기존 FastAPI 앱을 거의 수정 없이 Ray Serve로 이관 가능 |
| **컨트롤 플레인 필수** | 에이전트 수십 개 넘어가면 개별 CRD 관리 불가 — 중앙 제어 레이어 필요 |
| **데이터 플레인 공통 처리** | 인증/인가/레이트리밋/트레이싱을 모든 에이전트 앞단에서 일관 처리 |
| **GSLB + 멀티 리전** | 글로벌 사용자 = 지오 기반 라우팅 + 리전별 독립 설정 |
| **Eval = 에이전트 배포 게이트** | 프롬프트/모델 변경마다 골든 데이터셋 평가 필수 |
| **MCP 서버도 Ray Serve로** | MCP 서버 = FastAPI → Ray Serve에서 함께 호스팅 가능 |

---

## 참고

- **발표자**: Deepak (분산 시스템), Bhumik (에이전트 인프라), Apple Engineers
- **핵심 기술**: Ray Serve, Kuberay Operator, Ray Service CRD, GSLB
- **예제**: Trip Planner Agent (Destination Search + Weather Lookup + Synthesizer 3개 툴)
- **Ray 공식 문서**: MCP 서버를 Ray Serve로 배포하는 가이드 있음
- **Eval 도구**: LLM-as-a-Judge, Weights & Biases (언급), 자체 구축 가능
