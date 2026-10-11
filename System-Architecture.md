# System Architecture

> **상태: 1주차 클라우드 설계안 / 팀 검토 전**  
> 작성일: 2026-10-07. 실제 구축·검증 결과가 아닌 목표 구조입니다. 다음 주 팀 검토를 거쳐 수정합니다. 계정·리전·AZ 이름은 미정이며 비용 검토는 이번 문서에서 제외합니다.

## 개요

AI 뉴스 브리핑 서비스의 개발 환경은 온프레미스(develop), 운영 환경은 AWS(main)로 분리합니다. AWS는 퍼블릭 입구, 프라이빗 앱, 프라이빗 데이터의 3Tier로 구성하고 두 AZ에 분산합니다.

![AWS 3Tier A/B존 이중화 설계](images/cloud-architecture.png)

- 화면: 사용자 → CloudFront → 비공개 S3. 두 서비스는 VPC 서브넷 밖에 있습니다.
- API: 사용자 → 두 AZ에 연결된 ALB → 정상 앱 파드.
- 저장소: 양쪽 앱이 RDS·Redis의 현재 Primary 엔드포인트에 접속합니다. 각 AZ에 독립된 DB를 만들어 따로 쓰는 구조가 아닙니다.
- 외부 호출: 앱 A → NAT-A → IGW → 뉴스·AI API, 앱 B → NAT-B → IGW → 뉴스·AI API.
- ALB는 논리적 1개, NAT는 AZ별 1개로 총 2개입니다.

## 단계별 환경

| 단계 | 환경 | 배포 대상 | 배포 방식(계획) |
|---|---|---|---|
| 1 | 온프레미스 VM, kubeadm 멀티노드 | develop | GitHub Actions → 테스트 → 이미지 빌드 → GHCR push(커밋 SHA 태그) → 클러스터 안 self-hosted runner가 개발 클러스터에 적용 |
| 2 | AWS 3Tier, EC2 + kubeadm | main | GitHub Actions → 이미지 빌드 → EC2 클러스터 |
| 3 | AWS EKS, Terraform | main | Terraform으로 환경 구성 + GitHub Actions로 앱 배포 |

현재 클라우드 설계 목표는 EKS입니다. 실제 적용 방식과 각 단계 연결은 팀 검토 후 확정합니다.

## 네트워크 구조

VPC 주소 제안: `10.20.0.0/16`. 기존 팀 네트워크와 중복되면 변경합니다. 실제 리전과 AZ 이름은 추후 입력합니다.

| 구역 | AZ A | AZ B | 배치 대상 |
|---|---|---|---|
| 퍼블릭 | 10.20.0.0/24 | 10.20.1.0/24 | ALB의 AZ별 연결, NAT-A / NAT-B |
| 프라이빗 앱 | 10.20.10.0/24 | 10.20.11.0/24 | EC2 / EKS 작업 노드 |
| 프라이빗 데이터 | 10.20.20.0/24 | 10.20.21.0/24 | RDS Primary·Standby, Redis Primary·Replica |

### 라우팅

- 퍼블릭 A/B: `0.0.0.0/0 → IGW`.
- 앱 A: `0.0.0.0/0 → NAT-A`, 앱 B: `0.0.0.0/0 → NAT-B`. 앱 라우팅 표를 AZ별로 분리합니다.
- 데이터 A/B: 인터넷 기본 경로 없음. 내부 통신은 VPC local 경로를 사용합니다.
- NAT는 각 AZ의 앱이 자기 AZ의 NAT를 사용하도록 합니다. 장애 시 다른 NAT로 경로가 자동 변경되는 설계는 아닙니다.

### 접근 제어

| 대상 | 허용할 접근 |
|---|---|
| ALB | 사용자 HTTPS 443, 필요 시 HTTP를 HTTPS로 전환 |
| 앱 | ALB에서 오는 서비스 포트, 백엔드와 포트 확정 예정 |
| RDS | 앱 보안 그룹에서 MySQL 3306 |
| Redis | 앱 보안 그룹에서 구성한 TLS 포트 |
| 클러스터 관리 | 승인된 관리자·배포 실행 경로만 허용 |

