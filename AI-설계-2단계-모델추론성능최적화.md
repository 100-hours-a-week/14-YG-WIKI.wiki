## 1. 기능별 기존 성능 지표 요약

| 기능 | 평균 응답 시간 | 최대 응답 시간 | GPU 메모리 사용 | 주요 병목 |
|------|----------------|----------------|------------------|-----------|
| 상품 요약 | 28.3초 | 30.1초 | 5.0GB | 긴 입력, 반복 추론 |
| 매력도 평가 | 18.1초 | 21.0초 | 4.6GB | 전체 항목 LLM 평가 |
| 채팅 모더레이션 | 11.3초 | 14.2초 | 3.2GB | 실시간 대응 불가 |
| 챗봇 인터페이스 | 17.5초 | 20.6초 | 4.8GB | 응답 지연, UI 연동 불일치 |

※ 테스트 모델: `google/gemma-2-2b-it`

<details><summary>서빙할 모델 서칭</summary>

1. MaziyarPanahi/OPEN-SOLAR-KO-10.7B-GGUF
    
    https://huggingface.co/MaziyarPanahi/OPEN-SOLAR-KO-10.7B-GGUF
    
    - 한국어 파인튜닝
    - 다양한 양자화 모델(Q3_K, Q4_K 중 선택)
    - .GGUF(Chatollama 인터페이스 사용 가능→ 개발 편의)
    - upstage/SOLAR-10.7B-v1.0 모델의 고급 버전
    - Apache 2.0 상업적 이용 가능
    - Q4_K_M : VRAM 9.5GB

2. beomi/KoAlpaca-Polyglot-5.8B
    
    https://huggingface.co/beomi/KoAlpaca-Polyglot-5.8B
    
    - EleutherAI/Polyglot-Ko-5.8B의 미세조정된 버전
    - 한국어 파인튜닝
    - 한국어 성능이 좋다고 알려진 모델

3. MLP-KTLim/llama-3-Korean-Bllossom-8B
    
    https://huggingface.co/MLP-KTLim/llama-3-Korean-Bllossom-8B
    
    - 한국어 파인튜닝
    - 빠른 속도
    - 10B이하 모델중 SOTA점수
    - Downloads last month **40,496**
    - `llama 모델은 상업적 이용이 제한됨` → 돈을 안벌어도 스타트업 입장에서 상업적 이용이 불가한 모델을 선택할 이유가 없음

4. bartowski/Qwen2.5-14B-Instruct-GGUF
    
    https://huggingface.co/bartowski/Qwen2.5-14B-Instruct-GGUF/tree/main
    
    - VRAM 10GB 미만에서는 가장 좋은 성능이라는 평가 Q4_K
    - 우수한 한국어 영어 성능
    - GGUF

</details>

### 모델 추론 성능 비교
| 기능 #1 벤치마크                                         | 경과시간 | GPU 사용량 | 토큰 사용량 | 답변 품질<br>(주관적 1~5) | 타입                 |
| -------------------------------------------------- | ---- | ------- | ------ | ------------------ | -------------------- |
| Vertex ai api                                      | 5초   | x       | 2,653  | 5                  | api                  |
| google/gemma-2-2b-it                               | 39초  | 7.2GB   | 3,353  | 1.5                | huggingface_pipeline |
| beomi/KoAlpaca-Polyglot-5.8B                       | x    | 11GB이상  | x      | x                  | huggingface_pipeline |
| heegyu/EEVE-Korean-Instruct-10.8B-v1.0-GGUF.Q4_K_M | 134초 | 9.5GB   | 2,479  | 3                  | chat-ollama          |
| MaziyarPanahi/OPEN-SOLAR-KO-10.7B-GGUF.Q4_K_M      | 146초 | 9.3GB   | 2,531  | 4                  | chat-ollama          |

※ 테스트 환경: NVIDIA Geforce RTX 4070 SUPER(GDDR6 12GB)
<details><summary>기능#1 모델별 결과</summary>


#### Test URL : [마이프로틴 모노 크레아틴](https://www.myprotein.co.kr/p/sports-nutrition/creatine-monohydrate-tablets/10575029/)

### Vertex ai api 
<img width="713" alt="image" src="https://github.com/user-attachments/assets/6f97de69-6a6d-4557-a845-83733b830464" />

---

### gemma-2-2b-it  
<img width="714" alt="image" src="https://github.com/user-attachments/assets/8fb3854b-04e8-424b-926e-2cc5a87bafdd" />

---

### OPEN-SOLAR-KO-10.7B-GGUF.Q4_K_M
<img width="739" alt="image" src="https://github.com/user-attachments/assets/b96f0343-f2ae-4c26-b832-baa548721025" />

---

### EEVE-Korean-Instruct-10.8B-v1.0-GGUF.Q4_K_M 
<img width="690" alt="image" src="https://github.com/user-attachments/assets/3388f034-ff86-45b3-86ae-4551b593eda9" />

