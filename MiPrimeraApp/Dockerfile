# Usamos una imagen que incluye Maven y JDK para compilar
FROM maven:3.8.5-openjdk-17 AS build
WORKDIR /app
COPY . .
RUN mvn clean package

# Segunda fase: usamos Tomcat para ejecutar el resultado
FROM tomcat:9.0-jdk17
# Copiamos el archivo generado por Maven a Tomcat
COPY --from=build /app/target/*.war /usr/local/tomcat/webapps/ROOT.war
EXPOSE 8080
CMD ["catalina.sh", "run"]