Kubernetes 노드·제어 영역의 내부 통신 규칙은 별도 요구사항에 맞춰 구성합니다.

### 온프레미스 (develop)

| 항목 | 값 |
|---|---|
| 하이퍼바이저 | VirtualBox |
| 어댑터 1 | NAT. VM의 인터넷 접속(패키지·이미지 다운로드) |
| 어댑터 2 | 호스트 전용 `192.168.56.0/24`, DHCP 비활성, 노드 고정 IP |
| 노드 IP | k8s-cp `192.168.56.10`, k8s-worker1 `.11`, k8s-worker2 `.12` |
| 파드 대역 | `10.244.0.0/16` |
| 서비스 대역 | `10.96.0.0/12` (kubeadm 기본값) |
| CNI | Calico |
| 외부 노출 | ingress-nginx(NodePort). `/` → 프론트, `/api/*` → API |
| 팀원 접속 | 미정 (VPN 검토) |

- 노드 간 통신은 호스트 전용 네트워크를 사용합니다. 공유기와 무관해 장소가 바뀌어도 노드 IP가 유지됩니다.
- VirtualBox NAT는 모든 VM에 같은 IP(`10.0.2.15`)를 주므로, kubelet에 `--node-ip`로 호스트 전용 IP를 지정해 노드 주소가 겹치지 않게 합니다.
- 파드 대역은 노드 대역(`192.168.56.x`)과 겹치지 않도록 `10.244.0.0/16`으로 지정합니다. 겹치면 라우팅이 꼬입니다.
- 온프레미스 대역은 AWS VPC(`10.20.0.0/16`)와도 겹치지 않습니다. 두 환경을 VPN으로 직접 연결하지 않으며, 온프레미스에서 AWS로는 S3 백업 업로드만 나갑니다.
- 화면과 API가 같은 출처(Nginx가 `/api/*`를 백엔드로 프록시)이므로 온프레미스에서는 CORS가 필요하지 않습니다.
- `/actuator/*`는 Ingress에 연결하지 않고 클러스터 내부에서만 접근합니다. 메트릭·커밋 SHA 같은 내부 정보가 외부에 노출되지 않게 하기 위해서입니다.

## 컴퓨트

- 4주차: EC2 + kubeadm, 제어 노드 1대와 A/B 작업 노드 각 1대를 초기안으로 둡니다. 제어 노드 1대는 단일 장애 지점이며 학습 단계의 한계입니다.
- 5주차: EKS 관리형 제어 영역으로 전환하고 작업 노드를 A/B에 분산합니다. EKS 제어 영역은 우리 앱 서브넷의 EC2가 아닙니다.
- API·워커 복제본이 두 AZ에 분산되도록 배치 규칙을 적용하고, 한 AZ 장애 시 잔여 용량을 검증합니다.
- API는 HPA, 워커는 큐 길이 기반 KEDA 확장을 계획합니다. 노드 증설은 별도 설정합니다.
- 갱신 배치는 30분 주기 CronJob으로 실행하며 중복 실행을 제어합니다.
- 서버 크기·앱 포트·헬스체크 경로·메모리는 백엔드 실행 요건에 맞춰 확정합니다.

### 온프레미스 (develop)

| 항목 | 값 |
|---|---|
| 호스트 | 노트북 1대 (AMD Ryzen 5, 6코어 12스레드, 32GB, Windows) |
| 하이퍼바이저 | VirtualBox (Hyper-V 비활성 상태에서 직접 실행) |
| OS | Ubuntu Server 24.04 LTS (amd64) |
| 컨테이너 런타임 | containerd 2.4 (SystemdCgroup 사용) |
| Kubernetes | v1.35 (kubeadm·kubelet·kubectl 버전 고정) |

