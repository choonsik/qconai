# Beyond Prompting: Context Engineering for Production-Grade AI — 요약

**컨퍼런스**: QCon AI Boston 2026  
**발표자**: Ricardo Pereira, Developer Experience, Redis (브라질 출신 소프트웨어 엔지니어)  
**발표일**: 2026년 6월

---

## 핵심 메시지

> "컨텍스트 엔지니어링은 프롬프트를 잘 쓰는 것이 아니다. 인간다운 경험을 제공하기 위해 의도적으로 설계하는 아키텍처다."

Redis의 오픈소스 프로젝트 **Agent Memory Server(AMS)** 를 실제 Alexa 스킬("My Jarvis")에 적용하면서 경험한 **컨텍스트 엔지니어링 문제들과 해결 패턴**, 그리고 의외로 중요한 **비용 문제**를 실전 사례 중심으로 공유한다.

---

## 1. 배경: "My Jarvis" — Alexa + LLM + Redis AMS

### 시스템 구조

```
[Alexa 디바이스]  (8초 타임아웃 제약)
      ↓
[AWS Lambda] — Alexa Skills SDK
      ↓
[LangChain4J (Java)] — LLM 오케스트레이션
      ↓
[OpenAI GPT] — 질문 응답
      ↓
[Redis Agent Memory Server] — 단기/장기 메모리 저장
```

- **목적**: Redis AMS 오픈소스를 실제 인간 인터랙션으로 스트레스 테스트
- **이름 출처**: Marvel 유니버스의 AI 캐릭터 "Jarvis" (Iron Man)
- **핵심 제약**: Alexa 8초 응답 타임아웃

---

## 2. 첫 번째 발견: 모델 업그레이드는 답이 아니다

### 초기에 경험한 5가지 컨텍스트 문제

| 문제 | 설명 |
|------|------|
| **Context Poisoning** | 엉뚱한 답 — 맥락에 맞지 않는 정보 오염 |
| **Context Distraction** | 너무 많은 정보로 정작 중요한 답 못 찾음 |
| **Context Confusion** | 관련 없는 데이터가 섞여 혼란 |
| **Context Rot** | 시간이 지나며 컨텍스트 정보가 낡아짐 |
| **Context Clash** | 상충하는 정보 공존 → 버전/타이밍 혼선 |

### 흔한 실수: 모델 교체로 해결하려 함

```
문제 발생 → GPT 3.5 → GPT 5.4 업그레이드 (비용↑)
→ 결과: 아무것도 달라지지 않음
```

> "모델 업그레이드는 내 문제를 해결하지 못했다. 내가 필요한 건 **컨텍스트 엔지니어링**이었다."

---

## 3. Chapter 1 — 문제별 해결 패턴

### 문제 1: LLM은 시간 개념이 없다

```
사용자: "다음 주 수요일 약속 알려줘"
LLM:   ???  (지금이 언제인지 모름)
```

**해결**: **날짜/시간 도구 (Tool)** 제공
```java
// LangChain4J — 에이전트에 Tool 등록
.tools(new DateTimeTool())
// LLM이 날짜 컨텍스트를 도구로 획득
```

---

### 문제 2: LLM은 상태가 없다 (Stateless)

```
사용자: "내 이름은 Ricardo야"
에이전트: "알겠어요"
(5분 후)
사용자: "내 이름 기억해?"
에이전트: "모르는데요?"
```

**해결 1: 세션 메모리 (Short-Term Memory)**

```
Redis AMS → Session Memory (TTL 5분, vector store 기반)
LangChain4J → ChatMemoryStore 인터페이스 구현
→ 마지막 10개 메시지 버퍼
```

**문제**: 기본 LangChain4J 구현이 도구 양방향 호출 시 무한 루프 발생 → 8초 타임아웃 초과

**해결 2: 커스텀 Working Memory (pass-through)**
- 마지막 10개 메시지 버퍼 직접 구현
- 무한 루프 해결 + 세션 간 대화 유지

**해결 3: 장기 메모리 (Long-Term Memory)**

```
Context Retriever (추상 구현)
→ Redis AMS vector search (HNSW 인덱스)
→ Top-K 결과 → 과거 기억 회수
```

---

