## 서비스에 RAG 파이프라인이 필요한 이유

저희의 공동구매 플랫폼 서비스의 기능 중 **상품 요약 기능의 경우 다음과 같은 과정으로 작동**합니다:

### 🔗 기능 #1 : 상품 요약 기능
> 공구글 작성시 사용자로부터 상품정보가 들어있는 외부 웹 페이지(URL)를 전달 받으면 해당 페이지의 메인 상품정보를 요약해주는 기능
- 사용자가 전달한 url에 해당하는 페이지의 html을 가져와서 정제
- 정제된 데이터에서 필요한 상품정보를 추출한 다음 LLM을 통한 요약 진행

👉 따라서, url마다 달라지는 정보를 얻기 위해 RAG 파이프라인을 통한 외부 데이터 활용이 필요합니다.

---

## LangGraph 기반 설계 흐름도

### 🔗 기능 #1 : 상품 요약 기능 Flowchart(RAG)

```mermaid
flowchart TD
subgraph Config[recursion_limit=15]
    end

subgraph Router_graph["Routing"]
    Start(URL) --> Router[/Router/]
    Router --> fetch_html_tool
    Router --> coopang_html_tool
    Router --> vision_model_parser
end
    coopang_html_tool --> clean_html
    fetch_html_tool --> clean_html
    clean_html --> split_text

subgraph RAG_retrieve["RAG Retrieve"]
direction TB
    split_text([split_text])
    embed_texts([embed_texts])
    vector_search([vector_search])
    split_text --> embed_texts
    embed_texts --> vector_search
end
    vision_model_parser --> split_text

    direction TB
    LLM[LLM : ChatVertexAI or ChatOllama]:::llm
    hallucination_check[hallucination_check: Groundedness Evaluator]
    vector_search --> LLM
    LLM --> hallucination_check
    hallucination_check -->|만족| End(Product Information Summary)
    hallucination_check -->|불만족| rewrite_retrieve_query
    rewrite_retrieve_query --> vector_search
```
---
#### 🛠️ 사용하려는 외부 지식 소스
- 사용자가 전달한 url 페이지의 html(따라서 url을 전달 받을 때마다 기반이 되는 외부 데이터 소스가 달라짐)
- ex) https://www.myprotein.co.kr/p/sports-nutrition/essential-omega-3/10529329/
---

### 검색을 위한 구현 내용
- 임베딩 모델 선정 : `BAAI/bge-m3`

| 구분         | 내용      |                                                                                                                                                                       
| ---------- | --------- |
| **임베딩 방식** | • **Dual Embedding**: dense + sparse를 동시 출력해 의미·키워드 정보를 모두 보존  <br>• 8 k 토큰까지 입력 가능, 다국어 지원                                                                                                          |
| **임베딩 생성** | 1. HTML 텍스트를 2 k 토큰 청크로 분할  <br>2. 각 청크를 bge-m3에 넣어 `dense_embeddings`(512-/1024-dim)과 `sparse_embeddings`(토큰 ID↔가중치 딕셔너리) 동시 획득                                                                     |
| **인덱싱 방식** | • **Milvus Hybrid 컬렉션**에 두 필드를 함께 저장  <br>  – Dense : IVF_FLAT + COSINE, `nlist≈4 096`, `nprobe`로 탐색 폭 조정  <br>  – Sparse : BM25(HNSW) 인덱스 사용  <br>• 검색 시 `score = 0.7·dense + 0.3·sparse`로 비율 설정|

#### 검색 쿼리 예시
- 검색 쿼리의 경우 url마다 달라지는 상품 정보를 커버하면서도 문서 청크에서 메인 상품에 대한 내용이 검색되도록 쿼리를 작성해야 합니다.
- Test query = "상품설명, 이름, 가격, 성분, 특이상항 등 가장 메인 상품에 대한 전반적인 설명"

--- 

### RAG 적용 전후의 예상 효과
#### RAG 적용 전
- 특정 상품 페이지의 전체 html의 경우 몇십만 토큰이 계산될 만큼 방대한 텍스트량을 가지고 있습니다.
- 해당 html을 그대로 LLM에 전달하면 매우 많은 불필요한 정보가 담겨 할루시네이션 가능성이 높아지고, 답변의 질이 좋지 않습니다. 
- 또한, html에서 텍스트만 파싱하더라도 전체 텍스트의 경우 많은 토큰 수에 따른 계산비용과 답변 생성 시간이 오래걸리게 됩니다.

#### RAG 적용 후
- 유사도 검색을 통해 중요한 청크들만 LLM에 전달되므로 할루시네이션 가능성이 낮아지고, 답변의 신뢰도가 올라갑니다.
- 검색 결과 개수 조절을 통해 토큰 수를 조절할 수 있고, 전체 html을 넣는 것 보다 계산비용이 줄며, 답변 생성 시간이 빨라집니다.

<details>
<summary>실제 RAG 구현 전과 후 비교(미완)</summary>

기준 url: [마이프로틴](https://www.myprotein.co.kr/p/sports-nutrition/essential-omega-3/10529329/)
- html 테그 제거 후 테스트
- Open AI Tokenizer를 통해 계산(GPT-4o & GPT-4o mini 기준)

|기준|RAG 구현 전|RAG 구현 후|
|---|---|---|
|토큰 수|3,910)|1,272(k=6)|

</details>


