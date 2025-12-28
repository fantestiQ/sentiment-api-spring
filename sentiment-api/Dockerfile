# Usa uma imagem do Java 17
FROM eclipse-temurin:17-jdk-alpine

WORKDIR /app

# Copia o JAR que você gerou (que aparece na sua Imagem 4 dentro da pasta target)
COPY target/*.jar app.jar

# Roda a aplicação
ENTRYPOINT ["java", "-jar", "app.jar"]