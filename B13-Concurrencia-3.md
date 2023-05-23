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
* Usa `hilo.join()` para que el Hilo principal espere a que `hilo` termine, suponga que tiene 2 hilos (h1 y h2), por alguna razón el resultado del  hilo principal depende de la ejecución de estos 2 hilos, es por esto que se usa `h1.join() y h2.join` de esta forma no se obtendrá el resultado del hilo principal hasta que lo 2 hilos hayan terminado.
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

### Lock() - m = threading.Lock()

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

### RLock() - m = threading.RLock()

El Lock se toma por un solo Hilo a la vez, no importa la cantidad de hilos que tengamos. Ahora, es posible que el Lock sea tomado varias veces por UN hilo en distintas partes del código, pero hasta que  el Lock no sea liberado en TODAS las partes del código donde fue adquirido,  otro Hilo no podrá  adquirir el LOCK.

RLock es una variante del objeto de bloqueo Lock en Python y significa "bloqueo reentrante". El bloqueo reentrante significa que un hilo puede adquirir el bloqueo _**múltiples**_ veces antes de tener que liberarlo completamente (con el mismo número de liberaciones como el número de adquisiciones).

En el siguiente ejemplo se muestra el uso de RLock, ejecute el script paso a paso y podrá ver su funcionamiento.

[sinc_hilo_RLock.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/sinc_hilo_RLock.py)

### Semáforos

Los semáforos son una forma de controlar el acceso a recursos compartidos entre hilos concurrentes en programas que usan hilos. Los semáforos utilizan una variable llamada "contador" para registrar cuántos hilos pueden acceder al recurso compartido al mismo tiempo. Cuando un hilo desea acceder al recurso compartido, primero debe adquirir el semáforo. Si el contador del semáforo es mayor que cero, el semáforo se adquiere y el contador se decrementa. Si el contador es cero, el hilo se bloquea hasta que algún otro hilo libere el semáforo. Cuando un hilo termina de usar el recurso compartido, debe liberar el semáforo, incrementando así el contador.

Sin embargo, se debe tener precaución al usar semáforos y es importante evitar **deadlocks y race conditions**. Los deadlocks se producen cuando dos o más hilos están bloqueados y esperando el mismo recurso, sin que ninguno pueda continuar. Los race conditions ocurren cuando dos o más hilos tratan de acceder o modificar los mismos datos al mismo tiempo, lo que puede provocar errores y datos inconsistentes.

Los hilos se suichean solos, lo que hacemos es orientarlos, controlarlos en zonas críticas, como a la hora de acceder a memoria compartida

* `acquire()` - Espera si el contador es 0, de lo contrario decrementa el contador y continúa.
* `release()` - Incrementa el contador y señala a los hilos en espera (si hay alguno)

Nota: A diferencia de los Locks, `acquire() / release()` pueden ser llamados en cualquier orden y por cualquier hilo.

Hay varias aplicaciones de los semáforos:

* Control de recursos: Puede limitar el número de hilos que realizan ciertas operaciones. Por ejemplo, realizar consultas a bases de datos, realizar conexiones de red, etc.


```python
"""
s = threading.Semaphore(5)
significa que se están creando 5 permisos para acceder al recurso compartido.

Por lo tanto, en este caso, sólo habrá 5 hilos (threads) que podrán acceder al recurso compartido al mismo tiempo, después de lo cual los demás hilos deberán esperar hasta que uno de los 5 hilos existentes libere su permiso.
"""

s = threading.Semaphore(5)
# 5 = el número de permisos disponibles para acceder al recurso compartido
s.acquire()
s.release
```

* Señalización: Los semáforos pueden ser utilizados para enviar "señales" entre hilos. Por ejemplo, para hacer que un hilo despierte a otro hilo.
  * s = threading.Semaphore(0): se está creando un semáforo con un valor inicial de cero. Esto significa que no habrá permisos disponibles 
    para acceder al recurso compartido al comienzo. Esto se utiliza, por ejemplo, cuando un hilo necesita esperar a que otro hilo complete 
    cierta tarea antes de poder continuar con su propia tarea.

Ejemplo semaforo [sinc_hilo_semaforo.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/sinc_hilo_semaforo.py),Aquí, acquire() y release() ocurren en diferentes
hilos y en un orden diferente, A menudo se usa con problemas de productor-consumidor.

### Eventos

En Python, los eventos (events) son una forma de comunicación entre los hilos.Los eventos se utilizan para señalar una condición que ha ocurrido y que otros hilos pueden estar esperando. Por ejemplo, si un hilo necesita esperar a que otro hilo complete una tarea antes de continuar, puede esperar en un objeto de evento hasta que el otro hilo señale que la tarea está completa. El hilo que señala la finalización de la tarea puede fijar el evento mediante el método set().

