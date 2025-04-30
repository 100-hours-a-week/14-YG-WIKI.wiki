### 1. 아키텍처 
<img width="1126" alt="image" src="https://github.com/user-attachments/assets/0a617028-6c80-474b-b85f-ac24e13a9dd3" />

### 2. 인프라 구성 요소

구성 요소 | 기술 스택 | 설명
-- | -- | --
컨테이너화 | Docker | 서비스 단위 배포
오케스트레이션 | Kubernetes (EKS/GKE) | Auto-scaling
부하 분산 | NGINX Ingress / AWS ALB | HTTP 라우팅
모델 서빙 | Ollama, HuggingFace | GPU 추론 서버
로그 | Loki or ELK | 요청/오류 로그
임베딩 저장소 | FAISS + S3 | 벡터 기반 검색용

### 3. 모니터링 대상 및 시각화 도구
<img width="1286" alt="image" src="https://github.com/user-attachments/assets/23f5a3f6-c2e7-471f-82c6-b7a6662380c2" />

항목 | 지표 | 도구
-- | -- | --
FastAPI 서버 | 응답시간, 에러율 | Prometheus + Grafana
LLM 서버 | 추론 시간, GPU 사용률 | DCGM + Prometheus
시스템 | CPU/메모리 | node-exporter
사용자 이벤트 | API 호출 수 | locust
로그 | 에러, 트래픽 | prometheus

> 주요 알림 조건:
> 
> 응답시간(P95)이 3초 이상
> 
> GPU 메모리 90% 초과
> 
> 5xx 에러율 > 2%

### 4. 간이 부하 테스트 결과 (시뮬레이션 기반)
<img width="462" alt="image" src="https://github.com/user-attachments/assets/314641ed-eb8d-4061-b358-9eea0cac3ff0" />

#### 시뮬레이션 시나리오
- 가상 사용자(VU) 수 50→100→200 단계별 증가

- 각 단계별 3분 유지, 총 9분 실행

- 가상의 “/health” 엔드포인트와 스텁된 “/api/test” 호출

- 단계별 Throughput 및 시스템 리소스 반응 검증

#### 대시보드 예시 해설
- Requests per Second: 부하 단계 전환 시점에 부드럽게 증가하는지 확인

- Latency (P95/P99): 사용자 체감 성능 기준 P95 < 200 ms, P99 < 500 ms 목표

- Error Rate: 에러 발생 없이 0% 유지

- CPU/Memory: 각 부하 단계에서 여유 자원 확인 (CPU < 60%, 메모리 < 50% 목표)



> 로직 개발 완료 후 첫 CI/CD 배포 시점에 이 환경을 활용해 간이 부하 테스트를 수행하고, 결과를 기반으로 최종 성능 튜닝 및 SLA 준수 여부를 검증할 예정입니다.


### 5. 설계의 확장성 기여
- Kubernetes 기반으로 수평 확장 가능
- API 서버와 LLM 서버 분리 → 모델 교체 유연
- Prometheus + AlertManager → 실시간 알림
- 기능 추가 시 모듈 단위로 독립 배포
- LLM 트래픽 증가 시 GPU 서버만 별도 확장 가능

--- 

LangChain 기반 멀티스텝 체인 & Agent 구조는 우리 서비스의 핵심 기능에 정확히 부합

모듈화된 FastAPI 서버 구조 + GPU LLM 서버 분리는 확장성과 유지보수성을 높임

모니터링 체계와 자동화된 배포/복구 전략을 갖춤으로써, 트래픽 증가, 모델 교체, 기능 추가 등에도 지속가능한 운영이 가능한 구조를 확보함