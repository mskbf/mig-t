# --- STAGE 1: Build ---
FROM eclipse-temurin:26-jdk AS builder
WORKDIR /app
COPY gradlew .
COPY gradle gradle
COPY build.gradle* settings.gradle* ./
RUN chmod +x gradlew && ./gradlew dependencies --no-daemon
COPY src src
RUN ./gradlew bootJar --no-daemon

# --- STAGE 2: Runtime ---
FROM eclipse-temurin:26-jre
LABEL org.opencontainers.image.source="https://github.com/msbkf/mig-t"
WORKDIR /app
COPY --from=builder /app/build/libs/*.jar app.jar
COPY --from=builder /app/src/main/resources ./src/main/resources
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
