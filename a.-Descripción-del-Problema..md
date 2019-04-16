Gladiators GBP corresponde al _Proyecto II_ para el curso de _Algoritmos y Estructuras de Datos II (CE2103)_, el mismo consiste en un juego donde **los gladiadores deben atravesar una zona de intimidación para poder ingresar en el coliseo**. El juego está ambientado en la antigua Roma. Gladiators GBP es una aplicación cliente/servidor, básicamente **el servidor** _gestiona las poblaciones de gladiadores y torres_, y  **el cliente** _lleva el control de la lógica del juego_. El juego termina cuando un 25% de la población llega al coliseo. 

Cuando el **servidor inicia**, _genera una población de gladiadores y torres._ El server genera individuos con atributos aleatorios para cada población. Ambas poblaciones están cargadas en memoria y disponibles para enviarlas al cliente mediante una interfaz REST API.

**El cliente** _pide la población de gladiadores y la envía a través de la zona de intimidación._ Cuando la población se acaba, el server genera una nueva población. El juego le envía estadísticas al server para enviarle un ranking de los individuos con mejor desempeño en la zona de intimidación. El **server aplica una función de fitness** por medio de un algoritmo genético para seleccionar dos de los mejores gladiadores y los cruza con dos gladiadores aleatorios. Dichos hijos son ingresados a la población reemplazando 2 individuos. Se repite el ciclo.

Descripción de objetos en lógica de Juego:

1. **La Zona de Intimidación:** Es una cuadrícula de tamaño 10x10. El jugador coloca torres en
posiciones estratégicas para dificultar el paso de los gladiadores. La Zona de Intimidación tiene un **único punto de ingreso y un único punto de salida**. El punto de entrada debe ser la esquina superior izquierda y la salida es la esquina inferior derecha. _Para recorrer la zona de intimidación una iteración_ usa **Astar y otra backtrack**. Los gladiadores deben adaptar su camino de forma que puedan evadir las torres.

2. **Los Obstáculos:** Los obstáculos se encuentran en la Zona de Intimidación y corresponden a **torres que lanzan flechas y disminuyen la resistencia de los Gladiadores** que atraviesan la misma. Existen tres tipos de obstáculos: _Flechas sencillas, Flechas con fuego y Flechas con explosivos_.​ El server se encarga de gestionar una población de torres que hace disponible al jugador para colocar. Cuandola iteración termina, el juego le indica al server cuales torres fueron las mejores. Las mejores se cruzan entre sí y se colocan en la población

3. **Los Gladiadores:** Cada generación de Gladiadores selecciona los individuos con las mejores características, estos se seleccionan con un algoritmo genético. 



<p align="center">
<img src="https://res.cloudinary.com/dek4evg4t/image/upload/v1555285331/gladiators-gbp/isotipo.png" width="200"/>
</p>
