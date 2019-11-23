# Microservicios
## Descripción del problema
Se debe realizar 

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

