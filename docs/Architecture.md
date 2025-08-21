# Spring Cloud Config Server로 yml 설정 중앙 집중화 하기

1. github config-repo에서 각 서비스 별 yml 파일을 관리한다. (로컬 방식은 yml 업데이트 시 서버를 재실행해야 하는 문제가 있음)
2. 각 yml에서 사용하는 환경변수를 Jenkins Server에서 관리하고 CICD로 서버를 배포할 때 각 서버에 환경변수를 주입한다.
3. Spring Cloud Config Server에서 config-repo의 yml 파일들을 가져온다.
4. Micro Service(config client) 서버가 실행될 때 config server로부터 yml 파일을 받아온다.
5. POST /actuator/refresh 요청을 통해 yml 파일 수정 사항이 생기면 서버를 재실행할 필요없이 실시간으로 업데이트 한다.
6. Spring Cloud Bus로 Github Webhook과 연동하여 별도의 요청없이 yml을 github에 push하면 자동으로 반영한다.

<br>

```mermaid
 sequenceDiagram
      participant DEV as 개발자
      participant REPO as Config Repository<br/>(GitHub)
      participant JENKINS as Jenkins Server
      participant CONFIG as Config Server<br/>:8888
      participant USER as User Service<br/>:8081
      participant GATEWAY as Gateway Service<br/>:8080

      Note over DEV, GATEWAY: 1. 설정 변경 및 배포
      DEV->>REPO: Push config changes
      REPO->>JENKINS: Webhook trigger

      Note over JENKINS: 환경변수 준비
      JENKINS->>CONFIG: Deploy with ENV vars<br/>(DB_PASSWORD, JWT_SECRET)
      JENKINS->>USER: Deploy with ENV vars
      JENKINS->>GATEWAY: Deploy with ENV vars

      Note over DEV, GATEWAY: 2. 서비스 시작 시퀀스
      CONFIG->>REPO: Fetch YAML files<br/>(user-service.yml, gateway-service.yml)

      USER->>CONFIG: GET /user-service/default
      CONFIG->>USER: Return YAML with ${variables}
      Note over USER: 환경변수 치환<br/>${DB_PASSWORD} → actual_password

      GATEWAY->>CONFIG: GET /gateway-service/default
      CONFIG->>GATEWAY: Return YAML with ${variables}
      Note over GATEWAY: 환경변수 치환<br/>${JWT_SECRET} → actual_secret

      Note over DEV, GATEWAY: 3. 런타임 설정 새로고침
      DEV->>CONFIG: POST /actuator/refresh
      CONFIG->>REPO: Re-fetch latest configs
      CONFIG->>USER: Push config updates
      CONFIG->>GATEWAY: Push config updates
```

## 구현 과정

<!-- 마이크로 서비스 구현 전 진행 -->

1. Spring Cloud Config Server를 로컬 파일 읽기 방식으로 구현
2. Github config-repo 읽기 방식으로 개선
3. 일단 환경변수는 로컬에서 관리하고 로컬에서 모든 마이크로서비스를 구동하면서 개발 진행
<!-- 각 마이크로 서비스를 구현하고 나서 진행  -->
4. Jenkins CICD 구현
5. Spring Cloud Bus + Github Webhook 조합으로 push event trigger를 통해 업데이트 자동화

<br>

## 참고

### 🗂️ Config Repo 폴더 구조

```
config-repo/
├── user-service/
│ ├── user-service.yml
│ ├── user-service-dev.yml
│ └── user-service-prod.yml
├── gateway-service/
│ ├── gateway-service.yml
│ ├── gateway-service-dev.yml
│ └── gateway-service-prod.yml
```

<br>

### 🛡️ 네트워크 격리

#### 📍 핵심 개념
Config Server는 **내부 인프라 서비스**로, 외부 인터넷에 직접 노출할 필요가 없음.   
마이크로서비스들만 접근하면 되는 서비스이므로 **Private Network** 내부에 배치하여 보안을 강화.

#### 🏗️ 네트워크 구조