| 노드 | 역할 | vCPU | RAM | 디스크 | IP |
|---|---|---|---|---|---|
| k8s-cp | control plane, self-hosted runner | 2 | 4GB | 40GB | 192.168.56.10 |
| k8s-worker1 | worker | 2 | 6GB | 40GB | 192.168.56.11 |
| k8s-worker2 | worker | 2 | 6GB | 40GB | 192.168.56.12 |

| 워크로드 | 종류 | 비고 |
|---|---|---|
| API | Deployment | readiness는 DB 연결 기준 (Redis 제외, API 명세 기준) |
| 워커 | Deployment | 최소 1개 유지. 0개로 줄이면 기동 시간 때문에 질문 재투입(30초)·실패 처리(60초) 기준에 걸릴 수 있음 |
| 요약 갱신 배치 | CronJob | `concurrencyPolicy: Forbid`로 중복 실행 방지 |
| 프론트 | Deployment (Nginx) | 정적 파일 + `/api/*` 프록시 |

- 호스트 CPU가 x86(amd64)이라 AWS EC2와 같은 이미지를 그대로 사용합니다.
- 앱·DB·모니터링은 워커에 올라가므로 워커에 RAM을 더 배정합니다. 디스크는 사용한 만큼만 커지는 가변 크기입니다.
- swap은 비활성화합니다. kubelet이 메모리를 정확히 계산해 파드를 배치하기 위해서입니다.
- 온프레미스는 5주차에 KEDA를 설치하기 전까지 워커 수를 고정으로 운영합니다.

## 데이터 계층

| 구성 | AZ A 초기 배치 | AZ B 초기 배치 | 장애 대응 |
|---|---|---|---|
| RDS MySQL Multi-AZ DB instance | Primary | Standby | 동기 복제, 대기 DB 자동 승격 |
| ElastiCache Redis OSS 복제 그룹 | Primary | Replica | 비동기 복제, Multi-AZ·Automatic Failover 활성화 |

- RDS는 독립 DB 두 개가 아닌 Multi-AZ 배포 1개입니다. Standby는 평소 읽기 요청을 처리하지 않습니다. 3개 AZ를 사용하는 Multi-AZ DB cluster와 구분합니다.
- Redis는 클러스터 모드 비활성, 샤드 1개, 주 노드 1개 + 복제 노드 1개를 기준으로 설계합니다.
- RDS는 회원·질문·결과·작업 상태를, Redis는 캐시·작업 대기열을 담당합니다. 스키마는 백엔드와 ERD 문서에서 확정합니다.
- A/B 주·대기 역할은 초기 예시이며 장애 전환 후 바뀔 수 있습니다. 앱은 고정 IP 대신 서비스 엔드포인트와 재연결 로직을 사용합니다.
- Redis 비동기 복제는 최근 쓰기 일부 유실 가능성이 있습니다. DB 작업 상태, 재처리, 중복 처리 방지를 백엔드와 설계합니다.
- 이중화는 백업을 대체하지 않습니다. 스냅샷 복원과 데이터 검증은 별도로 수행합니다.

### 온프레미스 (develop)

| 구성 | 방식 | 비고 |
|---|---|---|
| MySQL | StatefulSet + PVC | kubeadm에는 기본 스토리지가 없어 local-path-provisioner로 PVC를 제공합니다 |
| Redis | Deployment | 단일 인스턴스. 캐시와 작업 대기열 |
| 백업 | etcd 스냅샷·MySQL 덤프 하루 1회, 7일 보관 | 5주차부터 S3로 전송합니다 |

- 온프레미스 데이터는 개발·검증용이며 이중화하지 않습니다. 운영 데이터는 AWS에만 둡니다.
- Redis 단일 인스턴스가 중단되면 대기열 항목이 사라질 수 있지만, 질문 상태의 기준은 DB이고 30초 넘은 PENDING 질문은 다시 대기열에 넣으므로 처리가 이어집니다 (API 명세 기준).

