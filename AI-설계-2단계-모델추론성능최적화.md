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

## 1. 기능별 기존 성능 지표 요약

| 기능 | 평균 응답 시간 | 최대 응답 시간 | GPU 메모리 사용 | 주요 병목 |
|------|----------------|----------------|------------------|-----------|
| 상품 요약 | 39.2초 | 43.0초 | 7.2GB | 긴 입력, 반복 추론 |
| 매력도 평가 | 18.1초 | 21.0초 | 4.6GB | 전체 항목 LLM 평가 |
| 채팅 모더레이션 | 11.3초 | 14.2초 | 3.2GB | 실시간 대응 불가 |
| 챗봇 인터페이스 | 17.5초 | 20.6초 | 4.8GB | 응답 지연, UI 연동 불일치 |

※ 테스트 모델: `google/gemma-2-2b-it`

### 모델 추론 성능 비교
| 기능 #1 벤치마크                                         | 경과시간 | GPU 사용량 | 토큰 사용량 | 답변 품질<br>(주관적 1~5) | 타입                 |
| -------------------------------------------------- | ---- | ------- | ------ | ------------------ | -------------------- |
| Vertex ai api                                      | 5초   | x       | 2,653  | 5                  | api                  |
| google/gemma-2-2b-it                               | 39초  | 7.2GB   | 3,353  | 1.5                | huggingface_pipeline |
| MaziyarPanahi/OPEN-SOLAR-KO-10.7B-GGUF.Q4_K_M      | 146초 | 9.3GB   | 2,531  | 4                  | chat-ollama          |
| heegyu/EEVE-Korean-Instruct-10.8B-v1.0-GGUF.Q4_K_M | 134초 | 9.5GB   | 2,479  | 3                  | chat-ollama          |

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
| 평균 응답 시간 | 39초 | **11.5초** | 약 **73% 감소** |
| GPU 사용량 | 7.2GB | **5.1GB** | 약 **30% 감소** |

**예상 근거**:  
입력 길이만 30~40% 줄여도 추론 시간은 선형 감소.  
반복 요청을 캐싱하면 중복 호출 최소화 가능.

---

### 기능 #2. 공구 매력도 평가

- **병목 요소**: 설명/타이틀/가격/수량 등 모든 항목을 LLM으로 처리
- **최적화 전략**
  - `✔` 숫자/단순 조건은 rule-based 사전 필터 처리
  - `✔` 항목별 평가를 batch로 묶어 추론
  - `✔` 설명/타이틀만 요약적으로 전달
  - `✔` Prompt를 간결화하여 **불필요한 토큰 감소**

| 항목 | 기존 | 예상 수치 (최적화 후) | 개선 예상 |
|------|------|--------------------------|------------|
| 평균 응답 시간 | 18.1초 | **5.2초** | 약 **71% 감소** |
| GPU 사용량 | 4.6GB | **3.1GB** | 약 **33% 감소** |

**예상 근거**:  
숫자 판단을 LLM 없이 처리하고, batch 구성으로 호출 수 감소 → latency/자원 사용량 동시 개선.
출력 토큰을 줄여 TPOT(Time per Output Token) 감소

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
  - `✔` 대화 context는 **최근 2~3턴만 유지**
    - context 길이는 latency보다 VRAM에 더 큰 영향 → 모델 안정성 향상
  - `✔` **Function Calling 구조 + action 포함 응답**
    - UI 렌더링은 클라이언트가 처리 → 모델 응답 이후 작업 분산
  - `✔` **반복 intent 요청은 캐싱**으로 응답 속도 확보

| 항목 | 기존 | 예상 수치 (최적화 후) | 개선 예상 |
|------|------|--------------------------|------------|
| 평균 응답 시간 | 17.5초 | **4.1초** | 약 **77% 감소** |
| GPU 사용량 | 4.8GB | **2.8GB** | 약 **42% 감소** |