La clase Event tiene los siguientes métodos y argumentos:

Métodos

* `set():` activa el objeto del evento, haciendo que todos los hilos que esperan en el objeto del evento se desbloqueen.
* `clear():` desactiva el objeto del evento, haciendo que los hilos que esperan en el objeto del evento se bloqueen hasta que se active el evento.
* `wait(timeout=None):` hace que el hilo actual espere hasta que el evento se active o hasta que expire el tiempo de espera. Si se proporciona el argumento timeout, se espera un número especificado de segundos antes de que se produzca un tiempo de espera.
* `is_set():` devuelve un valor booleano que indica si el evento está activo o no.

Argumentos

No hay argumentos obligatorios para el constructor de Event(), pero se puede proporcionar un valor booleano inicial (por defecto False) que determina si el evento está activo o no en el momento de la creación del objeto.

Ejempo de uso de Eventos con todos sus métodos:

* [sinc_hilo_event2.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/sinc_hilo_event2.py)

Los usos más comunes de los Eventos son:

* Barreras:es un mecanismo de sincronización que se utiliza para asegurarse de que todos los hilos de un programa hayan alcanzado un punto de ejecución antes de continuar. ejempo barreras: [sinc_hilo_event_barriee.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/sinc_hilo_event_barriee.py)

* Notificación: ejemplo- ejemplo: [sinc_hilo_event_notify.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/sinc_hilo_event_notify.py)

### variables de condición - Condition Variables `threading.Condition`

Permite a un hilo esperar por eventos y señala el momento en que otros hilos pueden continuar ejecutándose.
ondition es similar a Event, pero a diferencia de Event, se puede utilizar para la sincronización de múltiples hilos en un orden específico. En particular, se puede utilizar para evitar deadlock (bloqueo de los hilos).

Además de los métodos comunes a Python Event, Condition ofrece tres métodos adicionales:

* acquire([timeout]): bloquea el objeto de condición hasta que se pueda adquirir un candado. Si timeout es None, el bloqueo es indefinido. Si timeout es un número, acquire() esperará un máximo de timeout segundos para adquirir el candado.

* release(): libera el candado utilizado por acquire().

* wait([timeout]): hace que el hilo espere hasta que otro hilo haga una llamada a notify() o notify_all() en el mismo objeto de condición. Si timeout es None, la espera es indefinida. Si timeout es un número, wait() esperará un máximo de timeout segundos.

Loa siguientes métodod se utilizan para notificar a otros hilos que un evento ha ocurrido y que es tiempo de que reanuden ejecución.

* notify(): desbloquea uno de los hilos que están esperando en el objeto de condición. Si varios hilos están en espera, la elección del hilo que será desbloqueado es arbitraria.

* notify_all(): desbloquea todos los hilos que están esperando en el objeto de condición.

Es importante tener en cuenta que los métodos notify() y notify_all() sólo tienen efecto si se llaman después de haber adquirido el candado correspondiente del objeto de condición Condition con el método acquire().

En general, Condition se utiliza para comunicar entre hilos y sincronizar la ejecución de diferentes hilos. Es útil en escenarios donde múltiples hilos necesitan cooperar y coordinar sus acciones de forma ordenada.

Tenemos 2  actores principales:

**LOCK:** se utiliza para proteger el código que establece una especie de "condición" (por ejemplo, datos disponibles)

**SIGNAL:** se utiliza para notificar a otros hilos que se ha cambiado el estado de una "condición".

El patron comun donde se usa las Condition Variales son Producto/Consumidor

Imagine que hay una solo caja de memoria donde se pondrán guardar los elementos producidos y consumidos.
Hay que  controlar que  el trabajo de ambos, sea sincronizado, cuando el productor desee poner  UN elemento en la caja:

* Adquiere el `Lock` permiso para que solo él pueda escribir en la caja
*`Notifica` al consumidor solo para avisarle que ya hay un elemento en la caja.
* Libera el `Lock - release` para que el consumidor pueda acceder a la caja

Cuando el  el consumidor quiera ir a la caja:

* Debe Adquiere el `Lock` permiso para que solo él pueda escribir en la caja
* Verificar si hay elementos en la caja:
  * Si está vacía, debe `Esperar- wait()` a que el consumidor le `Notifique` que hay un elemento en la caja, aun así el consumidor debe 
  liberar el `lock`
* Si hay elementos en la caja este los consume, en la caja no debe quedar elementos
* Libera el `Lock - release` para que el productor puede acceder a la caja

