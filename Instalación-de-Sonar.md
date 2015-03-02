
***
# Instalación de Sonar

## Pasos para crear la base de datos de Sonar:

1. Descarga e instala MySQL
    sudo apt-get install mysql
2. Inicia una consola de mysql
    mysql --user root --password
2. Crea un usuario llamado 'sonar' con contraseña 'sonar'
    CREATE USER 'sonar'@'localhost' IDENTIFIED BY 'sonar';
3. Crea una base de datos llamada 'sonar' y asigna al usuario 'sonar' todos los permisos sobre la base de datos 'sonar'
    GRANT ALL PRIVILEGES ON sonar.* TO 'sonar'@'localhost';

## Pasos para instalar el servidor de Sonar
1. Descarga el proyecto desde: http://www.sonarqube.org/downloads/
2. Modifica el archivo <CARPETA_DESCARGA_SONAR>/conf/sonar.properties, de forma que en el apartado MySQL 5.x quede:

    sonar.jdbc.url=jdbc:mysql://localhost:3306/sonar?useUnicode=true&characterEncoding=utf8&rewriteBatchedStatements=true&useConfigs=maxPerformance

En el apartado DATABASE debe quedar:

    sonar.jdbc.username=sonar
    sonar.jdbc.password=sonar

3. Accede desde consola a la carpeta de SonarQube > bin > versión de Sistema Operativo
4. Ejecuta ./sonar.sh console. Con este paso queda levantado el servidor de Sonar

## Pasos para utilizar Sonar con Maven:

1. Añade las siguientes líneas en el archivo /etc/maven/settings.xml, entre las etiquetas _settings_:

```xml
    <profile>
        <id>sonar</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>
            <!-- Example for MySQL-->
            <sonar.jdbc.url>
                jdbc:mysql://localhost:3306/sonar?useUnicode=true&amp;characterEncoding=utf8
            </sonar.jdbc.url>
            <sonar.jdbc.username>sonar</sonar.jdbc.username>
            <sonar.jdbc.password>sonar</sonar.jdbc.password>
            <!-- Optional URL to server. Default value is http://localhost:9000 -->
            <sonar.host.url>
                http://localhost:9000
            </sonar.host.url>
        </properties>
    </profile>
```

2. Descarga el plugin de Sonar para Maven en https://github.com/SonarCommunity/sonar-maven-report
3. Extrae el proyecto descargado en la carpeta target del proyecto de Space Invaders
4. Ejecuta los siguientes comandos en la carpeta principal del proyecto:

    `mvn clean install ; mvn sonar:sonar`

4. Ejecuta mvn site, y podrás ver el informe de Sonar junto a los informes de los otros plugins