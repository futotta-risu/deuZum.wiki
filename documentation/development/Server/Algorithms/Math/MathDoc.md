### Clase Vectors.java

**Descripción**: Esta clase contiene los métodos para Vectores

| Nombre del Método | Parametros Formales | Return Type | Descripción |
| --- | --- | --- | --- |
| sumV | double[] arr1, double[] arr2 | double[] | Devuelve la suma de dos vectores |
| sumVC | double[] arr1, double val | double[] | Devuelve la suma de un vector y otro vector compuesto por todas las coordenadas un valor fijo |
| subV | double[] arr1, double[] arr2 | double[] | Devuelve la resta de dos vectores |
| subVC | double[] arr1, double val | double[] | Devuelve la resta de un vector y otro vector compuesto por todas las coordenadas un valor fijo |
| divVC | double[] arr1, double val | double[] | Devuelve la división de un vector respecto a un valor |
| normalize | double[] arr1 | double[] | Devuelve un vector normalizado |


### Clase Metrics.java

**Descripción**: Esta clase contiene los métodos métricos

| Nombre del Método | Parametros Formales | Return Type | Descripción |
| --- | --- | --- | --- |
| euclideanDistance | double[] arr1 | double | Devuelve la distanciia euclidea de un vector al origen |
| euclideanDistance | double[] arr1, double[] arr2 | double | Devuelve la distanciia euclidea de un vector a otro vector |
| flatKernel | double[] center, double radius, double[] newPos | double | Calcula el flat kernel de un punto respecto a una bola abierta |