```
🌐 인터넷 (Internet)
    ↓
🔒 방화벽/보안그룹 (차단)
    ↓
🌐 Public Network (외부 접근 가능)
    └── 🚪 Gateway Service (8080) - Load Balancer 역할
    
🏠 Private Network (내부 네트워크)
    ├── 🔧 Config Server (8888)
    ├── 👤 User Service (8081)
    └── 📦 Product Service (8082)
    
🔑 VPN Gateway ← 👨‍💻 개발자 (관리용 접근)
```

#### 🎯 접근 권한 설계

**✅ 허용되는 접근:**
- **마이크로서비스 → Config Server**: 설정 파일 요청
- **개발자 (VPN 경유) → Config Server**: 모니터링 및 디버깅
- **CI/CD (Jenkins) → Config Server**: 배포 및 헬스체크

**❌ 차단되는 접근:**
- **인터넷 → Config Server**: 직접 접근 완전 차단
- **외부 IP → Config Server**: 보안그룹에서 차단

#### 🔧 실제 구현 방법

##### **VPC 기반 클라우드 아키텍처**

🏠 **VPC (Virtual Private Cloud) 구성:**
```
MSA-VPC (10.0.0.0/16)
├── Internet Gateway
├── Public Subnet (10.0.1.0/24)
│   └── 🚪 Gateway Service (Load Balancer 역할)
└── Private Subnet (10.0.2.0/24)
    ├── 🔧 Config Server
    ├── 👤 User Service
    ├── 📦 Product Service
    └── 🛡️ NAT Gateway (외부 통신용)
```

🔒 **VPC 보안 정책:**

**🌐 Public Subnet (Gateway Zone)**
- **인터넷 게이트웨이**: 외부 트래픽 수신
- **Gateway Service**: 모든 외부 요청의 진입점
- **포트**: 8080 (HTTPS/HTTP)
- **접근**: 인터넷 전체 허용

**🏠 Private Subnet (Internal Zone)**
- **Config Server**: 설정 관리 전용
- **Backend Services**: 비즈니스 로직 처리
- **NAT Gateway**: 외부 API 호출 시에만 사용
- **접근**: VPC 내부 + VPN만 허용

🛡️ **네트워크 ACL 및 라우팅:**
```
Internet Gateway ← Public Subnet ← Private Subnet
       ↑                ↓               ↑
   외부 트래픽      Gateway Service   내부 서비스들
                        ↓               ↑
                 Route Table      NAT Gateway
```

🎯 **서비스 간 통신 흐름:**
1. **외부 → Gateway**: Internet Gateway 경유
2. **Gateway → Backend**: VPC 내부 라우팅
3. **Backend → Config**: VPC 내부 DNS
4. **Backend → 외부 API**: NAT Gateway 경유

💡 **VPC 구성의 장점:**
- **자동 격리**: 네트워크 레벨에서 보안 경계 생성
- **DNS 자동 해결**: 서비스명으로 내부 통신
- **확장성**: 새 서비스는 Private Subnet에 추가만
- **비용 효율**: 별도 Load Balancer 불필요
- **관리 단순화**: IP 대역 관리 자동화

#### 💡 왜 이렇게 해야 할까요?

**🔒 보안 강화:**
- Config Server에는 **민감한 설정 정보**가 포함될 수 있음
- 외부 공격자가 설정 정보에 접근하는 것을 원천 차단

**🚀 성능 향상:**
- 내부 네트워크 통신으로 **빠른 응답속도** 보장
- 외부 인터넷을 거치지 않아 **지연시간 최소화**

**🛠️ 관리 편의성:**
- 개발자는 **VPN으로만 접근**하여 디버깅 및 모니터링
- **권한 있는 사용자만** 관리 가능

#### 🔍 개발자 접근 시나리오

```bash
# 1. VPN 연결
vpn connect company-vpn

# 2. Config Server 상태 확인
curl http://10.0.2.100:8888/actuator/health

# 3. 특정 서비스 설정 조회  
curl http://10.0.2.100:8888/user-service/prod

# 4. 전체 서비스 설정 새로고침
curl -X POST http://10.0.2.100:8888/actuator/refresh
```

<br>

### 🔑 GitHub Personal Access Token 생성 방법

1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token → 권한 선택:

    - repo (Full control of private repositories)
    - read:org (Read org and team membership)

3. 생성된 토큰을 GITHUB_TOKEN으로 설정
