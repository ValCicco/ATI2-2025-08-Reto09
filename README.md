# Reto 9
Laboratorio 3

## Mis conclusiones

### ¿Qué diferencia existe entre un proyecto creado con maven y con gradle en su estructura?
Un proyecto creado con Maven normalmente sigue una estructura muy rígida. Maven obliga a que toda la configuración esté centralizada en un único archivo pom.xml, que define el proyecto, las dependencias y los plugins.

En cambio, un proyecto creado con Gradle es más flexible. Gradle permite reorganizar carpetas y tareas de forma mucho más libre. Gradle no depende de una estructura estricta, sino que funciona mediante scripts que pueden personalizar casi cualquier parte del proceso de construcción.

### ¿Qué caracteriza la definición de dependencias en un pom.xml en contraposición al build.gradle con que estuvimos trabajando hasta el laboratorio anterior?
En Maven, las dependencias se definen en un formato XML, dentro del archivo pom.xml. Esto hace que el archivo sea más estructurado.
Por otro lado, en Gradle, las dependencias se declaran con una sintaxis tipo script.

### ¿Cuáles son sus conclusiones?
Esta arquitectura, donde un servicio solo puede ser accedido a traves de un gateway, refleja cómo funcionan los sistemas reales en producción.

Los microservicios no se exponen al público directamente, sino que todo pasa por un gateway que controla, filtra y enruta el tráfico.

### ¿Cuál es el poder de la combinación de estas herramientas?
La combinación de Eureka + Spring Cloud Gateway + Docker crea un ecosistema muy poderoso porque con Eureka podemos hacer que los servicios se descubran automaticamente, con Gateway se manejan rutas, balanceo de carga, y Docker hace que sea mas facil desplegar cada microservicio.

### ¿Qué utilidad le ve en el desarrollo de una aplicación?
Con esta arquitectura los servicios pueden actualizarse sin afectar a los demás. Podemos escalar solo las partes que lo necesiten, tambien permite aplicar el balanceo de carga y enrutamiento dinámico.

### ¿Cómo podríamos aprovechar estos conceptos al desarrollar la aplicación propuesta para el proyecto del semestre?
Podriamos dividir la aplicación en microservicios según las funcionalidades principales.
Por ejemplo: usuarios, tareas, recordatorios.

Con Eureka hariamos que todos los servicios se registren automáticamente y puedan comunicarse entre ellos sin conocer direcciones fijas.

Utilizar el Gateway para exponer un único punto de entrada a los clientes y proteger los microservicios del acceso directo.

Contenerizar con Docker para que el equipo pueda ejecutar toda la aplicación sin configurar nada complicado.

## Cambios en el codigo
En los archivos pom.xml se modificaron aquellas dependencias que estaban agregando librerías propias de Spring MVC (las cuales traen Tomcat de forma implícita). Esto causaba errores en el Gateway.

Lo que se hizo fue ajustar dependencias que importaban spring-boot-starter-web, ya que este starter siempre trae Tomcat.

## Imagenes a entregar para el Laboratorio
1. Eureka Server
![Eureka Server](img/eureka.png)
2. Greeting-Microservice
![Greeting-Microservice](img/greeting-microservice.png)
3. Imagen del IDE
![IDE](img/ide.png)

## Mi contacto:
Email: valerria02@gmail.com