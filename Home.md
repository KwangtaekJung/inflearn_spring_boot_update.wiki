**[My Wiki Home](https://github.com/KwangtaekJung/KwangtaekJung.github.io/wiki)**


- 커리큘럼 총 42 개 (6시간 31분의 수업)


## 섹션 0. 스프링 부트 2.1
13 강 ∙ 2시간 6분
- 강의 자료
- 스프링 부트 2.1 변경 내역 소개
  - https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.1-Release-Notes
  - 출시일: 2018년 10월
  - 자바 11 지원
  - Spring Framework 5.1
  - Spring Data JPA, lazy 모드 지원
  - 의존성 변경
  - Bean Overriding을 기본으로 허용하지 않도록 변경
  - Actuator에 "/info"와 "/health"공개하도록 바뀜
  - 프로퍼티 변경
  - 로깅 그룹
- 의존성 변경
  - Spring Framework 5.0 -> Spring Framework 5.1
  - JUnit 4.12 -> JUint 5.2
  - Tomcat 8.5.39 -> Tomcat 9
    - BIO -> NIO
  - Hibernate 5.2 -> Hibernate 5.3
    - suport JPA 2.2
- Spring-JCL
  - 기본 개념
    - Logging Facade
      - JCL (Jakarta Commons Logging)
        - Runtime에 Logger 선택(binding 한다), 문제가 많았음 -> 현재는 거의 사용되지 않음.
      - SLF4J: Compile에 Logger 선택
    - Logger
      - JUL / Log4j / Log4j2 / Logback
  - 문제1. 기존에 이미 다른 로깅 퍼사드나 로거를 사용중인  프로젝트는 어떻게?
    - Bridge를 사용한다.
      - App -> JCL -> JCL-over-SLF4J -> SLF4J -> Binder -> Logger
  - 문제2. classpath에 여러 Logg가 설정되어 있을 경우, SLF4J가 사용할 로거는 어떻게 정하나?
    - Binder를 사용한다.
      - App -> SLF4J -> Log4J-SLF4J -> Log4j2
      - App -> SLF4J -> logback-classic -> Logback
  - Spring-JCL의 등장 
    - Bridge 겸 Binder이다
    - JCL-over-SLF4J 대체제
      - classpath에 Log4J2가 있다면 JCL을 사용한 코드가 Log4j2를 사용한다.
      - classpath에 SLF4J가 있다면 JCL을 사용한 코드가 SLF4J를 사용한다.
    - `Log42를 사용할 때는 별다른 브릿지나 바인더가 필요 없다.`
    - `SLF4J를 사용할 때에도 JCL을 굳이 exclusion하거나 JCL용 브릿지를 추가할 필요 없다.`
  - Spring Boot 2.x 로깅 시스템
    - App -> SLF4J -> logback-classic -> Logback
    - spring-core
      - spring-jcl
    - spring-boot-starter-logging
      - logback-classic
- 로거 변경하기
- 빈 오버라이딩 기본 설정 변경
  - Spring Boot의 Bean 등록
    - application에 정의한 Bean 등록
    - 자동 설정이 제공하는 빈 등록
  - 자동 설정 과정에서 기존 빈을 overriding 할 수 있던 부분이 허용하지 않도록 변경되었다.
    - Property를 변경해서 Bean Overriding을 허용할 수도 있지만 자동 설정에서 Condition* 애노테이션을 이용하는 것을 더 권장한.
      - spring.main.allow-bean-definition-overriding=true
- 자동 설정 지원
  - TaskExecutionAutoConfiguration
    - @EnableAsync / @Async
  - TAskSchedulingAutoConfiguration
    - @EnableScheduling / @Scheduled
  - spring-boot-starter-data-jdbc
- 프로퍼티 변경
  - https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.1.0-Configuration-Changelog
  - spring.data.jpa.repositories.bootstrap-mode=defered / lazy
- 프로퍼티 마이그레이터
  - spring-boot-properties-migrator
    - property가 어떻게 변경되었는지 알려주는 툴
    - 기존 deprecated된 설정도 동작하게 해준다.
- JUnit 5
  - Spring-Boot 2.1을 사용한다고 JUnit5가 기본 들어있지는 않다는 점에 유의할 것.
    - 명시적으로 JUnit5 의존성 추가 필요함. (org.junit.jupiter/junit-jupiter-api)
  - https://junit.org/junit5/docs/current/user-guide/
- DataSize
  - org.springframework.util.unit.DataSize
- 로그 그룹
  - 로그 그룹을 직접 만들 수 있다.
    - logging.group.XXX=org.springframework.data, org.hibernate, javax.persistence
      - 만든 로그 그룹에 레벨을 설정하면 그룹 전체에 다 적용된다.
      - logging.level.XXX=debug
  - 미리 만들어 놓은 로그 그룹을 이용할 수도 있다.
    - logging.level.web=DEBUG
    - logging.level.sql=DEBUG
      - logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE `=> SQL내 파라미터 출력`
- Actuator 관련 변경
  - /info, /health endpoint가 Spring Security를 추가하더라도 기본적으로 노출됨.
  - /info 정보 추가
    - 사용자가 정의한 값을 포함한 info.xxx의 모든 Properties
    - git.properties `-> build plugin 추가 필요함`
    - META-INF/build-info.properties `-> build maven plugin에 build-info goal 추가 필요`
## 섹션 1. 스프링 부트 2.2
8 강 ∙ 1시간 8분
- 스프링 부트 2.2 변경 내역 소개
  - https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.2-Release-Notes
  - 출시일: 2019년 10월
  - Java 13 Support
    - Spring Boot 2.2 adds support for Java 13. Java 8 and 11 are also supported.
  - 의존성 변경
  - 초기화 지연을 통해 애플리케이션 구동 시간 줄이는 기능 추가
  - Immutable @ConfigurationProperties
  - Actuator, health 그룹 지원
- 스프링 HATEOAS API 변경 내역
  - Spring Hateoas 0.25 -> 1.0.*
- 의존성 및 프로퍼티 변경
  - 의존성 변경
    - SpringFramework 5.1 -> 5.2
      - Spring WebFlux 기반 코틀린 코루틴 지원
      - RSocket 지원
      - R2DBC 지원: https://r2dbc.io 
      - JUnit Jupiter 5.7 지원
      - @Configuration에 proxyBeanMethods 속성 추가
        - @Configuration 객체도 주입 받을 수 있고 하위에 선언되어 있는 Bean들에 대한 제어를 위해 사용된다.
          - ex) @Autowired MyAppConfiguration myAppConfiguration `-> 굳이 이렇게 쓰는 경우가 있는가?`
        - 그냥 @Configuratino 하위에 @Bean으로 선언한 객체를 주입받아서 사용하는게 일반적일것 같다.
    - Spring Security 5.2
    - Spring Data Moore
    - JUnit 5 
      - spring-boot-starter-test now provides JUnit 5 by default.
  - Property 변경 (Deprecations in Spring Boot 2.2)
    - logging.file -> logging.file.name
    - logging.path -> logging.file.path
