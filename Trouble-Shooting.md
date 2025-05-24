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

### **🔧 [트러블 제목 또는 요약]**

- 🗓️ 발생일: YYYY-MM-DD
- 🔗 관련 이슈: [#이슈번호 - 이슈 제목](이슈 URL)

---

## **🔙 Backend (BE)**

> Spring Boot, MySQL, S3 연동, 환경변수, 로그, 컨테이너, DB 연결 등
> 

### **🔧 [트러블 제목 또는 요약]**

- 🗓️ 발생일: YYYY-MM-DD
- 🔗 관련 이슈: [#이슈번호 - 이슈 제목](이슈 URL)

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