## 인증

### AWS·배포 권한 설계

- 팀원별 로그인과 MFA, 업무에 필요한 최소 권한을 사용합니다.
- 인프라 관리, 앱 배포, 프론트 배포, 앱 실행 권한을 분리합니다.
- GitHub Actions는 OIDC 기반 단기 권한을 사용하며 신뢰 조건을 해당 저장소와 브랜치 또는 승인된 배포 환경으로 제한합니다.
- API 키·DB 암호는 Git에 저장하지 않고 비밀값 저장소로 관리합니다.
- 비공개 클러스터까지 접근 가능한 배포 실행 위치를 마련합니다. OIDC 인증만으로 내부 네트워크 접근이 가능해지는 것은 아닙니다.

### 온프레미스 (develop)

- 비밀 값: AI·뉴스 API 키와 DB 비밀번호는 Kubernetes Secret으로 주입합니다.
- 로그인 쿠키: 온프레미스는 HTTP로 서비스하므로 `COOKIE_SECURE=false`를 ConfigMap으로 주입합니다. 브라우저는 `localhost` 외의 HTTP 주소(VM IP)에서 Secure 쿠키를 저장하지 않기 때문입니다.
- 배포 권한: self-hosted runner는 관리자 권한이 아닌 배포 전용 ServiceAccount(RBAC로 앱 네임스페이스만 허용)로 클러스터에 접근합니다.
- 이미지 pull: GHCR 이미지가 비공개면 클러스터에 `imagePullSecret`을 등록합니다.
- S3 백업: 온프레미스는 IAM 역할을 쓸 수 없으므로, 백업 버킷 업로드만 허용한 전용 IAM 사용자를 클라우드 담당과 설계합니다.

사용자 로그인·JWT 등 앱 인증 상세는 백엔드 담당 작성 예정입니다.

## 프론트엔드

클라우드 연결 계획은 비공개 S3 + CloudFront로 정적 화면 제공, ALB의 HTTPS 주소로 API 호출입니다. 화면 구현·도메인·인증서·CORS·배포 상세와 담당 경계는 프론트 담당과 확정 예정입니다.

- 온프레미스: Nginx 컨테이너를 Ingress `/` 경로로 노출하고, `/api/*`는 백엔드로 프록시합니다. SPA이므로 Nginx는 `/api/*`를 제외한 없는 경로를 `index.html`로 돌려보냅니다.

## CI/CD

운영 배포 계획: main 변경 → 테스트 → 버전 고정 이미지 빌드·저장 → 운영 앱 배포 → 헬스체크. 실패 시 직전 정상 이미지로 복귀합니다. 개발·운영 분기와 이미지 저장소, 실행기 위치, 승인 규칙은 관련 담당과 확정 예정입니다.

구현 절차는 별도 배포 가이드에 기록합니다. 현재 자동 배포가 구축된 상태는 아닙니다.

### 온프레미스 (develop)

develop 변경 → 테스트 → 이미지 빌드 → GHCR에 커밋 SHA 태그로 push → control plane VM의 self-hosted runner가 클러스터에 적용 → `kubectl rollout status`로 확인, 실패 시 팀 채널 알림.

- 온프레미스 VM은 외부에서 접근할 수 없으므로, 클러스터 안의 runner가 GitHub에서 작업을 받아오는 방식을 사용합니다.
- 브랜치·승인·롤백 정책은 [배포 가이드](배포-가이드)를 따릅니다.

## IaC (Terraform)

아래는 5주차 코드화 대상이며 실제 모듈 구현 전입니다.

| 모듈(제안) | 역할 |
|---|---|
| network | VPC, 서브넷 6개, IGW, AZ별 NAT 2개, 라우팅 |
| compute | EKS, 관리형 작업 노드 그룹, 관련 보안 그룹 |
| data | RDS Multi-AZ, Redis 복제 그룹, 데이터 접근 규칙 |
| identity | OIDC, 배포·앱 실행 역할과 최소 권한 |
| frontend | S3·CloudFront, 프론트 담당과 관리 범위 협의 |

