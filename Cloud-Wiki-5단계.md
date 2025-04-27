# 5단계 - Kubeadm 오케스트레이션 설계

## 목차
- [1. 개요](#1-개요)
- [2. 기술 스택 및 트레이드오프](#2-기술-스택-및-트레이드오프)
- [3. Kubeadm 클러스터 설계](#3-kubeadm-클러스터-설계)
- [4. 오케스트레이션 전략](#4-오케스트레이션-전략)
- [5. 배포 자동화 고도화](#5-배포-자동화-고도화)
- [6. 구축 및 운영 절차](#6-구축-및-운영-절차)
- [7. 장애 대응 시나리오](#7-장애-대응-시나리오)
- [8. 구성 파일 및 명령어 정리](#8-구성-파일-및-명령어-정리)
- [9. 종합 정리 및 향후 계획](#9-종합-정리-및-향후-계획)

---

## 1. 개요
### 1.1 설계 목표 및 방향성
### 1.2 Kubernetes 오케스트레이션 도입 필요성
### 1.3 "kubeadm" 선택 이유 (대안 비교: EKS, GKE, K3s 등)

## 2. 기술 스택 및 트레이드오프
### 2.1 kubeadm vs Managed Kubernetes (EKS, GKE 등) 비교
### 2.2 CNI (Calico vs Flannel vs Cilium) 선택 이유
### 2.3 배포 방식 (Helm vs kubectl apply) 비교
### 2.4 CI/CD 도구 (ArgoCD vs Jenkins vs 직접 GitOps 스크립트) 비교
### 2.5 최종 선택 스택 요약

## 3. Kubeadm 클러스터 설계
### 3.1 전체 아키텍처 다이어그램
### 3.2 노드 구성 전략 (Control Plane, Worker)
### 3.3 네트워크 구성 전략 (Pod CIDR, Service CIDR, CNI)
### 3.4 스토리지 구성 (StorageClass, PVC 설계)
### 3.5 인증 및 보안 구성 (RBAC, Network Policy)

## 4. 오케스트레이션 전략
### 4.1 서비스 디플로이먼트 패턴
### 4.2 스케일링 전략 (HPA + Metrics Server)
### 4.3 롤링 업데이트와 Self-healing 설계

## 5. 배포 자동화 고도화
### 5.1 Helm Chart 구조 및 설계
### 5.2 ArgoCD 파이프라인 설계 및 적용 흐름
### 5.3 Jenkins를 활용한 CI 설계 (빌드, 테스트, 이미지 푸시)
### 5.4 버전 관리 및 롤백 전략

## 6. 구축 및 운영 절차
### 6.1 kubeadm init / join 절차
### 6.2 네트워크 플러그인 설치
### 6.3 CoreDNS, Metrics Server 설치
### 6.4 초기 클러스터 검증 방법

## 7. 장애 대응 시나리오
### 7.1 노드 장애 발생 시 복구 흐름
### 7.2 파드 장애 발생 시 복구 흐름
### 7.3 롤링 업데이트 실패 시 롤백 절차

## 8. 구성 파일 및 명령어 정리
### 8.1 kubeadm 주요 명령어 모음
### 8.2 Deployment / Service YAML 예시
### 8.3 Helm Chart 예시 구조
### 8.4 ArgoCD Application YAML 예시

## 9. 종합 정리 및 향후 계획
### 9.1 kubeadm 운영 한계 및 리스크
### 9.2 향후 고려 사항 (HA 구성, Managed Kubernetes 전환 가능성)