FROM eclipse-temurin:21-jdk-alpine
WORKDIR /app
COPY target/ati2microservicio-spring-cloud-gateway-service-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8761
# Configuración de entrada
ENTRYPOINT ["java","-jar","/app/app.jar"]