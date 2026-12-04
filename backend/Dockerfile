# Builds and runs the backend in a container (used by Render).
# Step 1 compiles the jar with Maven, step 2 runs it on a small Java 21 image.

FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn -q dependency:go-offline
COPY src src
# Tests need a local MySQL, so they are run on your own computer, not here.
RUN mvn -q package -DskipTests

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
# Free hosts give about 512 MB of memory; let Java use at most 75% of it.
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75"
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
