## 1. 모듈화 적용 후 서비스 아키텍처 다이어그램

## v2~3

<img width="787" alt="image" src="https://github.com/user-attachments/assets/218d594e-c7b8-46d7-91ea-7e3034a0e69f" />

## v4

<img width="991" alt="image" src="https://github.com/user-attachments/assets/8df27f95-4f74-481f-a376-f647abf1d9af" />

---

## 2. 각 모듈의 책임 및 분리 이유

| 구분 | 모듈명 | 주요 API | 주요 기능 | 분리 이유 |
|------|--------|----------|-----------|-----------|
| 📦 A | **상품 요약 / 매력도 평가 서버** | `/generation/description`, `/generation/adorable` | 상품 정보 요약, 공구 매력도 평가 | - HTML 크롤링, 텍스트 정제, 임베딩 등 연산 집약적 작업을 분리해 성능 최적화 <br> - 유사한 도메인(공동구매 글 작성)이라고 판단하여 한 모듈이 두 책임을 가지게 함 |
| 📦 B | **채팅 모더레이션 서버** | `/generation/moderation` | 사용자 메시지에 대한 부적절 표현 감지 | - 민감한 내용 필터링 처리로 실시간 반응 필요 및 타 모듈과 분리 |
| 📦 C | **챗봇 서버** | `/generation/query` | 자연어 쿼리 파싱 및 내부 API 호출, 화면 전환 수행 | - 다양한 기능(검색, 참여, 작성) 라우팅을 독립적으로 운영 가능 |
| 🧠 내부 모듈 | **LLM / Vision 모델 등** | `/llm/call`, `/llm/chat` | 각 모델별 추론 처리 (예: 자연어 요약, 데이터 분류 등) | - 고성능 처리를 위한 별도 인프라 및 배포 필요 |
---

## 3. 모듈 간 인터페이스 설계

### 3.0. 서버 간 통신 방식

| 출발지         | 대상지            | 통신 방식         |
| -------------- | ----------------- | ----------------- |
| 웹 서버  | FastAPI 서버  | HTTP REST         |
| 웹 백엔드 서버 | FastAPI 서버 | HTTP REST |
| FastAPI 서버       | 모델 서빙 모듈    | 내부 함수 호출, gRPC, 혹은 HTTP REST |
| 챗봇 서버      | 웹 백엔드 서버   | HTTP REST         |
| 챗봇 서버      | 웹 서버        | 이벤트 전송 (예: WebSocket, push) |

### 3.1. `/generation/description` – 상품 상세 설명 생성

- **소속 모듈:** 상품 요약 서버 (FastAPI A)
- **입력 포맷:**
    ```json
    {
      "url": "https://example.com/product"
    }
    ```
- **출력 예시:**
    ```json
    {
      "message": "상품 상세 설명이 생성되었습니다.",
      "data": {
        "description": "이 상품은 ..."
      }
    }
    ```
- **내부 호출:** LangGraph Agent, FAISS, Playwright/Selenium (내부 함수 호출 또는 RPC)

### 3.2. `/generation/adorable` – 공구 매력도 평가

- **소속 모듈:** 상품 요약 서버 (FastAPI A)
- **입력 포맷:**
    ```json
    {
      "title": "지금 안들어오면 평생 후회하는 공구",
      "name": "펩시제로 라임 355ml 캔",
      "price": 1000,
      "totalAmount": 30,
      "unitAmount": 3,
      "description": "모를수가없죠? 당장 참여하세요",
      "url": "https://..."
    }
    ```
- **출력 예시:**
    ```json
    {
      "message": "공구 매력도 평가가 완료되었습니다.",
      "data": {
        "score": 87,
        "grade": "A",
        "feedback": "상품 설명이 매력적이고 가격도 경쟁력 있어요!"
      }
    }
    ```
- **내부 호출:** sLLM(간단한 텍스트 평가), 룰 기반 점수 계산 로직

### 3.3. `/generation/moderation` – 익명 채팅 감시

