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

Las carpetas con el asterisco tienen la siguiente estructura
- Carpeta \*
    - CarpetaDoc.md
    - CarpetaFAQ.md

## Archivos Doc

Los archivos Doc son aquellos en los que se reunirá la información sobre las funciones que hay en el codigo. La estructura de estos archivos será el siguiente:

    ### Clase ClaseDeEjemplo.java
    
      
    
    **Descripción**: Esta clase deberá hacer algo y algo más.
    
      
    
    | Nombre del Método | Parametros Formales | Return Type | Descripción |
    
    | --- | --- | --- | --- |
    
    | ejemploReturnstring | String[] cadena, Pair<Int,  String> Nodos | String | Esta funcion hace algo que no he definido|


## Archivos FAQ

El documento CarpetaFAQ será el encargado de responder a las preguntas más frecuentes que se puedan tener a la hora de leer el codigo de cierto sector. Este archivo no debe estar solo enfocado en dudas sobre el código, sino tambien en dudas sobre el tiempo de ejecución, métodos de implementación o cambio, que función sería mejor en X caso, etc. Este archivo tendría el siguiente formato:

    ------
    **Q**: ¿Pregunta de Ejemplo?
    
    **A**: Respuesta de ejemplo.
    ------

