FROM eclipse-temurin:17-jdk-jammy

MAINTAINER binarybrains
ADD ./target/bbhealthapp-api-0.0.1-SNAPSHOT.jar /opt/app/bbhealthapp-api-0.0.1-SNAPSHOT.jar
WORKDIR /opt/app
ENV PATH="${PATH}:${JAVA_HOME}/bin"
EXPOSE 8080
ENTRYPOINT [ "java", "-jar", "/opt/app/bbhealthapp-api-0.0.1-SNAPSHOT.jar"]

