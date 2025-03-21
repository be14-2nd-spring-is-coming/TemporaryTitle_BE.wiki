# 프로젝트 패키지 구조 설명

## 📌 패키지 구조
```
be14-2nd-project-structure
  └─ com
    └─ sic
      └─ marktory
         └─ member
            ├─ command
            │  ├─ application
            │  │  ├─ controller
            │  │  ├─ dto
            │  │  └─ service
            │  └─ domain
            │     ├─ aggregate
            │     └─ repository
            ├─ common
            ├─ config
            └─ query
               ├─ controller
               ├─ dto
               ├─ mapper
               └─ service
```

## 📌 패키지 설명

### ✅ CQRS 패턴 적용
- **Command (JPA)** : 데이터 변경(Create, Update, Delete)과 관련된 패키지
- **Query (MyBatis)** : 데이터 조회(Read)와 관련된 패키지
- 도메인 단위로 **Query**와 **Command**를 분리하여 개발 진행

### ✅ 패키지별 역할
#### 1. `command`
- **application** : 비즈니스 로직 담당
  - `controller` : API 요청을 받아 서비스 호출
  - `dto` : 데이터 전달을 위한 객체
  - `service` : 핵심 비즈니스 로직 처리
- **domain** : 데이터와 직접 소통하는 계층
  - `aggregate` : 도메인 엔티티 및 애그리게이트 루트 관리
  - `repository` : 데이터 저장소와 소통 (JPA 활용)

#### 2. `query`
- **controller** : 조회용 API를 제공
- **dto** : 조회 데이터를 담는 객체
- **mapper** : MyBatis 기반으로 SQL 실행
- **service** : 데이터 조회 관련 비즈니스 로직 처리

#### 3. `common`
- 프로젝트에서 공통적으로 사용하는 클래스들을 모아둔 패키지
- 예외 처리, API 응답 클래스, Enum, 스케줄러(블랙리스트 관리) 등 포함

#### 4. `config`
- 라이브러리 및 서버 설정 관련 패키지
- 마이바티스 설정, 로그인 시 JWT 토큰 설정, 데이터베이스 설정 등을 관리

#### 5. `infrastructure`
- 외부 API 및 외부 서버와 통신이 필요한 경우 사용
- 현재는 모놀리스 방식으로 개발하지만, MSA 적용 시 활용 예정
- ex) 유레카 서버 설정 등

## 📌 개발 방식
- **Command**와 **Query**를 분리하여 역할을 명확히 구분
- **MSA 전환은 프로젝트 통합 시점에서 진행 예정**

