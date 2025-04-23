# ✅ LangChain 기반 멀티스텝 AI 구현 검토 보고서

---

## 1. 서비스에 멀티스텝 추론이 필요한가?

### ❓ 판단
우리의 공구 플랫폼에서는 단일 질의응답으로 처리할 수 있는 기능도 있지만, **상품 요약과 매력도 평가 기능은 다음과 같은 멀티 단계를 요구**합니다:

- 외부 웹 페이지(URL)에서 HTML 수집
- 텍스트 정제 및 핵심 정보 추출
- 검색(RAG) 또는 요약 LLM 호출
- 결과 후처리 및 응답 구성

또한 챗봇 기능에서도 다음과 같은 흐름이 필요합니다:

- 자연어 쿼리 파싱
- 의도 분류
- 내부 API 호출
- UI 이벤트 생성

👉 이처럼 단일 모델 호출로는 처리할 수 없는 **단계별 처리 과정**이 존재하므로, LangChain 스타일의 체인 구성이 **서비스와 매우 잘 맞음**.

---

## 2. LangChain 기반 체인 설계 흐름도

### 🔗 체인 구조: 상품 요약 기능

```mermaid
flowchart LR
    classDef default fill:#f2f0ff,color:#000000
    classDef first fill-opacity:0
    classDef last fill:#bfb6fc
    __start__([__start__]):::first
    fetch_url([fetch_url])
    clean_text([clean_text])
    split_text([split_text])
    embed_texts([embed_texts])
    vector_search([vector_search])
    generate_summary([generate_summary])
    __end__([__end__]):::last
    __start__ --> fetch_url
    fetch_url --> clean_text
    clean_text --> split_text
    split_text --> embed_texts
    embed_texts --> vector_search
    vector_search --> generate_summary
    generate_summary -- "regenerate" --> vector_search
    generate_summary -- "end" --> __end__
```

- 체인 유형: Retrieval-Augmented Generation (RAG) Chain

- 도구: Playwright (웹 수집), FAISS (벡터 검색), LangChain LLM

## 3. 사용된 도구 및 외부 리소스

단계 | 도구 | 역할
-- | -- | --
HTML 수집 | playwright | 실제 상품 페이지에서 전체 HTML 크롤링
정제 | BeautifulSoup.get_text() | HTML에서 텍스트 정리 및 노이즈 제거
청크 분할 | langchain.text_splitter | 일정 토큰 수 기준으로 나누기
임베딩 | Upstage-embed, LangChain FAISS | 텍스트를 벡터로 변환 후 저장
검색 | FAISS Retriever | URL에서 추출한 정보 중 유사한 내용 검색
요약 | LLM (gemma 기반) | 관련된 청크를 기반으로 요약 생성

## 4. 코드
``` python
from langchain.chains import RetrievalQA
from langchain.embeddings import HuggingFaceEmbeddings
from langchain.vectorstores import FAISS
from langchain.llms import HuggingFacePipeline
from langchain.document_loaders import WebBaseLoader

# 1. HTML 수집 및 텍스트 정제
loader = WebBaseLoader(["https://myprotein.com/xxx"])
documents = loader.load()

# 2. 임베딩 + FAISS 구축
embedding = HuggingFaceEmbeddings(model_name="jhgan/ko-sbert-nli")
db = FAISS.from_documents(documents, embedding)

# 3. RAG 체인 정의
llm = HuggingFacePipeline.from_model_id(model_id="google/gemma-2b")
qa = RetrievalQA.from_chain_type(llm=llm, retriever=db.as_retriever())

# 4. 호출
response = qa.run("이 상품의 주요 특징 3가지 알려줘")
```

## 5. 멀티스텝 체인을 도입한 이유와 효과
### 장점
- 정보 신뢰도 향상: LLM이 URL에 포함된 실제 텍스트에 기반해 요약 → 헛소리 줄어듦

- 복잡한 흐름 자동화: 수집 → 정제 → 요약 전체가 하나의 체인으로 동작 → 코드 유지보수 편리

- LLM 호출 횟수 최소화: 불필요한 재요약, 무의미한 전체 프롬프트 호출 방지

### 서비스 기능과의 연관성
- 상품 요약 기능: 체인이 없다면 크롤링 + 요약 처리를 모두 수동으로 구성해야 하며, 추후 기능 추가/변경이 어려움

- 챗봇 기능: LangChain Agent를 사용하면, 다양한 명령(intent)에 대해 유연하게 액션을 수행할 수 있음

## 6. 결론
우리 서비스의 상품 요약 및 챗봇 기능은 명확히 멀티스텝 처리 구조를 가지므로, LangChain 기반 체인 구조를 채택하는 것이 기술적으로 유의미하며 유지보수 및 기능 확장성 측면에서 매우 큰 이점을 가짐.