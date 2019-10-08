# Wiki

La wiki será nuestra principal forma de documentar el proyecto. Esta estará organizada de la siguiente forma por ahora:

- documentacion/
    - development/
        - Server/ \*
            - Database/ \*
            - IA/ \*
                - Bots/ \*
                - Data Mining/ \*
            - Security/ \*
        - Cliente/
            - Android/ 
            - Windows/
    - Material/
        - [Seguridad, IA,...]/ \*\*
    - use
        - Android/
        - Server/
        - Windows/
- groupInformation/
- _Sidebar.md
- AboutUs.md
- Home.md

Las comillas tienen el siguiente significado:

**\***: Las carpetas con el asterisco tienen la siguiente estructura
    - Carpeta \*
        - CarpetaDoc.md
        - CarpetaFAQ.md

El Documento CarpetaDoc contiene información sobre las funciones que contiene la clase o conjunto de clases en cuestión. La información de estas debería estar en la forma:

``
### Clase ClaseDeEjemplo.java

\*\*Descripción\*\*: Esta clase deberá hacer algo y algo más.

| Nombre del Método | Parametros Formales | Return Type | Descripción |
| --- | --- | --- | --- |
| ejemploReturnstring | String[] cadena, Pair<Int, String> Nodos | String  | Esta funcion hace algo que no he definido|  


``


Por otro lado, el documento CarpetaFAQ será el encargado de responder a las preguntas más frecuentes que se puedan tener a la hora de leer el codigo de cierto sector. Este archivo no debe estar solo enfocado en dudas sobre el código, sino tambien en dudas sobre el tiempo de ejecución, métodos de implementación o cambio, que función sería mejor en X caso, etc. Este archivo tendría el siguiente formato:

``
------

\*\*Q\*\*: ¿Que bibliografía habeis usado para este proyecto?

\*\*A\*\*: Toda la bibliografía que hemos usado se encuentra escrita en cada apartado de la documentación. Por otro lado, hemos hecho una pequeña lista dentro de la carpeta \[documentacion\]\(documentation/Bibliography\) y otra lista del material que se ha planteado alguna vez como posibilidad dentro de \[material\]\(documentation/DocumentationFAQ\).

------

``

