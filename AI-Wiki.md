# Sprint 1

<details>
<summary>
week 1. 아이디어 선정, 계획
</summary>

## AI 기능 설계
### 기능 #1 - url 상품정보 요약 기능(MVP)
- 사용자가 공고 작성 페이지에서 상품정보가 있는 url을 전달하면, 해당 페이지의 상품정보를 요약 제공하여 공고글 작성에 활용할 수 있도록 하기 위한 기능 
- url만 넘겨준다고 llm이 상품정보를 가져올 수 없다(마이프로틴 등 몇몇 정적페이지는 가능)
- 웹 페이지 동작방식과 접근 제한을 고려했을 때 단일 방식의 접근으로는 불가능한 페이지가 많을 것
> #### 목표 : **어떤 상품페이지의 url을 받더라도 유동적으로 동작하여 상품정보를 파싱해 주는 LLM Agent 모델 개발**

### 기능 #2 - 자연어로 서비스 조작 기능
- 사용자가 프롬프트 작성을 통해 서비스 조작을 가능하게 한다.
- ex) "햇반 공동구매 공고들 중에 수량 가장 많이 남은 공고로 이동해줘~" -> 해당 공구 페이지로 검색 및 이동
</details>


<details>
<summary>
week 2. 화면 설계서, 기능 정의서
</summary>

