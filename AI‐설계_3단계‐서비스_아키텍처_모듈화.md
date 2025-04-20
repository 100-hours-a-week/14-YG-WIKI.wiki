```mermaid
flowchart LR

A1["클라이언트 (웹/모바일)"]
B1["FastAPI API 서버 (/generation/*)"]

C1["닉네임 생성 모델 (/nickname)"]
C2["상품 요약 모델 (/description)"]
C3["매력도 평가 모델 (/adorable)"]
C4["채팅 모더레이션 모델 (/moderation)"]
C5["자연어 쿼리 라우터 (/query)"]

D1["크롤러 (Playwright/Selenium)"]
D2["FAISS 벡터 DB"]
D3["LangGraph Agent"]

A1 --> B1

B1 --> C1
B1 --> C2
B1 --> C3
B1 --> C4
B1 --> C5

C2 --> D1
C2 --> D3
D3 --> D2
```
