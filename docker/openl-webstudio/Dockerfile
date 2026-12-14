# Builder: clona y construye OpenL WebStudio
FROM maven:3.8.8-eclipse-temurin-17 AS builder

RUN apt-get update && apt-get install -y curl unzip
WORKDIR /build

RUN curl -L -o org.openl.rules.webstudio-5.22.1.war https://repo1.maven.org/maven2/org/openl/rules/org.openl.rules.webstudio/5.22.1/org.openl.rules.webstudio-5.22.1.war 

# Runtime: Tomcat
FROM tomcat:9.0-jdk17
WORKDIR /usr/local/tomcat/webapps
RUN rm -rf /usr/local/tomcat/webapps/*
COPY --from=builder /build/org.openl.rules.webstudio-5.22.1.war ./ROOT.war
EXPOSE 8080
CMD ["catalina.sh", "run"]



