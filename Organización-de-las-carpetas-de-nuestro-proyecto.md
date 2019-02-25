Nuestro proyecto en Visual Studio se organizará de la siguiente manera:
# 
Una carpeta Tests con un único proyecto y diferentes clases a depender de qué estemos testeando. Un proyecto MiniSQLEngine donde tendremos la librería Engine(dentro estará la clase abstracta Query) y las clases que heredan de Query. Por último tendremos la aplicación de consola desde lanzaremos el Gestor.
# 
Por el momento está la clase Engine, en ella definiremos tanto la clase Query como las clases que heredan de ella (una por cada tipo de Query, P.ej: insert into, select...)