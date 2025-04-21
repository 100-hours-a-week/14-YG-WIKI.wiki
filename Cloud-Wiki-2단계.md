# 2단계 - CI 파이프라인 설계

## 목차
- [설계 개요](#설계-개요)
- [선택 기술: GitHub Actions](#선택-기술)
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
## 선택 기술

| 항목 | 이유 |
| --- | --- |
| GitHub Actions | - GitHub 저장소와의 **완벽한 통합**: GitHub 내 Pull Request, Push, Tag 이벤트에 바로 반응 가능<br>- **추가 설치 없이 바로 사용** 가능: `.github/workflows/*.yml` 파일만 추가하면 바로 동작<br>- 초기 구성과 유지 비용이 매우 낮아 **MVP 단계에서 효율적**<br>- **PR 기반 협업 및 리뷰 플로우에 자연스럽게 통합**됨 |

---

### GitHub Actions 선택 이유 (FAQ)

#### Jenkins 안 쓰고 왜 GitHub Actions을 사용했나요?

> Jenkins는 강력하지만 직접 서버를 유지하고 보안 패치까지 고려해야 하는 운영 부담이 큽니다. GitHub Actions는 GitHub 내에서 서버 관리 없이 바로 실행되며, 팀 전체가 GitHub 기반으로 협업 중이기에 설정이 간편하고 러닝 커브가 낮습니다.

#### GitLab 안 쓰고 왜 GitHub을 썼나요?

> 이미 팀의 코드 저장소와 협업 도구가 GitHub에 구축되어 있어 GitHub Actions 도입이 가장 자연스러웠습니다. GitHub은 PR 리뷰, Actions, Wiki 등 개발에 필요한 모든 기능이 통합되어 있습니다.

#### GitHub 없이도 개발 가능하지 않나요?

> 개발은 가능하지만, 협업, 리뷰, 이력 관리, 자동화 배포까지 고려했을 때 GitHub은 사실상 필수 도구입니다. 로컬 개발만으로는 품질 보장이나 배포 일관성을 유지하기 어렵습니다.

#### CI가 꼭 필요한가요?

> 수작업 배포는 사람이 실수할 여지가 많고, 코드 병합 시점에 자동 테스트나 린트 확인 없이 운영 배포가 되는 위험이 존재합니다. CI는 이런 문제를 사전에 방지하며, 이후 CD로 자연스럽게 확장할 수 있는 기반이 됩니다.

#### CI를 꼭 지금 도입해야 하나요? 수작업 배포도 되는데요.

> 지금은 단일 개발 구조이지만, PR 리뷰나 협업이 본격화되면 배포 실수 위험이 급격히 늘어납니다. 특히 프론트/백엔드/AI가 분리된 구조에서 사람이 직접 배포할 경우 일관성·동기화 유지가 어렵습니다. 이미 워크플로우는 .yml 기반으로 작성되어 있어, 작업량 대비 효과가 가장 높은 시점입니다. CI는 대규모 팀에서만 필요한 게 아닙니다. 오히려 지금처럼 MVP + 다중 서비스 구조일 때 도입하면 이후 CD 확장도 자연스럽고, 테스트와 린트 같은 품질 관리도 초기에 정착시킬 수 있습니다.

#### GitHub Actions은 무료니까 쓴다는데, 나중에 유료되면 어떡할 건가요?

> 현재 개인/소규모 조직에 대해 월 2,000분 무료 제공, 퍼블릭은 무제한입니다. 만약 유료로 전환하더라도, 동일 파이프라인을 GitLab CI, Jenkins, CircleCI로 이식 가능한 구조로 설계되어 있습니다. `.yml` 기반 DSL은 대부분의 CI 도구에서 재활용 가능하기 때문에 벤더 락인 리스크가 낮습니다. 현재는 무료 정책 내에서 충분히 활용 가능하고, 향후 유료 정책 변화가 생겨도 비용 분석 후 이관 계획을 수립할 수 있습니다.

#### GitHub Actions 보안상 안전한가요? 배포 키나 시크릿 누출되면요?

> GitHub Actions는 `secrets.GITHUB_TOKEN`, Encrypted Secrets로 민감 정보를 보호합니다. `.env` 파일이나 인증 키는 절대로 GitHub에 커밋하지 않으며, Vault 또는 GCP Secret Manager 연동도 가능합니다. 배포 서버는 IP 제한 + 인증 키 기반 SSH를 사용하고 있어, 무작위 접근은 불가능합니다. 오히려 수작업 배포에서는 개인 PC에 키가 남거나, 실수로 커밋될 위험이 더 큽니다. CI 환경에서는 시크릿 접근이 자동 로그 추적되고 재현 가능하기 때문에, 보안 통제에 유리합니다.

#### CI 구성 자체가 복잡해서, 유지보수 비용이 오히려 늘지 않나요?

> GitHub Actions는 단순 `push → 빌드 → 배포` 흐름으로 구성되며, 대부분의 유지보수는 `workflow.yml` 1~2개 내에서 해결됩니다. 테스트/빌드 실패 시, GitHub UI 내 로그를 통해 문제 파악이 명확하므로, 운영 복잡도는 거의 없음. 커뮤니티가 방대하고 오류 메시지도 친절해서, 학습 비용 대비 운영 부담은 낮은 편입니다. 복잡한 파이프라인을 미리 설계한 게 아니라, 현재 구조에 맞춘 최소한의 자동화만 도입한 상태입니다.

#### 기존 개발자는 GitHub Actions에 익숙하지 않으면 어떻게 하죠?

> `.yml` 기반 문법은 직관적이며, 한눈에 `build`, `deploy`, `lint` 단계를 확인할 수 있습니다. 모든 파이프라인은 문서화(GitHub Wiki) 되어 있고, 로컬에서도 동일 명령어로 동작하도록 설계되어 있습니다. 신규 인원도 PR 하나만 보면서 파이프라인 구조를 익힐 수 있도록 최소화되어 있음. 우리는 오히려 팀원들이 배포를 몰라도 배포할 수 있게 하기 위해 CI를 도입한 겁니다. 이건 개발 생산성 도구입니다.

#### GitHub Actions 쓰면 GCP 배포에 적합한가요? AWS도 써야 하는데요.

> GitHub Actions는 GCP 뿐만 아니라 AWS, Azure, DockerHub, Firebase, Slack 등과의 연동 액션이 공식적으로 존재합니다. `gcloud`, `aws`, `kubectl`, `terraform` 등을 이용한 다중 클라우드 배포 예제가 많고, 우리도 추후 확장 가능합니다. 오히려 GitHub Actions는 클라우드 벤더에 종속되지 않고, 중립적인 파이프라인 구성 도구입니다.

---

### FAQ 요약

| 질문 | 논리 |
| --- | --- |
| Jenkins 왜 안 씀? | 유지비/학습비 크고, 지금은 GitHub 연동이 빠름 |
| GitLab 대신 GitHub 쓴 이유? | 팀이 GitHub 중심이고 PR 흐름에 익숙 |
| GitHub 없이도 개발 가능? | 가능은 하지만 품질보장/협업/배포에 불리 |
| CI 왜 지금 필요함? | 협업/오류 방지/CD 전환을 위해 지금이 적기 |
| 비용 걱정? | 무료 범위 충분, 이식성 높음 |
| 보안 문제? | GitHub Secrets 및 SSH 접근으로 통제됨 |

---

### 비용 및 운영 효율성

| 항목 | 이유 |
| --- | --- |
| 무료 요금제 제공 | - GitHub Actions는 퍼블릭은 무제한, 프라이빗은 월 2,000분 무료 제공으로 **MVP 및 소규모 서비스에 충분** |
| 서버 유지비 없음 | - Jenkins 대비 인프라 구축, 보안, 업데이트 비용 0원. 설정 후 즉시 사용 가능 |

---

### 학습 곡선 및 유지보수 용이성

| 항목 | 이유 |
| --- | --- |
| YAML 기반 구성 | - 구조가 단순하며, PR 리뷰를 통해 팀원이 쉽게 파악 가능. DSL(Groovy 등) 학습 불필요 |
| 유지보수 간편 | - 빌드/배포 실패 시 GitHub UI 로그로 바로 추적 가능. 장애 원인 분석이 쉽고 빠름 |

---

### 생태계 확장성 및 연동

| 항목 | 이유 |
| --- | --- |
| Marketplace 제공 | - 수천 개의 액션 활용 가능: `actions/checkout`, `setup-node`, `scp-action`, `docker`, `gcloud` 등 |
| 다양한 서비스 연동 | - Slack, AWS, GCP, DockerHub 등 **다양한 클라우드 및 툴과의 연동이 간편** |

---

### 보안 및 시크릿 관리

| 항목 | 이유 |
| --- | --- |
| Secrets 관리 | - GitHub `Secrets`를 통해 배포 키, 인증 정보 등을 안전하게 관리. 커밋 노출 위험 없음 |
| 배포 서버 보안 | - SSH 공개키 인증 방식 + GCP 방화벽 설정으로 **외부 침입 차단** |

---

### 향후 확장성

| 항목 | 이유 |
| --- | --- |
| 멀티 프로젝트 대응 | - 조건부 실행(`if:`), matrix 전략으로 서비스 분리 대응 가능 |
| CD 확장 기반 | - 이후 Helm, ArgoCD, Terraform 등과의 연계도 고려하여 설계 가능 |

---

### 결론

GitHub Actions는 초기 인프라와 개발 구조에서 **가장 낮은 비용으로 CI/CD 자동화 도입이 가능**한 도구입니다.

특히 팀이 이미 GitHub을 중심으로 협업하고 있는 상황에서,

추가 도구 없이 자동화 흐름을 구성할 수 있고,

**추후 운영 확장까지 고려했을 때도 유연하게 대응 가능한 선택지**입니다.

따라서 2단계 기술 스택으로 GitHub Actions를 채택한 것은 기능적, 운영적, 조직적 측면 모두를 고려한 전략적 선택입니다.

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

| 브랜치 | 작업 |
|--------|-----------|
| main | 전체 테스트, 커버리지, 아티팩트 생성 |
| release | - 최종 품질 검증(단위 테스트 + 커버리지 측정)<br/>- 커버리지 결과를 **풀스택 담당자에게 전달 (Slack/Discord Webhook)** |
| dev, feature/* |   - **Lint만 수행**<br/>- 개인적으론 린트는 로컬에서 수행하는 것이 바람직하나, 최소한의 자동 체크만 남겨둠 |

> 린트는 로컬에서 진행하는 것을 목표로 함 : 커밋이 지저분해짐 / pritier 같은 확장 프로그램으로 충분히 대체 가능.<br/>
> 위와 같은 트리거 조건이 있는 이유 : 불필요한 테스트 최소화 / 테스트 단위를 운영 단위에서만 돌려서 개발 속도를 올림
---

## 워크플로우 구성 명세

### fe repo
```yaml
name: CI - Frontend

on:
  push:
    branches: [ "main" ]  # main 브랜치 푸시 시 실행
  pull_request:
    branches: [ "main", "dev" ]  # PR이 main 또는 dev로 생성될 때 실행

jobs:
  frontend-ci:
    runs-on: ubuntu-latest  # Ubuntu 최신 버전에서 실행

    steps:
      - name: Checkout
        # 저장소의 코드를 체크아웃 (가져오기)
        uses: actions/checkout@v3

      - name: Setup Node
        # Node.js 18 버전 설치
        uses: actions/setup-node@v3
        with:
          node-version: "18"

      - name: Install dependencies
        # 의존성 설치 (CI 환경에 적합한 npm ci 사용)
        run: npm ci

      - name: Lint
        # 코드 스타일 검사 (ESLint 등)
        run: npm run lint

      - name: Test
        # 유닛 테스트 실행 및 커버리지 리포트 생성
        run: npm run test -- --coverage

      - name: Build
        # 프론트엔드 앱 빌드 (dist/ 생성)
        run: npm run build

      - name: Upload artifact
        # dist/ 폴더를 빌드 결과물로 업로드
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
        # 저장소 코드 가져오기
        uses: actions/checkout@v3

      - name: Set up JDK
        # Java 17 (Temurin 배포판) 설치
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Grant permission to Gradle
        # Gradle 실행 권한 부여 (권한 오류 방지)
        run: chmod +x gradlew

      - name: Build with Gradle
        # 프로젝트 빌드 (테스트 포함)
        run: ./gradlew build

      - name: Upload JAR
        # 빌드된 JAR 파일을 아티팩트로 업로드
        uses: actions/upload-artifact@v3
        with:
          name: backend-jar
          path: build/libs/*.jar4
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
        # 저장소 코드 체크아웃
        uses: actions/checkout@v3

      - name: Set up Python
        # Python 3.10 환경 설정
        uses: actions/setup-python@v4
        with:
          python-version: "3.10"

      - name: Install build tools
        # 빌드 도구 설치 (pip + build 패키지)
        run: |
          python -m pip install --upgrade pip
          pip install build

      - name: Build wheel
        # 파이썬 패키지 빌드 (.whl 파일 생성)
        run: python -m build

      - name: Upload .whl
        # 생성된 .whl 파일 업로드
        uses: actions/upload-artifact@v3
        with:
          name: fastapi-whl
          path: dist/*.whl
```


> 현재 프론트엔드, 백엔드, AI는 각각 별도의 저장소로 분리되어 있으며,
CI 파이프라인 또한 독립적으로 병렬 실행됨.
GitHub Actions 내에서는 각 .yml 파일이 각 서비스 단위로 작동하며, 서로의 실행과 무관하게 개별 커밋이나 PR에 따라 병렬로 처리됨.

⸻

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
