- 로깅은 프로그램 동작 시 발생하는 모든 일(서비스 동작 상태 및 장애)을 기록하는 행위를 말하며, 이를 통해 애플리케이션의 동작을 이해하고 모니터링하는 데 도움이 됩니다.

### System.out.println() 사용 지양
![image](https://github.com/user-attachments/assets/377cf6b2-b348-4bb9-aff9-4c764a89aa67)
- System.out.println() 등의 코드 내부 구현을 살펴보면, 메소드 내 부분적으로 synchronized 키워드가 붙어 있어 임계 영역이 존재합니다. 이로 인해 멀티 스레드 환경에서 동작할 때, 성능 측면에서 좋지 못한 영향을 끼칠 수 있습니다.

## 로깅 프레임워크(Logging Framework)

SLF4J, Logback 과 같은 로깅 프레임워크를 통해 로깅을 수행합니다. 해당 프레임 워크에서는 6가지 레벨로 로그를 나누어 관리할 수 있도록 돕습니다.

### 로그 레벨

- **Fatal** : 매우 심각한 에러, 프로그램이 종료되는 경우
- **Error** : 의도하지 않은 에러가 발생한 경우, 프로그램이 종료될 정도는 아닌 경우
- **Warn** : 에러가 될 수 있는 잠재적 가능성이 있는 경우
- **Info** : 명확한 의도가 있는 에러, 요구사항에 따라 시스템 동작을 보여주는 경우
- **Debug** : Info 레벨보다 더 자세한 정보가 필요한 경우
- **Trace** : Debug 레벨보다 더 자세한 정보를 제공, 개발 환경에서 버그를 해결하기 위해 사용

### SLF4J

- Simle Logging Facade for Java의 약자로 다양한 로깅 프레임워크에 대한 추상화(인터페이스) 역할을 하는 프레임워크입니다.
    - 실제 동작하는 구현체에 대한 정보를 클라이언트 코드에서는 몰라도 된다는 점에서 개방 폐쇄 원칙, 의존 역전 원칙이 잘 적용되었다고 볼 수 있습니다.

### logback

- Log4j를 토대로 만들어진 로깅 프레임워크 중 하나로 SLF4J의 구현체입니다.
- 스프링 프레임워크에서 채택하여 사용되어 지고 있습니다.

## logback 설정요소

**Logger**

- 실제 로깅을 수행하는 구성요소입니다.
- 로거가 사용 가능한 다섯 가지 레벨인 TRACE, DEBUG, INFO, WARN, ERROR 속성을 통해서 출력할 로그의 레벨을 조정할 수 있습니다.

**Appender**

- Logback은 로그 이벤트를 write하는 작업을 Appender에게 위임합니다. 즉, Appender는 로그 메세지가 출력될 대상을 결정합니다.
    - ConsoleAppender, FileAppender, RollingFileAppender 등을 제공합니다.

**Encoder(Layout)**

- Encoder는 로그 이벤트를 바이트 배열로 변환하고, 해당 바이트 배열을 OutputStream에 쓰는 작업을 담당합니다.
    - Appender에 포함되어 사용자가 지정한 형식으로 표현 될 로그 메시지를 변환하는 역할을 담당하는 요소입니다.

## 구현

- spring-logback.xml 파일을 생성하여 로깅 설정을 작성합니다.
  - info 레벨의 로그와 warn 이상의 로그를 분리하여 파일로 생성하기 위한 appender 설정 파일을 작성합니다.
    - info-file-appender.xml와 error-file-appender.xml 로 분리해 작성하였습니다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <!-- 로그 파일 경로 및 이름 설정 -->
    <property name="LOG_TEMP" value="./logs"/>
    <!-- 로그 패턴에 색상 적용 %clr(pattern){color} -->
    <conversionRule conversionWord="clr" converterClass="org.springframework.boot.logging.logback.ColorConverter"/>
    <!-- 로그 패턴 설정 -->
    <property name="LOG_PATTERN"
              value="[%d{yyyy-MM-dd HH:mm:ss}:%-3relative]  %clr(%-5level) %clr(${PID:-}){magenta} %clr(---){faint} %clr([%15.15thread]){faint} %clr(%-40.40logger{36}){cyan} %clr(:){faint} %boldWhite([%C.%M:%yellow(%L)]) - %msg%n"/>

    <!-- logback 에서 제공하는 설정 파일을 활용해 로깅을 수행할 수도 있습니다. -->
    <!--    <include resource="org/springframework/boot/logging/logback/defaults.xml" />-->
    <!--    <include resource="org/springframework/boot/logging/logback/console-appender.xml" />-->
    <!--    <include resource="org/springframework/boot/logging/logback/file-appender.xml" />-->

    <!-- Console Appender -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
        </encoder>
    </appender>

    <!-- 프로파일에 따라 로깅 정책을 다르게 작성할 수 있습니다. -->
    <springProfile name="!(prod|dev)">
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
        </root>
    </springProfile>

    <springProfile name="(prod|dev)">
        <property name="INFO_FILE" value="${LOG_TEMP}/spring.log}"/>
        <property name="ERROR_FILE" value="${LOG_TEMP}/spring_error.log}"/>

        <include resource="info-file-appender.xml"/>
        <include resource="error-file-appender.xml"/>

        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
            <appender-ref ref="INFO_LOG"/>
            <appender-ref ref="ERROR_LOG"/>
        </root>
    </springProfile>
</configuration>
```

- info-file-appender.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>

<included>
    <appender name="INFO_LOG" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <!-- 해당 파일 appender에서는 INFO 레벨의 로그만 수집합니다. -->
        <filter class="ch.qos.logback.classic.filter.LevelFilter">
            <level>info</level>
            <onMatch>ACCEPT</onMatch>
            <onMismatch>DENY</onMismatch>
        </filter>
        <!-- 출력패턴 설정-->
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
        </encoder>
        <file>${INFO_FILE}</file>

        <!-- File Rolling 정책 -->
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <!-- .gz,.zip 등을 넣으면 자동 일자별 로그 파일 압축 -->
            <fileNamePattern>${INFO_FILE}.%d{yyyy-MM-dd}.%i.gz</fileNamePattern>
            <!-- Application 기동 시 기존 아카이브 파일 삭제 -->
            <cleanHistoryOnStart>false</cleanHistoryOnStart>
            <maxFileSize>100MB</maxFileSize>
            <!-- 아카이브 삭제 조건 1 : maxHistory 일자별 로그 파일 최대 보관일(단위: 일), 설정 일 초과 시 파일 자동 제거 -->
            <maxHistory>10</maxHistory>
            <!-- 아카이브 삭제 조건 2 : totalSizeCap, maxHistory 속성 설정 시에만 동작한다. -->
            <totalSizeCap>5GB</totalSizeCap>
        </rollingPolicy>
    </appender>
</included>
```

- error-file-appender.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>

<included>
    <appender name="ERROR_LOG" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <!-- 해당 파일 appender 에서는 warn 이상의 로그를 수집합니다. -->
        <!-- 특정 로그 레벨을 임계점으로 필터링 수행 -->
        <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
            <level>WARN</level>
        </filter>
        <!-- 출력패턴 설정-->
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
        </encoder>
        <file>${ERROR_FILE}</file>

        <!-- File Rolling 정책 -->
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <!-- .gz,.zip 등을 넣으면 자동 일자별 로그 파일 압축 -->
            <fileNamePattern>${ERROR_FILE}.%d{yyyy-MM-dd}.%i.gz</fileNamePattern>
            <!-- Application 기동 시 기존 아카이브 파일 삭제 -->
            <cleanHistoryOnStart>false</cleanHistoryOnStart>
            <maxFileSize>100MB</maxFileSize>
            <!-- 아카이브 삭제 조건 1 : maxHistory 일자별 로그 파일 최대 보관일(단위: 일), 설정 일 초과 시 파일 자동 제거 -->
            <maxHistory>10</maxHistory>
            <!-- 아카이브 삭제 조건 2 : totalSizeCap, maxHistory 속성 설정 시에만 동작한다. -->
            <totalSizeCap>5GB</totalSizeCap>
        </rollingPolicy>
    </appender>
</included>
```
---
## 요청/응답 로깅 필터
```java
@Slf4j
@Component
public class LoggingFilter extends OncePerRequestFilter {
	@Override
	protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
		FilterChain filterChain) throws
		ServletException, IOException {

		ContentCachingRequestWrapper requestWrapper = new ContentCachingRequestWrapper(request);
		ContentCachingResponseWrapper responseWrapper = new ContentCachingResponseWrapper(response);

		long start = System.currentTimeMillis();
		filterChain.doFilter(requestWrapper, responseWrapper);
		long end = System.currentTimeMillis();
		LoggingData.of(requestWrapper, responseWrapper, (end - start) / 1000.0)
			.toPrettyLog();

		responseWrapper.copyBodyToResponse();
	}

	record LoggingData(
		String requestUri,
		String method,
		int status,
		Map<String, String> headers,
		Map<String, String> queryString,
		String requestBody,
		String responseBody,
		double elapsedTime
	) {

		static LoggingData of(ContentCachingRequestWrapper requestWrapper,
			ContentCachingResponseWrapper responseWrapper, double elapsedTime) {
			return new LoggingData(
				requestWrapper.getRequestURI(),
				requestWrapper.getMethod(),
				responseWrapper.getStatus(),
				getHeaders(requestWrapper),
				getQueryParameter(requestWrapper),
				contentBody(requestWrapper.getContentAsByteArray()),
				contentBody(responseWrapper.getContentAsByteArray()),
				elapsedTime);
		}

		private static Map<String, String> getHeaders(HttpServletRequest request) {
			Map<String, String> headerMap = new HashMap<>();

			Enumeration<String> headerArray = request.getHeaderNames();
			while (headerArray.hasMoreElements()) {
				String headerName = headerArray.nextElement();
				headerMap.put(headerName, request.getHeader(headerName));
			}
			return headerMap;
		}

		private static Map<String, String> getQueryParameter(HttpServletRequest request) {
			Map<String, String> queryMap = new HashMap<>();
			request.getParameterMap()
				.forEach((key, values) -> queryMap.put(key, String.join(";", values)));
			return queryMap;
		}

		private static String contentBody(final byte[] contents) {
			return new String(contents);
		}

		private void toPrettyLog() {

			log.info("""
					     
					:::: METHOD: {}, URI: {}, STATUS: {} ::::
					> Headers: {}
					> QueryString: {}
					> Request Body: {}
					> Response Body: {}
					> Elapsed Time: {}
					""",
				method,
				requestUri,
				status,
				headers,
				queryString,
				requestBody,
				responseBody,
				elapsedTime);
		}
	}
}
```