- 성능 개선
  - Spring Boot Application을 최대한 빠르게 띄우고 싶다면?
    - @Configuration(proxyBeanMethods = flase)
    - spring.main.lazy-initialization=true
    - spirng.data.jpa.repositories.bootstrap-mode=lazy
    - spring.jmx.enabled=false (by default)
  - 초기 구동 시간의 개선이므로 실제 요청 처리 시점에 지연이 발생할 수 있고 초기 구동 시 발생해야 할 문제점이 애플리케이션 동작 에 발생할 수 있다.
- @ConfigurationProperties 개선
  - Properties로 선언한 값들을 Bean 형태로 등록해서 꺼내 쓰기 위한 기능인데,
    - MyProperties.class 정의 후 @ConfigurationProperties(predix = 'myinfo')를 붙인다.
      - Bean으로 등록하기 위해... 
        - MyProperties.class에 @Component를 또 추가하거나 또는
        - @EnableConfigurationProperties(MyProperties.class)에 하나 하나 적어줘야 한다.
    - 개선
      - @ConfigurationPropertiesScan을 붙이면 Bean으로 자동 등록해준다.
  - Immutable @ConfigurationProperties 지원
    - MyProperties.class에 setter가 있어서 사용자가 선언한 properties 값들이 아닌 다른 값으로 변경할 수 있다.
    - 개선
      - @ConstructorBinding
      - 생성자를 통해 properties vlaues들을 binding 하므로 setter를 없앨 수 있다. Immutable 하게 만들 수 있다.
        - 기존에는 Setter를 통해서 Binding 기능을 지원했음. 

- Actuator, health 엔드포인트 변경

## 섹션 2. 스프링 부트 2.3
12 강 ∙ 2시간
- 스프링 부트 2.3 변경 내역 소개
01:52
- 의존성 및 프로퍼티 변경
13:13
- 스프링 부트 애플리케이션 도커 이미지 만들기
18:01
- 보다 효율적인 도커 이미지 만들기
11:11
- 스프링 부트로 효율적인 도커 이미지 만들기
17:38
- Graceful 셧다운
10:01
- Liveness와 Readiness 1부
07:55
- Liveness와 Readiness 2부
12:29
- Liveness와 Readiness 쿠버네티스 연동
12:04
- @ConfigurationProperties 퀴즈
04:37
- Actuator, configprops 엔드포인트 개선
06:15
- Properties 파일에 한글을 쓰면 왜 깨질까
04:54

## 섹션 3. 스프링 부트 2.4
9 강 ∙ 1시간 16분
- 스프링 부트 2.4 변경 내역 소개
07:08
- 의존성과 프로퍼티 변경
12:13
- 설정 파일 처리 방식 변경
17:16
- 설정 파일 추가
06:00
- Configuration Tree 지원
04:58
- 스프링 부트와 쿠버네티스 ConfigMap 연동
12:12
- 클라우드 플랫폼 기반 설정
04:23
- 프로파일 그룹
04:49
- 설정 파일 변경 마무리
07:09