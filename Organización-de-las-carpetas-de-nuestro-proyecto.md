Nuestro proyecto en Visual Studio se organizará de la siguiente manera:
# 
Una carpeta Tests con un único proyecto y diferentes clases a depender de qué estemos testeando. Un proyecto MiniSQLEngine donde tendremos la librería Engine(dentro estará la clase abstracta Query) y las clases que heredan de Query. Por último tendremos la aplicación de consola desde lanzaremos el Gestor.
# 
Hemos decidido crear una clase DataBase en la librería Engine para que el flujo vaya mejor.