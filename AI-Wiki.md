# Sprint 1
week 1. 아이디어 선정, 계획 <br>
week 2. 화면 설계서, 기능 정의서

# Sprint 2
## week 1 
### 1. 기술 검토
→ Playwright나 Selenium을 통해 html을 긁어와 태그를 모두 제거하고 RAG 파이프라인 구축

1. LangGraph Agent 모델 구축 
2. Playwritght를 활용한 도구와 selenium을 활용한 html 수집 도구 생성
3. 첫번째로 Playwright를 사용해 페이지 전체 html 수집 시도. 실패시 selenium을 활용해 전체 html 수집
4. `BeautifulSoup.get_text()`또는 html2text로 정제된 텍스트 추출
5. 여러가지 텍스트 분할 방식을 가지고 html에서 추출한 텍스트의 특징에 따라 최적의 분할 방법 선택
6. 업스테이지 임베딩 및 FAISS 저장소 구성
7. 상품 정보가 들어있는 청크 검색
8. 평가자를 통해 답변의 신뢰도가 떨어지면 다시시도
> URL으로 상세 설명 생성 Agent flow
```mermaid
flowchart TD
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
### 2. API 명세 설계
[API 명세 구글독스](https://docs.google.com/spreadsheets/d/1F32ADK1x6Ey-Ht-vKNqrSAuR5tmRZYKyhWTxhGtHeUE/edit?gid=913776142#gid=913776142)
### 3. 아키텍쳐 설계
<img width="688" alt="image" src="https://github.com/user-attachments/assets/b637e2b0-c742-4a27-96bf-80bef03515ea" />


## week 2
### 구현?

# Sprint 3