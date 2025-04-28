# 프로젝트 이름 Backend Wiki

### [서비스 바로가기]
[[Backend Repository]](https://github.com/100-hours-a-week/14-YG-BE)

---

## 목차

- [개발 일정](#개발-일정)
- [기술 스택](#기술-스택)
- [버전별 개발 로드맵](#버전별-개발-로드맵)
- [기능 구현 목록](#기능-구현-목록)
- [ERD](#erd)
- [API](#api)
- [개발 방식](#개발-방식)
- [디렉토리 구조 예시](#디렉토리-구조-예시)
- [컨벤션 룰](#컨벤션-룰)
- [Git 전략 및 규칙](#git-전략-및-규칙)
- [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-cicd-파이프라인)
- [코드 품질 관리 도구](#코드-품질-관리-도구)
- [이슈 관리 및 데일리 스크럼](#이슈-관리-및-데일리-스크럼)
- [트러블 슈팅](#트러블-슈팅)
- [일정 지연 시 대응](#일정-지연-시-대응)
- [고도화 계획](#고도화-계획)
- [🔖 참고 자료](#-참고-자료)

---

## 개발 일정

| 스프린트 | 이름 (업무 항목) | 기간 | 담당자 |
|----------|------------------|--------|--------|
| 1 | 아이디어 선정 & 기획 | 2025‑03‑31 → 2025‑04‑05 | 전원 |
| 1 | 기능 기획 | 2025‑04‑07 → 2025‑04‑07 | lucy |
| 1 | 기획 문서 작성 | 2025‑04‑08 → 2025‑04‑08 | kane |
| 1 | 기획 구체화 | 2025‑04‑09 → 2025‑04‑10 | lucy |
| 2 | 기술 검토 | 2025‑04‑14 → 2025‑04‑14 | lucy, kane |
| 2 | 개발 환경 세팅 | 2025‑04‑14 → 2025‑04‑14 | kane |
| 2 | ERD 설계 | 2025‑04‑15 → 2025‑04‑15 | lucy, kane |
| 2 | API 설계 | 2025‑04‑16 → 2025‑04‑17 | lucy, kane |
| 2 | 설계 피드백 | 2025‑04‑18 | kane, lucy |
| 2 | 설계 피드백 반영 및 수정 | 2025‑04‑21 → 2025‑04‑25 | lucy, kane |
| 3 | 사용자 인증 및 토큰 구현 | 2025‑04‑28 → 2025‑05‑01 | lucy, kane |
| 3 | 공동구매 상품 관리 기능 개발 | 2025‑05‑02 → 2025‑05‑06 | lucy, kane |
| 3 | 배포·QA | 2025‑05‑07 → 2025‑05‑09 | lucy, kane |
| 4 | 서비스 런칭·홍보 | 2025‑05‑12 → 2025‑05‑12 | tony |
| 4 | 유저 피드백·버그 픽스 | 2025‑05‑12 → 2025‑05‑16 | lucy, kane |
| 4 | 유지 보수 | 2025‑05‑19 → 2025‑05‑23 | lucy, kane |

---

## 기술 스택

> **프로젝트 특성** : 실시간 소통(WebSocket), 외부 API 연동(OAuth·PG), 확장성(MSA·GraphQL)을 고려한 웹 애플리케이션

| 구분 | 선정 기술 | 주요 용도 | 선택 이유 (경쟁 기술 대비) 주장, 납득되는 논리, 근거 |
| --- | --- | --- | --- |
| **언어** | **Java 21 (JDK 21)** | 서버 전반 | Virtual Threads로 대량 동시 처리에 유리. Kotlin 대비 팀 내 공통 기반 확보. |
| **프레임워크** | **Spring Boot 3.x** | 백엔드 프레임워크 | Spring Security·Jakarta EE 최신 스펙 지원. |
| **DB** | **MySQL 8.x** | 관계형 데이터 저장 | PostgreSQL 대비 학습 자료·호스팅 친화적, InnoDB 튜닝 용이. |
| **캐시/메시징** | **Redis** | 캐싱·pub/sub | 레디스 자체를 왜 사용하냐? 관리의 어려움(트레이드 오프) 반박하기 |
| **WebSocket** | **STOMP over WebSocket** | 실시간 메시징 | 메시지 타입 구분·Spring 연동 간편. |
| **IDE** | **IntelliJ IDEA Community** | 개발 도구 | Spring·Docker·JPA 강력 지원, 생산성 ↑. |
| **빌드 도구** | **Gradle** | 빌드·의존성 관리 | 선언형·유연, Spring 공식 권장. |
| **테스트** | **JUnit 5 + Mockito** | 단위·통합 테스트 | Spring Test 친화적, 러닝 커브 완만. |
| **API 문서화** | **Springdoc (OpenAPI 3)** | 자동 문서화 | 표준화·설정 간단, Swagger UI 제공. |

---

## 버전별 개발 로드맵

| 버전 | 기간 | 핵심 기능 | 담당자 |
| --- | --- | --- | --- |
| **MVP** | 2주 | 회원가입·JWT 로그인, 게시글·프로필 조회 | kane, lucy |
| **v2** | 2주 | Kakao OAuth, 채팅 WebSocket | kane, lucy |
| **v3** | 2주 | 결제 시스템, 이미지 클라우드 업로드 | TBD |
| **v4** | 2주 | 읽음 처리, 서비스 MSA 분리 | TBD |

> ⚠️ **MVP**는 프론트 통합 테스트를 위해 가장 빠른 일정으로 완료해야 합니다.

---

## 기능 구현 목록

- **회원 기능** : JWT 로그인, Kakao OAuth(예정)
- **게시글** : CRUD, 페이징, 검색
- **이미지 업로드** : MVP‑로컬 → v3‑클라우드(S3 등)
- **채팅** : STOMP + Redis pub/sub 구조, 읽음 처리(v4)
- **결제** : 외부 PG(Toss·KakaoPay) 연동(v3)

---

## ERD <a id="erd"></a>
기준일 : 2025‑04‑16
[ERD Cloud 바로가기](https://www.erdcloud.com/d/cwqJiiY37e2XnzZZJ)
![ERD](https://github.com/user-attachments/assets/85717bb8-d3d5-4edd-b6f8-10a83bc0ad16)

---

## API <a id="api"></a>
[Google Sheet API 명세서](https://docs.google.com/spreadsheets/d/1F32ADK1x6Ey-Ht-vKNqrSAuR5tmRZYKyhWTxhGtHeUE/edit?gid=446851643)

---

## 개발 방식

```text
0. Entity 작성 →
1️⃣ 테스트 시나리오 작성 → 2️⃣ 테스트 코드 (Controller → Service → Repository) →
3️⃣ GitHub Issue 생성 → 4️⃣ 기능 구현 → 5️⃣ Postman 검증 →
6️⃣ PR & Code Review → 7️⃣ API 명세 업데이트
```

---

## 디렉토리 구조 예시

```bash
src
 ├─ common/          # 전역 설정·유틸
 │   ├─ config/
 │   ├─ exception/
 │   ├─ util/
 │   └─ response/
 ├─ domain/          # 도메인 모듈
 │   ├─ user/
 │   │   ├─ controller/
 │   │   ├─ service/
 │   │   ├─ repository/
 │   │   ├─ dto/
 │   │   └─ entity/
 │   └─ post/
 └─ test/            # 단위·통합 테스트
     ├─ user/
     └─ post/
```

---

## 컨벤션 룰

### 1. 코드 스타일 (EditorConfig)

| 항목 | 값 | 설명 |
|------|-----|------|
| charset | utf‑8 | 문자 인코딩 |
| end_of_line | lf | 줄바꿈 방식 |
| indent_style | space | 들여쓰기 방식 |
| insert_final_newline | true | 파일 끝 개행 |
| trim_trailing_whitespace | true | 불필요 공백 제거 |
| max_line_length | 110 | 한 줄 최대 길이 |

### 2. CheckStyle 규칙(요약)

- 클래스 PascalCase, 메서드·변수 camelCase, 상수 UPPER_SNAKE_CASE
- import 순서 : 표준 → 외부 → 내부
- 110자 초과 라인 금지, 제어문 블록 `{}` 필수

### 3. 커밋 메시지

- 형식 : `<type>: <subject> (<#issue>)`
- subject : 소문자 시작, 마침표 생략, 5‑72자

| type | 설명 |
|------|------|
| feat | 기능 추가 |
| fix | 버그 수정 |
| docs | 문서 수정 |
| style | 스타일(비기능) |
| refactor | 리팩터링 |
| test | 테스트 코드 |
| chore | 설정 변경 |
| build | 빌드 설정 |
| ci | CI 설정 |
| deploy | 배포 |

#### 예시

```bash
feat: 카카오 OAuth2 로그인 추가 (#24)
```

### 4. PR 템플릿

```md
## 🔧 작업 내용 요약
- 주요 변경 사항을 간결히 기술합니다.

## 📌 관련 이슈
- closes #이슈번호

## ✅ 체크리스트
- [ ] 테스트 코드 작성 완료
- [ ] 로컬 테스트 통과
- [ ] 문서화 완료(OpenAPI 등)

## 💬 기타 사항
- 리뷰어 참고·논의할 점
```

---

## Git 전략 및 규칙

### 브랜치 전략

```
main     : 배포용 (태그 버전)
develop  : 통합 개발
feat/*   : 기능 단위
fix/*    : 버그 수정
refactor/*, test/*, docs/*, chore/*, build/*, ci/*, rename/*, remove/*
```

### 커밋 & PR 규칙

- **Squash Merge** 원칙(커밋 단일화)
- PR은 하나의 목적만 포함, Reviewer ≥ 1 필수

---

## 배포 환경 및 CI/CD 파이프라인

| 구분 | 도구·서비스 | 설명 |
|------|-------------|------|
| **서버** | GCP Cloud Run | 컨테이너 무중단 배포 |
| **CI** | GitHub Actions | PR 단위 Lint·Test·Jacoco 커버리지 코멘트 |
| **CD** | Cloud Build → Cloud Run | `main` 병합 시 자동 배포 |

---

## 코드 품질 관리 도구

| 도구 | 역할 | 목적 |
|------|------|------|
| .editorconfig | 코드 스타일 통일 | IDE 간 일관성 |
| Checkstyle | 정적 분석 | 스타일 위반 탐지 |
| JaCoCo | 커버리지 | 테스트 범위 파악 |
| Java Test Fixtures | 테스트 공용 코드 | 중복 최소화 |
| SonarQube | 품질 게이트 | 복잡도·중복·보안 분석 |

---

## 이슈 관리 및 데일리 스크럼

- **이슈** : 기능 단위 Task, Label(Type·Priority·Status) 필수, `Closes #num` 로 PR 연결
- **스크럼** : 매일 아침 Daily Scrum으로 상황 공유

---

## 트러블 슈팅

| # | 제목 | 링크 |
|---|------|------|
| 1 | 예) JWT 만료 시 리프레시 전략 | (작성 예정) |

---

## 일정 지연 시 대응

1. 데일리 스크럼에서 진척도 실시간 공유
2. 병목 원인 식별 후 리소스 재배치
3. 기능 스코프 조정·우선순위 재설정
4. 이해관계자와 변경 일정 공유

---

## 고도화 계획

- 결제 시스템 PG 연동 고도화
- 채팅 읽음·알림 기능
- 이미지 클라우드 스토리지(S3) 전환
- GraphQL 도입으로 Over/Under‑fetching 해결
- 도메인별 마이크로서비스 분리

---

## 🔖 참고 자료

- [Git Flow vs GitHub Flow](https://hudi.blog/git-branch-strategy/)
- [PR Template 가이드](https://velog.io/@yeguu037/GitHub-PR-template-만들기)
- [Springdoc 공식 문서](https://springdoc.org/)