### 문제 3: 멀티 테넌시 — 가족 구성원 분리

```
Ricardo가 질문 → 아내의 기억으로 답변 (위험!)
```

**해결: Vector Search + Post-Filtering**

```
vector search → Top-K 결과 →
  메타데이터 post-filter (tenant_id, owner) →
  해당 사용자 기억만 반환
```

- Alexa 음성/프로필 인식 → 사용자 ID 추출
- Top-K 적정값 탐색 (5, 10, 15 중 캘리브레이션)

---

### 문제 4: 지식 베이스와 개인 기억 구분

**유스케이스**: "차고 문 비밀번호가 뭐야?"

```
두 종류의 Long-Term Memory:
1. 개인 메모리 (user-specific) — 개인 경험/일정/선호
2. Knowledge Base — 집 관련 문서 (PDF), 기기 매뉴얼
```

**해결: Query Router (LLM as Router)**

```
사용자 질문
    ↓
[LLM Router] — 질문 성격 판단
    ↓                ↓
[개인 메모리      [Knowledge Base
 Retriever]       Retriever]
```

> "LLM을 답변 생성 외에 라우팅 결정에도 사용한다 — 인라인 LLM 호출."

---

### 문제 5: 대명사 해석 (Query Compression)

```
사용자: "지난주에 John Doe 만났어"
사용자: "그가 어디 사는지 알아?" (← '그' = John Doe)
에이전트: "누구 말씀이신가요?"
```

**해결: Query Transformer (Compression)**

```
LangChain4J → CompressingQueryTransformer
→ LLM이 대화 컨텍스트 기반으로 대명사 치환
→ "그가" → "John Doe가"로 자동 변환
```

---

### 문제 6: 벡터 검색의 과잉 결과 (Vector Search 부정확성)

```
질문: "내가 좋아하는 색이 뭐야?"
벡터 검색 결과: [좋아하는 색 = 검정] + [좋아하는 언어 = Java]
에이전트 답변: "검정을 좋아하고 Java 코딩도 좋아하시죠"
```

**해결 1: Few-Shot Design**

```
시스템 프롬프트에 예시 17개 포함:
Q: "어떤 프로그래밍 언어 써요?"
Context: [favorite_color=black, birthday=Oct5, enjoys=Java]
→ LLM이 "Java" 선택 방법 학습
```

**해결 2: Re-Ranking (핵심 기법)**

```
벡터 검색 Top-K 결과
    ↓
[Content Aggregator + Cohere Re-Ranking API]
    ↓
최소 점수 80% 필터링 (캘리브레이션 필요)
    ↓
관련성 높은 결과만 LLM에 전달
```

**실제 파이프라인 구성:**

```
[Context Injector (Few-Shot)]
      ↓
[Query Transformer (Compression)]
      ↓
[Query Router (개인기억 / KB 분기)]
      ↓
[Content Aggregator (Re-Ranking)]
      ↓
[LLM 최종 답변 생성]
```

---

## 4. Chapter 2 — 비용 문제 (가장 중요한 경고)

### 초기 비용 분석 (가족 3명, 사용자당 하루 10회 질문)

| 항목 | 비용 |
|------|------|
| OpenAI LLM | $4.20/일 (flat) |
| Cohere Re-Ranking | < $1/일 |

→ 작은 숫자처럼 보이나 **스케일 시 지수적 증가**

### 문제 원인: Forever-Growing Context

```
"무한 성장 컨텍스트" 구현:
매 질문 → LLM 응답 + 도구 호출 결과 → JSON에 영구 추가
→ 토큰 수 지수적 증가
→ 비용 비선형 폭증
```

### 해결 1: Token Window Chat Memory (임시 해결)

```java
TokenWindowChatMemory(
    maxTokens = 4096,  // 모델 최대 토큰
    tokenEstimator = new OpenAiTokenEstimator()
)
// 오래된 메시지를 토큰 기준으로 trim
```

**문제**: 오래됐지만 중요한 메시지도 임의 삭제

### 해결 2: Summarization (최종 해결)

```
컨텍스트 한계 도달 시 LLM 호출:
  "이 대화에서 사실/선호/중요 발언만 추출해서 요약해줘"
→ 압축된 요약으로 교체
→ 토큰 유지, 중요 정보 보존
```