실습 시간에 서비스 운영을 계획합니다. 종료·재생성 대상과 영구 데이터·백업·Terraform 상태 보관 대상을 분리하고, 실제 종료 절차는 구축 후 검증합니다.

- 온프레미스 VM은 Terraform 대상이 아니며, 설치 절차를 문서와 스크립트로 관리합니다. 앱 배포는 5주차부터 온프레미스와 EKS가 같은 Helm 차트를 values 파일만 바꿔 사용합니다.

## 모니터링

클라우드 측 관찰 대상은 ALB 정상 대상·응답 오류, 노드·파드 상태, DB 연결·장애 전환, Redis 복제·큐 길이, API·워커 처리 시간입니다. 도구·대시보드·알림 구성은 온프레미스 및 백엔드 담당과 협의 예정입니다.

### 온프레미스 (develop)

- 4주차부터 kube-prometheus-stack(Prometheus + Grafana)을 설치합니다.
- 관찰 대상: 노드·파드 자원, 앱 메트릭(`/actuator/prometheus`, 클러스터 내부 수집), 응답 시간·5xx 에러율, 캐시 적중률, 대기열 길이, 백업 성공 여부.
- 클라우드와 같은 대시보드를 쓸 수 있도록 지표 이름과 패널 구성을 공유하는 방향으로 협의합니다.

## 실측 검증 결과 요약

아직 구축 전이므로 실측값이 없습니다. 4주차 기준값 및 6주차 개선 결과를 측정 후 기입합니다.

| 시나리오 | 부하 | 실패율 | p95 응답시간 |
|---|---|---|---|
| 측정 후 작성 | 미측정 | 미측정 | 미측정 |

예정 검증: A/B 앱 분산, AZ 한쪽 앱 중단 시 ALB·잔여 앱의 외부 통신, RDS·Redis 장애 전환 후 재연결, 백업 복원, HPA·KEDA 확장. 상세 절차는 장애 시나리오·성능 테스트 문서에서 관리합니다.

온프레미스 예정 검증: 워커 노드 다운 시 파드 재배치, etcd 스냅샷 복구, MySQL 백업 복원, 온프레미스와 클라우드 복구 시간 비교.

## 알려진 한계

- 팀 검토 전 설계안이며 실제 계정·리전·버전·서버 크기·연결 상세는 미정입니다.
- 4주차 kubeadm 제어 노드 1대는 단일 장애 지점입니다. NAT·데이터 이중화만으로 클러스터 전체 고가용성이 완성되지는 않습니다.
- AZ 장애 시 남은 앱 용량과 재연결 동작을 검증해야 합니다. 장애 전환 중 일시 중단 가능성이 있습니다.
- Redis 복제는 비동기이므로 작업 유실·중복 처리 방지 설계가 별도로 필요합니다.
- 이 문서는 클라우드 설계 중심이며 온프레미스 상세·앱 인증·화면 설계는 각 담당이 보완합니다.
- 온프레미스 control plane도 1대라 단일 장애 지점입니다. control plane 장애 시 클러스터 관리가 멈추지만 실행 중인 파드는 유지됩니다.
- 온프레미스는 노트북 1대에서 실행되므로, 노트북이 꺼지거나 절전에 들어가면 개발 환경과 self-hosted runner가 함께 멈춥니다. 호스트는 전원 연결 시 절전을 해제해 운영합니다.
- 온프레미스에는 클라우드 로드밸런서가 없어 Ingress를 NodePort로 노출합니다.
- 온프레미스는 HTTP로 서비스하므로 운영과 쿠키 보안 설정(`COOKIE_SECURE`)이 다릅니다.

### 참고 자료

- [AWS: NAT AZ별 배치](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html)
- [AWS: RDS Multi-AZ DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)
- [AWS: Redis Multi-AZ와 장애 전환](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/AutoFailover.html)