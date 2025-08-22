# Spring Cloud Config Client 설정 가이드

## 📋 개요

이 문서는 Spring Cloud Config Server에서 중앙 집중식 설정을 사용하는 마이크로서비스(Config Client) 설정 방법을 상세히 안내합니다.

---

## 🏗️ 프로젝트 구조

```
your-microservice/
├── build.gradle                    # 의존성 설정
├── src/main/
│   ├── java/
│   │   └── YourServiceApplication.java
│   └── resources/
│       └── bootstrap.yml           # Config Client 연결 설정 (필수)
└── README.md
```

## 🎯 완전한 중앙 집중식 설정 철학

이 가이드는 **완전한 중앙 집중식 설정 관리**를 추구합니다:

### 핵심 원칙
- **Config Server Only**: 모든 설정은 Config Server에서만 관리
- **Bootstrap Only**: 각 마이크로서비스는 `bootstrap.yml`만 보유
- **No Local Config**: `application.yml` 파일을 사용하지 않음
- **Fail Fast 무시**: Config Server 의존성을 전제로 설계

### 🎯 이렇게 하는 이유
1. **설정 분산 방지**: 마이크로서비스별로 개별 설정 파일 관리 복잡성 제거
2. **중앙 집중 강화**: GitHub Repository에서 모든 환경의 모든 설정을 일괄 관리
3. **운영 편의성**: 설정 변경 시 Config Repository 하나만 수정하면 됨
4. **일관성 보장**: 모든 서비스가 동일한 설정 소스를 사용하여 일관성 확보
5. **DevOps 최적화**: CI/CD 파이프라인에서 설정 배포 자동화 최적화

---

## 📦 1. Gradle 의존성 설정

### dependency

```gradle
implementation 'org.springframework.cloud:spring-cloud-starter-config'
implementation 'org.springframework.cloud:spring-cloud-starter-bootstrap'
```

---

## ⚙️ 2. 설정 파일 구성

### 🚀 bootstrap.yml (핵심 설정)

**위치**: `src/main/resources/bootstrap.yml`

```yaml
# Config Client 연결 설정 (애플리케이션 시작 전 로드)
spring:
  application:
    name: user-service  # 🔥 중요: Config Repo의 폴더명과 일치해야 함
  
  cloud:
    config:
      # Config Server 연결 정보
      uri: http://localhost:8888  # Config Server 주소
      
      # 환경별 프로필 설정
      profile: default  # default, dev, prod 등
      label: main       # Git 브랜치명
      
      # 연결 설정
      fail-fast: true   # Config Server 연결 실패 시 애플리케이션 시작 중단
      retry:
        initial-interval: 1000      # 재시도 간격 (ms)
        multiplier: 1.1            # 재시도 간격 배수
        max-attempts: 6            # 최대 재시도 횟수
        max-interval: 2000         # 최대 재시도 간격 (ms)
      
      # 요청 타임아웃 설정
      request-connect-timeout: 5000  # 연결 타임아웃 (ms)
      request-read-timeout: 10000    # 읽기 타임아웃 (ms)

# Actuator 설정 (설정 리프레시용)
management:
  endpoints:
    web:
      exposure:
        include: health,info,refresh  # refresh 엔드포인트 노출
  endpoint:
    health:
      show-details: always
```

### ⚠️ application.yml을 사용하지 않는 이유

**중요**: 이 아키텍처에서는 `application.yml` 파일을 생성하지 않습니다.

**이유**:
1. **완전한 중앙집중화**: 모든 설정이 Config Server에서만 관리됨
2. **설정 충돌 방지**: 로컬 설정과 원격 설정 간의 우선순위 혼동 제거
3. **운영 일관성**: 개발/스테이징/운영 환경에서 동일한 설정 소스 사용
4. **관리 단순화**: 설정 변경 시 Config Repository만 수정하면 됨

**결과**: 마이크로서비스는 `bootstrap.yml`로만 Config Server에 연결하고, 모든 실제 설정은 Config Repository에서 가져옵니다.

---

## 🎯 3. Java 애플리케이션 설정

### YourServiceApplication.java

