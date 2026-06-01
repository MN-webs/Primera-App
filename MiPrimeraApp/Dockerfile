FROM tomcat:9.0-jdk17
# Ajusta la ruta si el war está en la raíz
COPY MiPrimeraApp.war /usr/local/tomcat/webapps/ROOT.war
EXPOSE 8080
CMD ["catalina.sh", "run"]
