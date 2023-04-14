# Concurrencia 3 y Paralelismo

“La optimización Prematura es la Fuente de todos los males”

La concurrencia se puede definir como hacer más de una cosa a la vez, o casi a la vez (escribir y ver noticias). Si tomamos en cuenta el ejemplo anterior, y hacemos una pausa en un instante de tiempo, vemos que no hacemos las cosas al tiempo, PAUSAMOS entre una y otra, hacemos como un intercambio en tiempo entre una actividad y la otra.

El paralelismo sí que es trabajar más de una cosa a la vez de modo simultáneo, por ejemplo (caminas, comer chicle) Si tomamos en cuenta el ejemplo anterior, y hacemos una pausa en un instante de tiempo, vemos que SI hacemos las cosas al tiempo, estamos masticando (abriendo o cerrando la boca) y además dando un paso para caminar.

* concurrencia: un servidor de red que se comunica con varios cientos de clientes, todos conectados a la vez
* paralelismo: una gran operación matemática que se ejecuta a través de múltiples CORES de CPU

En la concurrencia, y en el contexto que solo tenemos un CORE de CPU, la concurrencia implica multitarea, tenemos 2 tareas y estamos haciendo un task switch entre ambas

![multitarea_cancurrente.png](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/imagenes/multitarea_cancurrente.png)

Puede tener paralelismo si tienes múltiples CORES de CPU, aquí puedes obtener una ejecución simultánea. Si el número total de tareas supera el número de CPU, entonces cada CPU también realiza múltiples tareas

![paralelismo.png](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/imagenes/paralelismo.png)

### Tipos de tareas

hay diferentes tipos de tareas, entre las que se destacan las tareas:

* CPU BOUND (Vinculada a CPU): por lo general cálculos pesados matemáticos (cálculos con matrices), procesamiento de imágenes. Hacer una suma demasiado grande SIEMPRE está trabajando la CPU no hay tiempo muerto de espera, bueno NO hay CASI tiempo de espera.

* tareas de I/O entrada salida: peticiones de red, lectura, escritura, etc., su característica es que hay una cierta espera en su proceso, por ejemplo, la petición de red hay una espera mientras el servidor responde, hay un tiempo muerto. En las operaciones de lectura escritura, hay un tiempo muerto, mientas se escribe (esperar mientas escribe)

En el momento que una operación de I/O se la pase la mayor parte del tiempo, ESPERANDO se convierte en una I/O BOUND`. Por lo general son tareas como:

* Esperar una entrada por el usuario
* Redes
* Procesamiento de archivos

La mayoría de los programas “normales” están vinculados a I/O

![tareasIvinculadas-IO.png](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/imagenes/tareasIvinculadas-IO.png)

### Memoria en tareas Paralelas

las tareas paralelas pueden ejecutarse en el mismo espacio de memoria, esto implica:

* acceso simultáneo a objetos, que a menudo es una fuente de peligros

![memoriacompartida.png](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/imagenes/memoriacompartida.png)

Las tareas paralelas pueden correr en PROCESOS distintos, esto implica:

* las tareas No comparten memoria
* el IPC coordina los procesos: inter-Process Communication, o comunicación entre procesos en español. IPC es la forma en que los procesos en una computadora se comunican y comparten datos entre sí, incluso si están en diferentes programas o sistemas operativos. Hay varios métodos de IPC, como el uso de archivos compartidos, colas de mensajes, semáforos y sockets.
* entran a jugar actores como PIPES, FIFOS, regiones mapeadas de memoria

![memoriaprocesosseparados.png](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/imagenes/memoriaprocesosseparados.png)

### Computación Distribuida 

Las tareas pueden estar ejecutándose en sistemas distribuidos

* un grupo de estaciones de trabajo
* Comunicación a través de sockets

![computaciondistribuida.png](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/imagenes/computaciondistribuida.png)

### Consideraciones de Concurrencia y Paralelismo en PYTHON

* La concurrencia SUELE (no siempre) ser una opción realmente MALA si simplemente está tratando de hacer que un script de Python ineficiente se ejecute más rápido
* Debido a que se interpreta, a menudo puede hacer grandes ganancias al centrarse en mejores algoritmos o descargando trabajo en extensiones C (ctypes, Cython, Swig, etc.), esto para obtener un alto rendimiento
* Por ejemplo, una extensión C puede hacer que un script se ejecute 20 veces más rápido en comparación con la mejora marginal de paralelizar un script lento para que se ejecute en un par de núcleos de CPU.

## HILOS

Un hilo es como una pequeña “tarea” que se ejecuta de manera independiente dentro de tu programa.

* Hilo principal: cuando se ejecuta un programa en Python, inicia a ejecutar declaraciones en el HILO PRINCIPAL
* Se puede crear otro HILO diferente al PRINCIPAL que lanza o ejecuta una función. Entonces comienza a ejecutar declaraciones el HILO PRINCIPAL y luego el HILO SECUNDARIO para lanzar su función correspondiente, El hilo finaliza al regresar o salir de la función.
* La ejecución concurrente de declaraciones sucede cuando se ejecutan los 2 Ítems anteriores, con la aclaración de que no se ejecutan al mismo tiempo, se hace un suicheo entre ambos hilos, el PRINCIPAL Y EL SECUNDARIO

![Hilos1.png](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/imagenes/Hilos1.png)

Ejemplo de Hilos como Clases: [https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/cuenta_regresiva1.py](cuenta_regresiva1.py)
