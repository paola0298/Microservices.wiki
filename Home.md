# Microservicios
## Descripción del problema
Se debe realizar una aplicación web haciendo uso de contenedores de docker, la cual consiste en un servicio de almacenamiento con compresión en la nube. Ésta aplicación va a tener diferentes microservicios, uno para la interfaz de usuario, otro para el servicio de compresión de archivos, otro que contiene MySQL para el almacenamiento de archivos y el último para el manejo de la base de datos.

### Historias de usuario y descomposición en tareas
* Como usuario espero que haya una aplicación web en la que pueda subir archivos para que sean almacenados.
   * Crear container que ejecute Apache httpd.
   * Creación de la tabla donde se mostrarán los archivos almacenados (Material UI de Google para React).
* Como usuario espero poder subir archivos para poder tenerlos almacenados en la  nube
   * Crear el container de bases de datos MySQL.
   * Crear el container con liberty para el API en Java.
   * Crear la estructura de la base de datos.
   * Permitir subir archivos desde la aplicación web.
* Como usuario espero poder descargar archivos de la nube para poder realizar acciones con estos.
   * Mostrar los archivos subidos en la aplicación web.
   * Permitir descargar los archivos almacenados en la BD.
* Como usuario espero poder observar la metadata de los archivos, como el nombre, descripción, fecha de creación, última actualización y usuario que lo crea; para poder ver estos detalles.
   * Creación de espacio en la interfaz que permita visualizar todos los datos relevantes de los archivos.
* Como usuario espero que la aplicación web tenga una autenticación de usuarios para que no todas las personas puedan realizar todas las acciones disponibles.
   * Crear el container que ejecute NodeJS.
   * Colocar la lista de usuarios y permisos en XML al container.
   * Creación de ventana de login.
   * Comunicar el container con la aplicación web mediante Http.
* Como usuario espero que los archivos que suba a la nube sean comprimidos para poder aprovechar mejor el espacio.
   * Crear container con un spring boot.
   * Creación del algoritmo de compresión de Huffman.
   * Utilización del algoritmo de Huffman para la compresión de archivos.

### Distribución de historias de usuario por criticalidad

![](https://github.com/paola0298/Microservices/blob/master/imagen.png)

### Plan de iteraciones
Iteración 1
* Crear container que ejecute Apache Httpd. 
* Creación de la tabla donde se mostrarán los archivos almacenados (Material UI de Google para React). 

Iteración 2
* Crear container que ejecute NodeJS.
* Colocar la lista de usuarios y permisos en XML al container. 
* Creación de ventana de login.
* Comunicar el container con la aplicación web mediante http. 

Iteración 3
* Crear el container de bases de datos MySQL. 
* Crear la estructura de la base de datos. 

Iteración 4
* Crear el container con Liberty para el API en Java. 
* Permitir subir archivos desde la aplicación web. 

Iteración 5
* Crear un container con Spring Boot. 
* Creación del algoritmo de Huffman. 
* Utilización del algoritmo de Huffman para la compresión de archivos. 

Iteración 6
* Mostrar los archivos subidos en la aplicación Web.
* Permitir descargar los archivos almacenados en la BD.

Iteración 7
* Creación de espacio en la interfaz que permita visualizar todos los datos relevantes de los archivos. 

### Asignación de tareas a cada miembro del equipo
Marlon
* Crear container que ejecute Apache httpd.
* Creación de la tabla donde se mostrarán los archivos almacenados (Material UI de Google para React).
* Permitir subir archivos desde la aplicación web.
* Mostrar los archivos subidos en la aplicación web.
* Creación de espacio en la interfaz que permita visualizar todos los datos relevantes de los archivos.
* Colocar la lista de usuarios y permisos en XML al container.
* Comunicar el container con la aplicación web mediante Http.
* Creación del algoritmo de compresión de Huffman.

Paola
* Crear el container de bases de datos MySQL.
* Crear el container con liberty para el API en Java.
* Crear la estructura de la base de datos.
* Permitir descargar los archivos almacenados en la BD.
* Crear el container que ejecute NodeJS.
* Creación de ventana de login.
* Crear container con un spring boot.
* Utilización del algoritmo de Huffman para la compresión de archivos.

### Descripción de las estructuras de datos desarrollados
Se creo un árbol que es utilizado en el algoritmo de compresión, el cual se utiliza para descomprimir una cadena de bytes a su estado original.

### Descripción detallada de los algoritmos desarrollados
Se desarrolló el algoritmo de compresión utilizando los códigos de Huffman, el cual crea un árbol en base a las ocurrencias de cada caracter en una cadena de caracteres, el cual es luego utilizado para obtener los códigos comprimidos, y que se pueden descomprimir haciendo uso del mismo árbol.

### Problemas encontrados en forma de bugs de github
Ver [Issues](https://github.com/paola0298/Microservices/issues)