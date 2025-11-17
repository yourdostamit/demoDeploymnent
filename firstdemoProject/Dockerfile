# ---------- build stage ----------
FROM maven:3.9.4-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml mvnw ./
COPY .mvn .mvn
# copy source
COPY src ./src
# build the application (skip tests for faster CI builds; remove -DskipTests in production)
RUN mvn -B -f pom.xml clean package -DskipTests

# ---------- runtime stage ----------
FROM eclipse-temurin:17-jdk-jammy
WORKDIR /app
# copy the fat jar produced by maven
COPY --from=build /app/target/*.jar app.jar

# Expose the port (informational)
EXPOSE 8080

# Use java -jar; Render will map a container port to its routing port (PORT env var),
# but the image just runs the jar — binding is controlled by the app (server.port).
ENTRYPOINT ["java","-jar","/app/app.jar"]