```java
package com.example.yourservice;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.context.config.annotation.RefreshScope;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
public class YourServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(YourServiceApplication.class, args);
    }
}

// 🔄 설정 변경 시 자동 리프레시되는 컨트롤러 예시
@RestController
@RefreshScope  // 🔥 런타임 설정 리프레시 지원
public class ConfigTestController {
    
    @Value("${app.message:Default Message}")
    private String message;
    
    @Value("${app.version:1.0}")
    private String version;
    
    @Value("${database.url:jdbc:h2:mem:testdb}")
    private String databaseUrl;
    
    @GetMapping("/config")
    public ConfigInfo getConfig() {
        return new ConfigInfo(message, version, databaseUrl);
    }
    
    // Config 정보를 담는 DTO
    public record ConfigInfo(String message, String version, String databaseUrl) {}
}
```

## ❌ 9. 문제 해결 가이드

### 자주 발생하는 오류

#### 1. Config Server 연결 실패

**증상**: `Could not resolve placeholder` 또는 `Connection refused`

**해결책**:
```yaml
# bootstrap.yml에서 fail-fast 설정 확인
spring:
  cloud:
    config:
      fail-fast: false  # 개발 시 임시로 false 설정
      retry:
        max-attempts: 3
```

#### 2. 애플리케이션 이름 불일치

**증상**: 기본값만 로딩되고 Config Server 설정이 적용되지 않음

**해결책**:
- `bootstrap.yml`의 `spring.application.name`이 Config Repository 폴더명과 정확히 일치하는지 확인

#### 3. 환경변수 치환 오류

**증상**: `${DB_PASSWORD}` 등이 그대로 표시됨

**해결책**:
```bash
# 환경변수 설정 확인
export DB_PASSWORD=actual_password
export JWT_SECRET=your_jwt_secret

# 또는 IDE 실행 환경에서 설정
```

### 디버깅 방법

```yaml
# Config Repository에서 로깅 레벨 설정 (user-service.yml)
logging:
  level:
    org.springframework.cloud.config: DEBUG
    org.springframework.web.client: DEBUG
```

**참고**: 로깅 설정도 Config Repository에서 관리하여 중앙집중화를 유지합니다.

---

## 📚 10. 참고 자료

### 설정 우선순위 (높은 순서)

1. **Command Line Arguments**
2. **System Properties (JVM)**
3. **OS Environment Variables**
4. **Config Server Properties** 🔥 (주요 설정 소스)
5. **bootstrap.yml** (연결 설정만)

## 🎯 체크리스트

설정이 완료되었다면 다음 항목들을 확인하세요:

- [ ] `build.gradle`에 Config Client 의존성 추가
- [ ] `bootstrap.yml`에 Config Server 연결 정보 설정
- [ ] `spring.application.name`이 Config Repository 폴더명과 일치
- [ ] Config Server가 실행 중
- [ ] GitHub Repository 권한 및 토큰 설정
- [ ] Config Repository에 서비스별 설정 파일 생성
- [ ] `/actuator/health` 엔드포인트로 연결 상태 확인
- [ ] 설정값이 올바르게 주입되는지 테스트
- [ ] `/actuator/refresh`로 런타임 리프레시 테스트

---

## 💡 Best Practices

1. **완전한 중앙집중화**: 모든 설정을 Config Repository에서만 관리
2. **보안**: 민감한 정보는 환경변수로 관리 (Config Repository에서 참조)
3. **네이밍**: 서비스명과 폴더명을 일관성 있게 유지
4. **프로파일**: 환경별로 명확히 분리된 설정 사용
5. **모니터링**: Actuator 엔드포인트를 통한 상태 모니터링
6. **문서화**: Config Repository에서 각 설정 항목의 용도와 기본값 문서화
7. **단순성**: 마이크로서비스는 bootstrap.yml만 보유하여 복잡성 제거
8. **일관성**: 모든 환경에서 동일한 설정 소스 사용

이 가이드를 통해 Spring Cloud Config Client를 성공적으로 설정하고 중앙 집중식 설정 관리의 이점을 활용할 수 있습니다.