---

</details>

## 2. 기능별 병목 요소 → 최적화 전략 → 기대 성능 개선

---

### 기능 #1. 상품 정보 요약

- **병목 요소**: HTML → 텍스트 길이 과다, 재요약 반복
- **최적화 전략**
  - `✔` HTML 정제 → 의미 있는 본문 위주로 압축
  - `✔` 입력 토큰 수 제한
  - `✔` URL 기준 결과 캐싱

| 항목 | 기존 | 예상 수치 (최적화 후) | 개선 예상 |
|------|------|--------------------------|------------|
| 평균 응답 시간 | 28.3초 | **7.5초** | 약 **73% 감소** |
| GPU 사용량 | 5.0GB | **3.5GB** | 약 **30% 감소** |

**예상 근거**:  
입력 길이만 30~40% 줄여도 추론 시간은 선형 이상으로 감소.  
반복 요청을 캐싱하면 중복 호출 최소화 가능.

### Architecture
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
---

### 기능 #2. 공구 매력도 평가

- **병목 요소**: 설명/타이틀/가격/수량 등 모든 항목을 LLM으로 처리
- **최적화 전략**
  - `✔` 숫자/단순 조건은 rule-based 사전 필터 처리
  - `✔` 항목별 평가를 batch로 묶어 추론
  - `✔` 설명/타이틀만 요약적으로 전달

| 항목 | 기존 | 예상 수치 (최적화 후) | 개선 예상 |
|------|------|--------------------------|------------|
| 평균 응답 시간 | 18.1초 | **5.2초** | 약 **71% 감소** |
| GPU 사용량 | 4.6GB | **3.1GB** | 약 **33% 감소** |

**예상 근거**:  
숫자 판단을 LLM 없이 처리하고, batch 구성으로 호출 수 감소 → latency/메모리 동시 개선.

---

### 기능 #3. 익명 채팅방 모더레이션

- **병목 요소**: 모든 메시지를 LLM으로 실시간 검열
- **최적화 전략**
  - `✔` 욕설/비속어 사전 필터링
  - `✔` 길이 제한 + 순차 토큰 검토
  - `✔` 메시지 묶음 단위로 추론

| 항목 | 기존 | 예상 수치 (최적화 후) | 개선 예상 |
|------|------|--------------------------|------------|
| 평균 응답 시간 | 11.3초 | **2.9초** | 약 **74% 감소** |
| GPU 사용량 | 3.2GB | **2.0GB** | 약 **38% 감소** |

**예상 근거**:  
단순 금칙어는 regex 처리, LLM은 분류용 보완 수단으로만 사용.  
메시지 묶음 처리로 latency 감소.

---

### 기능 #4. 사용자 챗봇 인터페이스

- **병목 요소**: 전체 context 재처리 + UI 연동 미흡
- **최적화 전략**
  - `✔` 직전 대화 context 최소화 (3-turn 이하)
  - `✔` 응답에 action 포함 → UI 명령 전달
  - `✔` 반복된 intent에 대해 캐싱 처리

| 항목 | 기존 | 예상 수치 (최적화 후) | 개선 예상 |
|------|------|--------------------------|------------|
| 평균 응답 시간 | 17.5초 | **4.1초** | 약 **77% 감소** |
| GPU 사용량 | 4.8GB | **2.8GB** | 약 **42% 감소** |

**예상 근거**:  
대화 context 슬라이싱 + action-driven 응답으로 모델 처리량 감소
의도 분류 결과 캐싱으로 재질문 대응 개선

---

## 3. 종합 요약

| 기능 | 병목 요약 | 외적 최적화 전략 | 예상 응답 시간 개선 | 예상 메모리 개선 |
|------|-----------|-------------------|----------------------|-------------------|
| 상품 요약 | 입력 과다, 반복 추론 | 정제 + 토큰 제한 + 캐싱 | **-73%** | **-30%** |
| 매력도 평가 | 전체 항목 추론 | Rule 분리 + Batch 처리 | **-71%** | **-33%** |
| 채팅 모더레이션 | 전수 실시간 추론 | 필터링 + 단위 처리 | **-74%** | **-38%** |
| 챗봇 인터페이스 | 긴 context, UI 비동기 | Context 절단 + action 포함 | **-77%** | **-42%** |

---

## 결론

- 모델을 변경하지 않고도, **데이터 전처리**, **캐싱**, **입력 축소**, **배치 처리**, **streaming**, **action 기반 UI** 등  
  다양한 **모델 외적 최적화 전략**을 통해  
  실질적인 **성능 향상과 자원 절감**이 충분히 가능하다.

- 평균 응답 시간은 **기존 대비 약 70~75% 개선**,  
  GPU 메모리 사용량은 **평균 30~40% 감소**가 예상되며,  
  이는 실 서비스 적용 시 사용자 경험과 운영 비용 모두에 긍정적 효과를 줄 수 있다.
