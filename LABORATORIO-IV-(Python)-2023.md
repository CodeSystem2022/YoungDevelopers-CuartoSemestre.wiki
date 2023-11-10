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
![image](https://github.com/CodeSystem2022/YoungDevelopers-CuartoSemestre/assets/113066266/cefa0a4e-0d59-4ab8-b848-f1d503e79da8)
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
![image](https://github.com/CodeSystem2022/YoungDevelopers-CuartoSemestre/assets/113066266/cebdf3c8-521d-441d-83ba-231472fb8154)
* Documentación -> doc string
* Dunder doc (__doc__) -> parte 1 y 2
* String inmutables
* Método join para colecciones a cadenas -> Parte 1 y 2
* Método split cadena a lista -> Parte 1 y 2
-------------------------------------------------------------------------------------------------------
`CLASE 6: Profundizando en String -> Parte 2`
![image](https://github.com/CodeSystem2022/YoungDevelopers-CuartoSemestre/assets/113066266/2406e1d0-809a-4921-9df2-8e7a56109505)
* Parámetro posicional de tipo String
* Avanzamos desde una tupla
* Uso del método format() -> utilizamos place holder 
* Uso del template literal
* Uso del método print() para dar formato en la salida
-------------------------------------------------------------------------------------------------------
`CLASE 7: Proyecto en Python -> será para analizar el código`
![image](https://github.com/CodeSystem2022/YoungDevelopers-CuartoSemestre/assets/113066266/9615e77f-0928-4e2b-b189-099aa646f508)
* Proyecto en Python by Virginia Castellano -> Presentación
* Abriendo un poco el código y explicando lo que sucede
-------------------------------------------------------------------------------------------------------
`CLASE 8: Python en Entorno Profesional -> Parte 1`
![image](https://github.com/CodeSystem2022/YoungDevelopers-CuartoSemestre/assets/113066266/317af85f-b7b2-4ddc-a858-75f782243369)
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
Paso 1 -> ls -al ~/.ssh
Paso 2 -> ssh-keygen -t ed25519 -C "tu_correo@mail.com"
Paso 3 -> Enter file in which to save the key (/root/.ssh/id_ed25519):NO COLOCAR NADA SOLO ENTER
Paso 4 -> Enter passphrase (empty for no passphrase): password
Paso 5 -> Enter same passphrase again: password   => ingresamos de nuevo la contraseña
Paso 6 -> The key fingerprint is: nos genera un código personal con nuestro correo
Paso 7 -> eval `ssh-agent -s`  ingresamos este comando press enter
Paso 8 -> ssh-add ~/.ssh/id_ed25519  ingresamos este comando press enter
Paso 9 -> nos pide el password de nuevo => debemos ingresarlo luego enter
Paso 10 -> cat ~/.ssh/id_ed25519.pub   ingresar ahora este comando press enter
Paso 11 -> copy and paste en github.perfil Settings => SSH and GPG Keys 
Paso 12 -> New SSH key
Paso 13 -> Colocar un título
Paso 14 -> Pegar el código que obtuvimos desde la terminal en ubuntu => create
Paso 15 -> ahora hacemos un git push origin master o main => elegir una de las dos
Si elegiste master y era main va a crear la rama master o viceversa.
-------------------------------------------------------------------------------------------------------
`CLASE 10:  Python en Entorno Profesional -> Parte 3`
* Configuramos el gitignore y el README.md
* Creamos la carpeta game con el archivo main.py
* ¿Qué es pip? -> el gestor de paquetes de python
* Instalación global de matplotlib
* Instalación del entorno virtual con los paquetes necesarios

# Crear entorno virtual con el nombre venv
python3 -m venv venv
# Activar entorno virtual
source venv/bin/activate
# pip freeze para verificar que no ha nada instalado aún
pip3 freeze
# Instalar 
Antes de instalar Pillow(se instala con matplotlib), asegúrate de haber instalado las dependencias:
$ sudo apt-get install python-dev python-setuptools
$ sudo apt-get install libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk
# pip freeze para verificar lo instalado solo en el entorno virtual
pip3 freeze
desde aquí vamos a instalar un paquete:
pip3 install matplotlib + enter
* Creamos los archivos de main.py y charts.py
* Configuramos el main.py y ejecutamos
* Ahora vamos a ver algo de Docker by Francisco Rodeles

-------------------------------------------------------------------------------------------------------
`CLASE 11:  Python en Entorno Profesional -> Parte 4`
![image](https://github.com/CodeSystem2022/YoungDevelopers-CuartoSemestre/assets/113066266/0e253e26-2676-4aff-bbec-945a2458bae9)
* Descargar y pegar -> commitear y crear el entorno virtual
* Instalamos nuevamente las dependencias 
* Vamos a ver los archivos dentro de la carpeta app
* Vamos a la ejecución -> análisis y errores
* Hacemos mejoras y ajustes importantes -> probamos y ejecutamos
Parte -> 1
Parte -> 2
Parte -> 3 terminamos commiteando todo











