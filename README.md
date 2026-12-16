# tmpl-java-gradle-java17

KubeRocketCI template for a Spring Boot web application built with Gradle on Java 17.

It is a minimal REST service with one endpoint, tests, JaCoCo coverage and Checkstyle.

## Stack

| Component     | Version                                                   |
| ------------- | --------------------------------------------------------- |
| Java          | 17                                                        |
| Spring Boot   | 4.0.6                                                     |
| Build tool    | Gradle 9.2 (wrapper included, `./gradlew`)                |
| Coverage      | JaCoCo 0.8.14, 80% line coverage minimum                  |
| Code style    | Checkstyle 11.1.0, `config/checkstyle/checkstyle.xml`     |
| Runtime image | `eclipse-temurin:17-jre-alpine`, runs as `nobody:nogroup` |

Checkstyle stays on 11.x because 12 and newer need Java 21 to run.

## Build, test and run

```bash
./gradlew build      # compile, checkstyle, tests, JaCoCo report and coverage check
./gradlew bootRun    # start on http://localhost:8080
curl localhost:8080/api/hello
```

Reports: `build/reports/jacoco/test/html/index.html` and `build/reports/checkstyle/`.

## Docker

The Dockerfile copies the jar built by Gradle, so build first. JVM options come from `JAVA_OPTS`.

```bash
./gradlew clean bootJar
docker build -t tmpl-java-gradle-java17 .
docker run --rm -p 8080:8080 -e JAVA_OPTS="-Xmx512m -Xms256m" tmpl-java-gradle-java17
```

## License

Apache License 2.0, see [LICENSE](LICENSE).
