# 4단계 - Docker 컨테이너화 배포 설계

## 목차
- [컨테이너 기반 배포 도입 배경 및 필요성](#컨테이너-기반-배포-도입-배경-및-필요성)
- [도커+jenkins 기반 컨테이너 배포 전략 설계](#도커+jenkins-기반-컨테이너-배포-전략-설계)
- [개발환경과 운영환경 컨테이너 활용 차이](#개발환경과-운영환경-컨테이너-활용-차이)
- [시스템 구성도 및 기술 명세](#시스템-구성도-및-기술-명세)

---
## 컨테이너 기반 배포 도입 배경 및 필요성
### 도커와 jenkins를 왜 도입했을까?
- 환경 불일치 : "로컬에서는 되는데 서버에서는 안돼요" 같은 현상이 빈번
- 배포 시간 과다 : 코드 변경 후 서버 환경 설정 or 재시작에 소요되는 시간 증가
- 의존성 충돌 : 여러 서비스가 동일 서버 내에서 라이브러리/버전 충돌 발생
- 롤백 불편 : 오류 발생 -> 이전 버전 복구 같은 절차가 복잡함
- 배포 자동화의 부재 : 코드 변경마다 사람이 수동 배포

### 도커 도입에 따른 기대효과는 어떨까?
항목 | 기대 효과 | 트레이드오프
-- | -- | --
환경 통일성 확보 | 모든 환경(Dev, Prod)이 동일한 컨테이너로 구동 | 초기 Dockerfile 설계 및 관리 필요
빠른 배포 및 롤백 | 이미지 교체로 수 초 단위 배포 가능 | 이미지 버전 관리 체계 필요
의존성 격리 | 컨테이너 단위로 독립된 실행 | 자원(CPU/RAM) 사용량 관리 필요
자동화 기반 확장성 | CI/CD 연계가 좋아짐 | CI/CD 파이프라인 구성 추가 필요

### jenkins 도입에 따른 기대 효과

항목 | 기대 효과 | 트레이드오프
-- | -- | --
배포 자동화 | 커밋 발생 → 자동 빌드 → 자동 배포 | Jenkins 서버 자체 운영 관리 필요
배포 표준화 | 동일한 빌드/배포 플로우 유지 | Jenkinsfile 표준화 관리 필요
다양한 제어 흐름 가능 | 수동 승인, 롤백, 조건 분기 등 제어 가능 | Jenkins Pipeline 학습/설계 비용 발생
인프라 연동 유연성 | AWS CLI, Docker CLI 모두 쉽게 통합 가능 | Credential 관리 주의 필요

---
## 도커+jenkins 기반 컨테이너 배포 전략 설계
### 컨테이너 이미지 빌드와 관리 전략 정리

항목 | 설계 내용 | 도입 이유 (트레이드오프 분석)
-- | -- | --
Dockerfile 작성 | 서비스별 Dockerfile 작성 | 표준화된 빌드 환경 확보 (초기 설계 필요)
이미지 관리 | Jenkins 빌드 → AWS ECR Push | 일관된 이미지 버전 관리 (CI/CD 구성 필요)
태깅 전략 | 서비스명-환경-버전 (web-prod-v1.0.0) | 버전별 롤백 가능 (태깅 실수 주의)
이미지 수명 관리 | ECR Lifecycle Policy (최신 5개 유지) | 저장 비용 절감, 오래된 이력 접근 불편 가능성

### 컨테이너 간 연동 및 네트워크 구성 전략

항목 | 설계 내용 | 도입 이유 (트레이드오프 분석)
-- | -- | --
네트워크 방식 | Docker Bridge Network 사용 | 네임스페이스 격리 가능 (외부 통신 주의)
연동 방식 | 컨테이너 이름 기반 통신 | IP 변경 문제 해결 (DNS 설정 필요)
포트 매핑 | 고정 포트 설정 (8081~8084) | 통신 일관성 유지 (포트 관리 필요)
서비스 디스커버리 | Dev: Compose 서비스명Prod: 고정 포트 | Dev 편의성 / Prod 보안성 강화

### 호스트 머신 자원 할당 전략

항목 | 설계 내용 | 도입 이유 (트레이드오프 분석)
-- | -- | --
CPU/Memory 제한 | 컨테이너별 리밋 설정 | 리소스 독점 방지 (성능 튜닝 필요)
노드 배치 전략 | Web, App, DB 서버 분리 | 장애 영향 최소화 (비용 상승 가능)
Dev/Prod 리소스 차별화 | Dev는 소형, Prod는 안정성 중심 스펙 선택 | 비용 절감 + 운영 안정성 균형

---
### Jenkins 기반 배포 자동화 흐름 설계
1. Github Push 트리거 발생
2. Jenkins 트리거 -> 파이프라인 실행
3. Docker Build 실행(Dockerfile)
4. AWS ECR(Docker hub) Push : 버전 태그를 포함하여야 함
5. 운영 서버에 SSH 접속하여 Docker Pull
6. 기존 컨테이너 종료 -> 새 컨테이너 기동(Blue/Green 배포 기준)
7. Health Check 후 트래픽 전환(수동 승인으로 기동 가능)

> 추가 흐름 :
> - 실패 시 자동 롤백
> - Slack이나 Discord 알림 연동 

---
## 개발환경과 운영환경 컨테이너 활용 차이

항목 | 개발환경 (Dev) | 운영환경 (Prod) | 트레이드오프
-- | -- | -- | --
배포 방법 | Docker Compose로 자동 배포 | Jenkins+Docker 명령어로 개별 배포 | Dev 빠른 테스트 / Prod 신뢰성 중심
네트워크 구성 | Compose Network 자동 생성 | EC2 수동 Network 구성 | 편의성 / 보안성
환경변수 관리 | .env 파일 | Jenkins 배포 시 -e 옵션 적용 | 개발 편의 / 운영 보안 강화
로그 관리 | Docker 기본 로깅 | CloudWatch + Docker log-driver 연동 | Dev 단순 / Prod 모니터링 강화

---
## 시스템 구성도 및 기술 명세

## 컨테이너 시스템 구조 다이어그램 (Mermaid)
```mermaid
flowchart LR
  GitHub["GitHub (Push 발생)"]
  Jenkins["Jenkins Server (CI/CD)"]
  ECR["AWS ECR (이미지 저장)"]
  ALB["ALB (로드밸런서)"]

  subgraph Web_Server
    WebNginx["Nginx"]
    NginxBlue["Web (Blue) :8081"]
    NginxGreen["Web (Green) :8082"]
  end

  subgraph App_Server
    AppNginx["Nginx"]
    AppBlue["App (Blue) :8083"]
    AppGreen["App (Green) :8084"]
    Kafka["Kafka"]
  end

  subgraph DB_Server
    MySQL["MySQL :3306"]
    Redis["Redis :6379"]
  end

  GitHub --> Jenkins
  Jenkins --> ECR
  Jenkins --> WebNginx
  Jenkins --> AppNginx

  ALB --> WebNginx
  ALB --> AppNginx

  WebNginx --> NginxBlue
  WebNginx --> NginxGreen

  Web_Server --> App_Server

  AppNginx --> AppBlue
  AppNginx --> AppGreen

  AppBlue --> Kafka
  AppGreen --> Kafka
  
  Kafka --> MySQL
  Kafka --> Redis
```

### 기술 명세 상세
항목 | 상세
-- | --
컨테이너 요소 | Web(Nginx), App(SpringBoot/FastAPI), DB(MySQL+Redis)
이미지 이름 | web-service, app-service, mysql-db, redis-cache
이미지 저장소 | AWS ECR
빌드 방식 | GitHub Actions 또는 Jenkins Build
네트워크 | Docker Bridge Network
환경변수 주입 | .env (Dev), Jenkins run 옵션 (Prod)
로그 수집 | CloudWatch Logs 연동 (운영환경)

### 환경 변수 관리 전략

| 구분 | 개발환경(Dev) | 운영환경(Prod) | 비고 |
|------|---------------|----------------|------|
| 관리 방법 | `.env` 파일 직접 관리 | Jenkins Pipeline `-e` 옵션 주입 또는 AWS SSM Parameter Store 연동 | 운영환경에서는 민감정보 별도 관리 권장 |
| 민감정보 처리 | 로컬 `.env`에 저장 | SSM Parameter Store 사용 / 직접 입력 불가 | DB 비밀번호, JWT Secret 등 |
| 파일 예시 | `.env.dev`, `.env.prod` 분리 관리 | 없음 (직접 주입 방식) | Dev/Prod 환경 격리 |
| 업데이트 방법 | 코드와 함께 커밋 | Jenkinsfile 수정 or Parameter 업데이트 | 운영환경 반영 절차 분리 필요 |

### 멀티 버전 클라우드 아키텍처
<img src="https://github.com/user-attachments/assets/d8f41ffc-858f-40b4-9fba-f29e4181f46b" width="900">

### aws 버전 클라우드 아키텍처
<img src = "https://github.com/user-attachments/assets/1a01b81b-37d6-4593-b4de-ec77e2e2db02" width="900">

