
![image](https://github.com/user-attachments/assets/f725db54-80c7-4773-9c64-cd90e87243c0)

# 뭉치면 산(BUY)다

### 프로젝트 기간: 2025.03.31 ~ 2025.08.01<br>
### :hatching_chick:[서비스 바로가기](https://moongsan.com):hatching_chick:
### [디스콰이엇 바로가기](https://disquiet.io/product/%EB%AD%89%EC%B9%98%EB%A9%B4-%EC%82%B0%EB%8B%A4)

<br>

##  목차
> - [프로젝트 소개](#프로젝트-소개)
> - [주요 기능](#주요-기능)
> - [팀원 소개](#팀원-소개)
> - [기술 스택](#기술-스택)
> - [개발 일정](#개발-일정)
> - [아키텍처 구조](#아키텍처-구조)
> - [API 명세서](#api-명세서)
> - [하위 위키 보기](#하위-위키-보기)

<br>

## 프로젝트 소개
- **이름**: 뭉치면 산다
- **목표**: 공동 구매 소비자들을 중개하겠다

<br>

## 주요 기능
- 공동구매 모임 생성 및 참여

- 주문·결제 통합 관리

- 물류·배송 상태 추적

- 후기·평점 기능

- 커뮤니티·소통 채널

- 개인화 대시보드

- 알림·푸시 서비스

<br>

## 팀원 소개
<table>
    <tr align="center">
        <td><B>FrontEnd</B></td>
        <td><B>Backend</B></td>
        <td><B>Backend</B></td>
        <td><B>AI</B></td>
        <td><B>AI</B></td>
        <td><B>Cloud</B></td>
        <td><B>Cloud</B></td>
    </tr>
    <tr align="center">
        <td><a href="https://github.com/jinaaaaaaaaaaaaa">Jina</a></td>
        <td><a href="https://github.com/jieunyy">Lucy</a></td>
        <td><a href="https://github.com/khonetgithub">Kane</a></td>
        <td><a href="https://github.com/MorningNembi">Milo</a></td>
        <td><a href="https://github.com/taek105">Tony(대장)</a></td>
        <td><a href="https://github.com/lunghyun">Mello</a></td>
        <td><a href="https://github.com/sujin9393">Sally</a></td>
    </tr>
    <tr align="center">
        <td>
            <img src="https://github.com/jinaaaaaaaaaaaaa.png" width = 100>
        </td>
        <td>
            <img src="https://github.com/jieunyy.png" width = 100>
        </td>
        <td>
            <img src="https://github.com/khonetgithub.png" width = 100>
        </td>
        <td>
            <img src="https://github.com/MorningNembi.png" width = 100>
        </td>
        <td>
            <img src="https://github.com/taek105.png" width = 100>
        </td>
        <td>
            <img src="https://github.com/lunghyun.png" width = 100>
        </td>
        <td>
            <img src="https://github.com/sujin9393.png" width = 100>
        </td>
    </tr>
</table>

<br>

## 기술 스택

| 분류 | 기술 |
|------|------|
| Frontend | TypeScript, React, Vite |
| Backend | Spring Boot, Mysql, MongoDB, Redis, Kafka |
| AI | FastAPI, LangGrpah, LangSmith, PostgreSQL, vLLM |
| DevOps | Docker, AWS, Terraform, CI/CD |

<br>

## 개발 일정

| 기간 | 주요 작업 |
|------|-----------|
| 03/31 ~ 04/04 | 기획 |
| 04/07 ~ 04/13 | 디자인 |
| 04/14 ~ 04/27 | 설계 |
| 04/28 ~ 05/11 | 1차 MVP 구현 |
| 05/12 ~ 05/18 | QA, 배포 |
| 05/19 ~ 05/25 | 홍보(영업) 및 유지보수 |
| 06/02 ~ 06/08 | 유지보수 |
| 06/09 ~ 06/15 | 업데이트 개발 |
| 06/16 ~ 06/22 | 2차 배포(업데이트) |
| 06/23 ~ 06/29 | 유지보수 |
| 06/30 ~ 07/06 | 업데이트 개발 |
| 07/07 ~ 07/13 | 3차 배포(업데이트) |
| 07/14 ~ 07/20 | 유지보수 |
| 07/21 ~ 07/27 | 업데이트 개발 |
| 07/28 ~ 08/01 | 4차 배포(업데이트) |

<br>

## 아키텍처 구조
> 아키텍처 구조는 아래와 같은 단계로 고도화된다.
### 1. 단일 수작업 배포 아키텍처
<img src="https://github.com/user-attachments/assets/650730f8-d2c3-43a4-aff8-c5577114bef4" width=750>

### 2. 브랜치 전략에 따른 DEV/PROD 단일 인스턴스 아키텍처
<img src="https://github.com/user-attachments/assets/a90ec7f3-ce71-4927-98e3-55d4a13e39cd" width=750>

### 3. 브랜치 전략에 따른 DEV/PROD 3-tier 아키텍처
<img src="https://github.com/user-attachments/assets/47788560-fffe-4067-b033-03122e8bd70e" width=750>

### 4. GCP + Docker 배포 아키텍처 (nginx 포트포워딩을 통한 블루 그린 배포)
<img src="https://github.com/user-attachments/assets/0af3c725-8110-443d-84b1-8c2082d74581" width=750>

### 5. AWS + Docker 배포 아키텍처 (nginx 포트포워딩을 통한 블루 그린 배포)
<img src="https://github.com/user-attachments/assets/a1e825bc-12d1-4b3e-b30c-4a62f7e748d5" width=750>

<br>

# 각종 문서
## API 명세서
- [Google Sheet](https://docs.google.com/spreadsheets/d/1F32ADK1x6Ey-Ht-vKNqrSAuR5tmRZYKyhWTxhGtHeUE/edit?gid=1878554884#gid=1878554884)

## 피그마
- [ktb-14-figma](https://www.figma.com/design/bnI0anEcRVfGLPITxu7XQT/Side-Company-1.0.0-(%EC%8B%A4%EC%8A%B5%EC%9A%A9)-(Copy)?node-id=7937-54123&p=f&t=KfyKk7t2DyTd6IXz-0)

## 하위 위키 보기
- [Frontend Wiki 바로가기](https://github.com/100-hours-a-week/14-yg-wiki/wiki/Frontend-Wiki)
- [Backend Wiki 바로가기](https://github.com/100-hours-a-week/14-yg-wiki/wiki/Backend-Wiki)

