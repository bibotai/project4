FROM maven:3.9-eclipse-temurin-8 AS build
WORKDIR /app

# Configure Maven to use Aliyun mirror
RUN mkdir -p /usr/share/maven/ref/ && \
    echo '<?xml version="1.0" encoding="UTF-8"?>' > /usr/share/maven/ref/settings.xml && \
    echo '<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"' >> /usr/share/maven/ref/settings.xml && \
    echo '  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"' >> /usr/share/maven/ref/settings.xml && \
    echo '  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">' >> /usr/share/maven/ref/settings.xml && \
    echo '  <mirrors>' >> /usr/share/maven/ref/settings.xml && \
    echo '    <mirror>' >> /usr/share/maven/ref/settings.xml && \
    echo '      <id>aliyun</id>' >> /usr/share/maven/ref/settings.xml && \
    echo '      <name>Aliyun Maven</name>' >> /usr/share/maven/ref/settings.xml && \
    echo '      <url>https://maven.aliyun.com/repository/public</url>' >> /usr/share/maven/ref/settings.xml && \
    echo '      <mirrorOf>central</mirrorOf>' >> /usr/share/maven/ref/settings.xml && \
    echo '    </mirror>' >> /usr/share/maven/ref/settings.xml && \
    echo '  </mirrors>' >> /usr/share/maven/ref/settings.xml && \
    echo '</settings>' >> /usr/share/maven/ref/settings.xml

COPY source/ /app/

RUN cd /app && mvn clean package -DskipTests \
    -pl jeecg-module-system/jeecg-system-start -am -B \
    -Dmaven.test.skip=true \
    -s /usr/share/maven/ref/settings.xml

FROM eclipse-temurin:8-jre
WORKDIR /app
COPY --from=build /app/jeecg-module-system/jeecg-system-start/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar", "--spring.profiles.active=dev"]