# Gil global interpreter lock

## 1. Gil Hilos

***`Tareas de I/O o vinculadas al cpu:` encontrar el numero fibonacci, procesar lo que se lee de un disco (convertir a mayúsculas un texto).`Tareas de E/S:` todo lo de red, escribir o leer de un disco***

GIL:Global Interpreter Lock (Bloqueo de Interprete Global, limita el rendimiento del Hilo, es una fuente de `contencion` local.

Misterio: al ejecutar un bucle de un millón de iteraciones, en un hilo se demora menos que en ejecutarlo con 2, incluso 4, que es esto?, pues si GIL.

- Sequential : 7.0s
- Threaded (2 threads) : 15.4

### Hilos en python

los hilos en python son hilos Reales del sistema

- hilos POSIX (threads)
- hilos windows

Son totalmente administrados por el sistema operativo del host

### el Gil prohibe

- la Ejecución en paralelo.
- El GIL asegura que solo un hilo se ejecute en el intérprete a la vez, es el orquestador entre hilos de python. si hay un proceso en el cual intervienen varios hilos, el GIL switchea entre ellos.
- Simplifica muchos detalles de bajo nivel (administración de memoria, llamadas a extensiones C, etc.)
- Cuando un hilo se está ejecutando, sostiene (captura) el GIL

![gil/files/modelo_ejecucion_hilos.png](https://github.com/arbarr20/python-notes/blob/main/gil/modelo_ejecucion_hilos.png)

en las tareas de E/S (i/O) donde opera es (lectura, escritura, envío, recepción, etc)

### Tareas vinculadas al CPU

los hilos vinculados a la CPU que nunca realizan i/O se manejan como un caso especial:

- Se produce una "verificación" cada 100 "tics",no hay switcheo entre hilos, sino mas bien una verificación cada ciertos "tics", los tick son generados aleatoriamente

Cámbielo usando sys.setcheckinterval ()

![gil/files/check_ticks.png](https://github.com/arbarr20/python-notes/blob/main/gil/check_ticks.png)

- los tics se asignan libremente a las instrucciones del intérprete
- La verificación periódica es realmente simple
  - El hilo que se está ejecutando actualmente ...
  - Decrementa los "tics"
  - Reinicia el contador de ticks
  - (hace algo de trabajo) Ejecuta controladores de señales - `check`, esto si es el Hilo principal
  - Lanza el GIL (Dale una oportunidad a otro hilo si es de I/O - suelta el gil, libera el gil). lanzar el Gil es bloquear el hilo actual para que le toque a otro
  - Vuelve a adquirir el GIL. es como volver a un solo hilo, adquirir el gil es ejecutame a mi hilo que tengo el gil solamente.

**¿Cuál es la fuente de esa gran penalización en el rendimiento del subproceso vinculado a la CPU?**

- Simplemente no hay mucho código para mirar
- ¿La adquisición / liberación de GIL es la única responsable?
- ¿Cómo se enteraría?

## 2. El GIL y el cambio de hilo

### Lock de Python

- El intérprete de Python solo proporciona una tipo de bloqueo (en C) que se utiliza para construir todos los demás primitivas de sincronización de Hilos
- No es un simple bloqueo mutex (Un Mutex es un bloqueo que establecemos antes de usar un recurso compartido y liberamos después de usarlo)
- Es un semáforo binario construido a partir de un `pthreads mutex` y una variable de condición

El `GIL` es una instancia de este `lock`, este lock consiste en tres partes:

- locked = 0 estado del lock
- mutex = pthreads_mutex() tipo de lock segun el estado
- cond = pthreads_cond() Se usa para esperar / despertar

### Cambio de hilo

suponga que tiene 2 hilos:

- uno estara corriendo (tiene el gil)
- el otro estará listo, esperando que el primero libere el gil

![gil/files/thread_sw1.png](https://github.com/arbarr20/python-notes/blob/main/gil/thread_sw1.png)

- release (liberar el Gil), le pasa el control a otro, y me bloqueo
- acquire (Adquiere el control, adquiere al gil),me toca ejecutarse

de nuevo, tenemos 2 hilos como 2 Hilo:

- el hilo 1 realiza un proceso de I/O (lectura/escritura),este hilo podría bloquearse, por lo que libera el Gil para pasar la ejecución.
- este cambio de bloqueo - liberación da como resultado un `semáforo`, `señales` que indican cuándo liberar y bloquear el hilo.
- Cuando un hilo se bloquea o libera el Gil para pasar el control a otro hilo, esto lo hace la biblioteca de Hilos y el sistema operativo, cuanto tiempo se ejecuta un hilo para pasar el control a otro , eso lo decide el SO python solo le hace caso.

![gil/files/i:o_twotreads.png](https://github.com/arbarr20/python-notes/blob/main/gil/i:o_twotreads.png)

Pero quien decide, si le toca al mismo hilo, o a otro ?

![gil/files/cual_hilo_ejecutarse.png](https://github.com/arbarr20/python-notes/blob/main/gil/cual_hilo_ejecutarse.png)

Aquí es donde entra a trabajar los semáforos. los Hilos se guardan en una cola (queue) donde permanecen por un tiempo (cv.wait()), luego entra en juego las señales, cuando ocurre una cv.signal, se saca un hilo de la cola. pero que pasa luego?, si el SO

### Trabajo del SO

El sistema operativo tiene una cola de prioridad de Hilos / procesos listos para ejecutarse,Los hilos señalizados simplemente ingresan a esa cola, El sistema operativo luego ejecuta el proceso
o hilo con la más alta prioridad, importante Puede ser o no el hilo señalado.

En ese caso, el Hilo 1 podría continuar ejecutándose, y El hilo 2 se mueve a la cola "listo" del sistema operativo y se ejecuta en algún momento posterior

![gil/files/prioridad_so.png](https://github.com/arbarr20/python-notes/blob/main/gil/prioridad_so.png)

El Hilo 2 podría ejecutarse de inmediato, esta listo para asumir la ejecución, pero Upss, no depende de el, la prioridad mas alta dada por el SO es la que `gana`

Analizando El GIL y el cambio de hilo caso `ticks` :

- se inicializa varios thread con una prioridad dada por el SO
- se ejecuta un thread (haciendo algún trabajo)
- se cuentan 100 ticks
- se realiza un check:
  - actúa el semáforo (signal o flag) para indicar si se libera el Gil, pero como es un trabajo que no es de I/O el SO no tiene control,(no se sabe si continua el mismo hilo o le toca a otro) es un caso especial, entonces python tomó el control por medio de (pthreads)
    - pthreads utiliza una cola (queues) de THREADS
    - la señal o flag saca un hilo de la cola y llega el (OS Scheduling), la planificación del sistema operativo
      - El sistema operativo tiene una cola de prioridad de hilos / procesos listos para ejecutarse (es diferente a la cola de pthreads )
    - cuando pthreads saca un hilo de su cola, estos ingresan a la cola del SO, pero no solo esta el hilo enviado por pthreads , hay más de otros procesos distintos, entonces esto no significa que obligatoriamente ingrese a la cola del SO, aquí el que manda es la prioridad que de el SO.
    - el SO retorna a pthreads el hilo que continua según la `prioridad` asignada, puede ser el mismo u otro distinto que este en la cola (ready para ejecutarse), mientras los otros hilos esperan en la Cola del SO a ser ejecutados según su prioridad.

## 3. Cuales serian los problemas

Para estudiar la programación de Hilos con más detalle,
Python instrumentado con algunos `registros`,Registrado un gran rastro de todas las adquisiciones de GIL,
lanzamientos, conflictos, reintentos, etc.
El objetivo era tener una mejor idea de cómo los hilos fueron programadas, interacciones entre subprocesos,
comportamiento interno de GIL, etc.

### Registros del gil

Se agregó un contador de ticks adicional para registrar número de ciclos del intervalo de control (eventos del gil). el `lock` fue modificado para registrar eventos GIL.

anteriormente teníamos 2 eventos por decirlo de alguna forma:

- acquire
- release

Ahora, además de estos tenemos:

- Busy (gil ocupado): intente adquirir el Gil pero estaba en uso
- Retry (reintentar): intento repetido de adquirir el Gil pero Aún estaba en eso

Estos logs son muy grande, mas de 20MB en un segundo,pero analizando estos logs, se pudieron encontrar nuevos descubrimientos cuando se usa una CPU (1 core), y varios cpus (varios cores)

### Una CPU

Los hilos alternan la ejecución, pero cambian lejos con menos frecuencia de lo que imagina, esto quiere decir, que en realidad se demoran para cambiar de Hilo.

En realidad Pueden producirse cientos o miles de comprobaciones
antes de un cambio de contexto de hilo (esto es bueno).

![gil/files/unacpu_threading.png](https://github.com/arbarr20/python-notes/blob/main/gil/unacpu_threading.png)

### Multicore (la guerra del Gil)

Con varios núcleos, los Hilos ejecutables se programan simultáneamente en diferentes núcleos y batallan por el Gil.
El hilo 2 se señaliza repetidamente, pero cuando se despierta, el GIL ya se ha ido (readquirido)

![gil/files/battallagil_nulticore.png](https://github.com/arbarr20/python-notes/blob/main/gil/battallagil_nulticore.png)

[AQUI](http://dabeaz.blogspot.com/2010/01/python-gil-visualized.html) hay una simulacion de ejecucion con una cpu y varias cpu.

una pequeña transcripción de la simulación es la siguiente.

- Hilos con Una CPU :
  - piense en los 2 hilos como 2 barras horizontales (un CPU)
  - Los hilos alternan la ejecución, pero cambian lejos con menos frecuencia de lo que imagina, esto es alrededor de cientos de miles de `tikcs`
  - pueden ocurrir como falsas alarmas, un hilo dice me desperté, intente correr pero no puede por que otro hilo estaba ocupado, es después de un corto tiempo cuando en realidad si pasa el control (quiero el Gil pero no está disponible)
  - Pueden producirse cientos o miles de comprobaciones antes de un cambio de contexto de hilo (esto es bueno),Repetición de un despertar, el hilo que no tiene el control se despierta varias veces pero el Gil simplemente no está allí y se va a dormir
- Hilos Con 2 CPUs piense en 2 hilos como 2 barras verticales, pareciera que no hay paralelismo, porque comparten el GIL:
  - Los hilos alternan la ejecución, pero cambian con mucho mas frecuencia.
  - no hay falsas alarmas.
  - Repetición de un despertar, el hilo que no tiene el control se despierta varias veces pero el Gil simplemente no está allí y se va a dormir pero a diferencia con el primero es este caso es demasiado excesivo y es malo, es como El hilo 2 se señala repetidamente, pero cuando se despierta, el GIL ya se ha ido (readquirido).
  - los 2 cores estan peleando el sistema operativo dice, puedo ejecutar 2 cosas ala vez, asi que mantiene vivo el hilo original (en el que inicia la ejecución), despierta al otro hilo en el otro CORE y luego esta no se puede ejecutar por que el Gil no esta alli. el hilo que esta despierto pero sin ejecutarse esta agotando al sistema con muchas llamadas queriendo ejecutarse

### Manejo de Eventos Multi Núcleos

Los Hilos vinculados a la CPU (operaciones de cálculo "fibonacci") hacen la adquisición de GIL difícil para los hilos que quieren manejar eventos de E/s(escribir en disco). Estos Hilos que no Ejecutan eventos de entrada y salida NO QUIEREN SOLTAR EL GIL. esto parece algo lógico,si soy una operación de calculo, como el calculo de un factorial, no puedo interrumpir mi ejecución, se perderia mi información.

![gil/files/cpu_bloqueo.png](https://github.com/arbarr20/python-notes/blob/main/gil/cpu_bloqueo.png)

Las operaciones de E / S a menudo no bloquean, esto Debido al almacenamiento en búfer, el sistema operativo puede cumplir con las solicitudes de E / S de inmediato y mantener un hilo en ejecución,
Sin embargo, el GIL siempre se publica, Da como resultado una paliza de GIL bajo carga pesada.

![gil/files/i:o_task_nobloqueo.png](https://github.com/arbarr20/python-notes/blob/main/gil/i:o_task_nobloqueo.png)

- [AQUI](http://dabeaz.blogspot.com/2010/01/python-gil-visualized.html) se ve mucho mejor, en la simulacion del maestro.

## 4.Un Mejor GIL

entra a solucionar que un hilo este despierto y no puedo acceder al Gil que esta ocupado.

- No hay Ticks
- esta es la nueva variable : `static volatile int gil_drop_request = 0;` de la libreria `/* Python/ceval.c */`
- Un hilo se ejecuta hasta que el valor se establece en 1
- En ese momento, el hilo debe soltar el GIL

Supongamos que solo hay un hilo:

- Simplemente corre y corre y corre ...
- Nunca suelta el GIL
- Nunca envía señales
- ¡La vida es genial!

Supongamos que aparece un segundo hilo!:

- Está suspendido porque no tiene el GIL,lo tiene el Hilo 1
- De alguna manera, tiene que obtenerlo del Thread 1
- El hilo de espera hace un cv_wait cronometrado en GIL,Por defecto, el TIEMPO DE ESPERA es de 5 milisegundos, pero se puede cambiar (`cv_wait(gil, TIMEOUT)`)
- el hilo 2 espera a ver si el GIL se pone liberado voluntariamente por el hilo 1 (por ejemplo, si hay E / S o se duerme por alguna razón "el hilo 1"),Este es el caso fácil. El segundo hilo está señalado (recibe señal de que puede coger el GIL) y agarra el GIL.

![gil/files/newgil_milisecon.png](https://github.com/arbarr20/python-notes/blob/main/gil/newgil_milisecon.png)

- Si se agota el tiempo de espera, configure `gil_drop_request=1`,El hilo 2 luego repite su espera en el GIL(aún no, espere otro poquito)
- El hilo 1 se suspende después de esta nueva llamada concurrente del hilo 2
- Se envía una señal para indicar la liberación de GIL por parte del Hilo 1
- En una liberación forzada, hilo1 espera un ack
- Ack asegura que el otro Hilo obtuvo con éxito el GIL y ahora se está ejecutando
- y así se elimina esa forzada batalla por el gil
- El proceso ahora se repite para el hilo 1 para obtener el GIL, no importa que sea un Hilo vinculado a la CPU (hilo que no es de E/s)

![gil/files/milisecons-gil.png](https://github.com/arbarr20/python-notes/blob/main/gil/milisecons-gil.png)

***Pero Funciona !PARECIERA QUE SI:***

- siguiendo el primer ejemplo de inicio de tema del gil,:
  - Sequential : 11.53s
  - Threaded (2 threads) : 11.93s
  - Threaded (4 threads) : 12.32s
    Tenga en cuenta que Python todavía está limitado por GIL en todas las formas habituales (los hilos aún no proporcionan aumento de rendimiento)
    ¡Pero, por lo demás, parece prometedor!

## 5. Muere GIL

***Y saben que, No funciona muy bien para Hilos de E/S:***

- Ignora la alta prioridad de E / S o eventos
- Es posible que el hilo más merecedor no obtenga el GIL Causado por cola de variable de condición interna, esto Aumenta aún más el tiempo de respuesta
- Efecto convoy: Dado que las operaciones de E / S siempre liberan el GIL, Los subprocesos vinculados a la CPU siempre intentarán reiniciarse (E/S regalan el control fácil)
- Al finalizar la E / S (casi inmediatamente), el GIL se ha ido, por lo que el tiempo de espera debe repetirse.

![gil/files/convoy_efect.png](https://github.com/arbarr20/python-notes/blob/main/gil/convoy_efect.png)

## 6. Multicore 2 GIL 0

- El nuevo GIL ya está allí en un 90%. necesita un poco mas (2010)
- Prioridades: debe haber alguna forma de separar Límite de CPU (prioridad baja) y límite de E / S (alta prioridad) hilos
- Preferencia: los subprocesos de alta prioridad deben poder para adelantarse inmediatamente a los subprocesos de baja prioridad
- Los sistemas operativos utilizan tiempos de espera para
ajustar las prioridades de las tareas (cola de retroalimentación multinivel)
- Si un hilo es reemplazado por un tiempo de espera, es penalizado con prioridad reducida (hilo incorrecto)
- Si un hilo se suspende antes, se recompensa con prioridad elevada (buen hilo)
- Los subprocesos de alta prioridad siempre se adelantan a los bajos
hilos de prioridad
- ¿Quizás podría aplicarse al nuevo GIL?

## Conclusiones

- Arreglar Python para eliminar el GIL por completo es una proyecto exponencialmente más difícil
- Si hay algo que quitar, hay razones prácticas por las que el GIL sigue siendo eficiente
- Los hilos son una herramienta de programación muy útil para muchos tipos de problemas de concurrencia
- Los Hilos también pueden ofrecer un rendimiento excelente incluso con el GIL (necesitas estudiarlo)
- Sin embargo, debe conocer los trucos

## Gil 2

### Descripción

- Cosas que protege el GIL:

  - Actualizaciones del recuento de referencias
  - Tipos mutables (listas, dictados, conjuntos, etc.)
  - Alguna contabilidad interna
  - Seguridad del hilo de las extensiones C

- cosas para las que es bueno:

  - para tareas E/S funciona muy bien
    - Gil nuca se mantiene por mucho tiempo
    - la mayoría de los hilos simplemente se quedan durmiendo

- Principales problemas de GIL

  - Hilos utilizan varias CPU (para cálculo)
  - Instrucciones ininterrumpidas
  - Mal comportamiento de los Hilos vinculados a la CPU

- Para lo que no es Bueno:
  - Para las tareas de cpu ( Hilos de Computación): la CPU estará ocupada y no renunciara al Gil por si sola
    - Numeros Fibonacci
    - procesamientos de imágenes/audio
    - Analisis

### Caso server solicitud/respuesta

¿Por qué este experimento?

- La mensajería surge en muchos contextos
- Involucra E / S
- Fundación de diversas técnicas de trabajo en torno al GIL (procesos cooperativos + IPC)

![gil/files/server_solicitud:resouesta.png](https://github.com/arbarr20/python-notes/blob/main/gil/server_solicitud:resouesta.png)

Cada mensaje:tiene un tamaño de un encabezado de tamaño + carga útil

en la siguiente imagen se puede ver el pseudocódigo, de como funciona el server solicitud/respuesta.

![gil/files/SEUDOCODIGO-SERVER-ECHO.png](https://github.com/arbarr20/python-notes/blob/main/gil/SEUDOCODIGO-SERVER-ECHO.png)

Se hacen diferentes experimentos con una cantidad considerable de mensajes,10000 8K  mensajes y cuando los procesos son de I/O el tiempo de respuesta es "bueno".

![gil/files/server_solicitud:resouesta.png](https://github.com/arbarr20/python-notes/blob/main/gil/server_solicitud:resouesta.png)

tiempos de respuesta:

C + ZeroMQ :  12.8s
Python + ZeroMQ : 13.0s
Python + multiprocessing : 11.6s
Python-Blocking : 11.8s
Python-Nonblocking :  12.2s

pero al agregarle  un hilo con un proceso de cpu (calcular el fibonacci de 200 en una función recursiva) para que alterne entre I/o y cpu, el hilo con el cpu no suelta el gil, el gil penaliza y el tiempo de ejecución es muy alto.

![gil/files/mensajes_cputhread.png](https://github.com/arbarr20/python-notes/blob/main/gil/mensajes_cputhread.png)

tiempo de respuesta:

C + ZeroMQ :  12.6s (same)
Python + ZeroMQ : 91.6s (7.0x slower)
Python + multiprocessing : 103.3s (8.9x slower)
Python-Blocking : 142.7s (12.1x slower)
Python-Nonblocking :  126.2s (10.3x slower)

se puede ver que el Hilo con la función de procesamiento de cpu mantiene el gil, por que el Hilo con la función de I/O lo regala muy fácil.

[gil/files/cpu-bound.png](https://github.com/arbarr20/python-notes/blob/main/gil/cpu-bound.png)

Al momento de hacer estas notas, el autor original utilizo python 3.2, que trae un gil actualizado con prioridades, dándole una prioridad baja al Hilo con el proceso de cpu, de esta forma este Hilo libera el gil más facilmente.

estas prioridades se pueden cambiar manual mante.

![gil/files/mensajes_prioridades_gil.png](https://github.com/arbarr20/python-notes/blob/main/gil/mensajes_prioridades_gil.png)

```python
import sys
import threading
def cputhread():
 sys.setpriority(-1) # prioridad baja
 ...
t = threading.Thread(target=cputhread)
t.start()
```

![gil/files/mensajes_cputhread.png](https://github.com/arbarr20/python-notes/blob/main/gil/mensajes_cputhread.png)

resultados de : Enviar / recibir 10000 mensajes de 8k (Py3.2 + prioridades)

C + ZeroMQ :  12.6s (same)
Python + ZeroMQ : 17.6s (1.3x slower)
Python + multiprocessing : 14.2s (1.2x slower)
Python-Blocking : 13.0s (1.1x slower)
Python-Nonblocking :  14.0s (1.1x slower)

Usar Hilos con prioridades, es bueno hay que saber que se esta haciendo.
