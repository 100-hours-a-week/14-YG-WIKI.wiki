# 1단계 - Big Bang 방식 수작업 배포 설계
## 목차

- [1. 인프라 개요](#1-인프라-개요)
- [2. 기술 스택 선정 이유](#2-기술-스택-선정-이유)
- [3. 아키텍처 다이어그램](#3-아키텍처-다이어그램)
- [4. GCP VM 인스턴스 설정](#4-gcp-vm-인스턴스-설정)
- [5. 상세 배포 절차](#5-상세-배포-절차)
- [6. 배포 검증 및 체크리스트](#6-배포-검증-및-체크리스트)
- [7. 운영 및 리소스 관리](#7-운영-및-리소스-관리)
- [8. 다운타임 대비 가상 시나리오](#8-다운타임-대비-가상-시나리오)
- [9. 트러블슈팅 사례 및 개선점](#9-트러블슈팅-사례-및-개선점)
- [10. 결론 및 다음 단계](#10-결론-및-다음-단계)
- [11. 현행 방식 평가 및 자동화 비교](#11-현행-방식-평가-및-자동화-비교)


## 1. 인프라 개요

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
| FastAPI | Spring 내부 호출 방식으로 계획됨 |

## 2. 기술 스택 선정 이유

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


## 3. 아키텍처 다이어그램

<img width="560" alt="1단계 아키텍처 다이어그램" src="https://github.com/user-attachments/assets/0ff67cc0-2974-4d29-b9f6-643816fb89cb" />


```
사용자
   │
   ▼
Nginx (80 포트)
 ├── 정적 파일: / → React index.html
 └── API 프록시: /api/* → Spring Boot (8080)
                             └── 내부 호출 (향후): FastAPI (가상)
```

## 4. GCP VM 인스턴스 설정

### 1. 인스턴스 생성 (Ubuntu 22.04, e2-medium, 고정 IP)
| 항목 | 값 |
|------|----|
| 머신 이미지 | Ubuntu 22.04 LTS |
| 머신 유형 | e2-medium (vCPU 2개, RAM 4GB) |
| 부트 디스크 | 20GB, 표준 지속 디스크 |
| 방화벽 | HTTP(80), HTTPS(443) 허용 체크 |
| 외부 IP | 고정 IP 설정 권장 |

> 💡 인스턴스 생성 후 **정적 외부 IP**로 고정해두면 IP 변경 없이 도메인 매핑 가능

---
### 2. 방화벽 설정 (HTTP, SSH, API, FastAPI 포트 열기)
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
### 3. SSH 키 등록 및 접속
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
### 4. 필수 패키지 설치 (`nginx`, `node`, `openjdk`, `pip`)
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
### 4-1. MySQL 설치 및 초기 설정
GCP VM에 MySQL 서버를 설치하고, 기본 설정을 진행합니다.

```bash
# MySQL APT Repository 추가
wget https://dev.mysql.com/get/mysql-apt-config_0.8.29-1_all.deb
sudo dpkg -i mysql-apt-config_0.8.29-1_all.deb
sudo apt update

# MySQL 서버 설치
sudo apt install mysql-server -y

# MySQL 서비스 상태 확인
sudo systemctl status mysql
```

MySQL 설치 후, 다음과 같은 초기 설정을 진행: 
1. mockdb 데이터베이스 생성
2. mockuser 계정 생성 및 권한 부여

```bash
sudo mysql -u root -p
```
```bash
-- mockdb 생성
CREATE DATABASE mockdb;

-- mockuser 생성 및 비밀번호 설정
CREATE USER 'mockuser'@'localhost' IDENTIFIED BY 'mockpassword';

-- mockuser에 mockdb 접근 권한 부여
GRANT ALL PRIVILEGES ON mockdb.* TO 'mockuser'@'localhost';

-- 권한 적용
FLUSH PRIVILEGES;
```

```bash
spring.datasource.url=jdbc:mysql://localhost:3306/mockdb
spring.datasource.username=mockuser
spring.datasource.password=mockpassword
spring.jpa.hibernate.ddl-auto=update
```

### 5. 도메인 연결 (`hellomello.site`, `api.hellomello.site`)
- `VPC > 외부 IP 주소`에서 **고정 IP로 예약**
- `Route53`이나 `Cloud DNS`를 통해 `A 레코드` 설정하여 연결

예:
```
hellomello.site       A   <고정 IP>
api.hellomello.site   A   <고정 IP>
```

## 5. 상세 배포 절차

### 배포 절차에 따른 플로우차트
![yg--1차-플로우차트_gcp](https://github.com/user-attachments/assets/649c4905-10d7-4b9c-8c38-a3156cb1aeb2)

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

### 배포 절차 설명서

```
[1] 로컬 빌드 → [2] 서버 업로드 → [3] 수동 실행 → [4] 로그 확인 및 검증
```

| 단계 | 내용 | 도구 | 시간 |
|------|------|------|------|
| React 빌드 | `npm run build` | VSCode | 1분 |
| Spring 빌드 | `./gradlew build` | VSCode | 2분 |
| 서버 배포 | `scp`, `nohup` | SSH, Termius | 3~5분 |
| 로그 확인 | `tail -f`, Chrome | - | 2분 |

### 수동 롤백 절차

문제 발생 시, 이전 버전으로 복구하기 위한 절차

1. 백업된 `.jar` 및 `dist/` 폴더 확인
    - 백업 위치 예시: `/backup/2025-04-21/spring-v1.jar`, `/backup/2025-04-21/react-v1/`

2. 백엔드 롤백
    ```bash
    pkill -f mock_backend.jar
    cp /backup/2025-04-21/spring-v1.jar ~/mock_backend.jar
    nohup java -jar mock_backend.jar > spring.log 2>&1 &
    ```

3. 프론트엔드 롤백
    ```bash
    rm -rf /var/www/react/*
    cp -r /backup/2025-04-21/react-v1/* /var/www/react/
    sudo chown -R www-data:www-data /var/www/react
    ```

4. FastAPI 롤백 (해당 시)
    ```bash
    pkill -f main.py
    cp /backup/2025-04-21/app-v1.whl .
    pip install ./app-v1.whl
    python main.py &
    ```

5. 롤백 후 정상 작동 확인 (React 메인, API 응답, AI 호출)
- React 메인 페이지 접속
- API 호출(/api/hello) 응답
- FastAPI 내부 호출(/predict) 응답


### 단계별 담당자 

단계 | 작업 내용 | 담당자 | 사용 도구 | 예상 소요 시간
-- | -- | -- | -- | --
1 | Spring Boot `.jar` 빌드 | 백엔드 담당자 (lucy, kane) | VSCode, Gradle (`./gradlew build`) | 약 2분
2 | React 정적 파일 빌드 (`dist/`) | 프론트엔드 담당자 (jina) | VSCode, Vite (`npm run build`) | 약 1분
3 | FastAPI `.whl` 빌드 및 실행 준비 | AI 담당자 (tony, millo) | Python, `setup.py`, pip | 약 1~2분
4 | `.jar`, `dist/`, `.whl` 파일 서버에 업로드 | 클라우드 담당자 (mello, sally) | Termius (SFTP), `scp` | 약 3~5분
5 | SSH 접속 및 기존 프로세스 종료 | 클라우드 담당자 (mello, sally) | SSH, `ps -ef`, `kill -9 PID` | 약 1분
6 | Spring / React / FastAPI 새 버전 실행 | 클라우드 담당자 (mello, sally) | `java -jar`, `python main.py`, `serve dist` | 약 2분
7 | 브라우저를 통해 정상 작동 확인 (UI & API) | 프론트/백엔드 담당자 (jina, lucy, kane) | Chrome, Postman 등 | 약 2~3분
8 | 로그 모니터링 및 에러 확인 | 클라우드 담당자 (mello, sally) | `tail -f`, `journalctl`, `spring.log` | 필요 시 진행


<p><strong>총 예상 소요 시간: 약 10~15분</strong></p>
<p><strong>서비스 중단 예상 시간: 약 3~5분</strong></p>
<p><em>(서버 재시작 타이밍 기준)</em></p>
<!-- notionvc: 4c629173-5b5d-4ed6-b3b4-f29fddd0e3b1 -->


## 6. 배포 검증 및 체크리스트

### 배포 검증 

| 항목 | 명령/방법 | 기대 결과 |
|------|-----------|-----------|
| React 화면 로딩 | 브라우저 접속 | 초기 페이지 출력 |
| API 응답 확인 | curl, 브라우저 → /api/hello | 응답 정상 |
| FastAPI 내부 응답 | Spring → FastAPI 호출 | HTTP 200 OK 예상 |
| 프록시 확인 | Network 탭 | 200 OK |
| 로그 확인 | `tail -f` | 에러 없음 |

### 배포 체크리스트

- [ ] React dist 생성
- [ ] Spring `.jar` 생성
- [ ]  AI 모듈 실행 준비 완료
- [ ]  GCP 서버 접속 및 SFTP 업로드 완료
- [ ] FastAPI 업로드
- [ ] 기존 프로세스 종료
- [ ] 새 프로세스 실행 
- [ ]  서비스 정상 작동 확인
    - [ ]  메인 페이지 접속
    - [ ]  로그인 기능 확인
    - [ ]  AI 기능 정상 응답 확인
- [ ] 로그 확인
- [ ] JS 콘솔 오류 없음

배포 전 백업 여부 확인
- [ ] Spring .jar 백업 완료 (/backup/날짜/)
- [ ] React dist 백업 완료
- [ ] FastAPI 모듈 백업 (.whl)
- [ ] 롤백 스크립트 경로 확인 


## 7. 운영 및 리소스 관리

| 항목 | 주기 | 명령 / 도구 | 비고 |
|------|------|-------------|------|
| VM 상태 점검 | 주간 | `htop`, `df -h`, GCP 콘솔 | 리소스 사용률 모니터링 |
| Spring 프로세스 확인 | 매일 | `ps -ef \| grep java` | 중복 실행 여부 확인 |
| Nginx 설정 적용 | 설정 변경 시 | `nginx -t && systemctl restart nginx` | 설정 오류 및 재시작 |
| 로그 확인 | 장애 발생 시 | `tail -f spring.log`, `journalctl` | 실시간 로그 및 시스템 로그 |
| 프론트 재배포 | 수시 | `scp`, `chown` | 빌드된 React 파일 업데이트 |
| DB 상태 점검 | 주간 | `systemctl status mysql` | 접속 테스트 포함 |
| 배포 버전 관리 | 빌드 시 | `.jar`, `dist`에 날짜/git hash 포함 | `CHANGELOG.md`에 수동 기록 |

## 8. 다운타임 대비 가상 시나리오
<blockquote>
<p>실제 서비스 배포 또는 재시작 시 일시적인 다운타임 발생이 예상되므로, 저트래픽 시간대를 기준으로 가상의 장애 시나리오를 구성하여 대응 훈련을 진행</p>
</blockquote>

항목 | 내용
-- | --
가상 시점 | 새벽 3시 (트래픽이 가장 적은 시간대)
시나리오 요약 | 정기 배포 중 Spring Boot .jar 실행 오류로 인해 백엔드 API가 응답하지 않음
사전 준비 | - 이전 `.jar`, `dist/`, `.whl` 버전 백업- 롤백 스크립트 작성- 공지사항 배너 준비
대응 단계 | 1. 배포 10분 전, 상단 공지로 알림2. .jar 배포 시 에러 발생 시, 즉시 롤백 스크립트 실행3. API 응답 상태 및 프론트 UI 재확인4. 로그로 원인 분석 후, 재배포 판단
사용 도구 | `tail -f spring.log`, `curl /api/hello`, `pkill`, `scp`, `nohup`, Postman
예상 복구 시간 | 약 5분 내 (롤백 즉시 가능하도록 백업 유지 시)
테스트 항목 | - React UI 정상 노출 여부- `/api/hello` API 200 응답- FastAPI `/predict` 연동 정상 여부
사후 조치 | - 장애 발생 시점 로그 저장- 원인 분석 후 팀원 회고- 문제 내용 Wiki에 기록 (트러블슈팅 섹션)

**알림 예시 문구 (서비스 페이지 공지사항)**
<blockquote>
<p>[정기 점검 안내]</p>
<p>오늘 03:00 ~ 03:10 사이에 서비스 배포로 인해 일부 기능 이용이 일시적으로 제한될 수 있습니다.</p>
<p>서비스 이용에 불편을 드려 죄송합니다.</p>
</blockquote>
<!-- notionvc: 3563999f-b048-4197-912b-f2412b948f2b -->

## 9. 트러블슈팅 사례 및 개선점 

| 문제 | 원인 | 해결 | 향후 방안 |
|------|------|------|------------|
| React 경로 깨짐 | vite base 미설정 | `base: "./"` 지정 | 빌드 전 base 경로 검증 |
| API 404 | proxy_pass 경로 오설정 | `/api/* → localhost:8080` 수정 | curl로 응답 테스트 자동화 |
| curl OK, 프론트 404 | Nginx와 vite 경로 불일치 | Nginx/vite 경로 재정비 | 경로 기반 응답 체크 |
| .map 오류 | API 응답 타입 불일치 | `Array.isArray()` 방어 | 응답 포맷 사전 검사 |
| 프록시 루프 | Nginx 설정 중복 | `try_files` 단순화 | `nginx -t` 자동 검사 포함 |
| 포트 충돌 | Spring 중복 실행 | 기존 프로세스 종료 | 실행 전 포트 점유 확인 |
| npm 실행 오류 | start 스크립트/의존성 누락 | `npm install`, start 지정 | `build` 전 의존성 체크 |

## 10. 결론 및 다음 단계

- 수작업은 초기에는 빠르지만, 장기적으로는 협업/유지보수 측면에서 비효율
- CI 파이프라인을 도입하여 자동화/표준화를 시작할 필요 있음

**2단계 목표**
- GitHub Actions로 자동 빌드/테스트
- Nginx 설정 자동 검사 (`nginx -t`)
- 기본 경로/API 응답 자동 확인

## 11. 현행 방식 평가 및 자동화 비교 

| 이유 | 설명 |
|------|------|
| 빠른 MVP 검증 | 기능 구현 → 즉시 배포 → 피드백 루프 단축 |
| 저빈도 배포 | 주 1~2회 수동 배포로도 충분 |
| 단일 담당자 구조 | 책임 명확화 용이 |

**한계**
- 실수 발생 가능성, 특정 담당자 의존도 증가, 다운타임 존재


### 추가 비교 자료: 수작업 vs 자동화

항목 | 수작업 배포 (Big Bang) | 자동화 배포 (CI/CD)
-- | -- | --
배포 방식 | 개발자가 수동으로 빌드 및 업로드 (SCP, SSH) | 커밋/PR 이벤트 기반 GitHub Actions 등으로 자동 수행
배포 주체 | 특정 담당자(클라우드 담당자)에 의존 | 누구나 merge하면 자동 배포 가능
빌드 과정 | 수동 빌드 (./gradlew build, npm run build) | 자동 빌드 (빌드 스크립트 포함된 워크플로우)
업로드 방식 | Termius(SFTP), SSH 명령어로 직접 복사 | GitHub Actions로 서버 전송 및 배포 자동화
오류 가능성 | 높은 편 (파일 누락, 경로 실수, 테스트 없이 배포 등) | 낮은 편 (테스트 후 배포, 커밋 기준 항상 최신 상태 유지)
배포 일관성 | 작업자에 따라 달라질 수 있음 | 항상 동일한 배포 프로세스 따름
협업 | 누가 배포할지 명확하지 않음 (특히 브랜치 많을 때) | GitFlow 기반 develop/main 브랜치 구분으로 역할 명확
다운타임 | 서버 중지 후 재시작 → 약 3~5분 발생 가능 | 롤링/무중단 배포 가능 (향후 적용 시)
유지보수성 | 지속 가능성 낮음 (작업자 의존) | 장기적으로 안정적이고 확장 가능


<!-- notionvc: 6afee6b1-5f94-4373-b637-f2a6d88ae097 -->