- **소속 모듈:** 채팅 모더레이션 서버 (FastAPI B)
- **입력 포맷:**
    ```json
    {
      "message": "ㅋㅋ 바보들 이걸 왜사냐"
    }
    ```
- **출력 예시:**
    ```json
    {
      "message": "메세지가 올바르게 검증되었습니다.",
      "data": {
        "flagged": true
      }
    }
    ```
- **내부 호출:** 텍스트 분류 모델 또는 커스텀 LLM

### 3.4. `/generation/query` – 챗봇 서비스

- **소속 모듈:** 챗봇 서버 (FastAPI C)
- **입력 포맷:**
    ```json
    {
      "query": "마이프로틴 공구 검색해줘"
    }
    ```
- **출력 예시:**
    ```json
    {
      "message": "요청하신 자연어 쿼리를 성공적으로 처리했습니다.",
      "data": {
        "llm": "'마이프로틴 공구' 로 검색한 공구 리스트를 출력중입니다!",
        "action": {
          "type": "navigate",
          "target": "/productList?search=마이프로틴"
        }
      }
    }
    ```
- **내부 호출:** 백엔드 API 호출, 프론트엔드 이벤트 전송 (REST API, WebSocket 등)

### 3.5. `/llm/call` – 일반 목적 LLM 호출

- **소속 모듈:** 내부 LLM 모델 서빙 모듈 (🧠)
- **역할:** 외부 FastAPI 모듈(A/B/C)에서 요청 시 사용되는 범용 LLM 추론 API
- **입력 포맷:**
    ```json
    {
      "prompt": "이 상품의 주요 특징을 세 줄로 요약해줘",
      "temperature": 0.7,
      "max_tokens": 256
    }
    ```
- **출력 예시:**
    ```json
    {
      "message": "LLM 응답이 생성되었습니다.",
      "data": {
        "output": "이 제품은 맛이 좋고, 가격이 저렴하며, 배송이 빠릅니다."
      }
    }
    ```
- **내부 처리:** KV 캐싱, LangChain/LangGraph 추론 라우팅, 모델별 분기 처리
- **주요 특징:** 다양한 태스크에 범용적으로 사용됨 (요약, 평가, 필터링 등)

---

### 3.6. `/llm/chat` – 대화 특화 LLM 응답

- **소속 모듈:** 내부 LLM 모델 서빙 모듈 (🧠)
- **역할:** 챗봇 쿼리, 고객 응대, 자연어 라우팅 등 **대화형 시나리오**에 최적화된 경량 대화용 모델 API
- **입력 포맷:**
    ```json
    {
      "messages": [
        {"role": "user", "content": "펩시 공구 몇 개 샀어?"},
        {"role": "assistant", "content": "3개 참여하셨습니다."},
        {"role": "user", "content": "그거 참여 취소해줘"}
      ]
    }
    ```
- **출력 예시:**
    ```json
    {
      "message": "LLM 응답이 생성되었습니다.",
      "data": {
        "output": "참여하신 공구 3개를 모두 취소 처리했습니다."
      }
    }
    ```
- **내부 처리:** Role-based prompt 변환 → Chat 모델 호출 (gguf/transformers 기반)
- **적용 대상:** 주로 `C_chatbot_server`에서 호출

---

## 🔁 기타 참고

- 내부 모듈은 보통 `gRPC` 또는 `Local function call`로 호출되며, 외부 HTTP API처럼 사용할 수도 있음
- `/llm/call`과 `/llm/chat`은 모두 **멀티 모델, 멀티 목적** 대응을 염두에 둔 API 설계이며,
  추후에 `model="gemma"` 또는 `mode="summary/chat/moderation"` 같은 필드로 라우팅 세분화 가능

---

## 4. 모듈화로 기대되는 효과 및 장점