[피그마](https://www.figma.com/design/bnI0anEcRVfGLPITxu7XQT/-%EC%B0%90--14%EC%A1%B0-%EB%AD%89%EC%B9%98%EB%A9%B4-%EC%82%B0%EB%8B%A4?node-id=7223-21707&p=f&t=IqMzvP4dBZrnhvqk-0)

</details>

# Sprint 2

<details>
<summary>
week 1. 기술 검토, API 설계, 모델 최적화, 아키텍처 설계
</summary>

# 1. 기술 검토
→ Playwright나 Selenium을 통해 html을 긁어와 태그를 모두 제거하고 RAG 파이프라인 구축

#### Test model 구축
1. LangGraph Agent 모델 구축 
2. `Playwritght`를 활용한 도구와 `selenium`을 활용한 html 수집 도구 생성
3. 첫번째로 `Playwright`를 사용해 페이지 전체 html 수집 시도. 실패시 `selenium`을 활용해 전체 html 수집(fallback)
4. `BeautifulSoup.get_text()`또는 `html2text`로 정제된 텍스트 추출
5. 여러가지 텍스트 분할 방식을 가지고 html에서 추출한 텍스트의 특징에 따라 최적의 분할 방법 선택
6. OpenAI Embedding 및 FAISS 저장소 구성
7. 상품 정보가 들어있는 청크 검색
8. OpenAI gpt-3.5-turbo 모델
9. 평가자를 통해 답변의 신뢰도가 떨어지면 다시시도

> URL으로 상세 설명 생성 Agent flow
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

<details>
<summary>
테스트 해본 페이지
</summary>

<p>마이프로틴 - 그냥 gpt에 url 전달하면 요약 가능</p>

✅ 검색엔진에 잘 노출됨 | 구글이나 Bing 같은 검색엔진에 페이지 내용이 잘 노출되어 있어서, 웹검색 기반 도구 (예: LangChain + Tavily)로 내용을 검색하고 요약할 수 있었음
-- | --
✅ HTML 구조가 깔끔함 | 상품 설명이 정적인 HTML 안에 잘 정리돼 있음. BeautifulSoup이나 Web Scraper, 또는 Web Search Tool에서도 추출 용이
✅ 크롤링 제한 없음 | robots.txt, CORS, Cloudflare 등으로 과도한 차단이 걸려 있지 않음. 즉, 접근 허용되어 있음
✅ 페이지 URL이 검색 가능한 구조 | 링크가 검색엔진에 인덱싱되어 있어서 "URL + 요약"으로 검색하면 페이지 요약 결과가 나옴


공구마켓 - 웹검색 도구(tavily, playwright), 크롤링(bs4, selenium) 다 실패

|이유|설명|
|---|---|
|❌ **JavaScript 렌더링 기반 페이지**|콘텐츠가 서버에서 HTML로 오는 게 아니라, JS가 페이지에서 "동적으로" 렌더링함 → 일반 검색/크롤링 도구로 접근 불가|
|❌ **검색엔진에 인덱싱이 잘 안됨**|모바일 전용 도메인(`m.`)이라서 검색엔진에서 잘 안 보임. LangChain 검색 도구들도 노출된 정보 없음|
|❌ **크롤링 제한 정책이 있을 가능성**|headers, IP-based 차단, 혹은 robot.txt를 통해 봇 접근을 막았을 수 있음|
|❌ **상품 데이터가 iframe 또는 외부 JS에 있음**|페이지 소스에는 실제 상품 정보가 없고, script나 API 콜을 통해 나중에 불러옴|

쿠팡

|이유|설명|
|---|---|
|**❌ JavaScript 렌더링 기반 페이지**|상품 정보는 초기 HTML에 포함되지 않고, JavaScript 실행 후에 동적으로 로딩됨. `requests`, `BeautifulSoup` 등 정적 크롤링 도구로는 접근 불가|
|**❌ 검색엔진에 인덱싱이 잘 안됨**|쿠팡은 검색엔진 최적화(SEO)를 제한하여, 검색 기반 도구 (예: Tavily, Perplexity 등)로 해당 상품 상세페이지 내용 접근이 어려움|
|**❌ 크롤링 제한 정책이 존재**|쿠팡은 `robots.txt` 및 User-Agent 기반 접근 제한 설정이 있으며, 서버단에서 자동화 요청을 차단할 수 있음|
|**❌ 상품 데이터가 iframe 또는 외부 JS에 있음**|페이지 내에서 스크립트나 API 호출을 통해 데이터를 불러오며, 소스보기에 직접적인 상품 정보가 존재하지 않음|

네이버 스마트 스토어 - gpt에 물어보면 엉뚱한 상품요약 가져옴

| 이유                              | 설명                                                                                              |
| ------------------------------- | ----------------------------------------------------------------------------------------------- |
| ❌ **JavaScript 렌더링 기반 페이지**     | CJ 제일제당 스마트스토어는 콘텐츠를 HTML에 미리 담지 않고, JavaScript로 렌더링함 → 일반 크롤러, LLM WebSearch 도구로는 실제 데이터 접근 불가 |
| ❌ **검색엔진 인덱싱 어려움**              | 네이버 스마트스토어 상품 페이지는 구글 등 외부 검색엔진에 **인덱싱이 제한적**이라 Tavily나 Perplexity 같은 검색 기반 도구들이 내용을 찾지 못함      |
| ❌ **URL 파라미터에 광고 트래킹 정보 포함**    | `n_query`, `n_ad`, `NaPm` 등 **길고 복잡한 URL**은 LLM 기반 검색 도구가 본문 이해를 혼동하거나 우선순위를 낮게 판단할 수 있음        |
| ❌ **동일 제품이라도 구성 다양**            | "햇반 백미 300g 30개"가 실제로는 "햇반 210g × 24개" 등과 혼재돼 검색 결과가 일치하지 않음 → LLM이 오답 추론 가능성 증가                |
| ❌ **LangChain WebSearch 도구 한계** | LangChain의 `WebSearchTool`은 URL 자체보다 **검색 키워드 중심**으로 결과를 정리함 → URL 본문에 대한 직접 추출 기능은 없음          |

</details>


# 2. API 명세 설계
[API 명세 구글독스](https://docs.google.com/spreadsheets/d/1F32ADK1x6Ey-Ht-vKNqrSAuR5tmRZYKyhWTxhGtHeUE/edit?gid=913776142#gid=913776142)

### 🧾 상품 상세 설명 생성
**Endpoint:** `POST /generation/description`

<img src="https://github.com/user-attachments/assets/833aafd7-d143-4a69-9cfe-0927506916b4" width="800" height="400" />


#### 📮 요청 예시
```json
{
  "url": "https://myprotein/link"
}
```

- **필수**
  - `url`: String
- **선택**
  - (없음)

#### 📬 응답 예시

**200 OK**
```json
{
  "message": "상품 상세 설명이 생성되었습니다.",
  "data": {
    "description": "마이프로틴은 어쩌고 저쩌고 아주 훌륭한 상품입니다. 장점: 1. 맛있음, 2. 경제적임, 3. 배달비 무료(공구 한정)"
  }
}
```

**400 Bad Request**
```json
{
  "message": "유효하지 않은 URL 형식입니다.",
  "data": null
}
```

**500 Internal Server Error**
```json
{
  "message": "서버에서 오류가 발생했습니다. 잠시 후 다시 시도해주세요.",
  "data": null
}
```

---

### 🧾 자연어 쿼리 서비스
**Endpoint:** `POST /generation/query`

#### 📮 요청 예시
```json
{
  "query": "마이프로틴 공구 검색해줘"
}
```
```json
{
  "query": "첫번째 공구 수량 3개로 참가해줘"
}
```

- **필수**
  - `query`: String
- **선택**
  - (없음)

#### 📬 응답 예시

**200 OK**
```json
{
  "message": "요청하신 자연어 쿼리를 성공적으로 처리했습니다."
}
```
- 설명: 해당 API가 다른 백엔드 API를 호출합니다.

**400 Bad Request**
```json
{
  "message": "유효하지 않은 자연어 쿼리입니다."
}
```
- 설명: 어떤 API를 호출할 지 판단하지 못한 경우입니다.

**500 Internal Server Error**
```json
{
  "message": "서버에서 오류가 발생했습니다. 잠시 후 다시 시도해주세요."
}
```

---

### 🧾 공구 매력도 평가
**Endpoint:** `GET /generation/adorable`

#### 📮 요청 예시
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

- **필수**
  - `title`: String  
  - `name`: String  
  - `price`: int  
  - `totalAmount`: int  
  - `unitAmount`: int  
  - `description`: text  
- **선택**
  - `url`: String

#### 📬 응답 예시

**200 OK**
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
- 등급 기준:
  - 0~4 : FFF  
  - 5~19 : E  
  - 20~39 : D  
  - 40~59 : C  
  - 60~79 : B  
  - 80~95 : A  
  - 96~100 : SSS

**400 Bad Request**
```json
{
  "message": "유효하지 않은 요청입니다.",
  "data": null
}
```

**500 Internal Server Error**
```json
{
  "message": "서버에서 오류가 발생했습니다. 잠시 후 다시 시도해주세요.",
  "data": null
}
```

---

### 🧾 익명 채팅방 감시
**Endpoint:** `POST /generation/moderation`

#### 📮 요청 예시
```json
{
  "message": "ㅋㅋ 신들 이걸 왜사냐"
}
```
```json
{
  "message": "보이드는 ... 착해.."
}
```

- **필수**
  - `message`: String
- **선택**
  - (없음)

#### 📬 응답 예시

**200 OK**
```json
{
  "message": "메세지가 올바르게 검증되었습니다.",
  "data": {
    "flagged": true
  }
}
```
```json
{
  "message": "메세지가 올바르게 검증되었습니다.",
  "data": {
    "flagged": false
  }
}
```

**400 Bad Request**
```json
{
  "message": "요청 형식이 올바르지 않습니다.",
  "data": null
}
```

**500 Internal Server Error**
```json
{
  "message": "서버 내부 오류가 발생했습니다. 잠시 후 다시 시도해주세요.",
  "data": null
}
```

# 3. 아키텍쳐 설계
<img width="688" alt="image" src="https://github.com/user-attachments/assets/b637e2b0-c742-4a27-96bf-80bef03515ea" />

<!-- notionvc: 2dc370ee-9395-4bf6-a1a6-e5227431b319 -->
</details>

<details>
<summary>week 2. 설계 과제 4, 5, 6, 7</summary>

### 1. 과제 4

### 2. 과제 5

### 3. 과제 6

### 4. 과제 7
</details>

# Sprint 3