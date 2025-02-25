## 적용 배경

저희 팀은 도커를 활용해 프로젝트를 배포하였습니다. 그 과정에서 도커 이미지의 용량을 조절해 컴퓨팅 리소르를 효율적으로 활용할 수 있는 방법 “Multi Stage Build” 를 적용해보라는 멘토님의 피드백에 따라 저희도 적용을 하게 되었습니다.

애플리케이션 개발 시에는 개발 환경에서 사용한 라이브러리나 개발 지원 툴이 제품 환경에서 반드시 사용되는 것은 아닙니다. 제품 환경에는 애플리케이션을 실행하기 위해 최소한으로 필요한 실행 모듈만 배치하는 것이 컴퓨팅 리소스를 효율적으로 활용할 수 있습니다.

기존에는 빌드와 실행 과정이 하나의 Dockerfile에 묶여 있었기 때문에, 빌드 시 필요한 도구들(예: Gradle, Maven, JDK 등)까지 함께 포함되어 최종 이미지 크기가 커지는 문제가 있었습니다. 하지만 Multi-Stage Build를 적용하면 빌드 과정에서 필요한 요소와 실행 단계에서 필요한 요소를 분리하여, 실행 환경에는 불필요한 파일이나 라이브러리를 포함하지 않도록 최적화할 수 있습니다.

## 해결방안

### AS-IS

```java
FROM openjdk:17-jdk

ARG JAR_FILE=./build/libs/order-management-platform-0.0.1-SNAPSHOT.jar
COPY ${JAR_FILE} app.jar

ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### TO-BE

```java
FROM openjdk:17-jdk AS build

ARG JAR_FILE=./build/libs/order-management-platform-0.0.1-SNAPSHOT.jar
COPY ${JAR_FILE} app.jar

FROM eclipse-temurin:17-jre AS runtime

COPY --from=build /app.jar /app.jar

ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### 서버 환경에서 도커 이미지 용량 확인

![기존 빌드 도커 이미지 size : 543MB > multi build stage 적용 도커 이미지 size : 325MB](attachment:2bb341ae-1e60-4ed8-a0d2-16555c1f8f16:image.png)

기존 빌드 도커 이미지 size : 543MB > multi build stage 적용 도커 이미지 size : 325MB

## 관련 질문

Multi-Stage Build를 적용하는 과정에서, 팀원 중 한 분이 **“왜 빌드할 때에는 JDK를 사용하고 실행할 때에는 JRE를 사용하는가?”** 라는 질문을 하셨습니다. 그리고 **“빌드할 때부터 JRE를 사용하면 안 되는가?”** 에 대한 논의도 있었습니다.

이를 이해하기 위해 먼저 JDK(Java Development Kit)와 JRE(Java Runtime Environment)의 차이를 살펴보겠습니다.

1. **JDK**
    - Java 애플리케이션을 개발하고 빌드할 수 있는 도구입니다.
    - 컴파일러(`javac`), 디버거, 다양한 개발용 라이브러리를 포함하고 있습니다.
    - 즉, 소스 코드(.java)를 바이트 코드(.class)로 변환하는 과정에 필요합니다.
2. **JRE**
    - Java 애플리케이션을 실행하기 위한 **최소한의 환경**입니다.
    - Java 가상 머신(JVM)과 Java 표준 라이브러리만 포함되어 있습니다.
    - 따라서, **빌드 과정에서는 필요하지 않으며, 실행 시에만 사용됩니다.**

### 왜 빌드할 때는 JDK를 사용하고 실행할 때는 JRE를 사용하는가?

**빌드 단계에서는 JDK가 필요합니다.**

- 빌드 과정에서 `javac`와 같은 컴파일러를 사용해 소스 코드를 바이트 코드로 변환해야 합니다.
- 또한, Maven 또는 Gradle 같은 빌드 툴을 사용할 경우, 이를 실행하기 위해 JDK가 필요합니다.

**실행 단계에서는 JRE만 필요합니다.**

- 빌드가 완료된 후에는 `.jar` 파일을 실행하기만 하면 되므로, 실행을 위한 최소한의 환경인 JRE만 필요합니다.
- JRE를 사용하면 불필요한 개발 도구를 제거할 수 있어 최종 이미지 크기를 줄일 수 있습니다.
- 특히 Docker 환경에서는 이미지 크기를 줄이는 것이 중요한데, JDK 기반 이미지를 사용하면 불필요한 툴이 포함되어 이미지 크기가 증가할 수 있습니다.

### 빌드할 때부터 JRE를 사용하면 안 되는가?

**빌드 단계에서 JRE만 사용하면 문제가 발생할 수 있습니다.**

- JRE에는 `javac`(Java Compiler)와 같은 개발 도구가 포함되어 있지 않으므로, 애플리케이션을 빌드할 수 없습니다.
- 예를 들어, `./gradlew build` 명령을 실행하려면 Gradle이 JDK 환경에서 동작해야 하지만, JRE만 설치되어 있다면 빌드가 실패할 것입니다.

이를 Multi-Stage Build로 적용하면, 최종 Docker 이미지에서 불필요한 개발 도구를 제거하여 보다 가볍고 실행에 최적화된 컨테이너 환경을 구성할 수 있습니다.

출처

https://kimjingo.tistory.com/63#google_vignette

https://www.youtube.com/watch?v=gV3_y-DaNr8