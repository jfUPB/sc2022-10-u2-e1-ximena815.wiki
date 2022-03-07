Welcome to the sc2022-10-u2-e1-ximena815 wiki!

Para el getArray
       Se pide por el valor del tamaño a guardar para eso se usa `parr` y se destina a `parr->size` después se debe guardar en el **heap** usando `malloc` lo siguiente seria hacer el ciclo donde se pida los elementos del arreglo y guardarlo en `parr[i]`
 
Para arrayCommon
      Se inicia reservando un `int` y determinando el tamaño de `arrOut` , se inicia el ciclo que recorrerá los arreglos 1 y 2, siendo este para cada elemento de ambos arreglos, se hace una comparación de estos con un `if` para buscar elementos comunes, en caso de esto se realice otro ciclo  para revisar que no este en `arrOut` siendo que si no esta lo guarda y aumenta el tamaño de `arrOut` , si esta repetido no pasa nada de nada ya para lo ultimo `arrOut` se pone en `arrOut->size` y reserva el espacio del actual resultado de `arrOut` y para cambiar a la dirección correcta anterior de este y poner el el nuevo se usa `realloc`