### 해결 3: Semantic Caching (비용 75% 절감)

**동일 의미 = 캐시 히트**

```
"누가 저녁에 오나요?" 
"저녁 손님이 누구예요?" 
→ 벡터 유사도 → 같은 캐시 항목 히트
→ LLM 호출 없음
```

**구현: LangChain SemanticCache (Cache-Aside 패턴)**

```
캐시 조회 (벡터 유사도 검색)
    ↓
히트: 캐시 반환 (LLM 호출 없음)
미스: LLM 호출 → 결과 캐시 저장
```

**주의**: 유사도 임계값 캘리브레이션 필수 (너무 낮으면 false hit)

---

## 5. 컨텍스트 엔지니어링 패턴 전체 목록

| 패턴 | 해결한 문제 | 도구/기법 |
|------|------------|----------|
| **시간 도구 (Tool)** | LLM 시간 개념 없음 | LangChain4J Tool |
| **세션 메모리** | LLM 무상태 | Redis AMS + TTL |
| **장기 메모리 (LTM)** | 세션 만료 후 기억 없음 | Vector Search (HNSW) |
| **Post-Filtering** | 멀티 테넌시 혼선 | 메타데이터 필터 (tenant_id) |
| **Query Router** | 기억 vs 지식베이스 분기 | LLM as Router |
| **Query Compression** | 대명사/참조 해석 | CompressingQueryTransformer |
| **Few-Shot Design** | 벡터 검색 과잉 결과 | 시스템 프롬프트 예시 17개 |
| **Re-Ranking** | 결과 우선순위 없음 | Cohere API + Content Aggregator |
| **Token Window Memory** | 토큰 비용 폭증 | TokenWindowChatMemory |
| **Summarization** | 임의 메시지 삭제 | LLM 요약 호출 |
| **Semantic Caching** | 중복 LLM 호출 비용 | LangChain SemanticCache (75% 절감) |

---

## 6. 중요 교훈 및 주의사항

| 교훈 | 내용 |
|------|------|
| **모델 업그레이드 ≠ 해결** | 컨텍스트 문제는 더 큰 모델로 해결 안 됨 |
| **모든 것이 의도적이어야 함** | "Deliberately Intentional" — 반응형 패치 말고 선제적 설계 |
| **LLM은 여러 용도로 사용** | 답변 생성 외에도 라우팅, 요약, 압축에 사용 → 비용 증가 |
| **모델 변경 = 캘리브레이션 재작업** | Re-ranking 임계값, 캐시 유사도 임계값 모두 재조정 필요 |
| **비용은 비선형 증가** | 컨텍스트가 커질수록 LLM 비용은 지수적 증가 |
| **컨텍스트 엔지니어링은 아키텍처다** | 나중에 추가하는 기능이 아니라 처음부터 설계에 포함 |

---

## 7. 핵심 시사점 요약

| 원칙 | 내용 |
|------|------|
| **프롬프트 너머** | 시스템 프롬프트 개선으로는 인간다운 경험 불가능 |
| **파이프라인 = 아키텍처** | 컨텍스트 주입 → 변환 → 라우팅 → 재순위화 → 응답 |
| **비용은 설계 제약** | Semantic Caching + Token Window + Summarization으로 flat cost 달성 |
| **캘리브레이션은 지속 작업** | 모델/요구사항 변경마다 임계값 재조정 필수 |
| **메모리는 계층 구조** | 세션 메모리 → 장기 메모리 → 지식 베이스 (목적별 분리) |

---

## 참고

- **오픈소스**: Redis Agent Memory Server (AMS) — GitHub 공개
- **프레임워크**: LangChain4J (Java), LangChain (Python) — 동일 패턴 적용 가능
- **데모**: Alexa Skills + AWS Lambda + OpenAI + Redis
- **Re-Ranking**: Cohere API (경량, 저비용)
- **발표자 GitHub**: 전체 구현 코드 공개 (Alexa 스킬 + 컨텍스트 엔지니어링 패턴)
- **실제 사용 사례 확장**: 혈압 기록 도구 — 매일 측정값 저장, 의사 방문 시 평균 보고
