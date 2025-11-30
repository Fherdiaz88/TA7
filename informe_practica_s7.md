Práctica de Servidor Web
1. Titulo
Automatización del despliegue de una arquitectura de microservicios con Docker: Backend Spring Boot, PostgreSQL y pgAdmin

2. Tiempo de duración
Tiempo utilizado: 60 minutos

3. Fundamentos:

La containerización es una tecnología de virtualización a nivel de sistema operativo que permite empaquetar una aplicación y sus dependencias en una unidad aislada llamada contenedor. A diferencia de las máquinas virtuales tradicionales, los contenedores comparten el kernel del sistema operativo host, lo que los hace significativamente más ligeros y rápidos de iniciar (Merkel, 2014).

En esta práctica, se utilizan dos herramientas fundamentales:

Docker: Plataforma que permite desarrollar, enviar y ejecutar aplicaciones dentro de contenedores. Facilita la portabilidad, asegurando que el software funcione de manera idéntica en cualquier entorno, desde el desarrollo local hasta la producción en la nube.

Docker Compose: Herramienta para definir y ejecutar aplicaciones Docker de múltiples contenedores. Utiliza un archivo YAML para configurar los servicios, redes y volúmenes de la aplicación, permitiendo levantar toda la infraestructura con un solo comando (Turnbull, 2014).

Un concepto clave aplicado es el Multi-stage build (construcción en múltiples etapas). Esta técnica permite optimizar las imágenes de Docker utilizando una imagen intermedia para compilar el código (con herramientas pesadas como Maven y JDK completo) y una imagen final minimalista (solo JRE) para ejecutar la aplicación. Esto reduce drásticamente el tamaño de la imagen final y mejora la seguridad al no incluir el código fuente ni herramientas de compilación en producción (Docker Inc., 2023).

La arquitectura desplegada sigue el patrón de microservicios, donde la persistencia de datos se maneja a través de Volúmenes, mecanismos que permiten que los datos sobrevivan al ciclo de vida de los contenedores, y la comunicación se realiza mediante Redes Bridge definidas por el usuario, aislando el tráfico interno entre la base de datos y el backend.

4. Conocimientos previos.

Para realizar esta práctica, debemos tener claro los siguientes temas:
-Comandos Linux/CMD: Navegación por directorios, manipulación de archivos.
-Manejo de Git y GitHub Desktop: Clonación de repositorios.
-Fundamentos de Docker: Conceptos de imagen, contenedor, Dockerfile y docker-compose
-Java y Maven: Compilación básica de proyectos Spring Boot.
-Redes: Concepto de puertos (host vs contenedor) y localhost.

5. Objetivos a alcanzar
-Implementar una arquitectura de servicios interconectados utilizando Docker Compose.
-Configurar persistencia de datos en PostgreSQL mediante volúmenes de Docker.
-Automatizar la construcción de imágenes de aplicaciones Java utilizando Dockerfiles con multi-stage builds.
-Diagnosticar y solucionar problemas de compatibilidad de versiones (Java JDK) y conflictos de puertos.
-Desplegar herramientas de administración de bases de datos (pgAdmin) en contenedores.

6. Equipo necesario:
-Computador con sistema operativo Windows 10/11.
-Docker Desktop (versión 27.x o superior).
-Navegador web (Chrome, Firefox, etc.).
-Cliente Git (Terminal o GitHub Desktop).
-Editor de Código (VS Code).


7. Material de apoyo.
-Documentación oficial de Docker: https://docs.docker.com/
-Repositorio base del proyecto (GitHub).
-Documentación de Spring Boot y PostgreSQL.
-Guía de la asignatura sobre virtualización.
8. Procedimiento

-Paso 1: Clonación del Repositorio y Preparación.
<img src="img/clon.jpg" width="800px" />

-Paso 2: Creación del Dockerfile Optimizado.
Se implementó un Dockerfile utilizando la técnica de multi-stage build.
<img src="img/file.jpg" width="800px" />

-Paso 3: Definir las variables de env.
<img src="img/env.jpg" width="800px" />

-Paso 4: Orquestación con Docker Compose.
Se creó el archivo docker-compose.yml definiendo tres servicios:
-postgres_db: Base de datos.
-pgadmin: Interfaz gráfica de administración.
-backend_app: La aplicación Spring Boot.
<img src="img/yml.jpg" width="800px" />

-Paso 5: Despliegue de Servicios.
Se ejecutó el comando para construir y levantar los contenedores
<img src="img/bui.png" width="800px" />


-Paso 6: Verificación y Configuración de Base de Datos

<img src="img/admin.png" width="800px" />
<img src="img/ad.png" width="800px" />


9. Resultados esperados:

Tras aplicar las correcciones, todos los contenedores se iniciaron correctamente. La aplicación backend se conectó exitosamente a la base de datos PostgreSQL, ejecutó las migraciones de Flyway y quedó disponible para recibir peticiones.

Al acceder a la ruta raíz localhost:8080, se observa la página de error estándar de Spring Boot (Whitelabel Error Page), lo cual confirma que el servidor Tomcat embebido está funcionando y recibiendo peticiones, pero no hay una vista configurada para la ruta / (comportamiento esperado en una API REST).

<img src="img/server.png" width="800px" />


10. Bibliografía
Docker Inc. (2023). Multi-stage builds. Docker Documentation. Recuperado de https://docs.docker.com/build/building/multi-stage/

Merkel, D. (2014). Docker: lightweight linux containers for consistent development and deployment. Linux Journal, 2014(239), 2.

Turnbull, J. (2014). The Docker Book: Containerization is the new virtualization. James Turnbull.

Walls, C. (2016). Spring Boot in Action. Manning Publications Co.
