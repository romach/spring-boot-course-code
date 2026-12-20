# Build stage: a full JDK compiles the project and packages the jar
FROM eclipse-temurin:21-jdk AS builder
WORKDIR /builder

# Download the dependencies first: this layer is rebuilt only when pom.xml changes
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline --batch-mode --quiet

# Then compile and package; the tests need Docker, which the build doesn't have
COPY src/ src/
RUN ./mvnw package --batch-mode --quiet -DskipTests

# Split the jar into layers, from the least to the most often changed
RUN cp target/library-0.0.1-SNAPSHOT.jar application.jar \
    && java -Djarmode=tools -jar application.jar extract --layers --destination extracted

# Runtime stage: only a JRE and the extracted application
FROM eclipse-temurin:21-jre
RUN useradd --system app
USER app
WORKDIR /application

# One COPY per layer, so a code change rebuilds only the last one
COPY --from=builder /builder/extracted/dependencies/ ./
COPY --from=builder /builder/extracted/spring-boot-loader/ ./
COPY --from=builder /builder/extracted/snapshot-dependencies/ ./
COPY --from=builder /builder/extracted/application/ ./

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "application.jar"]
