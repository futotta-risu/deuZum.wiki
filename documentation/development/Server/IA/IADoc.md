### Clase Clustering.java

**Descripción**: Esta clase contiene los algoritmos de Clustering.

| Nombre del Método | Parametros Formales | Return Type | Descripción |
| --- | --- | --- | --- |
| KNN | KNN(ArrayList<double[][]> users, ArrayList<int[]> labels, ArrayList<double[][]> newVector, int[] kVal  | Recibe varios Sets de puntos, sus respestivas categorias y los puntos que se quiere verificar la etiqueta respecto a cada set. Devuelve una lista con la lista de las labels que le corresponden a cada vector |
| KNN | double[][] users, int[] lables, double[] newVector, int k | int | Algoritmo simple de KNN |
| MSC | ArrayList<double[][]> users, int[] convergencePeriod, double[] kernelSize | ArrayList<int[]>| Realiza el algoritmo MSC sobre varios sets de puntos |
| MSC | double[][] users, int convergencePeriod, double kernelSize  | int[] | Realiza el algoritmo MSC sobre un set de puntos |
| DBSCAN | ArrayList<double[][]> users, double[] radius, int[] minPoints | ArrayList<int[]> | Realiza el algoritmo DBSCAN sobre varios sets de puntos |
| DBSCAN0 | double[][] users, double radius | int[] |Realiza el algoritmo DBSCAN sobre un set de puntos asumiendo que el minimo de puntos para asumir un punto como parte de un cluster sea 0 |
| DBSCAN | double[][] users, double radius, int minPuntos | int[] |Realiza el algoritmo DBSCAN sobre un set de puntos |
| KMC | ArrayList<double[][]> users, int[] clusters, int[] iterations | ArrayList<int[]> | Realiza el algoritmo KMC sobre varios sets de puntos |
| KMC | double[][] users, int clusters, int iteration | int[] | Realiza el algoritmo KMC sobre varios un de puntos |
