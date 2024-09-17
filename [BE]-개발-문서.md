# 기술 스택
## JAVA: `JDK 21`
- 스프링 부트3부터 17이 필수이고, 장기 지원의 이유로 프로젝트 시작일 기준 안정적인 버전 중 가장 최신 버전인 21을 선택하였습니다.
- UTF-8이 기본값으로 사용되기 때문에 채택했습니다.

## Spring Boot: `3.2.9`

## postgreSQL: 
- 

---
# 디렉터리 구조

- 도메인 안에 mvc 계층 디렉터리 가짐
    
    ```
    도메인
    ├── domain
    │   └── entity
    ├── service
    └── ui
        └── dto
	     ├── request
	     └── response
    ```
    
- 도메인과 같은 단에 `글로벌(global)` 디렉터리
    - 그 안에는 `예외(exception)`, `컨피그(configuration)` etc

---
# 코드 컨벤션
## 기본 코드 스타일
- [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)


## 상세 코드 컨벤션
### 4-tier architecture

#### Presentation Layer

- **컨트롤러**
    - 네이밍 : `Domain + Controller`
- **DTO**
  - request / response 폴더 분리하기
  - 요청 dto 네이밍 : `Domain + Request`
  - 응답 dto 네이밍 : `Domain + Response`
  - `Record` 사용
  - 기본(원시)형 타입으로 선언하기

#### Business Logic Layer

- **서비스**
    - query - `Domain + Query + Service`
    - query 외 - `Domain + Command + Service`

#### Data Access Layer

- **레퍼지토리**
    - 네이밍 : `Domain + Repository`
- **엔티티**
    - 빌더 사용
    - setter 사용 X
        - 업데이트에 필요한 메서드 생성해서 사용하기
    - 롬복(Lombok)
    
    ```java
    @Getter
    @Builder
    @NoArgsConstructor(access = PROTECTED)
    @AllArgsConstructor(access = PRIVATE)
    ```
    
    - id 생성 전략 : `GenerationType.IDENTITY`
    - 모든 엔티티에 id 필드에 @Column 어노테이션 추가
    - 모든 필드의 타입은 참조형으로 통일
    - 선언 이후 변동이 없는 필드에 한해서 `final` 선언하기
    - 일대일, 다대일 연관관계 지연 로딩 설정하기 (`fetch = FetchType.LAZY`)

### Exception enum 
- 400번대 상태 코드의 경우, 
  - 상수 마지막에 상태코드 사유 구절 붙이기
  - Ex. `DIARY_NOT_FOUND`
- 500번대 상태 코드의 경우, 
  - 상수명 마지막에 Java Exception 네이밍 붙이기
  - 어떤 에러인지 직관적으로 이해할 수 있는 네이밍
  - Ex. 

### import문
- 와일드 카드 사용 지양

### 매개변수 줄바꿈
- 100줄이 넘지 않으면 한 줄로 작성
- 넘는 경우, 한 줄에 매개변수 하나씩
```java
public ReservationService(
            ReservationRepository reservationRepository,
            ReservationValidator reservationValidator) {
        this.reservationRepository = reservationRepository;
        this.reservationValidator = reservationValidator;
    }
```

### 테스트
 