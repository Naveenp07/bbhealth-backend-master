# ---------- Stage 1: Build ----------
FROM maven:3.9.6-eclipse-temurin-8 AS build

WORKDIR /app

COPY pom.xml ./
RUN mvn dependency:go-offline -B

COPY src ./src

RUN mvn clean package -DskipTests


# ---------- Stage 2: Run ----------
FROM eclipse-temurin:8-jre-alpine

WORKDIR /app

# Copy built jar
COPY --from=build /app/target/*.jar app.jar

# App runs on port 8090
EXPOSE 8090

# Environment variables (optional defaults)
ENV MASTER_SVC_HOST=localhost
ENV MASTER_SVC_PORT=8080

ENTRYPOINT ["java", "-jar", "app.jar"]

