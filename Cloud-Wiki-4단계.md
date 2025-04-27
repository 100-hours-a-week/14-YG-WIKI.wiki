# 4단계 - Docker 컨테이너화 배포 설계

## 목차
- [1. Docker 도입 결정 및 범위](#1-docker-도입-결정-및-범위)
- [2. 컨테이너 배포 전략 설계](#2-컨테이너-배포-전략-설계)
- [3. 시스템 구성도 및 기술 명세](#3-시스템-구성도-및-기술-명세)
- [4. 제출 항목 정리](#4-제출-항목-정리)

---

## 1. Docker 도입 결정 및 범위

### ✅ 도입 배경

- 기존 수작업 배포 환경에서는 개발 환경과 운영 환경의 차이로 인해 오류가 자주 발생
- 운영 서버마다 의존성 설치 및 환경 설정 시간이 길고, 배포 실수가 잦았음
- 컨테이너화를 통해 서비스 환경의 **표준화, 일관성 확보, 배포 자동화 기반 마련**

### ✅ 도입 대상

| 구성 요소 | 컨테이너 여부 | 도입 이유 |
|------------|----------------|------------|
| Frontend (React) | ✅ | 정적 리소스 서빙용 Nginx + React 빌드 파일 포함 이미지로 배포 |
| Backend (Spring Boot) | ✅ | 빌드된 JAR을 실행하는 독립 컨테이너로 분리, 배포 및 실행 간결화 |
| AI (FastAPI) | ✅ | Python 의존성 문제 해결, `.whl` 기반 경량 컨테이너로 패키징 |
| DB (MySQL) | ❌ | GCP VM 내 독립 설치 유지 (데이터 지속성, 백업 및 스냅샷 활용 때문) |

---

## 2. 컨테이너 배포 전략 설계

### ✅ 이미지 빌드 및 관리

- **CI 단계에서 이미지 빌드 및 태깅**: 커밋 SHA 또는 태그 기반으로 이미지 버전 관리
- **GitHub Actions CI + DockerHub Registry 연동**
- 태깅 전략:
  - `fe:dev`, `fe:stage`, `fe:v1.0.0`
  - `be:latest`, `ai:feature-x`

### ✅ 서비스 간 연동 방식

- **단일 VM에서 Docker Compose 기반 서비스 구성**
- 내부 네트워크로 컨테이너 간 통신 (`backend` → `ai`, `frontend` → `backend`)
- 포트 매핑:
  - Nginx(React): 80
  - Spring Boot: 8080
  - FastAPI: 8000

### ✅ 개발 환경 vs 운영 환경 차이

| 항목 | 개발 환경 | 운영 환경 |
|------|------------|------------|
| 빌드 | 로컬 Dockerfile + Compose | GitHub Actions CI 자동 빌드
| 실행 | `docker-compose up` | 배포 서버에 이미지 pull + 컨테이너 실행
| 관리 | 직접 테스트 및 수정 | systemd 또는 shell script로 컨테이너 재시작 자동화

---

## 3. 시스템 구성도 및 기술 명세

### 멀티 버전 클라우드 아키텍처
<img src="https://github.com/user-attachments/assets/d8f41ffc-858f-40b4-9fba-f29e4181f46b" width="900">

### aws 버전 클라우드 아키텍처
<imag src = "https://github.com/user-attachments/assets/80805621-448a-45b0-acd4-50fb02077430" width="900">

### 컨테이너 구조 다이어그램 (예시 설명)

```
[ Host OS (GCP VM) ]
└── docker-compose
    ├── frontend (Nginx + React build)
    ├── backend (Spring Boot JAR)
    └── ai (FastAPI with .whl)
```

### ✅ Dockerfile 주요 구성 예시

#### Backend
```Dockerfile
FROM eclipse-temurin:17-jdk
COPY build/libs/app.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

#### Frontend
```Dockerfile
FROM node:18 as build
WORKDIR /app
COPY . .
RUN npm ci && npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
```

#### AI (FastAPI)
```Dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY dist/myai.whl ./
RUN pip install myai.whl
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### ✅ 환경변수 및 포트 정리

| 서비스 | 포트 | 주요 ENV | 설명 |
|---------|------|------------|------|
| frontend | 80 | - | Nginx default |
| backend | 8080 | DB_HOST, JWT_SECRET | 외부 DB 및 인증 연동 |
| ai | 8000 | MODEL_PATH | 모델 경로 지정 |

---

## 4. 제출 항목 정리

### 🔹 컨테이너 구조 다이어그램
- 단일 GCP VM 내 Docker Compose로 실행되는 frontend/backend/ai 구성
- 각 컨테이너는 독립 이미지 기반, 내부 브릿지 네트워크로 통신

#### 시퀀스 다이어그램
<img src="https://github.com/user-attachments/assets/60dc9662-ecf7-484d-bfac-8dfe77f76fe3" width="600">

### 🔹 Docker 도입 전략 설명서
- 환경 불일치 해소, 배포 시간 단축, 의존성 관리 표준화 등을 이유로 Docker 도입
- CI/CD 파이프라인과 연동하여 자동 빌드 및 배포 가능하도록 설계함
- Docker 이미지 태깅, 저장소 등록 방식 등도 전략적으로 정의

### 🔹 기술 구성 명세
- 각 서비스별 Dockerfile 구성
- 컨테이너별 포트 및 환경변수 정리
- 베이스 이미지, 빌드 경로 등 명확히 기술

### 🔹 추가 자료 (선택)
- `docker-compose.yml` 예제
- 리소스 할당 및 컨테이너별 제한 설정 (필요 시)
- 도입 전/후 프로세스 비교표

