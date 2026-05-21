FROM maven:3.8.6-openjdk-8 AS build
WORKDIR /app
COPY source/ ./source/
RUN cd source && mvn clean package -DskipTests \
    -pl jeecg-module-system/jeecg-system-start -am -B \
    -Dmaven.test.skip=true

FROM amazoncorretto:8
WORKDIR /app
COPY --from=build /app/source/jeecg-module-system/jeecg-system-start/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar", "--spring.profiles.active=dev"]