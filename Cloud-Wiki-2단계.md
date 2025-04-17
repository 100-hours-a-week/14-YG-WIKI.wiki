# 2단계 - CI 파이프라인 설계

## 목차
- [설계 개요](#설계-개요)
- [선택 도구: GitHub Actions](#선택-도구-github-actions)
- [CI 파이프라인 흐름 및 트리거 조건](#ci-파이프라인-흐름-및-트리거-조건)
- [브랜치 전략 연계](#브랜치-전략-연계)
- [워크플로우 구성 명세](#워크플로우-구성-명세)
- [단계별 구성 설명](#단계별-구성-설명)
- [CI 도입 효과](#ci-도입-효과)
- [추가 플로우 차트](#추가-플로우-차트)
- [제출 항목 정리](#제출-항목-정리)
- [결론 및 다음 단계](#결론-및-다음-단계)

---

## 설계 개요

| 항목 | 설명 |
|------|------|
| 목표 | GitHub Actions를 활용해 React/Spring 프로젝트의 빌드 및 테스트 자동화 |
| 적용 범위 | 프론트엔드(Vite), 백엔드(Spring Boot), 테스트, 린트 검사 |
| 기대 효과 | 수작업 오류 제거, 반복 작업 자동화, 협업 품질 향상 |
| 한계 조건 | GCP 단일 VM 기반, GitHub Actions 무료 플랜 기준 실행 |

---

## 선택 도구: GitHub Actions

### 선택 이유

1. **GitHub 저장소와의 통합성**  
   - GitHub 기반 개발과 직접 통합, 별도 도구 필요 없음  
2. **간단한 YAML 설정**  
   - `.github/workflows/`에 `.yml` 파일만 추가하면 구성 완료  
3. **비용 효율성**  
   - 무료 사용량 제공으로 예산 부담 없음  
4. **생태계 풍부**  
   - 다양한 액션 마켓플레이스로 확장 용이  
5. **소규모 프로젝트에 적합**  
   - 단일 리포지토리 내 CI 흐름 구성에 최적

---

## CI 파이프라인 흐름 및 트리거 조건

```
[개발자 커밋/PR 생성] 
    ↓
[CI 트리거: GitHub Actions 실행]
    ↓
[1단계: 의존성 설치 및 코드 빌드]
    ↓
[2단계: 코드 정적 분석 (Lint)]
    ↓
[3단계: 단위 테스트 및 커버리지 측정]
    ↓
[4단계: 테스트 성공 시 빌드 아티팩트 생성]
    ↓
[결과 저장 및 Slack 알림 (예정)]
```

| 이벤트 | 수행 작업 |
|--------|-----------|
| `main` 브랜치 push | 정식 CI 수행 (build + test + artifact 생성) |
| PR 생성 시 | 테스트 및 린트만 수행 (품질 검증) |

---

## 브랜치 전략 연계

| 브랜치 | 목적 | 수행 내용 |
|--------|------|------------|
| `main` | 운영용 | 전체 빌드 및 배포 대상 생성 |
| `dev`, `feature/*` | 기능 개발용 | 린트 및 테스트만 수행 |

---

## 워크플로우 구성 명세

### fe repo
```yaml
name: CI - Frontend

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main", "dev" ]

jobs:
  frontend-ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: "18"

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Test
        run: npm run test -- --coverage

      - name: Build
        run: npm run build

      - name: Upload artifact
        uses: actions/upload-artifact@v3
        with:
          name: frontend-dist
          path: dist/
```

### be repo
```yaml
name: CI - Backend

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main", "dev" ]

jobs:
  backend-ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Set up JDK
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Grant permission to Gradle
        run: chmod +x gradlew

      - name: Build with Gradle
        run: ./gradlew build

      - name: Upload JAR
        uses: actions/upload-artifact@v3
        with:
          name: backend-jar
          path: build/libs/*.jar
```

### ai repo
```yaml
name: CI - AI Package

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main", "dev" ]

jobs:
  ai-ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: "3.10"

      - name: Install build tools
        run: |
          python -m pip install --upgrade pip
          pip install build

      - name: Build wheel
        run: python -m build

      - name: Upload .whl
        uses: actions/upload-artifact@v3
        with:
          name: fastapi-whl
          path: dist/*.whl
```


---

## 단계별 구성 설명

| 단계 | 설명 | 도구 |
|------|------|------|
| Checkout | GitHub 코드 받아오기 | `actions/checkout@v3` |
| Node 셋업 | Node 18 환경 구성 | `actions/setup-node@v3` |
| 의존성 설치 | `npm ci`로 깨끗한 설치 | NPM |
| 린트 검사 | `eslint`로 코드 스타일 체크 | `npm run lint` |
| 유닛 테스트 | `jest` 등으로 실행 + 커버리지 측정 | `npm run test -- --coverage` |
| 결과 저장 | 커버리지 결과 저장 | `actions/upload-artifact` |

---

## CI 도입 효과

| 항목 | 도입 전 | 도입 후 |
|------|---------|---------|
| 빌드 주기 | 수동 실행 | 커밋/PR 시 자동 |
| 테스트 누락 | 빈번 | 자동화로 검증 가능 |
| 코드 품질 보장 | 리뷰 의존 | 린트 + 테스트 병행 |
| 배포 안정성 | 낮음 | 배포 전 품질 보장 가능 |

---

## 추가 플로우 차트
### 파이프라인 플로우 차트
<img src="https://github.com/user-attachments/assets/cd0c4e9d-78dd-4f8f-bd0e-3a1c6ad9d47d" width="712" />


### 파이프라인 시퀀스 다이어그램
<img src="https://github.com/user-attachments/assets/57d38df1-4776-4472-a11f-834393df1495" width="712" />

```
[개발자 코드 커밋]
        ↓
[GitHub Actions 트리거]
        ↓
+------------------------------+
|  Step 1: 의존성 설치        |
+------------------------------+
        ↓
+------------------------------+
|  Step 2: 코드 정적 분석     |
+------------------------------+
        ↓
+------------------------------+
|  Step 3: 유닛 테스트 실행    |
+------------------------------+
        ↓
+------------------------------+
|  Step 4: 커버리지 리포트 생성 |
+------------------------------+
        ↓
[결과 저장 및 실패 시 알림]
```

---

## 제출 항목 정리

- `.github/workflows/ci.yml` 구성 파일
- 테스트 결과 (캡처 or 로그)
- 커버리지 리포트 스크린샷
- CI 도입 전후 비교 요약 표

---

## 결론 및 다음 단계

- 현재 수작업 배포 환경에 자동화된 CI 흐름 도입 완료
- 다음 단계인 3단계에서는 GCP 서버로의 자동 배포 (CD) 구축 예정  
  (ex: `scp`, `ssh`, `nginx -t`, `systemctl restart` 자동화 포함)
