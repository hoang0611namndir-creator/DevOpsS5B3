# Lightweight JRE 17 runtime (no JDK, no Gradle inside the image)
FROM eclipse-temurin:17-jre-alpine

# Default working directory inside the container
WORKDIR /app

# Copy the JAR built on the host by: ./gradlew bootJar
COPY build/libs/notification-service.jar app.jar

EXPOSE 8084

# Exec form: java runs as PID 1 and receives stop signals directly
ENTRYPOINT ["java", "-jar", "app.jar"]
