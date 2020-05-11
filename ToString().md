# MÉTODO ToString

* La clase **Object** es la clase base del árbol de jerarquía de clases de Java, todas las clases Java heredan directa o indirectamente de la clase Object, por ende este método también se hereda de **java.lang.Object**.
* El método **toString** nos permite mostrar la información completa de un objeto, es decir, el valor de sus atributos pero el contenido de este String depende del objeto sobre el que se esté aplicando.
* Cabe destacar que por defecto el método System.out.println() invoca al método toString() de nuestro objeto, pero podríamos usar el método toString() de manera explícita de la siguiente forma:

     ![1](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-autonomo-clase04-1bimestre-rm-palacios/master/1.png)

## EJEMPLO:
* Si tenemos la clase Numero

  ![2](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-autonomo-clase04-1bimestre-rm-palacios/master/2.png)

* Y se quisiera imprimir el objeto de la siguiente manera

  ![3](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-autonomo-clase04-1bimestre-rm-palacios/master/3.png)

* El programa imprimiría este contenido en pantalla:

  ![4](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-autonomo-clase04-1bimestre-rm-palacios/master/4.png)

* Lo cual no representa en absoluto el valor del objeto, es decir su **contenido**. Lo que se busca es obtener una representación textual del objeto, y para eso debe sobreescribir en la clase el método toString() el cuál es heredado desde la clase Object. Quedando así:

  ![5](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-autonomo-clase04-1bimestre-rm-palacios/master/7.png)

* Presentando en pantalla este contenido:

  ![6](  https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-autonomo-clase04-1bimestre-rm-palacios/master/6.png)


## BIBLIOGRAFÍA
[Función toString para clases en Java](https://www.discoduroderoer.es/funcion-tostring-para-clases-en-java/)

[Programación Java](http://puntocomnoesunlenguaje.blogspot.com/2013/12/clase-object-java.html)

[Java – Método toString()](https://leonardogtzr.wordpress.com/2013/06/25/java-metodo-tostring/)
   