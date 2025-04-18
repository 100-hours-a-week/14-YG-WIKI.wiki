### 기능 #1 url을 전달받아 해당 상품정보 요약
- 공고글 작성 페이지에서 상품정보가 들어있는 url을 받으면 상세 내용 입력칸에 상품정보를 요약해서 제공하는 기능

#### Model Architecture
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
- Tset : OpenAI gpt-4o-mini
- MVP :  GCP Vertex AI chat-bison@001 (테스트 중)
- After : 미정

<details>
<summary>서빙할 모델 서칭</summary>
> 조건 1. 무겁지 않으면서(현재 기준 임의 15GB 미만) 한글화 성능이 괜찮은 모델
## 모델 리스트
1. meta-llama/Llama-2-7b-chat-hf
파라미터: 7B

파일 크기: 약 13.7 GB (FP16) 
[허깅 페이스](https://huggingface.co/meta-llama/Llama-2-7b-chat-hf?utm_source=chatgpt.com)

대화 최적화: Llama‑2‑Chat 계열로 대화(use-case)용으로 튜닝됨 
[허깅 페이스](https://huggingface.co/meta-llama/Llama-2-7b-chat-hf?utm_source=chatgpt.com)

Function Calling: Hugging Face Inference API의 /chat/completions에서 함수 호출 지원 
[허깅 페이스](https://huggingface.co/docs/hugs/en/guides/function-calling?utm_source=chatgpt.com)
[허깅 페이스](https://huggingface.co/docs/inference-providers/en/tasks/chat-completion?utm_source=chatgpt.com)

2. kfkas/Llama-2-ko-7b-Chat
파라미터: 7B

파일 크기: 약 13.7 GB (FP16) 
[허깅 페이스](https://huggingface.co/kfkas/Llama-2-ko-7b-Chat?utm_source=chatgpt.com)

한국어 특화 Chat: 한국어 코퍼스로 추가 사전학습된 Chat 모델 
[허깅 페이스](https://huggingface.co/kfkas/Llama-2-ko-7b-Chat/tree/main?utm_source=chatgpt.com)

Function Calling: HF Inference API의 ChatCompletion 인터페이스에서 사용 가능 
[허깅 페이스](https://huggingface.co/docs/hugs/en/guides/function-calling?utm_source=chatgpt.com)
[허깅 페이스](https://huggingface.co/docs/inference-providers/en/tasks/chat-completion?utm_source=chatgpt.com)

3. beomi/Llama-2-ko-7b-Chat-q4f16_1
형식: 4비트 양자화(quantized) Chat 모델 
[허깅 페이스](https://huggingface.co/beomi/Llama-2-ko-7b-Chat-q4f16_1/tree/d6d86eac79dbb7a95be862b080e4d0c31597cebf?utm_source=chatgpt.com)

파일 크기: 4비트 포맷으로 약 4–8 GB 수준

Function Calling: HF Inference의 ChatCompletion 엔드포인트와 호환 
[허깅 페이스](https://huggingface.co/docs/hugs/en/guides/function-calling?utm_source=chatgpt.com)
[허깅 페이스](https://huggingface.co/docs/inference-providers/en/tasks/chat-completion?utm_source=chatgpt.com)

4. StarFox7/Llama-2-ko-7B-chat-gguf
형식: GGUF 양자화(quantized) Chat 모델

파일 크기: q4_0 3.9 GB, q5_1 5.2 GB, q8_0 7.2 GB 
[허깅 페이스](https://huggingface.co/StarFox7/Llama-2-ko-7B-chat-gguf?utm_source=chatgpt.com)

Function Calling: Hugging Face Inference ChatCompletion API에서 함수 호출 지원 
[허깅 페이스](https://huggingface.co/docs/hugs/en/guides/function-calling?utm_source=chatgpt.com)
[허깅 페이스](https://huggingface.co/docs/inference-providers/en/tasks/chat-completion?utm_source=chatgpt.com)

5. 24bean/Llama-2-ko-7B-Chat-GGUF
파라미터: 6.86B (Chat 전용)

파일 크기: q8_0 7.29 GB 
[허깅 페이스](https://huggingface.co/24bean/Llama-2-ko-7B-Chat-GGUF?utm_source=chatgpt.com)

Function Calling: Hugging Face Inference의 /chat/completions에서 사용 가능 
[허깅 페이스](https://huggingface.co/docs/hugs/en/guides/function-calling?utm_source=chatgpt.com)
</details>
