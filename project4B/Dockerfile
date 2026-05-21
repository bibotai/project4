FROM maven:3.8-eclipse-temurin-8 AS build
WORKDIR /app
COPY source/jeecg-boot/ ./jeecg-boot/
RUN cd jeecg-boot && mvn clean package -DskipTests \
    -pl jeecg-module-system/jeecg-system-start -am -B \
    -Dmaven.test.skip=true

FROM eclipse-temurin:8-jre
WORKDIR /app
COPY --from=build /app/jeecg-boot/jeecg-module-system/jeecg-system-start/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar", "--spring.profiles.active=dev"]