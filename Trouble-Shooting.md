# **🛠️ 트러블슈팅 모음**

이 문서는 공동구매 플랫폼 프로젝트 중 발생한 **기술적 문제 및 해결 과정**을 영역별로 정리한 문서입니다.

각 항목은 실제 해결된 이슈를 링크로 기록하며, 유지 보수 및 회고의 기준점으로 활용됩니다.

---

## **☁️ Cloud**

> 인프라, Docker, Ansible, 인증서, 배포 자동화, 로그 관리 등

### **`[Docker 컨테이너에서 /var/log/moongsan 로그가 생성되지 않음]`**

- 🗓️ 발생일: 2025-05-24  
- 🔗 관련 이슈: [#29 - 로그가 /var/log/moongsan 에 생성되지 않음](https://github.com/100-hours-a-week/14-YG-CLOUD/issues/29)
---

## **🧠 AI**

> OpenAI, Langsmith, GCP 인증, FastAPI, 프록시 등
> 

### **`[유효한 응답이 프론트까지 전달되지 않음]`**

- 🗓️ 발생일: 2025-05-12
- 🔗 관련 이슈: [AI - 쿠팡 크롤링 프록시 이슈 #10](https://github.com/100-hours-a-week/14-YG-AI/issues/10)
- 코멘트: 처음에는 크롤링에 사용하는 프록시의 네트워크 문제인 줄 알았는데, Spring 서버에서 30초가 넘는 요청을 차단하는 것이었음

---

## 🔙 Backend (BE)

> Spring Boot, MySQL, S3 연동, 환경변수, 로그, 컨테이너, DB 연결 등
> 

### 🔧 정렬 결과 불일치로 인한 다중 커서 도입

- 🗓️ 발생일: 2025-05-03
- 🔗 관련 이슈: [#145 - [Trouble Shooting] BE - GroupBuy/ 커서 도입 후 정렬 결과 불일치](https://github.com/100-hours-a-week/14-YG-BE/issues/145)

### 🔧 타입 변경을 통한 NPE 해결

- 🗓️ 발생일: 2025-05-11
- 🔗 관련 이슈: [#146 - [Trouble Shooting] BE - GroupBuy/ 인증 없이 상세 페이지 조회 시 NPE 발생](https://github.com/100-hours-a-week/14-YG-BE/issues/146)

### 🔧 레디스 TTL을 통한 게시글 중복 생성 해결

- 🗓️ 발생일: 2025-05-19
- 🔗 관련 이슈: [#147 - [Trouble Shooting] BE - GroupBuy/ 공구 게시글 중복 생성 요청 발생](https://github.com/100-hours-a-week/14-YG-BE/issues/147)

### 🔧 MYSQL와 FLYWAY 버전 불일치 해결

- 🗓️ 발생일: 2025-05-28
- 🔗 관련 이슈: [#148 - [Trouble Shooting] BE - MySQL/ Flyway와 MySQL 버전 불일치 문제 발생](https://github.com/100-hours-a-week/14-YG-BE/issues/148)

### 🔧 예외를 적용한 비동기 응답 처리

- 🗓️ 발생일: 2025-06-03
- 🔗 관련 이슈: [#149 - [Trouble Shooting] BE - 롱폴링 결과 없을 시 503 Service Unavailable 발생](https://github.com/100-hours-a-week/14-YG-BE/issues/149)

### 🔧 Spring Boot 버전을 반영한 prefix 적용

- 🗓️ 발생일: 2025-06-04
- 🔗 관련 이슈: [#150 - [Trouble Shooting] BE - 도커 환경에서 Redis 연결 실패](https://github.com/100-hours-a-week/14-YG-BE/issues/150)

### 🔧 OSIV 필터 부분 차단

- 🗓️ 발생일: 2025-06-09
- 🔗 관련 이슈: [#172 - [Trouble Shooting] BE - SSE 도입 후 DB 커넥션 고갈 문제](https://github.com/100-hours-a-week/14-YG-BE/issues/172)

### 🔧 Cache-aside 패턴 구현 및 ZSet 스코어 충돌 문제 해결

🗓️ 발생일: 2025-06-14  
🔗 관련 이슈: [#188 - [Trouble Shooting] BE - 레디스 캐싱 도입 후 채팅 메세지 커서 미작동 문제](https://github.com/100-hours-a-week/14-YG-BE/issues/188)

### 🔧 데브 서버(Docker) 환경에서 채팅 기능 미작동 

🗓️ 발생일: 2025-06-16  
🔗 관련 이슈: [#191 - [Trouble Shooting] BE - 로컬 정상·데브 서버(Docker) 환경 채팅 기능 미작동](https://github.com/100-hours-a-week/14-YG-BE/issues/191)

### 🔧 ZSet 스코어 충돌로 인한 캐시 누락 문제

🗓️ 발생일: 2025-06-23  
🔗 관련 이슈: [#191 - [Trouble Shooting] BE - Redis 캐싱 중복 및 누락 메시지 문제](https://github.com/100-hours-a-week/14-YG-BE/issues/226)

---

## **🖼️ Frontend (FE)**

> React, 정적 파일 서빙, CORS, 빌드 아티팩트, 도메인 연결 등
> 

### **🔧 [트러블 제목 또는 요약]**

- 🗓️ 발생일: YYYY-MM-DD
- 🔗 관련 이슈: [#이슈번호 - 이슈 제목](이슈 URL)

---

### **📌 사용 예시**

```md
## 🔙 Backend (BE)

### `로그가 /var/log/moongsan 에 생성되지 않음`
- 🗓️ 발생일: 2025-05-24
- 🔗 관련 이슈: [#29 - 로그가 /var/log/moongsan 에 생성되지 않음](https://github.com/orgs/100-hours-a-week/projects/144/views/2?pane=issue&itemId=112208867&issue=100-hours-a-week%7C14-YG-CLOUD%7C29)

### `Dockerfile 수정했는데 적용되지 않음`
- 🗓️ 발생일: 2025-05-24
- 🔗 관련 이슈: [#23 - Dockerfile 수정했는데 적용 안됨](https://github.com/orgs/100-hours-a-week/projects/144/views/2?pane=issue&itemId=112199158&issue=100-hours-a-week%7C14-YG-CLOUD%7C23)
```