## 서비스에 멀티스텝 추론이 필요한 이유

저희의 공동구매 플랫폼 서비스의 기능 중 **상품 요약과 자연어 처리 챗봇은 다음과 같은 멀티 단계를 요구**합니다:

### 🔗 기능 #1 : 상품 요약 기능
- 외부 웹 페이지(URL)에서 HTML 수집
- 텍스트 정제 및 핵심 정보 추출
- 검색(RAG) 또는 요약 LLM 호출
- 결과 후처리 및 응답 구성

### 🤖 기능 #4 : 자연어 처리 챗봇
- 자연어 쿼리 파싱
- 의도 분류
- 내부 API 호출
- UI 이벤트 생성

> #### 👉 이처럼 단일 모델 호출로는 처리할 수 없는 **단계별 처리 과정**이 존재하므로, LangChain 및 LangGraph 스타일의 아키텍처 구성이 **서비스와 매우 잘 맞습니다**.

---

## LangGraph 기반 설계 흐름도

### 🔗 기능 #1 : 상품 요약 기능 Flowchart(RAG Pipeline)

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
    direction TB
    LLM[LLM : ChatVertexAI or ChatOllama]:::llm
    hallucination_check[hallucination_check: Groundedness Evaluator]
    coopang_html_tool --> clean_html
    fetch_html_tool --> clean_html
    clean_html --> RAG[RAG Retrieve]
    vision_model_parser --> RAG
    
    RAG --> LLM
    LLM --> hallucination_check
    hallucination_check -->|만족| End(Product Information Summary)
    hallucination_check -->|불만족| rewrite_retrieve_query
    rewrite_retrieve_query --> RAG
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

```Python
from langgraph.graph import StateGraph, START, END
from typing_extensions import TypedDict
from typing import Any, List, Dict

# ── 1) 상태 스키마 정의 ──────────────────────────────────────────
class AgentState(TypedDict):
    input: str               # 최초 URL 또는 재작성된 질의
    html: str                # 페치된 HTML
    rag_ctx: Any             # RAG 파이프라인 입력 (텍스트 청크 등)
    llm_out: str             # LLM 결과
    verdict: str             # 환각 검사 결과 ("good"/"bad")
    steps: List[Dict[str, Any]]

# ── 2) 그래프 생성 ────────────────────────────────────────────────
graph = StateGraph(AgentState)

# ── 3) 노드 정의 ──────────────────────────────────────────────────

def router_node(state: AgentState) -> dict:
    """
    URL 패턴에 따라 어떤 페치 도구를 쓸지 결정.
    예: 쿠팡 URL이면 coopang_html_tool, 일반 페이지면 fetch_html_tool
    """
    url = state["input"]
    if "coupang.com" in url:
        return {"next_tool": "coopang_html_tool"}
    elif url.endswith((".jpg",".png")):
        return {"next_tool": "vision_model"}
    else:
        return {"next_tool": "fetch_html_tool"}

def fetch_html_tool(state: AgentState) -> dict:
    html = FETCH_HTML(state["input"])  
    return {"html": html}

def coopang_html_tool(state: AgentState) -> dict:
    html = FETCH_COUPANG_HTML(state["input"])
    return {"html": html}

def vision_model(state: AgentState) -> dict:
    features = RUN_VISION_MODEL(state["input"])
    return {"html": None, "rag_ctx": features}

def rag_node(state: AgentState) -> dict:
    # html 또는 vision output을 RAG 파이프라인에 넣어 텍스트 청크 생성
    ctx = BUILD_RAG_CONTEXT(state.get("html"), state.get("rag_ctx"))
    return {"rag_ctx": ctx}

def llm_node(state: AgentState) -> dict:
    # RAG 컨텍스트를 LLM에 전달하여 응답 생성
    out = CALL_LLM(state["rag_ctx"])
    return {"llm_out": out}

def eval_node(state: AgentState) -> dict:
    # 응답이 문서 근거에 기반했는지 검사
    valid = CHECK_HALLUCINATION(state["llm_out"], state["rag_ctx"])
    return {"verdict": "good" if valid else "bad"}

def rewrite_query(state: AgentState) -> dict:
    # bad 판정 시 RAG 질의를 재작성
    new_q = REWRITE_QUERY(state["llm_out"])
    return {"input": new_q}

# ── 4) 노드 등록 ──────────────────────────────────────────────────
graph.add_node(START, lambda s: {})  
graph.add_node("router", router_node)
graph.add_node("fetch_html_tool", fetch_html_tool)
graph.add_node("coopang_html_tool", coopang_html_tool)
graph.add_node("vision_model", vision_model)
graph.add_node("rag", rag_node)
graph.add_node("llm", llm_node)
graph.add_node("evaluate", eval_node)
graph.add_node("rewrite_query", rewrite_query)

# ── 5) 전이 정의 ──────────────────────────────────────────────────
graph.set_entry_point("router")

# router → 선택된 페치 도구
graph.add_conditional_edges("router", lambda s: s["next_tool"])

# 각 도구 → RAG
for tool in ("fetch_html_tool","coopang_html_tool","vision_model"):
    graph.add_edge(tool, "rag")

# RAG → LLM → 평가
graph.add_edge("rag", "llm")
graph.add_edge("llm", "evaluate")

# 평가: good→END, bad→질의 재작성
graph.add_conditional_edges(
    "evaluate",
    lambda s: "rewrite_query" if s["verdict"]=="bad" else END,
    {"rewrite_query":"rewrite_query", END:END}
)

# 재작성 → RAG (재검색)
graph.add_edge("rewrite_query", "rag")

# ── 6) 컴파일 & 실행 헬퍼 ───────────────────────────────────────────
app = graph.compile()

def run(url: str):
    init = {"input": url, "html":"", "rag_ctx":None, "llm_out":"", "verdict":"", "steps":[]}
    return app.invoke(init)
```