Ejemplo1 Producto/Consumidor con condition: [sinc_hilo_condition1.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/sinc_hilo_condition1.py)

Ejemplo2 Producto/Consumidor con condition:[sinc_hilo_condition2.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/sinc_hilo_condition2.py) En este ejemplo se usa `wait()`, libera el lock cuando se está esperando y lo adquiere nuevamente cuando se despierta

Nota:Trabajar con todas las primitivas de sincronización es mucho más complicado de lo que parece. Hay muchos casos extremos desagradables y cosas horribles que pueden salir mal, como un mal rendimiento, bloqueos, livelock, falta de recursos, programación extraña de la CPU, entre otros.
> David Beazley

## Hilos y Colas (Threads and Queues)

Los programas con hilos de ejecución a menudo son más fáciles de manejar si se pueden organizar en componentes de productor/consumidor conectados por colas.

![hilos-colas](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/imagenes/productor-%20consumidor-hilos-colas.png)

En lugar de "compartir" datos, los hilos solo se coordinan enviándose datos entre ellos. Se puede pensar en los "pipes" de Unix, si se quiere

Algunas de sus clases y métodos:

* [q = queue.Queue(maxsize=0)](https://docs.python.org/es/3/library/queue.html#queue.Queue)
* [q.get() ](https://docs.python.org/es/3/library/queue.html#queue.Queue.get)
* [q.put(item, block=True, timeout=None)](https://docs.python.org/es/3/library/queue.html#queue.Queue.put)
* [q.empty()](https://docs.python.org/es/3/library/queue.html#queue.Queue.empty)
* [q.full() ](https://docs.python.org/es/3/library/queue.html#queue.Queue.full)

El uso de la cola se basa en adherirse estrictamente a las operaciones `get/put`. Si lo hace, no es necesario utilizar otros primitivos de sincronización.
la sincronización en las colas se produce de manera interna sin necesidad de utilizar explícitamente un objeto de bloqueo (lock). Esto se debe a que las operaciones de `put` y `get` en la cola están diseñadas para ser "atómicas", es decir, para ser operaciones indivisibles que no pueden ser interrumpidas por otros hilos.

Cuando se realiza una operación de `put` o `get`, la cola comprueba si hay otros hilos esperando en una cola de espera interna para esa operación. Si no hay hilos esperando, la operación se realiza sin problemas. Si hay hilos esperando, la cola activa el siguiente hilo en la cola de espera y le da acceso exclusivo a la cola. Esto asegura que sólo un hilo a la vez pueda `poner` y `obtener` elementos de la cola.

En resumen, el módulo queue de Python implementa la sincronización internamente en las operaciones de `put` y `get` de las colas, de modo que los hilos puedan trabajar de forma segura sin necesidad de utilizar explícitamente un objeto de bloqueo.  

hay un punto critico, y es que no se usa Lock aqui, las colas, tienen un mecanismo se señalización:

* [q.task_done()](https://docs.python.org/es/3/library/queue.html#queue.Queue.task_done)
* [q. join()](https://docs.python.org/es/3/library/queue.html#queue.Queue.join)

Ejemplo1 de colas: [colas_hilos1.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/colas_hilos1.py)

Ejemplo2 de colas join() task_done:[colas_join_done.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/colas_join_done.py)

Como nota final, Puedes tener tantos consumidores/proveedores como quieras conectados a la misma cola.En la práctica, trata de mantenerlo simple

## El problema con los Hilos (Aestan, pero pueden mejorar)

Suponga que la tarea que realizaremos es vinculada a la CPU (CPU-bound), estas tareas se caracterizan por hacer un uso constante de la CPU, no tienes tiempo de espera, como los cálculos matemáticos, los procesamientos de imágenes, etc., en este caso la tarea será decrementar en Uno el número 100000000.

Lo haremos de 3 formas y algunas variantes entre ellos:

Hilos: [test_hilos_cpub.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/test_hilos_cpub.py)
1. dentro del script comparas el decremento con 2 hilos, esto es 2 hilos suicheandose para decrementar el número. Además, hay una función que decrementa el número pero en forma secuencial.
Compare el resultado de los 2 hilos y la forma secuencial, verá que los resultados son muy  similares
2.  reduzca el número de hilos a 1 y compare el resultado, de la ejecución con un solo hilo y la forma secuencial. Verá que el hilo tiene menor tiempo de ejecución.

Procesos:[test_proces_cpub.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/Hilos/test_proces_cpub.py)
1. Creas 2 procesos para ejecutar la función que decrementa el número, además hay una función secuencial que también decrementa el número, la idea es comparar a estos 2, verá que la forma secuencial es mucho más rápida.

2. Elimina un proceso, y compara la ejecución con la forma secuencial, verá que  AUNQUE la forma secuencial sigue siendo más rápida,  UN proceso hace más rápida la tarea que 2  PROCESOS

## La verdad de los Hilos de Python

Python maneja los hilos como un sistema real de hilos, esto quiere decir que es compatible con POSIX thread (hilos compatibles con los SO que tienen POSIX) y con el manejo de Hilos en Windows. Además,  los hilos son Administrados completamente por el sistema operativo anfitrión,  como el planificador/cambio de hilos.
Todo el manejo de Hilos en Python está escrito en C.

[aquí mas información del GIL](https://github.com/arbarr20/python-notes/wiki/B11-Gil)

Hora como se mencionaba en los ejemplos de por qué hay problema con los hilos en Python, esto es por el famosísimo GIL.
* El Gil es implementacón del Interprete de python no del SO.
* Es un Semaforo sin nombre POSIX.
* Todo el bloqueo del intérprete se basa en señales (semaforos).
* Para adquirir el GIL, comprueba si está libre. Si no, duerme y espera una señal.
* Para liberar el GIL, libéralo y señaliza.
* El GIL Solo permite que un hilo de Python pueda ejecutarse en el intérprete a la vez.
* Hay un "bloqueo global del intérprete" que controla cuidadosamente la ejecución del hilo.
* El GIL asegura que cada hilo tenga acceso exclusivo a todo el intérprete interno cuando se está ejecutando.

Python no tiene un planificador de hilos (Thread Scheduling):
* aclaración Thread Scheduling es diferente a GIL
* No hay noción de prioridades de hilos, prelación, planificación de round-robin, etc.
* Por ejemplo, la lista de hilos en el intérprete no se usa para nada relacionado con la ejecución de hilos
* **Toda la planificación de hilos se deja al sistema operativo anfitrión (por ejemplo, Linux, Windows, etc.)**

En la siguiente imagen puedes ver con claridad lo que se dijo anteriormente. 

![manejo-hilos-SO.png](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/imagenes/manejo-hilos-SO.png)

### Comportamiento del GIl en Tareas (I/O = E/S)

* Cuando se dice que se adquiere el GIL, esto significa que por ejemplo el hilo que lo adquiere toma el gil,  (está trabajando el hilo) y bloquea los demás hilos en el intérprete

* Cuando se dice que Libera el GIL, es porque el hilo que tenía  GIL entro en una operación de (E/S= I/O) bloqueante. Es decir, cuando el hilo está trabajado obtiene el gil, cuando en el transcurso de esa tarea debe esperar  a que un proceso se complete, como esperar la respuesta de un servidor, etc. al iniciar esta espera libera el gil.

* Cuando un hilo libera el gil, automatícente si hay más hilos esperando obtener el gil, estos  u obtienen para poder hacer su trabajo.

* Si observa el Gil en Python es cooperativo, mientras  que hago una tarea y por acción de esta (I/O) debo esperar sin hacer nada, en vez de seguir  amarrando el gil en este tiempo muerto, lo libero para que otros lo aprovechen mientras espero. Es COOPERATIVO

![gil-IO.png](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/imagenes/gil-IO.png)

### Comportamiento del GIl en Tareas enlazadas a la CPU (CPU Bound)

Las tareas CPU-bound en Python son aquellas que consumen principalmente recursos de CPU en lugar de recursos de E/S (entrada/salida), como la lectura y escritura de archivos o la conexión a una base de datos. Estas tareas se caracterizan por ser intensivas en cálculos y suelen utilizar operaciones matemáticas o algoritmos complejos.

Teniendo en cuenta lo anterior, el manejo del intérprete con este tipo de tareas, es distinto. La forma de lidiar con los hilos limitados por la CPU es que el intérprete realiza periódicamente una "verificación" (1check = 100ticks). Por defecto, se realiza cada 100 "ticks" del intérprete. El intervalo de verificación es un contador global que es completamente independiente de la planificación de hilos. 

NOTA:En nuestros ejemplos, cuando usamos SOLO la biblioteca threads, estamos trabajando con un SOLO CORE o NÚCLEO de la CPU, Solo cuando usamos bibliotecas que crean más PROCESOS como el módulo multiprocessing en el cual se usan Nuevos CORES para ejecución de tareas.

Durante la verificación periódica,  Solo en el hilo principal, se ejecutarán los manejadores de señal pendiente si los hay, de Liberación y re-adquisición del GIL.Al liberar brevemente el GIL, otros hilos tienen la oportunidad de ejecutarse.

* VARIOS HILOS DE EJECUCIÓN PARA TAREAS CPU BOUND ES MALA IDEA esto es por quese gastan  recursos adicionales que se necesitan para realizar una tarea específica. Por ejemplo, el overhead de un sistema operativo incluye la memoria y los ciclos de CPU que se utilizan para administrar y mantener el sistema en funcionamiento, en lugar de realizar la tarea principal para la que se utilizó la CPU.
* ES MEJOR USAR UNA ALTERNATIVA SECUENCIAL (no hay overhead)
* La fuente de este overhead: es la sobrecarga de la señalización (si la preguntadera = los Ticks periódicos), ya que Después de cada 100 
  ticks, el intérprete sé:
  * Bloquea un mutex.
  * Señala en una variable de condición/semáforo donde otro hilo siempre está esperando.
  * _Debido a que otro hilo está esperando, se activan procesos y llamadas al sistema adicionales de subprocesos para entregar la señal._

Cuando se crean varios procesos con el módulo multiprocessing en Python, por defecto se crea un nuevo intérprete de Python para cada proceso, lo que significa que cada proceso tiene su propio espacio de memoria y su propio intérprete de Python. Esto hace que cada proceso sea independiente y no afecte a otros procesos, lo que puede ser útil en muchos escenarios de aplicaciones paralela

Ya en este punto hay que hacer una aclaración muy importante:
* puedes usar un hilo en un solo core de CPU para tareas vinculadas a la CPU (parece buena idea)
* puede usar varios Hilos en un CORE o varios Hilos en Varios CORES para una tarea vinculada a la CPU (mala idea)

**Aunque el módulo multiprocessing de Python utiliza procesos en lugar de hilos y cada proceso tiene su propio intérprete de Python, el problema del GIL aún puede existir cuando se utilizan múltiples procesos y _comparten recursos entre ellos._**Mas adelante veremos tecnicas para manejar de forma efectiva los recursos compartidos entre procesos.

![gil-multiple-core.png](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/imagenes/gil-multiple-core.png)

Python puede comunicarse con C/C++, Las extensiones de C/C++ pueden liberar el bloqueo del intérprete y ejecutarse de manera independiente. Una vez liberado, el código C no debe realizar ningún procesamiento relacionado con el intérprete de Python u objetos de Python, El código C en sí debe ser seguro para subprocesos

### Hay una luz para trabajar con HILOS

Los hilos en un SOLO CORE son buenos para trabajar con tareas de E/S, Por ejemplo: un servidor de red que necesita mantener varios miles de conexiones TCP de larga duración, pero no realiza toneladas de procesamiento pesado de la CPU.
Se preguntará por qué  es bueno Python en esto:
• Python no está haciendo la programación, el sistema operativo es quien hace el manejo de hilos.(recuerdas?)
• Por lo tanto, Python tendrá un comportamiento de respuesta similar a un programa en C con muchos hilos limitados por entrada/salida.

## Procesos y Mensajes

Como se dijo anteriormente Cuando se crean varios procesos con el módulo multiprocessing en Python, por defecto se crea un nuevo intérprete de Python para cada proceso, lo que significa que cada proceso tiene su propio espacio de memoria y su propio intérprete de Python. Esto hace que cada proceso sea independiente y no afecte a otros procesos, lo que puede ser útil en muchos escenarios de aplicaciones paralela, Pero e con la salvedad  que los diferentes intérpretes cooperen enviándose mensajes entre sí.

### Paso de Mensajes entre Procesos

![paso-mensajes-procesos.png](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/imagenes/paso-mensajes-procesos.png)

Parece simple:
* Cada instancia de Python es independiente
* Los programas simplemente envían y reciben mensajes

Pero hay Dos problemas principales:
* ¿Qué es un mensaje?
* ¿Cuál es el mecanismo de transporte?

### Mensajes

Un mensaje es simplemente un conjunto de bytes (un búfer), es decir, una representación "serializada" de algunos datos. Crear datos serializados en Python es fácil.

usamos el modulo [pickled](https://github.com/arbarr20/python-notes/wiki/B10.-Generadores--Parte-2---SO-Python---Concurrencia-1#pickled de python

* `pickle.dump(someobj,f)`: serializa
* `someobj = pickle.load(f)`: des-serializa

Aquí, un archivo podría ser un archivo, un pipe, un envoltorio alrededor de un socket, etc.

Tambien puedes usar pickle para convertir objetos en cadenas de bytes,Podría utilizar esto para incrustar un objeto Python en una carga útil de mensaje:
* `s = pickle.dumps(someobj)`
* `someobj = pickle.loads(s)`

Usar pickle es casi demasiado fácil
* Casi cualquier objeto de Python funciona
* Tipos incorporados (listas, diccionarios, tuplas, etc.)
* Instancias de clases definidas por el usuario
* Estructuras de datos recursivas

Excepciones
* Archivos y conexiones de red
* Ejecución de generadores, etc.

Hay una implementación alternativa de pickle llamada cPickle (escrita en C). Úsela siempre que sea posible, ya que es mucho más rápida.Hay algunas cosas que cPickle no puede hacer, pero son algo oscuros si se te complica su uso, pues te pasas a pickle.

* `import cPickle as pickle`
* `pickle.dump(someobj,f)`

### Mecanismo de Trasporte

Python tiene varios mecanismos de bajo nivel
* Pipes
* Sockets
* FIFOs

Librerías proporcionan acceso a otros sistemas(nodos, clusters).
* MPI
* XML-RPC

veamos un ejemplo de Lanzando un subproceso (subprocess-bajo nivel) y conectándolo mediante un pipe, el esquema es el siguiente:

![subprocess-pipe.png](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/imagenes/subprocess-pipe.png)

Comúnmente se usa  subprocess para ejecutar programas separados y recolectar su salida (por ejemplo, comandos del sistema asi:)

```python
import subprocess
import logging


logging.basicConfig(level=logging.DEBUG, format='[%(threadName)s:%(process)d] %(message)s')


# del contenido de test.txt muestrame la linea que tenga la palabra 'unas'
p1 = subprocess.run(['cat', 'python/coleccion_scripts_python/test.txt'],
                    capture_output=True, text=True)
logging.debug(p1.stdout)
# se indica que la entrada estándar de del proceso p2 no sera el habitual (teclado) sino que cambia,
# por la salida del proceso p1.
p2 = subprocess.run(['grep', '-n', 'unas'], capture_output=True, text=True, input=p1.stdout)
logging.debug(p2.stdout)
```

Sin embargo, si se coloca una capa de pickling alrededor de los archivos, se vuelve mucho más interesante.
Se convierte en un canal de comunicación donde se pueden enviar prácticamente cualquier objeto de Python como se muestra en el siguiente ejemplo.

[padre1.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/procesos/padre1.py)
[hijo1.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/procesos/hijo1.py)

Se pueden tener muchos intérpretes de Python, hasta 1000 comunicándose entre sí. Hay que saber muy bien lo que está haciendo cuando usamos el módulo  subprocess,  ya que sus clases tiene una gran cantidad de argumentos, y estos pueden tener significados distintos según su aplicación.

## Módulo Multiprocessing

Este es un módulo para escribir programas Python concurrentes basados en procesos de comunicación, Un módulo que es especialmente útil para el procesamiento concurrente de enlaces de CPU.En lugar de objetos "Thread", ahora trabajas con objetos "Process".

Los procesos se ejecutan hasta que se detiene el método run(). Una sugerencia es que se deben lanzar los procesos en el bloque `if __name__ == '__main__'`.

Algunos Métodos importantes:

* [multiprocessing.Process](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.Process)
* [Process.run](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.Process.run)
* [Process.start](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.Process.start)
*[Process.join](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.Process.join):Cuando se 
  crea un proceso secundario utilizando multiprocessing, este proceso se inicia de manera asincrónica y se ejecuta en paralelo con el 
  proceso principal. Si el proceso principal termina su ejecución antes de que el proceso secundario termine, el proceso secundario seguirá 
  ejecutándose en segundo plano.

  Para evitar que esto suceda, se utiliza el método join() para esperar a que el proceso secundario termine. Si el método join() se llama en 
  un proceso secundario, el proceso secundario esperará a que su proceso padre (el proceso principal) termine su ejecución antes de 
  finalizar. Si el método join() se llama en el proceso principal después de haber creado un proceso secundario, el proceso principal 
  esperará a que el proceso secundario termine antes de continuar con su propia ejecución.

* [Process.daemon](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.Process.daemon):El 
  método daemon de la biblioteca multiprocessing de Python se utiliza para indicar si un proceso secundario creado con 
  multiprocessing.Process es un demonio o no. Cuando un proceso se ejecuta como demonio, se ejecutará en segundo plano mientras el proceso 
  principal continúa su ejecución, y se finalizará cuando el proceso principal termine de ejecutarse.

* [Process.terminate](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.Process.terminate)

ejemplo- multiprocessing: [multiprocessing-1.py](https://github.com/arbarr20/python-notes/blob/COYPA/concurrencia3_paralelismo/scripts/procesos/multiprocessing-1.py)

### PIPES comunicación entre procesos

Los pipes (tuberías) en un sistema operativo se utilizan para que dos procesos puedan comunicarse entre sí a través de un canal unidireccional. Un proceso escribe en el extremo de entrada del pipe mientras que otro proceso lee desde el extremo de salida del pipe. De esta manera, los datos se transmiten de forma secuencial y bidireccional entre los procesos.

El sistema operativo utiliza un buffer intermedio para almacenar los datos que se están transmitiendo en el pipe. Si el proceso que escribe datos en el pipe es más rápido que el proceso que los lee, el buffer se llena y el proceso de escritura se bloquea hasta que haya espacio suficiente en el buffer. De manera inversa, si el proceso de lectura es más rápido que el proceso de escritura, el buffer se vacía y el proceso de lectura se bloquea hasta que haya suficientes datos para leer.

como en los procesos no hay Memoria distribuida:

* Con multiprocessing, no hay estructuras de datos compartidas
* Cada proceso está completamente aislado
* Dado que no hay estructuras compartidas, se olvida todo lo relacionado con bloqueos
* Todo se centra en el envío de mensajes

Algunos Métodos importantes que usa mumtiprocessing con los PIPES:

* [multiprocessing.Pipe](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.Pipe)
* [Connection.send](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.connection.Connection.send)
* [Connection.recv](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.connection.Connection.recv)
* [Connection.send_bytes](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.connection.Connection.send_bytes)
* [Connection.recv_bytes](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.connection.Connection.recv_bytes)
* [Connection.poll](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.connection.Connection.poll)

En el siguiente ejemplo donde se comunicarán 2 procesos con tuberías,  tener muy en cuanta el uso de `connection.close()`, ya que Esta función se utiliza generalmente después de que un proceso haya terminado de enviar o recibir datos a través del pipe y ya no necesite la conexión. Al cerrar  esa conexión, se libera los recursos asociados a ella. Esta función debe utilizarse con precaución, por el hecho de que cerrar la conexión demasiado pronto o en el momento equivocado puede llevar a problemas como bloqueos en la comunicación o la pérdida de datos.
Por ejemplo, si un productor envía datos a través de un pipe a un consumidor y cierra la conexión antes de que el consumidor termine de recibir todos los datos, el consumidor podría perder algunos datos y no ser capaz de completar su trabajo. En este caso, cerrar la conexión antes de tiempo sería un uso inadecuado de connection.close().

ejemplo comunicación procesos con pipes: [multiprocessing-pipes.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/procesos/multiprocessing-pipes.py)


La función Pipe() imita en gran medida el comportamiento de las tuberías de Unix. Sin embargo, opera a un nivel más alto, no es un flujo de bytes de bajo nivel. Se envían mensajes discretos que son objetos de Python (serializados) o búferes.

### Colas (Queues)

Cuando se usan múltiples procesos, uno generalmente usa el paso de mensajes para la comunicación entre procesos y evita tener que usar primitivas de sincronización como locks.

Para pasar mensajes se puede usar [Pipe()](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.Pipe) (para una conexión entre dos procesos) o una cola (queue)(que permite múltiples productores y consumidores).

Los tipos [Queue](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.Queue), [SimpleQueue](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.SimpleQueue) y [JoinableQueue](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.JoinableQueue) son colas multi-productor, multi-consumidor FIFO (primero en entrar, primero en salir) modeladas en [queue.Queue](https://docs.python.org/es/3/library/queue.html#queue.Queue) en la biblioteca estándar. Se diferencian en que [Queue](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.Queue) carece de [task_done()](https://docs.python.org/es/3/library/queue.html#queue.Queue.task_done) y [join()](https://docs.python.org/es/3/library/queue.html#queue.Queue.join) métodos introducidos en Python 2.5 [queue.Queue](https://docs.python.org/es/3/library/queue.html#queue.Queue) class.

Si usa [JoinableQueue](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.JoinableQueue), entonces debe llamar a [JoinableQueue.task_done()](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.JoinableQueue.task_done) para cada tarea eliminada de la cola (queue) o de lo contrario el semáforo utilizado para contar el número de tareas sin terminar puede eventualmente desbordarse, lanzando un excepción.

Algunos Métodos Importantes:

* [q = Queue()](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.Queue)
* [q.put(item)](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.Queue.put)
* [item = q.get()](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.Queue.get)
* [q = JoinableQueue()](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.JoinableQueue)
  * [q.task_done()](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.JoinableQueue.task_done) 
  * [q.join() ](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing#multiprocessing.JoinableQueue.join)


Una característica sutil de las colas es que tienen un "hilo alimentador" detrás de escena.
* Colocar un elemento en una cola devuelve inmediatamente (permitiendo que el productor siga trabajando).
* aaEl hilo alimentador trabaja solo para transmitir datos a los consumidores.

Ejemplo colas-multiprocessing: [multiprocessing-queues.py](https://github.com/arbarr20/python-notes/blob/COYPA/concurrencia3_paralelismo/scripts/procesos/multiprocessing-queues.py)

## Introduccion Pool de Procesos con multiprocessing

La idea general de Pool es (piscina), entonces, crear un conjunto de procesos destinados a una tarea. En él. Ejemplo que pondremos más adelante es calcular el `sha512()` de todos los ficheros dentro de un directorio.
Se le dice a Python, créame un número "x" de procesos, y asígnales estas tareas para que las ejecutes en paralelo. Python retornará, él resulta dato en un objeto propio del "pool" el cual se debe recuperar con "alguna función propia de la biblioteca". Luego accedemos a los resultados y los guardamos en algún lado.

Algumos métodos utilizados:

* [p = multiprocessing.pool()](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing%20pool#multiprocessing.pool.Pool)
* [p.apply_async(funcion,(args,))](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing%20pool#multiprocessing.pool.Pool.apply_async): ejecuta la funcion con el numero de procesos definidos de forma paralela. devuelve un objeto AsyncResult que es el que contine el resultado, para obtener este resultado se usa [resultado = retorno_apply_async.get(timeout)](https://docs.python.org/es/3/library/multiprocessing.html?highlight=multiprocessing%20pool#multiprocessing.pool.AsyncResult.get)

script ejemplo: [multiprocessing-pool.py](https://github.com/arbarr20/python-notes/blob/COYPA/concurrencia3_paralelismo/scripts/procesos/multiprocessing-pool.py)

Para este script en concreto se crean 2 procesos, se definen las rutas de los ficheros dentro del directorio especificado, se le asigna a cada proceso una ruta de cada fichero para que haga el proceso de hash, por ejemplo (fichero 1 al proceso 1, fichero 2 al proceso 2, fichero 3 al proceso 1 cuando termine con el fichero 1) esto no lo asignamos nosotros, esto lo hace Python con `p.apply_async(compute_digest, (fullname,))`. Lo curioso es que para cada proceso que va ejecutando y termina, su resultado es retornado como un objeto algo como` (multiprocessing.pool.ApplyResult object at 0x10b72a750>)`, al final tendremos varios de estos objetos por cada tarea terminada por cada proceso. Seguidamente, para obtener nuestro resultado se usa el `ApplyResult.get()` esto retorna el resultado concreto de la tarea realizada(el hash de cada ruta) pero con 2 condiciones, si la tarea aún no ha sido terminada se espera hasta que termine y si esta termina, pues la muestra.

## Alternativas a Hilos y Procesos

Principalmente, esto se centra en la E/S asincrónica y la multiplexación de E/S.

Se intenta hacer que un único proceso de Python funcione lo más rápido posible sin ninguna sobrecarga de hilos/procesos (por ejemplo, cambio de contexto, espacio de pila, entre otros).  usar un solo hilo de forma eficiente par tareas de I/O

Dos enfoques

Programación basada en eventos
* Convertir todo el manejo de E/S en eventos
* Realizar todo a través de controladores de eventos
* asyncore (descontinuado en 3.6 lo eliminarán el python 3.12), Twisted, etc.

 Corrutinas
* Multitarea cooperativa en Python
* Tasklets, green threads, etc.


### Generadores

[repaso-generadores](https://github.com/arbarr20/python-notes/wiki/B10.-Generadores--Parte-2---SO-Python---Concurrencia-1#repaso-generadores)

[Generadores de forma grafica](https://jarroba.com/generadores-en-python-la-base-del-streaming/)

### Corrutinas Funciones generaoras

[corrutinas-y-concurrencia](https://github.com/arbarr20/python-notes/wiki/B10.-Generadores--Parte-2---SO-Python---Concurrencia-1#generadores-parte-2---corrutinas-y-concurrencia)

### Un genedador puede ceder el Control (esta es la magia)

Sin usar yielf from

ejemplo uso manejador de tareas con generadores:[generadores.py](https://github.com/arbarr20/python-notes/blob/main/concurrencia3_paralelismo/scripts/generadores/generadores.py): en los comentarios del script hay diferentes explicaciones que te harán entender mejor el script.

Usando Yield from:

[yield-from](https://github.com/arbarr20/python-notes/wiki/9.-Generadores-Parte-1-Apache-log#yield-from)