- **개발 생산성 향상:** 각 모듈이 독립적이므로 팀원들이 병렬로 개발할 수 있음  
- **배포 및 운영 효율화:** 모델 업데이트나 교체 시 영향 범위 최소화, 개별 모듈 스케일링 가능  
- **유지보수 용이:** 문제 발생 시 특정 모듈만 집중적으로 수정 가능  
- **성능 최적화:** 고성능 연산(예: LLM, 크롤러 등)은 별도 자원 할당 가능  
- **확장성:** 새로운 기능 추가나 변경 요구사항에 대해 모듈별로 분리하여 대응 가능

---

## 5. 모듈화된 설계가 팀의 서비스 시나리오에 부합하는 이유

| 변화 시나리오                         | 변경 대상 모듈                         | 영향을 받는 범위 |
|--------------------------------------|--------------------------------------|------------------|
| 공구의 익명 채팅 트래픽이 급증       | 채팅 모더레이션 서버       | 해당 서버만 스케일 아웃, 필요한 자원만 증가시킬 수 있음 |
| URL을 사용한 데이터 수집 로직 변경   | 상품 요약 / 매력도 평가 서버         | Playwright/Selenium 로직 수정, 챗봇 서비스나 채팅 모더레이션 기능 영향 없음 |
| 챗봇 LLM 모델 변경                   | 챗봇 서버의 LLM 모듈          | 챗봇 서버 LLM 모듈 교체, 웹 백엔드/웹서버/다른 FastAPI 서버 영향 없음 |
| 웹 백엔드 서버 유지보수                     | 웹 백엔드 서버                           | 백엔드 서버만 일시 중단, FastAPI 서버 영향 없음 |
| 프론트엔드 UI 변경                   | 웹 서버                 | API 인터페이스 유지되므로 FastAPI 서버 및 모델 서빙 모듈 영향 없음 |


## 6. 파일 구조
```plaintext
llm-service-architecture/
├── A_summary_adorable_server/                # 📦 A: 상품 요약 / 매력도 평가 서버
│   ├── app/
│   │   ├── main.py                           # FastAPI 엔트리포인트
│   │   ├── api/
│   │   │   ├── description.py                # /generation/description
│   │   │   └── adorable.py                   # /generation/adorable
│   │   ├── services/
│   │   │   ├── summarizer.py                 # 요약 처리 로직
│   │   │   └── evaluator.py                  # 매력도 평가 로직
│   │   ├── utils/
│   │   │   ├── crawler.py                    # Playwright/Selenium 크롤링
│   │   │   └── text_cleaner.py               # HTML 텍스트 정제
│   │   └── models/
│   │       └── response_schema.py            # 응답 포맷
│   └── tests/
│       ├── test_description.py
│       └── test_adorable.py
│
├── B_moderation_server/                      # 📦 B: 채팅 모더레이션 서버
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   │   └── moderation.py                 # /generation/moderation
│   │   ├── services/
│   │   │   ├── moderation_engine.py          # 필터링/판단 로직
│   │   │   └── rules.py                      # 비속어 룰셋
│   │   └── models/
│   │       └── response_schema.py
│   └── tests/
│       └── test_moderation.py
│
├── C_chatbot_server/                         # 📦 C: 챗봇 서버
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   │   └── query.py                      # /generation/query
│   │   ├── services/
│   │   │   ├── query_router.py               # 자연어 쿼리 → intent 라우팅
│   │   │   └── action_generator.py           # action 객체 생성
│   │   ├── clients/
│   │   │   ├── backend_api.py                # 백엔드 연동
│   │   │   └── frontend_event.py             # 프론트 전송(WebSocket/push)
│   │   └── models/
│   │       └── response_schema.py
│   └── tests/
│       └── test_query.py
│
├── shared/                                   # 🧠 공통 모듈
│   ├── llm/
│   │   ├── llm_client.py                     # 공통 LLM 호출기
│   │   └── kv_cache.py                       # KV 캐싱 유틸
│   ├── config/
│   │   └── settings.py                       # 환경 변수 및 공통 설정
│   └── logging/
│       └── logger.py                         # 공통 로깅
│
└── docker/
    ├── Dockerfile.A
    ├── Dockerfile.B
    ├── Dockerfile.C
    └── docker-compose.yml                   # 개발/로컬 테스트용
```
