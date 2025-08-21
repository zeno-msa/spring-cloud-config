# Spring Cloud Config Server 설정 가이드

## 📋 개요
이 문서는 `application.yml` 파일의 각 설정 항목에 대한 상세한 설명을 제공합니다.

---

## 🏗️ 기본 서버 설정

### server.port: 8888
- **설명**: Config Server가 실행될 포트 번호
- **기본값**: 8888 (Spring Cloud Config Server 표준 포트)
- **용도**: 다른 마이크로서비스들이 이 포트로 설정을 요청

---

## 🌐 Spring Cloud Config 설정

### spring.application.name
- **설명**: 애플리케이션 이름
- **값**: spring-cloud-config
- **용도**: 서비스 식별 및 모니터링

### spring.cloud.config.server.git
GitHub Repository 연동을 위한 Git 설정

#### uri
- **설명**: GitHub Repository URL
- **형식**: `https://github.com/username/repository-name.git`

#### default-label
- **설명**: 기본 브랜치명
- **값**: main
- **용도**: 설정을 가져올 기본 브랜치 지정

#### username & password
- **설명**: GitHub 인증 정보
- **username**: GitHub 사용자명 (환경변수: `GITHUB_USERNAME`)
- **password**: Personal Access Token (환경변수: `GITHUB_TOKEN`)
- **보안**: 민감정보이므로 반드시 환경변수 사용

#### search-paths
- **설명**: Repository 내에서 설정 파일을 찾을 경로
- **값**: `'{application}'`
- **의미**: 각 서비스명으로 된 폴더에서 설정 파일 검색
- **예시**: 
  - user-service → `user-service/` 폴더에서 검색
  - gateway-service → `gateway-service/` 폴더에서 검색

#### clone-on-start
- **설명**: 서버 시작 시 Repository 즉시 복제 여부
- **값**: true
- **장점**: 시작 시 연결 문제를 즉시 감지 가능

#### force-pull
- **설명**: 항상 최신 상태로 강제 업데이트
- **값**: true
- **장점**: 로컬 캐시 문제 방지, 항상 최신 설정 보장

### spring.cloud.config.server.health
Repository 연결 상태 모니터링 설정

#### repositories
- **설명**: 모니터링할 Repository 목록
- **구조**: 
  ```yaml
  repositories:
    config-repo:          # 식별자 (임의 이름)
      label: main         # 체크할 브랜치
      name: config-repo   # Repository 이름
      profiles: default   # 체크할 프로필
  ```

#### 용도
- `/actuator/health` 엔드포인트에서 Repository 연결 상태 확인
- CI/CD 파이프라인에서 배포 가능 여부 판단
- 운영 모니터링 시스템과 연동

### spring.profiles.active
- **설명**: 활성 프로필
- **값**: git
- **의미**: Git 방식으로 설정 파일 로딩 (native 대신)

---

## 📊 Management 설정 (Actuator)

### management.endpoints.web.exposure.include
- **설명**: 외부에 노출할 Actuator 엔드포인트
- **값**: health, info
- **용도**:
  - `/actuator/health`: 서버 상태 확인
  - `/actuator/info`: 애플리케이션 정보 확인

### management.endpoint.health.show-details
- **설명**: Health 엔드포인트 상세 정보 표시 조건
- **값**: always
- **옵션**:
  - `never`: 상세정보 절대 표시 안함
  - `when-authorized`: 인증된 사용자만 상세정보 표시
  - `always`: 항상 상세정보 표시 (개발환경 권장)
- **의미**: 개발 단계에서는 디버깅을 위해 always 사용

---

## 📝 Logging 설정

### logging.level
- **org.springframework.cloud.config**: INFO
  - Config Server 관련 로그 레벨
  - 설정 로딩, Repository 연동 상태 등 정보 로그
- **root**: WARN
  - 전체 애플리케이션 기본 로그 레벨
  - 경고 이상만 로그 출력

---

## 🔧 환경변수 목록

실행 시 설정해야 할 환경변수들:

```bash
# GitHub 인증 정보
export GITHUB_USERNAME=your-github-username
export GITHUB_TOKEN=ghp_your-personal-access-token
```

---

## 🚀 Repository 구조

설정에 따른 GitHub Repository 구조:

```
config-repo/
├── application.yml              # 전체 서비스 공통 설정
├── application-dev.yml          # 개발환경 공통 설정
├── application-prod.yml         # 운영환경 공통 설정
├── user-service/               # User Service 전용 폴더
│   ├── user-service.yml        # 기본 설정
│   ├── user-service-dev.yml    # 개발환경 설정
│   └── user-service-prod.yml   # 운영환경 설정
├── gateway-service/            # Gateway Service 전용 폴더
│   ├── gateway-service.yml
│   ├── gateway-service-dev.yml
│   └── gateway-service-prod.yml
└── product-service/            # Product Service 전용 폴더
    ├── product-service.yml
    └── product-service-dev.yml
```

---

## 🔍 Health Check 예시

### 정상 상태 응답
```bash
curl http://localhost:8888/actuator/health
```

```json
{
  "status": "UP",
  "components": {
    "configServer": {
      "status": "UP",
      "details": {
        "config-repo": {
          "status": "UP",
          "details": {
            "repository": "https://github.com/user/config-repo.git",
            "label": "main"
          }
        }
      }
    }
  }
}
```

### 연결 실패 응답
```json
{
  "status": "DOWN",
  "components": {
    "configServer": {
      "status": "DOWN",
      "details": {
        "config-repo": {
          "status": "DOWN",
          "details": {
            "error": "Cannot clone repository"
          }
        }
      }
    }
  }
}
```