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
  - Logging Facade
    - JCL: Runtime에 Logger 선택, 문제가 많음 -> 현재는 사용되지 않음.
    - SLF4J: Compile에 Logger 선택
  - Logger
    - JUL
    - Log4j
    - Log4j2
    - Logback
- 로거 변경하기
- 빈 오버라이딩 기본 설정 변경
- 자동 설정 지원
17:35
- 프로퍼티 변경
09:15
- 프로퍼티 마이그레이터
08:21
- JUnit 5
12:47
- DataSize
04:40
- 로그 그룹
07:16
- Actuator 관련 변경
10:15

## 섹션 1. 스프링 부트 2.2
8 강 ∙ 1시간 8분
- 스프링 부트 2.2 변경 내역 소개
03:53
- 스프링 HATEOAS API 변경 내역
06:21
- 의존성 및 프로퍼티 변경 1부
05:58
- 의존성 및 프로퍼티 변경 2부
11:57
- 성능 개선
16:30
- @ConfigurationProperties 개선 1부
07:00
- @ConfigurationProperties 개선 2부
06:23
- Actuator, health 엔드포인트 변경
10:12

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