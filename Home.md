Welcome to the Si-funciona-no-lo-toques wiki!
# 
El sistema de ficheros que vamos a manejar para nuestro gestor será el siguiente:
Una carpeta 'root' o raíz desde donde se ejecutará el gestor, dentro tendremos el directorio data donde tendremos todas las bases de datos guardadas. Las bases de datos se guardarán como directorios cuyo nombre será el nombre de la base de datos y dentro tendrá directorios cuyo nombre serán el de las talas y que contendrán cada unos dos archivos: data y def por cada tabla de la base de datos de la siguiente manera, 'nombre_tabla.def' y 'nombre_tabla.data'.
# 
 En el archivo def se definirá la estructura de la tabla de la siguiente manera: "nombre_atributo tipo_atributo Es PK(true/false),", por ejemplo --> id int true,.
 En el archivo data se almacenará el contenido de la tabla separando las tuplas por punto y coma, y los atributos se separarán por comas de la siguiente manera:
"dato_columna_1.1,dato_columna1.2,dato_columna1.3;dato_columna_2.1,dato_columna2.2,dato_columna2.3"
# 
Además se ha decidido que si el cliente manda una Query esta pasará al server, este la parseará y dependiendo de la sentencia que sea la mandaremos a un método que ejecutará la sentencia por lo que tendremos un método por sentencia.
## 
Si se ejecuta una sentencia insert se deberán poner obligatoriamente todos los atributos.