# **Acerca de**
***
fbcmd4j es un cliente de Facebook en línea de comando que te permite realizar múltiples acciones y consultas desarrollado por mí.

Utiliza la librerías de Facebook4J para realizar la conexión con el API de Facebook y Apache Log4j 2 para crear logs sobre los eventos de información y error de la aplicación.

# **Proyecto**
***
![Diagrama de Flujo](https://utmedu-my.sharepoint.com/personal/al02816936_tecmilenio_mx/_layouts/15/guestaccess.aspx?docid=181668c067395461fa2569be4e1dcf1b7&authkey=AXp-2hLBLzLPm2rPccheYnE)

## **Clases**

### **main**
Clase contenedora del método main, menú de opciones, proceso de autenticación, exportación de datos a archivo .txt

### **Variables**
* appId

app Id de aplicación de Facebook
* appSecret

app Secret de aplicación de Facebook
* appToken

app Token de aplicación de Facebook
* redU

redireccionamiento de página web en cuanto el login sea exitoso

### **Métodos**
* Método principal 

imprime menú en cuyas opciones incluye la solicitud del acces tokenmediante el log in del usuario, obtiene newsfeed, obtine wall, publica estado y link
* askToSaveFile

Método que exporta datos a archivo txt

### **utils**
Clase contenedora de métodos secundarios de impresión de datos y escritura de archivo exportado

### **Métodos**
* printPost

Imprime contenido de cada post ya sea wall o newsfeed
* savePostToFile

Crea archivo txt y escribe datos de wall o newsfeed requeridos

# **Guías**
***
### **Clonar repositorio**
`git clone https://github.com/EdwinH10/fbcmj4.git`

### **Importar a Eclipse**
1. Dar clic en `File -> Import -> Existing Projects into Workspace`
2. Seleccionar la carpeta raíz donde se clonó el proyecto.

### **Exportar .jar**
1. Dar clic derecho al proyecto en Eclipse.
2. Seleccionar Export -> Runnable JAR file.

### **Ejecutar .jar**
1. Abrir la carpeta bin.
2. Abrir la terminal (utilizar privilegios de administrador en Windows).
3. Navegar a la carpeta fbcmd4j/bin donde se encuentra el archivo fbcmd4j.jar.
4. Ejecutar el comando java -jar fbcmd4j.jar.