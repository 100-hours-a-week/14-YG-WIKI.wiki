# 4단계 - Docker 컨테이너화 배포 설계

## 목차
- [시스템 구성도 및 기술 명세](#시스템-구성도-및-기술-명세)

---
## 컨테이너 기반 배포 도입 배경 및 필요성

---
## 컨테이너 배포 전략 설계

---
## 시스템 구성도 및 기술 명세

## 컨테이너 시스템 구조 다이어그램 (Mermaid)
```mermaid
flowchart LR
  ALB["ALB (로드밸런서)"]

  subgraph Web_Server
    NginxWeb["Ngnix"]
    NginxBlue["Nginx (Blue) :8081"]
    NginxGreen["Nginx (Green) :8082"]
  end

  subgraph App_Server
    NginxApp["Ngnix"]
    AppBlue["App (Blue) :8083"]
    AppGreen["App (Green) :8084"]
    Kafka["Kafka"]
  end

  subgraph DB_Server
    MySQL["MySQL :3306"]
    Redis["Redis :6379"]
  end

  ALB --> NginxWeb
  ALB --> NginxApp

  NginxWeb --> NginxBlue
  NginxWeb --> NginxGreen

  NginxApp --> AppBlue
  NginxApp --> AppGreen

  Web_Server --> App_Server
 
  AppBlue --> Kafka
  AppGreen --> Kafka

  Kafka --> MySQL
  Kafka --> Redis

```

### 멀티 버전 클라우드 아키텍처
<img src="https://github.com/user-attachments/assets/d8f41ffc-858f-40b4-9fba-f29e4181f46b" width="900">

### aws 버전 클라우드 아키텍처
<img src = "https://github.com/user-attachments/assets/1a01b81b-37d6-4593-b4de-ec77e2e2db02" width="900">

#### 시퀀스 다이어그램
<img src="https://github.com/user-attachments/assets/60dc9662-ecf7-484d-bfac-8dfe77f76fe3" width="600">