**예상 근거**:  
출력 토큰 수가 제한되므로 TPOT 감소, TTFT 단축 → 사용자 경험 향상.  
캐싱 및 UI 분리 설계는 전체 지연 시간의 40~60% 개선에 기여.

---

## 3. 종합 요약

| 기능 | 병목 요약 | 외적 최적화 전략 | 예상 응답 시간 개선 | 예상 GPU 메모리 개선 |
|------|-----------|-------------------|----------------------|-----------------------|
| 상품 요약 | 긴 입력, 반복 요약 | HTML 정제, 토큰 제한, 콘텐츠 해시 기반 캐싱 | **-70% 이상** | **-30% 이상** |
| 매력도 평가 | 과도한 항목별 추론 | Rule-based 분기, Batch 처리, 간결화된 프롬프트 | **-65~70%** | **-30~35%** |
| 채팅 모더레이션 | 모든 메시지 실시간 추론 | 사전 필터링, 단위 묶음 추론 | **-70~75%** | **-35~40%** |
| 챗봇 인터페이스 | 긴 context, 응답-UI 비동기 | 대화 context 최소화, action 분리, intent 캐싱 | **-75% 이상** | **-40% 이상** |

---

## 3.1 파일 구조

```plaintext
llm/gemma-2b/
├── README.md
├── requirements.txt
├── .env
├── data/
│   └── prompts/                   # 테스트용 입력 프롬프트
├── models/
│   └── gemma-2b/                  # 로컬 모델 저장 디렉토리
├── inference/
│   ├── run_summary.py             # 상품 정보 요약 (기능 1)
│   ├── run_attractiveness.py      # 공구 매력도 평가 (기능 2)
│   ├── run_moderation.py          # 채팅 모더레이션 (기능 3)
│   ├── run_chatbot.py             # 챗봇 인터페이스 (기능 4)
│   └── utils.py                   # 공통 유틸 (latency 측정 등)
├── optimization/
│   ├── tokenizer_trim.py          # 입력 토큰 정제
│   ├── cache_manager.py           # 콘텐츠 해시 기반 캐싱
│   ├── batching.py                # batch 처리 유틸
│   └── kv_cache_simulator.py      # KV 캐싱
├── benchmarks/
│   ├── latency_results.csv        # 지연 시간 측정 로그
│   ├── memory_usage.csv           # GPU 메모리 사용량 기록
│   └── evaluation_report.md       # 품질 평가 리포트
└── scripts/
    ├── crawl_html.py              # HTML 크롤러
    ├── analyze_tokens.py          # 토큰 수 분석기
    └── visualize_latency.py       # 성능 그래프 시각화

```


## 4. 결론

이번 산출물은 `google/gemma-2-2b-it` 모델 기반 추론 환경에서  
실제 기능별 병목을 분석하고, **모델을 변경하지 않은 채**  
**입력/출력 제어, 처리 구조 개선, 캐싱 전략 등 외적 최적화만으로**  
성능을 얼마나 개선할 수 있는지를 검토했습니다.

- **입력 길이 조절, 캐싱, KV 저장, batch inference** 등은  
  추론 지연 시간(latency), 사용자 체감 속도(TTFT), 처리량(throughput)을  
  효과적으로 개선할 수 있는 핵심 전략으로 확인됐습니다.
  
- 특히 **출력 토큰 수 제어**와 **stream 기반 출력**은  
  LLM 응답의 전체 구조를 바꾸지 않고도 **사용자 만족도에 직접적인 개선**을 가져올 수 있습니다.

### 결론적으로,

- 모델 교체 없이도 실서비스 기준 평균 **70% 이상의 응답 속도 단축**,  
  GPU 자원 사용은 **30~40% 이상 절감**이 **현실적으로 기대 가능**합니다.

- 이러한 외적 최적화 전략은 향후 더 크고 복잡한 모델을 도입하더라도  
  **스케일업 대응과 운영 효율성 확보의 기반이 될 수 있을거라고 기대합니다.**

