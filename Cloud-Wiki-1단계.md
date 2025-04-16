
# 1단계 - Big Bang 방식 수작업 배포 설계

## 목차
- [인프라 개요](#인프라-개요)
- [기술 스택 선정 이유](#기술-스택-선정-이유)
- [아키텍처 다이어그램](#아키텍처-다이어그램)
- [GCP VM 인스턴스 설정](#-gcp-vm-인스턴스-설정)
- [상세 배포 절차](#상세-배포-절차)
- [배포 검증 절차](#배포-검증-절차)
- [운영 및 리소스 관리](#운영-및-리소스-관리)
- [트러블슈팅 사례 및 개선점](#트러블슈팅-사례-및-개선점)
- [결론 및 다음 단계](#결론-및-다음-단계)
- [현행 배포 방식 분석](#현행-배포-방식-분석)
- [배포 절차 설명서](#배포-절차-설명서)
- [배포 체크리스트](#배포-체크리스트)
- [추가 비교 자료: 수작업 vs 자동화](#추가-비교-자료-수작업-vs-자동화)
---

## 인프라 개요

### 레포지토리 링크(Mock)

| 레포지토리 | 설명 |
|------------|------|
| [mock_frontend](https://github.com/lunghyun/mock_frontend) | Vite 기반 React 프론트엔드 |
| [mock_backend](https://github.com/lunghyun/mock_backend) | Spring Boot 기반 백엔드 API 서버 |

### 인프라 구성 정보
| 항목 | 설명 |
|------|------|
| Cloud Provider | GCP (asia-northeast3) |
| 인스턴스 | Ubuntu 22.04, e2-medium |
| 배포 방식 | 수작업(Big Bang) |
| 구성 요소 | React (Vite), Spring Boot, Nginx, MySQL |
| FastAPI | Spring에서 내부 호출 |

---

## 기술 스택 선정 이유

---

### 1. Cloud Provider: **GCP (asia-northeast3)**

| 항목 | 이유 |
|------|------|
| **GCP** | - Google Cloud는 학생 및 개발자에게 $300 크레딧을 제공하여 **비용 없이 테스트 가능한 환경** 제공<br>- GCP 콘솔은 UI가 직관적이고 실시간 리소스 시각화가 뛰어나, **인프라 관리 학습용으로 적합**<br>- `Cloud Shell`, `gcloud CLI`, `IAM`, `VPC 설정`이 AWS에 비해 단순하여 MVP 초기 설계에 유리 |
| **asia-northeast3 (서울 리전)** | - **대한민국 내 사용자 대상 지연(Latency)** 최소화를 위해 서울 리전 선택<br>- 실제 측정 시 서울 리전은 미국 리전 대비 평균 **RTT(Round Trip Time)가 150~200ms 이상 낮음**<br>- 타 리전 대비 GCP 서울 리전의 VM, Cloud SQL, Load Balancer 지연이 적고, **HTTP 응답 속도가 30~40% 향상**됨 |

> 참고: [GCP 리전별 응답 속도](https://cloud.google.com/about/locations)

---

### 2. 인스턴스 타입: **Ubuntu 22.04, e2-medium**

| 항목 | 이유 |
|------|------|
| **Ubuntu 22.04 LTS** | - LTS(Long Term Support) 버전으로 **보안 패치 및 안정성 보장**<br>- `apt` 패키지 매니저를 통한 패키지 설치가 간편하고, 공식 문서나 커뮤니티가 풍부하여 장애 대응이 쉬움<br>- 다양한 실무 환경에서 표준적으로 사용되며, Nginx/Java/Python/MySQL 등 주요 오픈소스와 호환성 우수 |
| **e2-medium (vCPU 2, RAM 4GB)** | - **MVP용 서비스**로 가성비 중심의 리소스 구성 선택<br>- Java(Spring Boot) + React + MySQL 운영에 **무리가 없는 최소 스펙**<br>- 프리티어 초과 후에도 상대적으로 요금이 저렴하며, 테스트 환경으로는 최적 |

---

### 3. 배포 방식: **수작업(Big Bang)**

| 항목 | 이유 |
|------|------|
| **Big Bang 방식** | ### 3. 배포 방식: **수작업(Big Bang)**

| 항목 | 이유 |
|------|------|
| **Big Bang 방식** | - 초기 단계에서는 **MVP 검증 및 기능 테스트**가 우선이며, **빠른 배포와 피드백 수렴**이 중요함<br>- 현재 인프라는 단일 VM 기반으로 단순한 구조이며, 배포 담당자가 고정되어 있어 **수작업으로도 안정적인 관리 가능**<br>- CI/CD 도입을 위한 도구 학습과 설정에는 시간이 소요되므로, **단기적인 효율성을 위해 수작업 방식 우선 적용**<br>- 주 1~2회 수준의 저빈도 배포, 복잡한 협업이 요구되지 않는 환경에서 **비용과 리소스를 절감**할 수 있는 방식 |

---

### 4. 구성 요소 선정

#### Nginx

| 항목 | 이유 |
|------|------|
| **Nginx** | - React의 정적 자산을 빠르게 서빙 가능하며, `/api/*` 경로에 대해 Spring Boot로 프록시 처리 가능<br>- `try_files`와 `proxy_pass` 설정으로 SPA 라우팅 + 백엔드 프록시 처리를 **단일 서버에서 모두 처리 가능**<br>- 리소스 사용이 적고, 동시 접속 처리 성능이 뛰어나며, <br>**Netcraft 기준 웹 서버 점유율 1위 (2024년 기준 43.6%)**<br>- 공식 문서, 예제, StackOverflow 사례가 매우 많아 장애 대응이 빠르고, **팀 전체가 빠르게 숙지 가능** |

#### MySQL

| 항목 | 이유 |
|------|------|
| **MySQL** | - 전통적인 RDBMS로, Spring Boot와의 연동(JPA, JDBC)이 매우 원활<br>- `Entity 관계`, `조회 쿼리`, `정렬`, `검색 필터링` 등 **관계형 모델링이 필요한 서비스 구조에 적합**<br>- GCP Cloud SQL로의 확장성 보장<br>- PostgreSQL에 비해 메모리 사용량이 적고, 실습 환경에서 빠르게 구동 가능<br>- 학습 곡선이 낮고, 팀원 대부분이 **기초적인 SQL 및 MySQL 운영 경험 보유** |

---

## 아키텍처 다이어그램
<img width="721" alt="1단계 아키텍처 다이어그램" src="https://github.com/user-attachments/assets/76dd5f49-aa17-4c22-86cc-aa781feb0fbf" />

```
사용자
   │
   ▼
Nginx (80 포트)
 ├── 정적 파일: / → React index.html
 └── API 프록시: /api/* → Spring Boot (8080)
                             └── 내부 호출 (향후): FastAPI (가상)
```

---

## GCP VM 인스턴스 설정

### 1. GCP 인스턴스 생성

| 항목 | 값 |
|------|----|
| 머신 이미지 | Ubuntu 22.04 LTS |
| 머신 유형 | e2-medium (vCPU 2개, RAM 4GB) |
| 부트 디스크 | 20GB, 표준 지속 디스크 |
| 방화벽 | HTTP(80), HTTPS(443) 허용 체크 |
| 외부 IP | 고정 IP 설정 권장 |

> 💡 인스턴스 생성 후 **정적 외부 IP**로 고정해두면 IP 변경 없이 도메인 매핑 가능

---

### 2. 방화벽 규칙 추가

`VPC 네트워크 > 방화벽 규칙` 메뉴에서 아래 규칙을 추가:

| 이름 | 포트 | 프로토콜 | 대상 |
|------|------|-----------|------|
| allow-http | 80 | TCP | 모든 인스턴스 |
| allow-backend | 8080 | TCP | 백엔드 API용 |
| allow-fastapi | 5000 | TCP | (FastAPI 예정 포트) |
| allow-ssh | 22 | TCP | 관리용 SSH 접속 |

```bash
# CLI 예시
gcloud compute firewall-rules create allow-http \
    --allow tcp:80 --source-ranges=0.0.0.0/0 --target-tags=http-server
```

---

### 3. SSH 키 설정 및 접속

- GCP Console > 인스턴스 상세 > "SSH 키" 항목에 로컬 public key 등록
- 또는 웹 SSH로 바로 접속 가능

#### 로컬에서 SSH 키 생성 (없을 경우)
```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
# 기본 저장 위치: ~/.ssh/id_rsa
# 생성된 공개 키 확인:
cat ~/.ssh/id_rsa.pub
```
#### GCP에 SSH 키 등록
	1.	GCP Console → [Compute Engine] → [VM 인스턴스] → 해당 인스턴스 클릭
	2.	하단 “SSH 인증 키” 항목에서
→ ~/.ssh/id_rsa.pub 내용 전체를 복사하여 붙여넣기
	3.	저장 후 인스턴스 우측 상단 “연결 정보”에서 등록된 사용자 확인 가능

#### SSH 접속 예시
```bash
ssh -i ~/.ssh/id_rsa <USERNAME>@<EXTERNAL_IP>
```
> 💡 예시: ssh -i ~/.ssh/id_rsa lsh@34.xxx.xxx.xxx<br/>
> 주의: 사용자명 <USERNAME>은 id_rsa.pub의 주석 또는 GCP 등록 항목 기준으로 설정됨

---

### 4. 필수 패키지 설치

```bash
# 기본 유틸리티
sudo apt update && sudo apt install -y \
    nginx git curl unzip ufw \
    python3 python3-pip \
    openjdk-17-jdk

# Node.js & npm 설치 (React용)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
```

---

### 5. 고정 IP 및 도메인 연결 (선택)

- `VPC > 외부 IP 주소`에서 **고정 IP로 예약**
- `Route53`이나 `Cloud DNS`를 통해 `A 레코드` 설정하여 연결

예:
```
hellomello.site       A   <고정 IP>
api.hellomello.site   A   <고정 IP>
```
---

## 상세 배포 절차

### 1. VM 세팅 및 포트 열기
```bash
# 포트: 80, 8080 오픈
ssh lsh@<EXTERNAL_IP>
```

### 2. Nginx 설치 및 설정
```bash
sudo apt update && sudo apt install nginx -y
sudo vi /etc/nginx/sites-available/default
```

### Nginx 설정 예시
```nginx
server {
    listen 80;
    server_name _;

    root /var/www/react;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        add_header Access-Control-Allow-Origin *;
        add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
        add_header Access-Control-Allow-Headers "*";
    }
}
```

```bash
sudo nginx -t && sudo systemctl restart nginx
```

### 3. React 빌드 및 업로드
```bash
cd mock_frontend
npm install && npm run build
scp -r dist/* lsh@<EXTERNAL_IP>:/tmp/react

ssh lsh@<EXTERNAL_IP>
sudo mkdir -p /var/www/react
sudo cp -r /tmp/react/* /var/www/react/
sudo chown -R www-data:www-data /var/www/react
```

**vite.config.ts 설정**:
```ts
base: "./"
```

### 4. Spring Boot 실행
```bash
scp mock_backend.jar lsh@<EXTERNAL_IP>:~/
nohup java -jar mock_backend.jar > spring.log 2>&1 &
```

### 5. (가상) FastAPI 구성 시나리오
- 별도 5000 포트에서 구동
- Spring Boot가 내부 HTTP 호출 (ex: `/predict`, `/summary`)
- 클라이언트는 오직 Spring Boot를 통해서만 간접 접근

---

## 배포 검증 절차

| 항목 | 명령/방법 | 기대 결과 |
|------|-----------|-----------|
| React 화면 로딩 | 브라우저 접속 | 초기 페이지 출력 |
| API 응답 확인 | curl, 브라우저 → /api/hello | 응답 정상 |
| JS 콘솔 오류 확인 | F12 콘솔 | `.map` 오류 없음 |
| 프록시 정상 작동 | Network 탭 → /api/* 요청 | 200 OK |
| FastAPI 응답 테스트 (가상) | Spring → FastAPI 호출 | 내부 5000 포트 응답 수신 |
| Nginx 상태 확인 | `systemctl status nginx` | active |
| Spring 로그 확인 | `tail -f spring.log` | 오류 없음 |

---
## 🧩 서비스 구성 요소 명세

### 🔹 주요 구성 요소

| 구성 요소         | 설명                                          | 포트     | 디렉토리 위치                   |
|------------------|-----------------------------------------------|----------|----------------------------------|
| **Nginx**        | 정적 파일 서빙 및 API 리버스 프록시 처리       | 80       | `/etc/nginx/`, `/var/www/react/` |
| **React (Vite)** | 사용자 프론트엔드 정적 페이지                  | -        | `/var/www/react/`                |
| **Spring Boot**  | 백엔드 애플리케이션, 클라이언트의 API 요청 처리 | 8080     | `~/mock_backend.jar`             |
| **FastAPI** *(가상)* | 향후 Spring에서 내부 호출로 연동될 AI API 서버 | 5000     | `/home/user/ai-api/`             |
| **MySQL**        | 관계형 데이터베이스                           | 3306     | `/var/lib/mysql/`                |

---

### 🔹 배포 전후 흐름도 (단일 VM 기준)

```plaintext
[사용자 브라우저]
       │
       ▼
[Nginx:80]
 ├── "/"        → React 정적 파일 (index.html)
 └── "/api/*"   → Spring Boot:8080
                   └── 내부 HTTP 요청 → FastAPI:5000 (가상)
```
---
### 📦 리소스 상세 구성표

| 범주         | 자원 항목            | 사양 / 설정                                 | 목적 및 비고                                |
|--------------|----------------------|----------------------------------------------|---------------------------------------------|
| **VM**       | GCP e2-medium        | vCPU 2, RAM 4GB, Ubuntu 22.04 LTS            | GCP에서 제공하는 기본 가성비 테스트 인스턴스 |
| **디스크**   | 부트 디스크 (표준)   | 20GB, 표준 지속 디스크                      | OS 및 애플리케이션 배포 공간                |
| **네트워크** | VPC 네트워크         | 기본 VPC + 방화벽 규칙 (80, 8080, 5000, 22) | 서비스 접근 및 SSH 접속을 위한 포트 개방    |
| **DB**       | MySQL                | 로컬 설치형, 기본 포트(3306)                | Spring 연동 테스트용 데이터베이스           |
| **도메인**   | 고정 외부 IP (옵션)  | hellomello.site / api.hellomello.site        | 도메인 연결 시 A 레코드 설정                |
| **보안**     | SSH 공개키 인증 방식 | 사용자 로컬 공개키 등록                     | 팀원별 접근 제어                             |

---

### ⚙️ 배포 및 운영 도구 요약

| 목적               | 도구 / 명령어                                      | 비고                                |
|--------------------|----------------------------------------------------|-------------------------------------|
| 서버 패키지 설치   | `apt update && apt install ...`                   | nginx, nodejs, python, openjdk 등 설치 |
| 프론트 빌드        | `npm run build`                                    | React 정적 파일 생성                |
| 프론트 업로드      | `scp -r dist/* 사용자@IP:/tmp/react`              | GCP 인스턴스로 빌드 파일 전송      |
| 프론트 배포 경로   | `sudo cp -r /tmp/react/* /var/www/react/`         | nginx 정적 파일 경로로 복사        |
| 백엔드 빌드       | './gradlew clean build'                          | jar 파일 생성
| 백엔드 업로드      | `scp mock_backend.jar 사용자@IP:~/`               | jar 파일 전송                       |
| 백엔드 실행        | `nohup java -jar mock_backend.jar &`              | Spring Boot 백그라운드 실행        |
| 백엔드 중지        | `ps -ef | grep java`, `kill -9 [PID]`             | 실행 중인 프로세스 종료            |
| Nginx 설정 및 적용 | `/etc/nginx/sites-available/default`, `nginx -t`  | 리버스 프록시 설정 및 재시작        |
| 로그 확인          | `tail -f spring.log`, `journalctl -xe`            | 실시간 로그 확인                    |
| 프로세스 확인      | `netstat -tulnp`, `ps -ef`                         | 포트 충돌 또는 다중 실행 점검       |
---
## 운영 및 리소스 관리

| 항목 | 주기 | 명령 또는 절차 |
|------|------|----------------|
| Spring 프로세스 확인 | 매일 | `ps -ef | grep java` |
| Nginx 재시작 | 설정 변경 시 | `sudo nginx -t && systemctl restart nginx` |
| React 변경 시 재배포 | 수시 | `scp + chown` |
| 로그 확인 | 장애 발생 시 | `tail -f spring.log` |
| GCP VM 상태 점검 | 주간 | GCP 콘솔, `htop`, `df -h` |
| MySQL 상태 확인 | 주간 | `systemctl status mysql`, DB 접속 테스트 |

### 배포 버전 관리
- `.jar` 또는 `dist` 파일에 **날짜 또는 git hash** 포함
  - 예: `mock_backend-20240416-abc123.jar`
- 빌드 기록은 수동으로 `CHANGELOG.md` 또는 Wiki에 기록
---

## 트러블슈팅 사례 및 개선점

| 문제 | 발생 상황 및 원인 | 해결 방법 | 향후 개선 방향 |
|------|------------------|-------------|----------------|
| React 화면이 표시되지 않음 | - Vite로 빌드한 정적 파일이 root 경로를 기준으로 설정됨<br>- 기본 `base: "/"` 설정으로 인해 상대 경로가 깨짐 | vite.config.ts에 `base: "./"` 설정 | CI에서 base 경로 설정 누락 여부 사전 검증 스크립트 적용 |
| `/api` 요청 시 404 오류 발생 | - Nginx의 `proxy_pass`에 `/`가 붙어 잘못된 요청 경로 생성 | `proxy_pass http://localhost:8080;` 설정 | CI에서 API 경로 테스트 추가 (ex: curl 로 `/api/hello` 응답 확인) |
| curl은 OK, 프론트에서는 404 오류 | - React의 상대 경로 설정과 Nginx proxy 설정 불일치 | vite base 설정 및 Nginx 프록시 경로 재점검 | 브라우저 자동 테는 생략, 경로 기반 API 응답 체크로 대체 |
| `.map` 오류 | - API 응답이 배열이 아닐 경우 발생 | `Array.isArray()`로 프론트에서 방어 처리 | CI에서 백엔드 `/api/users` 등 응답 타입 샘플 검사 |
| 프록시 루프 오류 | - Nginx의 try_files + root 중복 설정 | 설정 단순화 (`try_files $uri $uri/ /index.html;`) | Nginx 설정 테스트 포함 예정 (`nginx -t` 자동 검사) |
| API가 여러 번 실행되어 포트 충돌 발생 | - 기존 Spring Boot 프로세스가 종료되지 않은 채로 `nohup java -jar ...` 명령을 반복 실행 | 동일 포트(8080)에 여러 프로세스가 바인딩되어 충돌 발생 | CI 전 수동 배포 시 `ps -ef | grep java` 확인 후, `kill -9 <PID>`로 기존 프로세스 종료 명시 |
| `npm start` 실행 오류 | - package.json의 `"start"` 스크립트가 누락되었거나 잘못 지정됨<br>- 또는 의존성 설치 누락 (node_modules 없음) | - `npm install` 실행 후 확인<br>- `package.json` 내 `"start": "vite"` 등 정확한 명령어 지정 필요 | CI에서 `npm run build` 실행 전 `npm install` 및 `npm start` 스크립트 존재 여부 자동 체크 |
---

## 결론 및 다음 단계

Big Bang 방식의 수작업 배포는 다음과 같은 문제점을 가지고 있음:

| 문제 | 설명 | CI 기반 대응 전략 |
|------|------|------------------|
| 수동 작업 반복 | 명령어 오타, 경로 누락 등 수동 실수 발생 가능 | GitHub Actions로 `빌드 + 테스트 + 경로 검증` 자동화 |
| 테스트 생략 | 배포 전 테스트 미흡으로 런타임 오류 발생 | 백엔드 API 응답 테스트, 프론트 기본 페이지 접근 체크 포함 |
| 협업 불가 | 특정 담당자에 의존한 배포 구조 | 누구나 GitHub PR 후 빌드 테스트 확인 가능 구조 전환 |

---

## 2단계 전환 목표

| 항목 | 설명 |
|------|------|
| **CI 도입** | GitHub Actions로 빌드 및 주요 API 응답 테스트 자동화 |
| **경로/포트 검증** | `/api/hello`, `/` 등의 응답 상태 자동 확인 |
| **Nginx 설정 유효성 검사** | `nginx -t` 명령을 통해 설정 오류 여부 자동 확인 |
| **API 형식 검증** | API 응답이 배열인지 기본 포맷 검증 (ex: users 목록) |

> 📌 **2단계의 핵심은 배포 전 자동 점검을 통해 오류를 줄이고, 협업 가능한 테스트 기반 배포 흐름을 만드는 것입니다.**
---

## 현행 배포 방식 분석

### 1. 왜 이 설계가 필요한가?

- 소규모 MVP 단계에서 배포 빈도가 낮고, 배포 책임자가 명확히 정해져 있어 수작업 배포로도 관리 가능
- 초기 단계에서는 빠른 기능 테스트와 피드백 수렴이 중요하며, 자동화 도구 도입에 소요되는 시간과 학습 비용을 줄이기 위해 수작업 방식 선택
- 주로 메인 페이지, 공구 상세 페이지, 로그인 기능 등 단순한 기능 중심
- 주 1~2회 배포로 충분하고 다운타임도 큰 문제가 되지 않음
- 빠른 기능 테스트와 피드백 수렴이 핵심이며, 복잡한 자동화는 아직 불필요
- **비용 절감 목적**으로 수작업 방식이 유리함

### 2. 수작업 배포로 인한 한계

| 항목 | 설명 |
|------|------|
| 오류 가능성 | 파일 누락, 경로 실수, 덮어쓰기 누락 |
| 담당자 의존성 | 특정 클라우드 담당자에게 종속됨 |
| 다운타임 | 서버 재시작 시 약 3~5분 중단 발생 |
| 확장성 부족 | 사용자 증가 시 무중단 배포 어려움 |
| 유지보수성 | 장기적으로 비효율적인 구조 |

---

## 배포 절차 설명서

```
[배포 시작]
   ↓
[1. 로컬 빌드]
 ├─ React 정적 파일 빌드 (npm run build)
 └─ Spring Boot JAR 빌드 (./gradlew build)

   ↓
[2. GCP 서버에 파일 업로드]
 ├─ React dist → /var/www/react
 └─ Spring .jar → 홈 디렉토리
    (FastAPI: requirements.txt + main.py 업로드도 고려)

   ↓
[3. 서버 측 수동 작업]
 ├─ 기존 프로세스 종료 (ps -ef | kill)
 ├─ React 정적 파일 복사 (scp → nginx root)
 ├─ Spring Boot 실행 (nohup java -jar ...)
 └─ (FastAPI 실행: python main.py)

   ↓
[4. 서비스 확인]
 ├─ 브라우저 접속 (IP 또는 도메인)
 ├─ /api/* 프록시 정상 작동 확인
 └─ JS 콘솔 에러 확인 (.map 오류 등)

   ↓
[5. 로그 확인 및 마무리]
 ├─ tail -f spring.log
 ├─ systemctl status nginx
 └─ 필요 시 재시작 (sudo systemctl restart nginx)
```

| 단계 | 작업 내용 | 담당자 | 사용 도구 | 예상 소요 시간 |
| --- | --- | --- | --- | --- |
| 1 | Spring Boot `.jar` 빌드 | 클라우드 담당자 | VSCode, Gradle | 2분 |
| 2 | React 정적 파일 빌드 | 클라우드 담당자 | VSCode, Vite | 1분 |
| 3 | FastAPI 실행 준비 | 클라우드 담당자 | pip, VSCode | 1분 |
| 4 | `.jar`, `dist`, `AI 파일` 업로드 | 클라우드 담당자 | Termius (SFTP) | 3~5분 |
| 5 | 기존 프로세스 종료 | 클라우드 담당자 | SSH (`kill -9 PID`) | 1분 |
| 6 | 새로운 버전 실행 | 클라우드 담당자 | `java -jar`, `python main.py`, `serve dist` | 2분 |
| 7 | 브라우저 통해 정상 확인 | 클라우드 담당자 | Chrome, Postman 등 | 2~3분 |
| 8 | 로그 확인 | 클라우드 담당자 | `tail -f`, `journalctl` | 필요 시 |

**총 소요 시간:** 약 10~15분  
**서비스 중단 시간:** 약 3~5분 (서버 재시작 기준)

### 역할 분담
| 역할 | 담당자 | 책임 |
|------|--------|------|
| 프론트 빌드 | Jina | React 빌드 및 업로드 준비 |
| 백엔드 빌드 | Kane, Sally | Spring Boot 빌드 및 `.jar` 전달 |
| 배포 및 실행 | sally | VM 접속, 파일 배포, Nginx 설정 |
| 최종 검증 | mello | 브라우저, Postman 테스트 수행 |

### 배포 시점
- 기본적으로 **주 2회 수동 배포**를 원칙으로 함
- 긴급 수정 사항이 있을 경우, QA 승인 후 수시 배포 가능

### 비상 대응 절차
- `.jar.bak`, `dist.bak` 등의 백업 파일 유지
- 오류 발생 시 즉시 기존 프로세스 재기동
- `systemctl restart nginx`, `kill -9`, `nohup` 등으로 수동 복구
---

## 배포 체크리스트

- [ ] Spring Boot `.jar` 빌드 완료
- [ ] React `dist` 폴더 생성 완료
- [ ] FastAPI 실행 준비 완료
- [ ] GCP 서버에 SFTP 업로드 완료
- [ ] 기존 프로세스 종료됨
- [ ] 새 프로세스 실행 완료
  - [ ] `java -jar`
  - [ ] `serve -s dist` or `/var/www/html` 복사
  - [ ] `python main.py`
- [ ] 메인 페이지 및 로그인 동작 확인
- [ ] AI 기능 응답 확인
- [ ] 에러 로그 확인 완료

---

## 추가 비교 자료: 수작업 vs 자동화

| 항목 | 수작업 배포 | 자동화 배포 (CI/CD) |
|------|--------------|---------------------|
| 배포 방식 | 수동 빌드 및 업로드 | 커밋/PR 이벤트로 자동 |
| 배포 주체 | 특정 담당자 | 누구나 PR/Merge 가능 |
| 빌드 과정 | 수동 빌드 | 자동 빌드 스크립트 |
| 업로드 방식 | SCP/SFTP | GitHub Actions 또는 CD |
| 오류 가능성 | 높음 | 낮음 |
| 일관성 | 작업자 따라 상이 | 항상 동일 |
| 협업 | 책임 불명확 | GitFlow 기준 역할 명확 |
| 다운타임 | 중단 → 재시작 방식 | 롤링 배포 가능 |
| 유지보수성 | 작업자 종속 | 확장성 우수 |