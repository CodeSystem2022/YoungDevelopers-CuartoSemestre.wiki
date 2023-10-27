## PYTHON
-----------------------------------------------------------------------------------------------------
Es un lenguaje de programación que se utiliza para crear sitios web y software, automatizar tareas y realizar análisis de datos. Es de propósito general, lo que significa que se puede utilizar para crear una variedad de programas diferentes y no está especializado en ningún problema específico. Es uno de los leguajes mas utilizados debido a su versatilidad y facilidad para utilizarlo.


`CLASE 1: Laboratorio con Python`
* Comenzamos con el laboratorio de usuario: como tarea se debe crear el UML
* Comenzamos a cargar la base de datos -> continuamos con postgresql
* Vamos a avanzar con la clase entidad Usuario
* Comenzamos con la Clase de UsuarioDAO
* Comenzamos las pruebas de la Clase UsuarioDAO y menu_app_usuario
* Comenzamos a generar las diferentes opciones en menu_app_usuario
* Prueba final
-------------------------------------------------------------------------------------------------------
`CLASE 2: Profundizando en Python con Sistemas Numéricos -> Parte 1`
* Comenzamos con -> Decimal, Binario, Octal y Hexadecimal
* Seguimos con -> Decimal, Binario, Octal y Hexadecimal Ahora con int('valor', base)
* Tipo float como constructor y comienzo de exponencial
* Exponencial negativo y positivo
* Valor Infinito Positivo y negativo
-------------------------------------------------------------------------------------------------------
`CLASE 3: Profundizando con Sistemas Numéricos y String-> Parte 2`
* Tipo NaN (Not a Number)
* Tipo Bool 
  * Parte 1 -> Trabajamos con el constructor bool()
  * Parte 2 -> Utilizamos el tipo str (String)
  * Parte 3 -> Trabajamos con las Colecciones
  * Parte 4 -> Sentencia de control if else
  * Parte 5 -> Terminamos con ciclos
* Concatenación de String
* Clase help()
  * Parte 1 -> Consulta con la clase str (String)
  * Parte 2 -> Consulta con el módulo math
-------------------------------------------------------------------------------------------------------
`CLASE 5: Profundizando en String`
* Documentación -> doc string
* Dunder doc (__doc__) -> parte 1 y 2
* String inmutables
* Método join para colecciones a cadenas -> Parte 1 y 2
* Método split cadena a lista -> Parte 1 y 2
-------------------------------------------------------------------------------------------------------
`CLASE 6: Profundizando en String -> Parte 2`
* Parámetro posicional de tipo String
* Avanzamos desde una tupla
* Uso del método format() -> utilizamos place holder 
* Uso del template literal
* Uso del método print() para dar formato en la salida
-------------------------------------------------------------------------------------------------------
`CLASE 7: Proyecto en Python -> será para analizar el código`
* Proyecto en Python by Virginia Castellano -> Presentación
* Abriendo un poco el código y explicando lo que sucede
-------------------------------------------------------------------------------------------------------
`CLASE 8: Python en Entorno Profesional -> Parte 1`
* Vamos a entrar en los diferentes enlaces -> leer la información e installar
* Introducción a WSL -> lectura y guía de instalación subsistema windows
* Instalación de programas y pasos a seguir.
-------------------------------------------------------------------------------------------------------
`CLASE 9: Python en Entorno Profesional -> Parte 2`
* Terminal Linux -> Comandos para iniciar Python Profesional
* Comandos para utilizar e instalar dependencias
* Más instalaciones por hacer y extensiones para VSC
* Configuraciones, instalaciones para solucionar posibles errores
* Como se ejecutan desde la terminal los archivos.py
* Creamos el repositorio en GitHub desde la terminal
* Solucionamos fallas en GitHub -> Guía y enlace desde YouTube
* Comandos a agregar en la terminal mostrados en el video de YouTube:
-Paso 1 -> ls -al ~/.ssh
-Paso 2 -> ssh-keygen -t ed25519 -C "tu_correo@mail.com"
-Paso 3 -> Enter file in which to save the key (/root/.ssh/id_ed25519):NO COLOCAR NADA SOLO ENTER
-Paso 4 -> Enter passphrase (empty for no passphrase): password
-Paso 5 -> Enter same passphrase again: password   => ingresamos de nuevo la contraseña
-Paso 6 -> The key fingerprint is: nos genera un código personal con nuestro correo
-Paso 7 -> eval `ssh-agent -s`  ingresamos este comando press enter
-Paso 8 -> ssh-add ~/.ssh/id_ed25519  ingresamos este comando press enter
-Paso 9 -> nos pide el password de nuevo => debemos ingresarlo luego enter
-Paso 10 -> cat ~/.ssh/id_ed25519.pub   ingresar ahora este comando press enter
-Paso 11 -> copy and paste en github.perfil Settings => SSH and GPG Keys 
-Paso 12 -> New SSH key
-Paso 13 -> Colocar un título
-Paso 14 -> Pegar el código que obtuvimos desde la terminal en ubuntu => create
-Paso 15 -> ahora hacemos un git push origin master o main => elegir una de las dos
Si elegiste master y era main va a crear la rama master o viceversa.










