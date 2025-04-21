# 6단계 - Kubernetes 기반 배포 자동화 (AWS EKS 기준)

## 목차
- [1. Kubernetes 도입 필요성 결정](#1-kubernetes-도입-필요성-결정)
- [2. Kubernetes 배포 아키텍처 설계](#2-kubernetes-배포-아키텍처-설계)
- [3. 구성도 및 기술 명세](#3-구성도-및-기술-명세)
- [4. 제출 항목 정리](#4-제출-항목-정리)

---

## 1. Kubernetes 도입 필요성 결정

### ✅ Kubeadm 대비 한계 및 요구사항 증가

- 마이크로서비스 수가 증가하고 서비스 복잡도가 커짐에 따라, 단순한 kubeadm 기반 클러스터만으로는 유지보수가 어려움
- **서비스 디스커버리, Secret/ConfigMap 관리, Canary 배포, 자동 확장** 등 정교한 컨트롤이 요구됨
- 무중단 배포, 버전별 배포 전략, Pod 상태 관찰 및 자동 복구 등 실서비스 운영의 핵심 기능들을 도입하기 위해 Kubernetes 필요

### ✅ Kubernetes(EKS) 도입의 효과

- **EKS(EKS Fargate 포함)**를 활용하여 관리형 Kubernetes 클러스터 구성 가능
- Control Plane 관리 불필요 → 오직 애플리케이션 배포와 설정에 집중 가능
- IAM과 연계된 세밀한 보안 통제, CloudWatch와의 연동을 통한 모니터링 편의성 확보
- Helm + ArgoCD 통한 GitOps 방식 배포로 운영 자동화 가능

---

## 2. Kubernetes 배포 아키텍처 설계

### ✅ 클러스터 구조 및 네임스페이스 전략

| 구성 요소 | 설정 |
|------------|------|
| 클러스터 | AWS EKS (1 Control Plane, 2 Worker Node / m5.large) |
| 네트워크 | VPC 기반 클러스터, 각 노드 서브넷 분리 구성 |
| 네임스페이스 | `dev`, `stage`, `prod` 구분 운영 |
| 인그레스 | ALB Ingress Controller 사용 |
| Storage | EBS 기반 Persistent Volume 사용 (backend, ai) |

### ✅ 리소스 구성 전략

| 서비스 | 리소스 종류 | Replica | 업데이트 전략 | Auto Scaling | 기타 |
|---------|----------------|---------|----------------|---------------|--------|
| frontend | Deployment | 3 | RollingUpdate | ❌ | Static HTML served via Nginx |
| backend | Deployment + HPA | 2~5 | RollingUpdate + Canary (Argo Rollouts) | ✅ | DB 연결, EBS 필요 |
| ai | StatefulSet | 1 | Recreate | ❌ | 모델 볼륨 마운트 |

### ✅ 기타 구성 요소

- **서비스 디스커버리:** ClusterIP + Ingress 조합으로 파드 간 내부 통신 + 외부 접근 분리
- **Secret/ConfigMap:** app 설정 분리 및 key 관리 (`SPRING_PROFILES_ACTIVE`, `AI_MODEL_PATH` 등)
- **ArgoCD:** Git 저장소 기반 자동 배포 및 버전 관리
- **Helm:** 버전별 차트 관리 및 환경 값 파일 분리 (`values-dev.yaml`, `values-prod.yaml` 등)

---

## 3. 구성도 및 기술 명세

### ✅ 클러스터 구성도 요약 (설명용)
```
[AWS EKS Cluster]
├── Namespace: dev
│   ├── frontend (Deployment, 3 pods)
│   ├── backend (Deployment, 3 pods)
│   └── ai (StatefulSet, 1 pod)
├── Namespace: stage
│   └── ...
├── Namespace: prod
│   └── ...

[LoadBalancer(ALB)] → Ingress Controller → Service → Pod
```

### ✅ Deployment 예시 (backend)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: dev
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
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
          image: myrepo/backend:v1.0.1
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: 300m
              memory: 512Mi
            limits:
              cpu: 1
              memory: 1Gi
          envFrom:
            - configMapRef:
                name: backend-config
            - secretRef:
                name: backend-secret
```

### ✅ 기술 요소 요약

| 항목 | 값 |
|------|-----|
| 클러스터 | AWS EKS (v1.29) |
| 배포 도구 | Helm + ArgoCD |
| AutoScaler | Metrics Server + HPA (CPU 기반) |
| Ingress Controller | AWS ALB Controller |
| Storage | EBS (ReadWriteOnce) |
| Namespace | dev, stage, prod |
| GitOps | ArgoCD App 별 환경분리 운영 |

---

## 4. 제출 항목 정리

### 🔹 Kubernetes 클러스터 아키텍처 다이어그램
- EKS 클러스터 구조 + 네임스페이스별 파드 구성 + ALB Ingress 구조 시각화
- Service → Ingress → ALB 흐름 반영

#### 시퀀스 다이어그램
<img src="https://github.com/user-attachments/assets/6ba7e5a2-039d-43c2-bbc9-c04e0cbe8f34" width=720>

### 🔹 설계 설명 및 타당성 보고서
- Kubeadm 기반 운영에 비해 관리 자동화, 보안 통제, 고가용성 측면에서 Kubernetes + EKS가 유리
- 복잡한 배포 전략(Canary), 리소스 통제(HPA), GitOps 도입 가능 등 운영 편의성 확보
- 서비스 복잡성 증가와 요구에 맞춘 자연스러운 전환

### 🔹 Kubernetes 리소스 명세서
- Deployment, StatefulSet 구성 및 설정 항목 (replica, limit, env, mount 등)
- ConfigMap / Secret / HPA 등의 리소스 목록과 핵심 설정 포함
- 주요 리소스의 YAML 예시로 실현 가능성 보완

### 🔹 추가 자료 (예시 시나리오)
- Canary 배포를 통한 backend v1.0.0 → v1.1.0 단계적 전환 과정
- ArgoCD를 통한 자동 Rollout 후 Helm Rollback 사례
- EKS Dashboard 또는 `kubectl get all -n dev` 결과 스크린샷

