# AWS Network Design

## 1. 프로젝트 개요

AWS EC2 인스턴스에 Self-Managed Kubernetes 클러스터를 구축하기 위한 네트워크 설계 문서이다.

Terraform을 사용하여 AWS 네트워크 인프라를 코드로 관리하고, Control Plane 및 Worker Node를 운영한다.

## 2. 네트워크 구성

| 항목 | CIDR |
|---|---|
| VPC | 10.0.0.0/16 |
| Public Subnet | 10.0.1.0/24 |
| Private Subnet | 10.0.11.0/24 |

- Region: 추후 결정
- Availability Zone: 1개
- Network: IPv4

## 3. VPC 설계

### VPC

- CIDR: 10.0.0.0/16
- 프로젝트 전용 네트워크 공간
- Public Subnet과 Private Subnet을 포함한다.

### Public Subnet

- CIDR: 10.0.1.0/24
- Internet Gateway를 통한 인터넷 통신
- NAT Gateway 배치
- 추후 외부 사용자에게 서비스를 제공할 Load Balancer 배치

### Private Subnet

- CIDR: 10.0.11.0/24
- Kubernetes Control Plane 배치
- Kubernetes Worker Node 2대 배치
- 외부에서 직접 접근할 수 없도록 구성
- 필요한 외부 통신은 NAT Gateway를 통해 처리

## 4. 네트워크 구성 요소

### Internet Gateway (IGW)

- VPC와 인터넷 사이의 통신 경로 제공
- Public Subnet의 Route Table과 연결

### NAT Gateway

- Private Subnet 내부 인스턴스의 외부 인터넷 통신 지원
- 외부에서 Private Subnet으로 직접 접속하는 용도로 사용하지 않는다.
- Public Subnet에 배치한다.

### Route Table

Public Route Table:
- 10.0.0.0/16 → local
- 0.0.0.0/0 → Internet Gateway

Private Route Table:
- 10.0.0.0/16 → local
- 0.0.0.0/0 → NAT Gateway

## 5. Kubernetes 노드 배치

| 노드 | 배치 위치 | 역할 |
|---|---|---|
| Control Plane | Private Subnet | 클러스터 관리 |
| Worker Node 1 | Private Subnet | 애플리케이션 실행 |
| Worker Node 2 | Private Subnet | 애플리케이션 실행 |

서버 접근은 AWS Systems Manager Session Manager를 우선 활용한다.

## 6. 보안 설계

- Security Group을 이용하여 필요한 포트만 허용한다.
- SSH 및 Kubernetes API 접근을 제한한다.
- Worker Node에 불필요한 외부 접근을 허용하지 않는다.
- AWS 자격 증명과 개인 키를 GitHub에 업로드하지 않는다.
- 실제 구현 시 Kubernetes 노드 간 통신에 필요한 포트를 별도로 정의한다.

## 7. 설계 시 고려사항

- 단일 Availability Zone 기반의 학습용 구성이다.
- 실제 운영 환경에서는 다중 AZ 및 고가용성 구성을 고려해야 한다.
- NAT Gateway는 시간 및 데이터 처리량에 따른 비용이 발생한다.
- 실습 종료 후 불필요한 AWS 리소스를 삭제하여 비용을 관리한다.

## 8. 향후 구현 계획

1. Terraform으로 VPC 생성
2. Public / Private Subnet 생성
3. Internet Gateway 및 NAT Gateway 구성
4. Route Table 및 연결 구성
5. Security Group 구성
6. EC2 인스턴스 생성
7. Kubernetes 클러스터 구축