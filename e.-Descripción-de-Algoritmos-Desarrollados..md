# Genetic Algorithm
     
Este se encarga de crear nuevas generaciones de gladiadores a partir de las características de los mejores
gladiadores de la oleada anterior, de modo que es algoritmo genético se encarga de que las oleadas de gladiadores estén enuna constante mejora, basando la misma en los mejores representantes de oleadas anteriores. Mediante la utilización de estos algoritmos se pretende que los gladiadores mediante esta mejora tengan más probabilidades de llegar al punto final sin que las torres se los impida.
 
# aStar
     
Este algoritmo de búsqueda de caminos, el cual se encarga de encontrar, mediante un muy eficiente proceso (El cual consiste en expandir su rango de búsqueda al rededor del mapa, tomando en cuenta el peso de cada casilla recorrida), la ruta más corta (de menos peso) hacia el punto final u objetivo planteado, este, obviamente, evade todo tipo de obstáculos. El objetivo de este es que se llegue más rápido al punto, dando menos margen a las torres para hacer daño a los gladiadores. Este funciona expandiendo sus posibilidades hacia el punto final, omitiendo choques, ya que al evaluar continuamente todas las casillas adyacentes a él, siempre podrá encontrar la ruta mas corta hacia el final, ya que descarta choques, o movimientos de más en el recorrido.

# Backtracking
     
El algoritmo de retroceso se encarga únicamente de encontrar un camino hacia el punto final, evadiendo todos los obstáculos, este es muy ineficiente, debido a que según ciertas circunstancias, para este algoritmo, hallar un camino se vuelve una tarea extremadamente larga y tediosa, ya que su forma de trabajar consiste en avanzar y devolverse siempre que algo le impida su progreso, cambiando su ruta cada vez que se devuelve. No es la mejor opción ya que, aparte de que no encuentra el camino más corto, dura mucho realizando su tarea, por la cantidad de veces que tiene que retroceder y volver a valorar.

<p align="center">
<img src="https://res.cloudinary.com/dek4evg4t/image/upload/v1555285331/gladiators-gbp/isotipo.png" width="200"/>
</p>

