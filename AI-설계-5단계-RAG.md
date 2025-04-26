## 서비스에 RAG 파이프라인이 필요한 이유

저희의 공동구매 플랫폼 서비스의 기능 중 **상품 요약 기능의 경우 다음과 같은 과정으로 작동**합니다:

### 🔗 기능 #1 : 상품 요약 기능
> 공구글 작성시 사용자로부터 상품정보가 들어있는 외부 웹 페이지(URL)를 전달 받으면 해당 페이지의 메인 상품정보를 요약해주는 기능
- url에 해당하는 페이지의 html을 가져와서 정제
- 정제된 데이터에서 필요한 상품정보를 추출한 다음 상품정보 요약 프롬프트 생성
- 프롬프트를 LLM에 전달하여 상품정보 요약

#### 👉 이처럼 사용자로부터 어떠한 url을 받아도 작동할 수 있도록 해당 url 페이지의 html을 기반으로 한 응답을 생성할 필요가 있습니다.  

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
subgraph RAG_pipeline["RAG Process"]
direction TB
    split_text([split_text])
    embed_texts([embed_texts])
    vector_search([vector_search])
    split_text --> embed_texts
    embed_texts --> vector_search
    
    vision_model_parser --> split_text

    direction TB
    LLM[LLM : ChatVertexAI or ChatOllama]:::llm
    hallucination_check[hallucination_check: Groundedness Evaluator]
    vector_search --> LLM
    LLM --> hallucination_check
    hallucination_check -->|만족| End(Product Information Summary)
    hallucination_check -->|불만족| rewrite_retrieve_query
    rewrite_retrieve_query --> vector_search
end
```

```mermaid
flowchart TD
  %% 전역 설정
  subgraph Config[recursion_limit=15]
  end

  %% 1) URL 기반 라우팅
  subgraph Router_graph["Routing"]
    Start(URL) --> Router
    Router --> fetch_html_tool
    Router --> coopang_html_tool
    Router --> vision_model_parser
  end

  %% 2) RAG 파이프라인
  subgraph RAG_pipeline["RAG Pipeline"]
    direction TB
    clean_text([clean_text])
    split_text([split_text])
    embed_texts([embed_texts])
    vector_search([vector_search])
    clean_text --> split_text
    split_text --> embed_texts
    embed_texts --> vector_search
  end

  %% 데이터 흐름 연결
  fetch_html_tool --> clean_text
  coopang_html_tool --> clean_text
  vision_model_parser --> clean_text

  %% 3) LLM 호출 및 평가
  vector_search --> LLM[/LLM : ChatVertexAI or ChatOllama/]:::llm
  LLM --> hallucination_check[/hallucination_check: Groundedness Evaluator/]:::eval
  hallucination_check -->|만족| End([End])
  hallucination_check -->|불만족| rewrite_retrieve_query
  rewrite_retrieve_query --> vector_search
```

#### 🛠️ 사용된 도구 및 외부 리소스
| 단계          | 도구/라이브러리                              | 설명                                                                     |
| ----------- | ------------------------------------- | ---------------------------------------------------------------------- |
| HTML 콘텐츠 수집 | `Requests`, `Selenium`, `Playwright`  | 웹 페이지의 HTML 콘텐츠를 가져옵니다. 동적 콘텐츠의 경우 Selenium 또는 Playwright를 사용하여 처리합니다. |
| 텍스트 분할      | `RecursiveCharacterTextSplitter`      | 추출된 텍스트를 의미 있는 청크로 분할합니다.                                              |
| 임베딩 생성      | `OpenAIEmbeddings`                    | 텍스트를 벡터로 변환하여 의미를 수치화합니다.                                              |
| 벡터 저장       | `FAISS`                               | 생성된 벡터를 저장하고 유사도 검색을 수행합니다.                                            |
| 문서 검색기      | `Retriever`                           | 사용자의 질의와 관련된 정보를 벡터 스토어에서 검색합니다.                                       |
| 언어 모델       | `Vertex AI`, `Huggingface`, `Ollama` | 검색된 정보를 기반으로 최종 응답을 생성합니다.                                             |

<details>
<summary>기능 #1 실제 구현한 코드 일부</summary>

</details>


## 멀티스텝 체인 도입의 장점 및 서비스 기능과의 연관성
### 1. 복잡한 작업의 자동화
- 장점: 단일 모델 호출로는 처리하기 어려운 복잡한 작업을 여러 단계로 나누어 자동화할 수 있습니다.

- 서비스 연관성: 예를 들어, 사용자가 제공한 URL에서 상품 정보를 추출하고 요약하는 과정은 단일 단계로 처리하기 어려울 수 있습니다. 멀티스텝 체인을 통해 웹 페이지 로딩, 정보 추출, 요약 등의 단계를 자동화하여 효율적인 처리가 가능합니다.​

### 2. 정확도 향상
- 장점: 각 단계에서의 세분화된 처리를 통해 전체 작업의 정확도를 높일 수 있습니다.

- 서비스 연관성: 상품 정보를 추출할 때, 먼저 관련 문서를 검색하고, 그 후에 요약하는 방식으로 처리하면, 보다 정확한 정보를 제공할 수 있습니다.​

### 3. 유연한 확장성
- 장점: 새로운 기능이나 도구를 체인에 쉽게 추가하거나 수정할 수 있어, 서비스의 확장성이 높아집니다.

- 서비스 연관성: 예를 들어, 향후 이미지 분석 기능을 추가하고자 할 때, 기존 체인에 해당 기능을 추가하여 전체 흐름을 수정하지 않고도 새로운 기능을 통합할 수 있습니다.​

### 4. 에이전트 기반의 동적 의사결정
- 장점: 에이전트를 통해 조건에 따라 다양한 경로로 작업을 수행할 수 있어, 보다 지능적인 서비스 제공이 가능합니다.

- 서비스 연관성: 사용자의 요청에 따라 웹 검색을 수행하거나, 내부 데이터베이스를 조회하는 등 다양한 경로로 정보를 제공할 수 있습니다.

