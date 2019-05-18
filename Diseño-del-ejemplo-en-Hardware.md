¿Cómo se mostrará el grid en cada “n” momento del proceso?

- El grid se muestra utilizando una función que se encarga de comunicarse con la matriz y prender solo donde se encuentra actualmente una reina ( a nivel lógico esta es representada por un 1 en una matriz de enteros ), los campos donde no se encuentren reinas actualmente se pasaran a apagado aun si estos estaban apagados anteriormente, esto para asegurar que si existía una reina en esa posición, este LED ya no produzca luz a la hora de actualizar la matriz.

¿Cómo se le informará al usuario cuando se encontró una solución al problema de las reinas con el N elegido?

- Si el programa llegase a conseguir un resultado, entonces un método llamado blinkWinner el cuál recibe como parámetro el grid se encargará mostrar las reinas en su última posición. Este método apaga y prende las posiciones donde se encuentran las reinas para decirle al usuario que ha encontrado una solución.

¿Si no se llegase a una solución, entonces como se le informará al usuario de este estado?

- Cuando el programa no encuentra una solución para el problema de las reinas en N, procederá a llamar a la función noSolucion, la cual recibe como parámetro el grid. Esta función procede a intentar formar una X en el grid de manera tal que esta sea la señal para el usuario de que no hubo solución.
