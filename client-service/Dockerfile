# ======== Étape 1 : Build avec Maven ========
FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /app

# Copier les sources et le pom
COPY ./src ./src
COPY ./pom.xml .

# Compiler le projet et générer le JAR
RUN mvn clean package

# ======== Étape 2 : Runtime léger ========
FROM eclipse-temurin:17-jdk-alpine
VOLUME /tmp

# Copier le JAR généré
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} client-app.jar

# Démarrer le service
ENTRYPOINT ["java", "-jar", "/client-app.jar"]
