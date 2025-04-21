# 3단계 - CD(지속적 배포) 파이프라인 설계

## 목차
- [1. CD 적용 범위 및 브랜치 전략](#1-cd-적용-범위-및-브랜치-전략)
- [2. 배포 전략 비교 및 선택 이유](#2-배포-전략-비교-및-선택-이유)
- [3. CD 파이프라인 설계](#3-cd-파이프라인-설계)
- [4. 워크플로우 구성 명세 (서비스별)](#4-워크플로우-구성-명세-서비스별)
- [5. 보안 및 시크릿 관리](#5-보안-및-시크릿-관리)

---

## 1. CD 적용 범위 및 브랜치 전략

### 브랜치 전략

```
main → stage → dev → feature
```

| 브랜치 | 설명 | 배포 대상 |
|--------|------|-----------|
| `main` | 운영 버전 (배포 승인) | **prod** |
| `stage` | 운영 전 검증 (최종 QA) | **stage** |
| `dev` | 통합 개발 브랜치 | **dev** |
| `feature/*` | 개별 기능 개발 브랜치 | X (배포 없음) |

1. **개발 효율성과 독립성**
    - 각 개발자가 `feature/*` 브랜치에서 독립적으로 작업함으로써 충돌을 줄이고, 빠르게 기능을 구현할 수 있음.
    - `dev` 브랜치를 통해 통합 테스트를 수행하고, 코드 리뷰를 거친 후에만 상위 브랜치(`stage`, `main`)로 병합되도록 하여 코드 품질을 유지함.
2. **배포 안정성 확보** 
    - `stage` 브랜치는 운영 직전 환경으로서 최종 QA를 수행할 수 있는 안정적인 중간 단계를 제공함.
    - 실제 `main` 배포는 태그 푸시와 수동 승인 후 진행되므로 실수로 인한 배포 리스크를 줄임.
3. 자동화 흐름과 명확한 배포 타이밍 구현 
    - 브랜치별로 배포 대상 환경이 명확히 매핑되어 있어 자동화된 CD 파이프라인 구현이 용이함.
        - `dev` 브랜치 → 개발 서버 자동 배포
        - `stage` 브랜치 → QA 서버 자동 배포
        - `main` 브랜치 → 운영 서버 수동 배포

### CD 적용 범위

| 환경 | 방식 | 설명 |
|------|------|------|
| `dev` | 자동 배포 | `dev` 브랜치 push 시 자동 |
| `stage` | 자동 배포 | `stage` 브랜치 머지 시 자동 |
| `prod` | 승인 후 배포 | `main` 브랜치에 태그 push 시 수동 승인 후 배포 진행 |

---

## 2. 배포 전략 비교 및 선택 이유

### 📊 배포 전략 비교표

| 전략명 | 특징 | 장점 | 단점 | 적합한 상황 |
|--------|------|------|------|-------------|
| **Blue-Green** | 두 개의 동일한 환경을 번갈아 운영 | 무중단, 빠른 롤백 | 인프라 자원 2배 | 안정성 중심, 소규모 운영 |
| **Canary** | 점진적 트래픽 분배 | 사용자 기반 검증 | 설정 복잡 | 대규모 서비스, 자동화 완비 |
| **Rolling Update** | 인스턴스를 순차 교체 | 자원 절약 | 롤백 어렵고 중간 상태 존재 | 쿠버네티스 기반 |
| **Recreate** | 기존 중단 후 새로 배포 | 구현 쉬움 | 다운타임 발생 | 테스트 또는 내부 QA |

### Blue-Green 전략 선택 이유

| 이유 | 설명 |
|------|------|
| **단순 구현** | VM 기반에서 LB 전환만으로 간편 구성 가능 |
| **빠른 복구** | 문제 발생 시 즉시 이전 버전으로 롤백 가능 |
| **무중단 배포** | 사용자 경험에 영향 없음 |
| **현재 운영 여건** | 작은 팀, 적은 트래픽 환경에 적합 |

---

## 3. CD 파이프라인 설계

### 인프라 구조 요약

| 서비스 | 배포 대상 | 방식 |
|--------|------------|--------|
| FE (React) | GCP VM + Nginx | 정적 파일 복사 |
| BE (Spring Boot) | GCP VM + systemd | JAR 복사 후 서비스 재시작 |
| AI (FastAPI) | GCP VM + uvicorn | .whl 설치 후 프로세스 재시작 |

### 배포 흐름
#### 플로우 차트
![image](https://github.com/user-attachments/assets/375453c5-4fd5-48b6-b9a5-048d78844d22)


#### 시퀀스 다이어그램
![image](https://github.com/user-attachments/assets/a5971899-fe70-4b2c-a680-4f1b758855bc)

<h3>배포 트리거 조건</h3>

조건 | 동작
-- | --
dev 브랜치 push | 개발 서버(GCP VM)로 자동 배포
stage 브랜치 merge | QA 서버(GCP VM)로 자동 배포
main 브랜치에 태그 push | 운영 서버로 수동 승인 후 배포 (v* 형식의 태그만 허용)


<ul>
<li>GitHub Actions Workflow 파일 내부에서 <code>on.push.branches</code> 조건으로 설정</li>
<li>운영 배포의 경우 <code>workflow_dispatch</code>를 추가해 수동 승인 가능</li>
</ul>
<!-- notionvc: f2589774-b900-4428-ac0a-6338af86da93 -->

---

## 4. 워크플로우 구성 명세 (서비스별)

### Frontend (`.github/workflows/deploy.yml`)
```yaml
name: FE Deploy

on:
  push:
    branches: [dev, stage]  # dev, stage 브랜치에 push되면 자동 배포
  push:
    tags:
      - "v*"  # main 브랜치에 v* 태그 push 시 수동 승인 배포

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3  # 저장소 코드 체크아웃
      - uses: actions/setup-node@v3  # Node.js 설정
        with:
          node-version: '18'
      - run: |
          npm ci  # 의존성 설치
          npm run build  # 정적 파일 빌드
      - uses: appleboy/scp-action@v0.1.3  # dist 파일 서버에 전송
        with:
          host: ${{ secrets.FE_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: "dist/*"
          target: "/var/www/html"
```

### Backend (`.github/workflows/deploy.yml`)
```yaml
name: BE Deploy

on:
  push:
    branches: [dev, stage]
  push:
    tags:
      - "v*"

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-java@v3
        with:
          java-version: '17'
      - run: ./gradlew clean build  # 빌드 및 테스트
      - uses: appleboy/scp-action@v0.1.3  # jar 전송
        with:
          host: ${{ secrets.BE_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: "build/libs/*.jar"
          target: "/home/ubuntu/app.jar"
      - uses: appleboy/ssh-action@v1.0.0  # systemd 재시작
        with:
          host: ${{ secrets.BE_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: sudo systemctl restart spring-app
```

### AI (`.github/workflows/deploy.yml`)
```yaml
name: AI Deploy

on:
  push:
    branches: [dev, stage]
  push:
    tags:
      - "v*"

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      - run: |
          pip install -r requirements.txt  # 의존성 설치
          python setup.py bdist_wheel  # wheel 빌드
      - uses: appleboy/scp-action@v0.1.3  # .whl 전송
        with:
          host: ${{ secrets.AI_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: "dist/*.whl"
          target: "/home/ubuntu/"
      - uses: appleboy/ssh-action@v1.0.0  # uvicorn 프로세스 재시작
        with:
          host: ${{ secrets.AI_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            source ~/venv/bin/activate
            pip install /home/ubuntu/*.whl
            pkill uvicorn || true
            nohup uvicorn main:app --host 0.0.0.0 --port 8000 &
```

---
### 롤백 전략

- 각 서비스는 `previous/` 디렉토리 또는 이전 JAR/WHL/HTML 백업을 유지
- 헬스체크 실패 시 이전 버전으로 자동 복귀
- 서비스 운영 중 문제가 발생하면 수동 롤백도 가능 (`rollback.sh` 스크립트 제공 예정)

---

### 배포 후 알림 및 도메인 연결 유지

- 배포 성공/실패 여부를 GitHub Actions Slack 또는 Discord Webhook으로 알림 전송
- `gabia` 도메인은 항상 Blue 또는 Green 중 active 상태의 서버와 연결됨 (DNS 미변경)

---

## 5. 보안 및 시크릿 관리

| 항목 | 설명 |
|------|------|
| `SSH_PRIVATE_KEY` | 배포용 SSH 비공개 키 |
| `DEPLOY_USER` | 배포 서버 접속 사용자 이름 |
| `FE_HOST` / `BE_HOST` / `AI_HOST` | 서비스별 배포 대상 서버 IP |
| 환경변수 파일 (.env) | 서버 내부에서만 유지, GitHub Actions에는 포함 X |
