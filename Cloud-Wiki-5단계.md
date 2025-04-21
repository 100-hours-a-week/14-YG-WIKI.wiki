# 5단계 - Kubeadm 오케스트레이션 설계

## 목차
- [1. Kubeadm 도입 필요성 평가](#1-kubeadm-도입-필요성-평가)
- [2. Kubeadm 클러스터 설계](#2-kubeadm-클러스터-설계)
- [3. 구성도 및 기술 명세](#3-구성도-및-기술-명세)
- [4. 제출 항목 정리](#4-제출-항목-정리)

---

## 1. Kubeadm 도입 필요성 평가

### ✅ 도입 배경 및 목적

- 기존 단일 Docker Compose 환경은 **단일 노드**에 의존하며 **확장성, 고가용성, 자원 분산** 측면에서 한계 존재
- 트래픽 증가에 따라 서비스가 수직 확장이 아닌 **수평 확장 기반 구조 필요**
- 장애 발생 시 자동 복구(Self-healing) 기능이 필요한 시점 도달
- Kubeadm을 활용하여 **자체 Kubernetes 클러스터 구성**, 클러스터에 맞춤형 보안 및 네트워크 설정 가능
- 클라우드 종속 없이 베어메탈 또는 GCP VM에서 **직접 제어 가능한 환경** 구축

### ✅ 대안 대비 장점

| 항목 | Kubeadm | K3s / Minikube | GKE / EKS 등 매니지드 Kubernetes |
|------|---------|----------------|-------------------------------|
| 제어권 | ✅ 높음 (직접 설정) | 제한적 | ❌ 제한됨 (플랫폼 의존) |
| 운영 복잡도 | ❌ 높음 | 낮음 | 매우 낮음 |
| 확장성 | ✅ 가능 | 제한적 | ✅ 우수 |
| 실무 적합성 | ✅ 고급 운영 학습 가능 | 테스트/학습용 | 실 운영 적합 |

> 우리 팀은 **Kubernetes 학습을 겸한 운영 최적화**를 목표로 하기 때문에, kubeadm이 가장 현실적인 선택지임

---

## 2. Kubeadm 클러스터 설계

### ✅ 클러스터 구성

| 역할 | 노드 수 | 설명 |
|------|---------|------|
| Master | 1 | 클러스터 제어 및 스케줄링 담당
| Worker | 2 | 서비스 파드 실행, 실제 트래픽 처리

- 각 노드는 GCP VM (e2-medium, Ubuntu 22.04 기준)
- 컨테이너 런타임: `containerd`
- 네트워크 플러그인: `Calico`

### ✅ 네트워크 및 통신

- Pod 간 통신: Calico CNI, 각 pod는 클러스터 내부 IP 보유
- 서비스 노출: NodePort (dev/stage), LoadBalancer (prod)
- Ingress Controller(Nginx) 설치 및 외부 트래픽 라우팅

### ✅ 서비스 배포 및 스케일 전략

| 서비스 | 배포 단위 | 복제본 수 | 업데이트 방식 | 자가 복구 |
|---------|------------|------------|----------------|------------|
| frontend | Deployment | 2 | Rolling Update | ✅ |
| backend | Deployment + HPA | 2~4 | Rolling Update | ✅ |
| ai | Deployment | 1 | Recreate | ✅ |

- 메트릭 서버 설치 후 **HPA(Horizontal Pod Autoscaler)** 설정
- `requests.cpu` 및 `limits.memory` 명시하여 자원 효율적 사용

### ✅ 운영 자동화

- ArgoCD 사용: GitOps 방식으로 Kubernetes 리소스 자동 배포
- Helm Chart 사용: 서비스별 버전 관리 및 값 분리 가능
- Secret, ConfigMap 분리 관리

---

## 3. 구성도 및 기술 명세

### ✅ Kubeadm 클러스터 구조도 (설명 예시)

```
[ GCP VM - Master Node ]
 └── kube-apiserver
 └── controller-manager
 └── scheduler
 └── etcd (내장)

[ GCP VM - Worker Node 1 ]
 └── frontend pod (2개)
 └── backend pod (2개)

[ GCP VM - Worker Node 2 ]
 └── backend pod (1개)
 └── ai pod (1개)

[ 공통 구성 ]
 └── kube-proxy
 └── Calico CNI
 └── ArgoCD Controller
 └── Ingress-Nginx Controller
```

### ✅ 주요 kubeadm 명령

```bash
# Master 초기화
kubeadm init --pod-network-cidr=192.168.0.0/16

# 워커 노드 조인
kubeadm join <MASTER_IP>:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>
```

### ✅ Deployment 예시 (Backend)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: myrepo/backend:v1.0.0
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: 250m
            memory: 512Mi
          limits:
            cpu: 500m
            memory: 1Gi
```

### ✅ 기술 요소 요약

| 요소 | 설정 값 |
|------|----------|
| CNI | Calico (v3.26) |
| Ingress Controller | Nginx |
| GitOps 도구 | ArgoCD |
| CI/CD 연동 | GitHub Actions + Helm + ArgoCD |
| 클러스터 자원 | e2-medium (2vCPU, 4GB RAM) |

---

## 4. 제출 항목 정리

### 🔹 Kubeadm 클러스터 아키텍처 다이어그램
- Master 1대, Worker 2대 구성
- 서비스별 파드 분산 배치 구조 포함
- Calico 기반 CNI, Nginx Ingress Controller 포함

#### 시퀀스 다이어그램
<img src="https://github.com/user-attachments/assets/9e058d47-0661-49f3-903c-de326fc4ec7c" width=600>

### 🔹 오케스트레이션 설계 설명
- 트래픽 증가, 서비스 수 증가에 따라 멀티 노드 필요성 대두
- 무중단 배포, 오토스케일링, 장애 복구 기능을 직접 구현하기 위해 Kubeadm 도입
- Helm + ArgoCD를 통한 배포 고도화 구조 설계

### 🔹 구체적인 설정 명세
- `kubeadm init/join` 명령 및 파라미터 명시
- 서비스별 Deployment 구성 예시 포함
- 리소스 제한 및 복제본 수, 파드 구조까지 설명

### 🔹 추가 자료 (예시 시나리오)
- Node2 다운 시 backend 파드가 Node1으로 재스케줄되는 흐름
- backend 서비스 v1.0.0 → v1.1.0 롤링 업데이트 시 단계별 과정 설명
- ArgoCD를 통한 GitOps 기반 업데이트 예시 (Git 커밋 → 자동 배포)

