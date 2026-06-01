# Usamos una imagen oficial de Tomcat basada en Linux
FROM tomcat:9.0-jdk17

# Copiamos el archivo .war que NetBeans generó en tu carpeta 'dist'
# Nota: La carpeta 'dist' debe estar en la raíz de tu repositorio en GitHub
COPY dist/MiPrimeraApp.war /usr/local/tomcat/webapps/ROOT.war

# Exponemos el puerto 8080 (el puerto estándar de Tomcat)
EXPOSE 8080

# Comando para ejecutar Tomcat
CMD ["catalina.sh", "run"]
