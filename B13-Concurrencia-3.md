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

### Hilos como clases

En el siguiente ejemplo se configura un hilo dentro de una clase, cada instancia de esta clase es un hilo, ejecuta el siguiente ejemplo, analiza su ejecución y comentarios y entenderás como funciona, también verás el suicheo entre hilos.

Ejemplo de Hilos como Clases: [https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/cuenta_regresiva1.py](cuenta_regresiva1.py)

### Hilos como funciones 

se muestra como asignar un hilo para la ejecución de una función

* Genera un objeto Thread, pero su método run() solo llama a la función dada.
* Una vez que comienza un hilo, se ejecuta de forma independiente.
* Usa `hilo.join()` para esperar a que un hilo termine su ejecución, suponga que tiene 2 hilos (h1 y h2), por alguna razón, desea que no 
 ejecuten alternadamente (suicheo), más bien desea que se ejecute primero uno y luego el otro, para esto se pone en el código `h1.join()`, 
 espera a que el hilo 1 termine y luego de esto el hilo 2 puede seguir su ejecución.

Ejemplo de Hilos como Funciones: [https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/cuenta_regresiva2.py](cuenta_regresiva2.py)

### Hilos Demonios (Daemon Thread)

Los hilos demonio pueden crearse en Python utilizando el módulo threading y estableciendo el atributo `daemon` en `True` para el hilo específico.
El hilo se ejecutará en segundo plano y finalizará la ejecución automáticamente cuando la aplicación principal(HILO PPAL) salga o se cierre inesperadamente. Es importante tener en cuenta que los hilos demonio no deben ejecutar tareas críticas de la aplicación, ya que podrían interrumpirse en cualquier momento.

Ejemplo Hilo demonio:

```python
import threading
import time
import logging


logging.basicConfig(format='[%(threadName)s] %(message)s', level=logging.DEBUG)

# como la función es ejecutada por un Hilo demonio, esta se ejecuta
# cada segundo hasta que el hilo principal termine.
def daemon_thread():
    logging.info("Iniciando hilo demonio...")
    while True:
        logging.info("El hilo demonio está haciendo algo...")
        time.sleep(1)


if __name__ == "__main__":
    # Crear un hilo demonio
    daemon = threading.Thread(target=daemon_thread)
    daemon.setDaemon(True)
    daemon.start()

    logging.info("La aplicación principal ha comenzado.")

    # Simular una ejecución de la aplicación
    time.sleep(5)

    logging.info("La aplicación principal está saliendo.")
```

### Acceso A la Memoria Compartida

El principal problema al modificar una variable de memoria compartida en hilos es la posibilidad de que se produzcan condiciones de carrera o race conditions. Esto ocurre cuando varios hilos acceden y modifican una variable compartida al mismo tiempo, lo que puede generar resultados inesperados y errores en el programa.

Para evitar las condiciones de carrera, es necesario implementar mecanismos de sincronización entre los hilos, como el uso de bloqueos o semáforos, para garantizar que solo un hilo acceda a la variable compartida en un momento dado y que otros hilos esperen hasta que la variable esté disponible.

Ejemplo problem raice Condition:

```python

import threading
import time
import logging

logging.basicConfig(format='[%(threadName)s] %(message)s', level=logging.DEBUG)

counter = 0
def increment():
    global counter
    for i in range(10):
        time.sleep(1)
        logging.info(counter)
        counter += 1

if __name__ == "__main__":
    t1 = threading.Thread(target=increment)
    t2 = threading.Thread(target=increment)
    t1.start()
    t2.start()
    t1.join()
    t2.join()
    # aunque estamos diciendo que un hilo espere hasta que el otro termine,
    # observe la ejecución del script y vera que hay la secuencia tiene errores.
    logging.info(f"Valor final del contador:, {counter}")
```

### Sincronización de lo Hilos (Evitar el Race Condition)

La biblioteca threading define los siguientes objetos para sincronizar hilos

* Lock
* RLock
* Semaphore
* BoundedSemaphore
* Event
* Condition

#### Lock() - m = threading.Lock()

**Bloqueo Mutex Bloqueo de exclusión mutua (Mutex)**: Se utiliza principalmente para sincronizar hilos para que solo un hilo pueda realizar modificaciones en datos compartidos en cualquier momento dado.

```python
m.acquire() # Adquiere el lock
m.release() # Libera el lock
```

Solo un hilo puede adquirir el bloqueo (lock) con éxito en cualquier momento dado. Si otro hilo intenta adquirir el bloqueo cuando ya está en uso, se bloquea hasta que se libere el bloqueo.

Los `Mutex Lock` son comunmente utilizados en TODAS secciones criticas del codigo (al momento de acceder a la memoria compartida). Es responsabilidad del programador identificar TODAS estas secciones criticas. De nada sirve aplicar lock en una función `Incrementear` y en la función `Decrementar` NO.

Reglas importantes para seguir a la hora de trabajar con Lock:

*  Los bloqueos adquiridos siempre deben ser liberados
* Tenga Cuidado con las  excepciones, siga eldsiguiente flujo para no tener errores:

```pyhton
x_lock.acquire()
try:
 statements using x
finally:
 x_lock.release()
```

* use administrador de contexto para evitar algunos errores que python y acorrige, ya que adquiere y libera el lock automaticamente:

```python
with x_lock:
      x += 1
```

* No escriba código que adquiera más de un mutex lock a la vez.

```python
with x_lock:
      ...declaraciones
    with y_lock:
        ...declaraciones
```
Ejemplo de sincronización de Hilos con lock:

1. [sinc_hilo_lock1.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/sinc_hilo_lock1.py)
2. [sinc_hilo_lock2.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/sinc_hilo_lock2.py)

#### RLock() - m = threading.RLock()

RLock es una variante del objeto de bloqueo Lock en Python y significa "bloqueo reentrante". El bloqueo reentrante significa que un hilo puede adquirir el bloqueo múltiples veces antes de tener que liberarlo completamente (con el mismo número de liberaciones como el número de adquisiciones). En otras palabras, un hilo no se bloqueará al adquirir un bloqueo RLock que ya ha adquirido. Esto puede ser útil en situaciones en las que un hilo necesita adquirir el mismo bloqueo en diferentes secciones de código.