</details>

### 🤖 기능 #4 : 자연어 처리 챗봇 Flowchart(LLM Agent)

```mermaid
flowchart TD
  subgraph Agent["LLM Agent"]
    direction TB
    LLM[/LLM : ChatVertexAI or ChatOllama/]:::llm
    Decision[Agent Decision Node]
  end

  subgraph Tools["Available Tools"]
    Service-search[service_search_call]:::tool
    Service-inquiry[service_inquiry_call]:::tool
    Service-operation[service_operation_call]:::tool
    WebSearch[WebSearch]:::tool
  end

  subgraph Eval["Evaluator"]
    EvaluatorNode[Evaluator]:::eval
  end

  LLM --> Decision
  Decision -->|Call| Service-search
  Decision -->|Call| Service-inquiry
  Decision -->|Call| Service-operation
  Decision --> WebSearch
  Service-search -->|Consequences| Decision
  Service-inquiry -->|Consequences| Decision
  Service-operation-->|Consequences| Decision
  WebSearch --> Decision
  Decision --> EvaluatorNode
  EvaluatorNode -->|good| END([End])
  EvaluatorNode -->|bad| Decision

  %%classDef llm  fill:#073642,stroke:#839496   
  %%classDef tool fill:#002b36,stroke:#93a1a1   
  classDef eval fill:#6c71c4,stroke:#dc322f

```
#### 🛠️ 사용된 도구 및 외부 리소스
| **카테고리**       | **도구/리소스**                                                        | **설명**                                     |
| -------------- | ----------------------------------------------------------------- | ------------------------------------------ |
| **LLM**        | ChatVertexAI, ChatOllama                                          | 자연어 명령을 처리하고 도구 호출을 결정하는 언어 모델입니다.         |
| **검색 도구**      | WebSearch                                                         | 외부 웹 검색을 통해 추가 정보를 수집합니다.                  |
| **서비스 API 도구** | service_search_call, service_inquiry_call, service_operation_call | 자체 서비스의 검색, 문의, 운영 관련 API를 호출하여 기능을 수행합니다. |
| **평가자**        | EvaluatorNode                                                     | 에이전트의 응답을 평가하여 품질을 판단하고, 필요시 재호출을 결정합니다.   |



<details>
<summary>기능 #4 실제 구현한 코드 일부</summary>

``` python
from langgraph.graph import StateGraph, START, END
from typing_extensions import TypedDict
from typing import Any, Dict, List

# 1) 상태 스키마 정의
class AgentState(TypedDict):
    # 사용자의 원문 입력 또는 이전 단계 결과
    input: str
    # 마지막 호출된 도구 이름
    last_tool: str
    # 대화 및 작업 기록
    steps: List[Dict[str, Any]]
    # 평가 결과 (good/bad)
    verdict: str

# 2) 그래프 인스턴스 생성
graph = StateGraph(AgentState)

# 3) 노드 함수들 (구체 구현 생략)
def agent_node(state: AgentState) -> dict:
    # LLM으로부터 다음 행동(도구 호출)을 결정
    return {}

def tool_service_search(state: AgentState) -> dict:
    # service_search_call 도구 호출
    return {}

def tool_service_inquiry(state: AgentState) -> dict:
    # service_inquiry_call 도구 호출
    return {}

def tool_service_operation(state: AgentState) -> dict:
    # service_operation_call 도구 호출
    return {}

def tool_web_search(state: AgentState) -> dict:
    # 외부 웹 검색 도구 호출
    return {}

def evaluator_node(state: AgentState) -> dict:
    # 응답 평가 및 verdict 업데이트
    return {"verdict": "good"}  # 또는 "bad"

# 4) 노드 등록
graph.add_node(START, lambda s: {})  # 진입점
graph.add_node("agent",      agent_node)
graph.add_node("search",     tool_service_search)
graph.add_node("inquiry",    tool_service_inquiry)
graph.add_node("operation",  tool_service_operation)
graph.add_node("web_search", tool_web_search)
graph.add_node("evaluate",   evaluator_node)

# 5) 전이 정의
graph.add_edge(START, "agent")
graph.add_edge("agent", "search")
graph.add_edge("agent", "inquiry")
graph.add_edge("agent", "operation")
graph.add_edge("agent", "web_search")

# 각 도구 실행 후 다시 에이전트로 복귀
for node in ("search","inquiry","operation","web_search"):
    graph.add_edge(node, "agent")

# 에밸류에이터: bad → agent, good → END
graph.add_conditional_edges(
    "evaluate",
    lambda s: "agent" if s["verdict"] == "bad" else END
)

# Agent 노드 이후에 평가 노드로 이동
graph.add_edge("agent", "evaluate")

# 6) 그래프 컴파일
app = graph.compile()

# 7) 실행 예시
# init = {"input": "사용자 명령", "last_tool":"", "steps":[], "verdict":""}
# result = app.invoke(init)

```

</details>

---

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