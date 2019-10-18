### Clase Clustering.java

**Descripción**: Esta clase contiene los algoritmos de Clustering.

| Nombre del Método | Parametros Formales | Return Type | Descripción |
| --- | --- | --- | --- |
| KNN | ArrayList<double[][]> users, ArrayList<int[]> labels, ArrayList<double[][]> newVector | ArrayList<int[]>  | Recibe varios Sets de puntos, sus respestivas categorias y los puntos que se quiere verificar la etiqueta respecto a cada set. Devuelve una lista con la lista de las labels que le corresponden a cada vector |
| KNN | double[][] users, int[] lables, double[] newVector | int | Algoritmo simple de KNN |
| KMC | ArrayList<double[][]> users, int[] clusters, int[] convergencePeriod | ArrayList<int[]>| Realiza el algoritmo KMC sobre varios sets de puntos |
| KMC | double[][] users, int clusters, int convergencePeriod  | int[] | Realiza el algoritmo KMC sobre un set de puntos |
| DBSCAN | ArrayList<double[][]> users, double[] radius | ArrayList<int[]> | Realiza el algoritmo DBSCAN sobre varios sets de puntos |
| DBSCAN | double[][] users, double radius | int[] |Realiza el algoritmo DBSCAN sobre un set de puntos   |


