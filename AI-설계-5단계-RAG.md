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