Java 17 Docker Image – Optimized & Production-Ready 
Run Java 17 applications in Docker with ease!
A minimal, secure, and efficient Dockerfile specifically built for Java 17 (LTS)—ideal for Spring Boot apps, microservices, and cloud-native deployments.

# Use the official Eclipse Temurin Java 17 JRE slim image
FROM eclipse-temurin:17-jre-jammy

# Create a non-root user to run the app securely
RUN adduser --disabled-password --gecos '' appuser && \
    chown -R appuser:appuser /home/appuser

# Switch to non-root user
USER appuser

# Set working directory
WORKDIR /home/appuser/app

# Copy your JAR file (rename "app.jar" as needed)
COPY --chown=appuser:appuser target/*.jar app.jar

# Expose the port your app uses (e.g., 8080)
EXPOSE 8080

# Run the application
ENTRYPOINT ["java", "-jar", "app.jar"]




Use multi-stage build

# Build stage (optional if building outside Docker)
# FROM maven:3.8.6-eclipse-temurin-17 AS build
# COPY . .
# RUN mvn clean package -DskipTests

# Runtime stage
FROM eclipse-temurin:17-jre-jammy
RUN adduser --disabled-password --gecos '' appuser
USER appuser
WORKDIR /home/appuser/app
# COPY --from=build target/*.jar app.jar
COPY --chown=appuser:appuser target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
📄 License
MIT License – see LICENSE

🔗 Project Link
🔗 GitHub Repository: https://github.com/codiebyheaart/java_docker_file_for_java17
⭐ Star the repo if it saves you time! ⭐
Deploy smarter, containerize faster. 🐳
