
# Generadores parte 3

Aparte del contexto de la guía hablare brevemente de `profiler`, que es para medir el desempeño de nuestra aplicación y asi analizar decisiones de mejoramiento.

el script es el siguiente: esta echo de modo que se pueda usar como un decorador

```python
import cProfile
import pstats # para visualizar las estadísticas
#import io


def profile(func):
    """A decorator for profiling with cProfile"""
    def wrapper(*args, **kwargs):
        profiler = cProfile.Profile()
        profiler.enable()
        func(*args, **kwargs)
        profiler.disable()
        #stats_output = io.StringIO()
        #profile_stats = pstats.Stats(profiler, stream=stats_output).sort_stats('cumtime')
        profile_stats = pstats.Stats(profiler).sort_stats('cumtime')
        profile_stats.print_stats()
    return wrapper
```

Alguna información importante que arroja la ejecución del script:

`197 function calls (192 primitive calls) in 0.002 seconds`: indica que se monitorizaron 197 llamadas. De esas llamadas, 192 fueron primitive, lo que significa que la llamada no fue inducida por recursividad.

`Ordered by: standard name`:indica que la cadena de texto en la columna del extremo derecho se utilizó para ordenar la salida

`ncalls  tottime  percall  cumtime  percall filename:lineno(function)`: estos encabezados significan:

`ncalls`:por el número de llamadas.
`tottime`:para el tiempo total empleado en la función dada (y excluyendo el tiempo realizado en llamadas a subfunciones)
`percall`:es el cociente de tottime dividido por ncalls
`cumtime`: esta es la que a mi parecer parece mas entendible. es el tiempo acumulado empleado en esta y todas las subfunctions (desde la invocación hasta la salida). Esta cifra es precisa incluso para funciones recursivas.
`percall`:es el cociente de cumtime dividido por llamadas primitivas
`filename`:lineno(function) proporciona los datos respectivos de cada función

Cuando hay dos números en la primera columna (por ejemplo, 3/1), significa que la función se repite. El segundo valor es el número de llamadas primitivas y el primero es el número total de llamadas. Tenga en cuenta que cuando la función no se repite, estos dos valores son iguales y solo se imprime la figura.

## 1. Repaso Generadores y Corrutinas

si declaras un `yield` en un función, esta  se convierten en una función generadora, por lo general, esta función generadora es consumida por un iterador (un bucle `for` por ejemplo).

```python
# función generadora
def decrementar (n):
    while n > 0:
        yield n
        n-=1

#consumiendo la función generadora

for i in decrementar(5):
    print("T-menos", i)
```

El objeto generador se ejecuta en respuesta de  un `next(gen)`

```python
# función generadora
def decrementar (n):
    while n > 0:
        yield n
        n-=1

c = decrementar(3)
print(c)
print(next(c))
print(next(c))
print(next(c))
# en el siguiente next se genera un StopIteration esto es por que no hay mas datos
# que generar
print(next(c))
```

los anteriores ejemplos son los mas básicos, hay aplicaciones mas interesantes que hacer con generadores.

### Generadores como PIPELINES

Los Generadores apilados dan como resultado tuberías de procesamiento(PIPELINES), esto es similar a los shell pipes en Unix.

![pipeline-generator.png](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/pipeline-generator.png)

[generadores1](https://github.com/arbarr20/python-notes/wiki/9.-Generadores-Parte-1-Apache-log)

[generadores2](https://github.com/arbarr20/python-notes/wiki/B10.-Generadores--Parte-2---SO-Python---Concurrencia-1)

### Corrutinas

Una corrutina es un generador que recibe cosas,dicho de otra forma es un generador al que enviamos cosas.

```python
def receiver(): # esto es una corrutina
    while True:
        item = yield
        print('Got', item)

recv = receiver()
next(recv) 
recv.send('Hello')
recv.send('World')
```

```python
def receiver():
    while True:
        item = yield
        print('Got', item)
        yield 'retorno yield'# esto es lo que se guarda en value


recv = receiver()
next(recv) # Avanza al primer yield
value =recv.send('Hello')
print(value)
```

las Corrutinas se pueden usar para el procesamiento de flujo de datos, como se muestra en la siguiente imagen.

![data-flow-corrtines.png](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/data-flow-corrtines.png

### Cerrar un Generadores

gen.close() - Terminar un generador

```python
def generator(): 
    try:
        yield
    except GeneratorExit:
        print("saliendo")
# Shutting down

g = generator()
next(g) 
g.close() 
```

### Generar excepciones

Permite lanzar excepciones con un generador.

```python
def generator(): 
    try:
        yield
    except RuntimeError as e:
        print(e)
    yield 'val'

g = generator()
next(g) 
val = g.throw(RuntimeError,'Generando error dentro de generador')# se genera una excepción
print(val)
```

### yield from (delegar a un sub generador)

Permite que los generadores llamen a otros generadores,Las operaciones se realizan al rendimiento actual.Se devuelve el valor de retorno (si lo hay).

```python
# ejecute paso a paso y analice la información.
def chain(x, y):
    yield from x
    yield from y

a = [1, 2, 3]
b = [4, 5, 6]

for x in chain(a, b):
    print(x,end=' ')

c = [7,8,9]
for x in chain(a, chain(b, c)):
    print(x, end=' ')
```

## 2. Algo diferente, Generadores y `with`

### Administradores de contexto

la declaración `with` Permite controlar la entrada/salida de un bloque de código, como abrir un fichero, hacer algo con el fichero y por ultimo cerrar el fichero.

Es fácil crear un administrador de contexto:

```python
import time
from contextlib import contextmanager
@contextmanager
def timethis(label):
    start = time.time()
    try:
        yield # este yield es la clave de este tipo de administrador de contexto
    finally:
        end = time.time()
        print('%s: %0.3f' % (label, end-start))

# Usando el administrador de contexto

with timethis('counting'):
    n = 10
    while n > 0:
        n -= 1
```

Ejemplo: Directorios temporales, [aquí](https://docs.python.org/3/library/tempfile.html#tempfile.mkstemp) la explicación de `tempfile.mkdtemp()`

```python
import tempfile
import shutil
from contextlib import contextmanager
import time

@contextmanager
def tempdir():
    outdir = tempfile.mkdtemp(prefix='file-',suffix='.temp',dir='./')
    try:
        yield outdir
    finally:
        time.sleep(20)# ver el fichero antes de borrarse
        shutil.rmtree(outdir)
# dirname = outdir
with tempdir() as dirname:
    print(dirname)
```

### Introduciéndonos en los administradores de contexto

en mi opinion los administradores de contexto nos ayudan tener código mas seguro, ya que solo definimos una estructura de código segura y se utiliza en otros ambientes, reduce la cantidad de try except.
los administradores de contexto tienen la siguiente estructura:

1. La definición del administrador de contexto teniendo en cuenta los ejemplos anteriores de archivos temporales
    * __init__: inicializacion
    * __enter__: entrada de datos
    * __exit__: cerrar correctamente el administrador de contexto

    ```python
    import tempfile
    import shutil

    class tempdir(object):

        def __init__(self,prefix='T',suffix='.temp',dir='./') -> None:
            self.prefix=prefix
            self.suffix =suffix
            self.dir = dir        
        def __enter__(self):
            self.dirname = tempfile.mkdtemp(self.prefix,self.suffix,self.dir)
            return self.dirname
        def __exit__(self, exc, val, tb):
            shutil.rmtree(self.dirname)
    ```

2. Como se llama o como se utiliza el administrador de contexto
    * '.temp','temp': son los argumentos del __init__, estos son opcionales

    ```python
    with tempdir('.temp','temp') as dirname:
    print(dirname)
    ```

3. Como es que entra los generadores aquí.?

    ```python
    import tempfile, shutil
    from contextlib import contextmanager
    @contextmanager
    def tempdir():
        dirname = tempfile.mkdtemp(prefix='file-',suffix='.temp',dir='./')
        try:
            yield dirname
        finally:
            shutil.rmtree(dirname)
    ```

para completar la información, ver la siguiente imagen,Cada mitad se asigna a métodos de administrador de contexto

![yeild-contexmanager.png](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/yeild-contexmanager.png)

#### Como funciona el decorador `@contextmanager`

* Hay una clase envolvente asi:

```python
class GeneratorCM(object):
    def __init__(self, gen):
        self.gen = gen

    def __enter__(self):
        return next(self.gen)# inicia el generador 

    def __exit__(self, etype, val, tb):
        try:
            # si no hay errores continuamos con el cierre
            if etype is None:
                next(self.gen)
            else:
                self.gen.throw(etype, val, tb)
            raise RuntimeError("Generator didn't stop")
        except StopIteration:
            return True
        except:
            if sys.exc_info()[1] is not val: raise
```

Algunas ayudas para aclarar el script anterior:

sintaxis: __exit__(self, tipo_excepción, valor_excepción, rastreo_excepción)

parámetros:
`tipo_excepción`: indica la clase de excepción.
`valor_excepción`: indica el tipo de excepción. como divide_by_zero error, float_point_error, que son tipos de excepciones aritméticas.
`rastreo_excepción` : traceback es un informe que tiene toda la información necesaria para resolver la excepción.

`raise (levantar en español`): por lo general python es quien levanta las excepciones cuando encuentra algo fuera de lo normal, pero también podemos ser nosotros quien lo hagamos, esto se logra con `raise` asi: `raise ZeroDivisionError("Información de la excepción")`.Alternativamente, la última cláusula except puede omitir el(los) nombre(s) de excepción `raise solito`, sin embargo, el valor de la excepción debe recuperarse de `sys.exc_info()[1].`

* Definición del decorador

```python
def contextmanager(func):
    def run(*args, **kwargs):
        return GeneratorCM(func(*args, **kwargs))
    return run
```

este es el ejemplo completo de la definición del administrador de contexto con un generador.[cm](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/cm.py)

## 3. Procesamiento asíncrono

lo que veremos a continuación es un pequeño resumen, pero información mas completa se encuentra [aquí](https://superfastpython.com/threadpoolexecutor-exception-handling/)

### concurrencia

La definición formal del diccionario es Simultaneidad. en python estas simultaneidades se relacionan con nombres como (hilos,tareas,procesos). cada uno de estos nombres en su ejecución dentro de un script puede detenerse, ya que el CPU es quien los maneja. Es decir el CPU puede cambiar entre uno y otro, el estado de cada uno se puede guardar para reiniciarse justo donde se interrumpió.

hasta este momento hilos,tareas,procesos se ven como algo igual, pero al profundizar en ellas hay diferencias muy grandes.

aclaremos algo sobre la simultaneidad:

* en multiprocesamiento: ejecutas en paralelo, varios cores de la cpu. `caminar y comer chicle`, si paras el tiempo es esta actividad veras que efectivamente hacer las 2 cosas al mismo tiempo.
* en hilos: usan un solo core, y por lo tanto se ejecutan uno a la vez,Simplemente encuentran hábilmente formas de turnarse para acelerar el proceso general, esto es a lo que se llama concurrencia. `estudiar y ver Instagram`, si paras el tiempo verás que las 2 actividades No se hacen al mismo tiempo, veras que tienes que PAUSAR,CEDER una para hacer la otra y asi en un ciclo de PAUSAS y CEDER hasta terminar.a esto se le llama CONCURRENCIA.

A continuación se utilizará una biblioteca llamada `concurrent.futures`, esta biblioteca crea `VARIOS` hilos de ejecución para ejecutar varias tareas o funciones a diferencia de un modulo que se trabajará mas adelante llamado `AsyncIO` que solo trabaja en un solo trabaja en`UN` hilo de ejecución. Pero y cual es la diferencia?, pues es la forma como los Hilos o Hilo se `TURNAN` para hacer las TAREAS.
cuando se lanzan varios hilos el SO los conoce a cada uno y puede interrumpirlos en CUALQUIER MOMENTO para comenzar a ejecutar otro hilo distinto, a esto se le llama `multitarea preventiva`, ya que el SO puede adelantarse a su hilo para hacer un cambio por otro.La multitarea preventiva es útil porque el código en el hilo no necesita hacer nada para hacer el cambio. También puede ser difícil debido a esa frase `"en cualquier momento`". Este cambio puede ocurrir en medio de una sola declaración de Python, incluso una trivial como x = x + 1.
Cuando se lanza UN solo hilo, como es el caso de AsyncIO, este usa `MULTITAREA COOPERATIVA`,en este las tareas o funciones deben cooperar anunciando cuándo están listas para CEDER el control o ser cambiadas, esto supone una implementación diferente a la hora de programar estas funciones o tareas, pero el beneficio de hacer este trabajo adicional por adelantado es que siempre sabe dónde se intercambiará su tarea,No se intercambiará en medio de una declaración de Python a menos que esa declaración esté marcada, no nos sorprenderá el SO con un corte inesperado.

un aspecto importante a tratar, es que no en todos los escenarios es conveniente la concurrencia, solo es util en aquellos escenarios vinculados a E/S (I/O) ya que hacen que el programa se relentice, esto es porque naturalmente debe ESPERAR algo que no depende del mismo programa si no de otros recursos externos y son por lo general mas lentos que la CPU,Los ejemplos de cosas que son más lentas que su CPU son innumerables, pero afortunadamente su programa no interactúa con la mayoría de ellos. Las cosas lentas con las que su programa interactuará con mayor frecuencia son el `sistema de archivos y las conexiones de red`.

***NOTA:"Usar asyncio cuando pueda (CUNDO LAS BIBLIOTECAS A UTILIZAR SEAN ASYNC), threadingcuando deba,CUANDO LA BIBLIOTECA A USAR NO TENGA LA VERSION ASYNC". asyncio puede proporcionar la mejor velocidad para este tipo de programa, pero a veces necesitará bibliotecas críticas que no han sido portadas para aprovechar asyncio. Recuerde que cualquier tarea que no ceda el control del bucle de eventos bloqueará todas las demás tareas.***

a continuación estudiaremos un poco de ejecución de tareas con varios hilos multitarea preventiva.

Es importante antes de continuar estudiar muy bien `concurrent.futures` específicamente lo que tiene que ver con FUTUROS y POOL DE THREADS

Definiciones antes de iniciar:

`pool de threads`:un pool, o una piscina, por su traducción al español, podemos definirlo como un mecanismo el cual nos permite crear una n cantidad threads los cuales vivirán el tiempo que nosotros deseemos, estos nos da la posibilidad de reutilizar dichos threads sin tener que crear nuevos. En otras palabras, un pool de threads nos permitirá reciclar threads ya existentes de tal forma que podamos asignarles nuevas tareas
Para nosotros implementar un pool de threads en Python será necesario apoyarnos del módulo concurrent, utilizando la clase ThreadPoolExecutor.

Al utilizar el parámetro max_workers podremos definir la cantidad de threads a crear.

Una vez el pool haya sido creado podremos programar y ejecutar los threads a través del método `submit`. Este método funciona de la siguiente manera:

El método `Submit` recibe como argumento la tarea a ejecutar de forma concurrente.
Si existe un thread disponible, es decir un thread el cual no esté ejecutando nada de forma concurrente, se le es asignado a la tarea.
Una vez el thread tenga asignado una tarea, el método `submit` se encarga de ejecutarlo, y se repite el proceso.

`futuros`:Un Futuro no es más que la abstracción de un resultado; un valor el cual, justo ahora, no se encuentra disponible, pero eventualmente puede hacerlo, dentro de un futuro. podemos ver a los futuros de Python como las promesas, un valor que justo ahora nos esta disponible, pero en un futuro probablemente lo esté.

Las instancias `Future` son creadas por `Executor.submit()`. y tine varios métodos tales como los que se muestran [aquí](https://docs.python.org/3/library/concurrent.futures.html#future-objects), pero uno de los mas importantes son:

`result(timeout=None)`:Devuelve el valor devuelto por la llamada. Si la llamada aún no se ha completado, este método esperará unos segundos de tiempo de espera. Si la llamada no se ha completado en segundos de tiempo concurrent.futures.TimeoutError de espera, se generará una. timeout puede ser un int o float. Si no se especifica el tiempo de esperaNone o , no hay límite para el tiempo de espera.
Si el futuro se cancela antes de completarse, entonces CancelledError se recaudará.
Si la llamada generó una excepción, este método generará la misma excepción a los futuros les podemos asignar la n cantidad de callbacks que deseemos. Basta con que utilicemos, nuevamente, el método `add_done_callback`.

`callbacks`:  acciones que queremos se ejecuten una vez el futuro posea valor. Para definir qué acción queremos que se ejecute, haremos uso del método `add_done_callback`. Este método recibe como argumento una función, la función a ejecutar cuando exista algún valor por parte del futuro.otro lado, la función que usemos como callback debe, obligatoriamente, poseer el parámetro `future`, parámetro que no es más que el futuro mismo. Podremos acceder a su valor del futuro a través del método result.

`running`: Retorna **True** si la tarea se está ejecutando actualmente.`running = future.running()`
`done`: Retorna **True** si la tarea se completó o se canceló.`done = future.done()`

hay otras fuciones a nivel de modulo  como `wait()` que espera a que se completen los objetos `Future` y `as_completed` esto es con el fin de  obtener objetos Future a medida que se van completando.

`wait()` : puede tomar uno o más objetos Future y regresará cuando ocurra una acción específica, como que todas las tareas se completen, una tarea se complete o una tarea genere una excepción.
`as_completed()` : Devuelve objetos futuros de una colección a medida que completan su ejecución.

***Esto es útil si desea realizar operaciones de espera en varios grupos de subprocesos que ejecutan diferentes tipos de tareas***
se usa de la siguiente manera: En mi caso particular me sucedió en un script de ejemplo de la guía de David M. Beazley concretamente en el script  [inline1.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/inline1.py), resulta que si tienes una tarea que es asignada a un Futuro, PERO quieres que ESA misma tarea sea ejecutada por ese MISMO futuro varias veces, se genera un error como este `RuntimeError: cannot schedule new futures after interpreter shutdown` la forma mas sencilla y sin complicarme mucho fue agregar un `wait([future])` asi como se muestra en el siguiente script

```python
from perfil import profile
from concurrent.futures import ThreadPoolExecutor,wait
class Task:
    def __init__(self, gen):        
        self._gen = gen      
    def step(self, value=None):        
        try:
            # la primer vez que se ejecuta es para inicializar el generador        
            fut = self._gen.send(value)    
            # espere a que el futuro termine, o mas bien a que la tarea tenga un resultado      
            # tenga en cuenta que es por que UN futuro esta ejecutando 
            wait([fut])                     
            fut.add_done_callback(self._wakeup)   
        except StopIteration as exc:             
            pass
    def _wakeup(self, fut):                   
        result = fut.result()           
        self.step(result)
        


# Example
if __name__ == '__main__':
    from concurrent.futures import ThreadPoolExecutor
    import time
    import logging   
    logging.basicConfig(level=logging.DEBUG, format='%(threadName)s: %(message)s',)


    pool = ThreadPoolExecutor(max_workers=8)

    def func(x, y):
        logging.info(f'Ejecutando la Tarea {x} + {y}')    
        time.sleep(1)        
        return f'resultado= {x + y}'
        

    def do_func(x, y):
        logging.info("do_func")
        result = yield pool.submit(func, x, y)        
        logging.info(f'got-resultdo_func {result}')     


    # ejecutando de esta forma no hay problemas sin el wait
    #t=Task(do_func(2,3))     
    #t.step() 
    
    def do_many(n):
        while n>0:                                              
            result = yield pool.submit(func,n,n)
            logging.info(f"{result}") 
            n -= 1 
    # al ejecutar de esta forma sin el wait hay problemas
    # no te preocupes por el profile, solo es un decorador para información estadística del script       
    @profile        
    def start():
        t2 = Task(do_many(2))
        t2.step()
    start()
```

`recomendación`:implementar futuros es una excelente idea siempre que trabajemos con tareas las cuales puedan llegar a bloquear nuestro programa y sean de I/O. Por otro lado no es muy recomendable trabajar futuros y Threads cuando realicemos cálculos complejos, para ello mejor apoyarnos de procesos, por que sí, los futuros también pueden ser utilizados junto con procesos

### Casos en los que se cometen errores

* Esperar un valor futuro de otro Futuro. tengo 2 funciones y una depende del resultado de la otra y viceversa
* delegar 1 hilo ejecutor para 2 o mas tareas

```python
from concurrent.futures import ThreadPoolExecutor
import time
def wait_on_b():
    time.sleep(5)
    print(b.result())  # b nunca se completará porque está esperando en a.
    return 5

def wait_on_a():
    time.sleep(5)
    print(a.result())  # a nunca se completará porque está esperando en b.
    return 6

def wait_on_future():
    f = executor.submit(pow, 5, 2)
    # Esto nunca se completará porque solo hay un hilo de trabajo y
    # está ejecutando esta función.

executor = ThreadPoolExecutor(max_workers=1)
executor.submit(wait_on_future)


executor = ThreadPoolExecutor(max_workers=2)
a = executor.submit(wait_on_b)
b = executor.submit(wait_on_a)
```

otros ejemplos para ver el uso de pool de threads:

```python
#ejemplo1 tomado de código facilito
import time
import logging

from concurrent.futures import Future

logging.basicConfig(level=logging.DEBUG, format='%(message)s :%(threadName)s')

def callback(future):
    logging.info('Hola, soy un callback que se ejecuta hasta que el Futuro posea un valor!')
    logging.info(f'El valor del futuro es: {future.result()}')

if __name__ == '__main__':
    future = Future()

    logging.info('>> Futuro creado. No posee valor alguno.')

    future.add_done_callback(callback)

    logging.info('>>> Establecemos una acción a ejecutar una vez el Futuro posee valor alguno.')

    time.sleep(2)

    future.set_result('CódigoFacilito')

    logging.info('>>> Después de 2 segundos se asigna un valor al Futuro.')
```

```python
#ejemplo2 tomado de código facilito
import logging
import requests


from concurrent.futures import ThreadPoolExecutor

logging.basicConfig(level=logging.DEBUG, format='%(threadName)s: %(message)s',)

URLS = [
    'https://codigofacilito.com/',
    'https://twitter.com/home',
    'https://www.google.com/',
    'https://es.stackoverflow.com/',
    'https://stackoverflow.com/',
    'https://about.gitlab.com/',
    'https://github.com/',
    'https://www.youtube.com/'
]

def generate_request(url):
    return requests.get(url)

def check_status_code(response):
    logging.info(f'>>> La respuesta del servidor es: {response.status_code}')

if __name__ == '__main__':
    with ThreadPoolExecutor(max_workers=2) as executor:
        futuros = [ executor.submit(generate_request, url) for url in URLS ]
        
        for futuro in futuros:
            #[<Future at 0x10c942670 state=running>, ....]
            futuro.add_done_callback(lambda future: check_status_code( future.result())) 

# si no queda muy claro puede hacer la comparación con este codigo

"""
def generate_request(url):
    return requests.get(url)

def check_status_code(future):
    response = future.result()
    logging.info(f'>>> La respuesta del servidor es: {response.status_code}')

if __name__ == '__main__':
    with ThreadPoolExecutor(max_workers=2) as executor:

        for url in URLS:
            futuro = executor.submit(generate_request, url)
            futuro.add_done_callback(check_status_code)

"""
```

Regresando a la guía:

### Caso 1

Considere el modelo de ejecución de la siguiente imagen donde se ejecuta en un  hilo separado,retardo de tiempo, en respuesta a un evento, etc.

![modelo-ejecución1](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/modelo-ejecucion.png)

un ejemplo con un conjunto de hilos, o lo que se llama Thread Pool, lo que hace es Ejecuta la función en un hilo separado, y  Espera un resultado

```python
from concurrent.futures import ThreadPoolExecutor

def func(x, y):
    'Alguna función. nada muy interesante'
    import time
    time.sleep(5)
    return x + y

pool = ThreadPoolExecutor(max_workers=8)
#fut = futuro, un resultado que se calculara mas tarde
fut = pool.submit(func, 2, 3)
#fut = <Future at 0x109ef7250 state=running>
r = fut.result()# la espera de este resultado es bloqueante (una espera al fin)
print('Got:', r)
```

### Caso 2

Alternativamente, puede registrar una devolución de llamada

```python
from concurrent.futures import ThreadPoolExecutor

def func(x, y):
    'Alguna función. nada muy interesante'
    import time
    time.sleep(5)
    return x + y

if __name__ == '__main__':

    pool = ThreadPoolExecutor(max_workers=8)

    def pooll():
        '''
        With callback ( devolución de llamada).
        '''
        fut = pool.submit(func, 2, 3)
        fut.add_done_callback(result_handler)


    def result_handler(fut):
        try:
            result = fut.result()
            print('Got:', result)
        except Exception as e:
            print('Whoops:', e)  
            print('Failed: %s: %s' % (type(e).__name__, e))  

    pooll()
```

### caso 3 Exceptions

```python
from concurrent.futures import ThreadPoolExecutor

def func(x, y):
    'Alguna función. nada muy interesante'
    import time
    time.sleep(5)
    return x + y

pool = ThreadPoolExecutor(max_workers=8)
fut = pool.submit(func, 2, "hello")
print(fut)
r = fut.result()
print('Got:', r)
```
ejemplo de los 3 casos [aquí](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/simplefuture.py)

### pool threads como administrador de contexto

Renombremos un poco las funciones para verlo mas claro, HAY UNA ENTRADA Y UNA SALIDA.

```python
def entry():
    fut = pool.submit(func, 2, 3)
    fut.add_done_callback(exit)
# en la salida se manejan las posibles excepciones
def exit(fut):
    try:
        result = fut.result()
        print('Got:', result)
    except Exception as e:
        print('Failed: %s: %s' % (type(e).__name__, e))
```

podríamos usar el siguiente truco:

```python
@inlined_future
def do_func(x, y):
    result = yield pool.submit(func, x, y)
    print('Got:', result)
run_inline_future(do_func)
```

Un ejemplo de lo anterior es [inline1.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/inline1.py) que tiene un error para cierta parte del código que se corrige en [inline1-ok.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/inline1-ok.py)

en el cual existen 2 partes:

* se envuelve el generador en una "task" `t = Task(gen)`
* Se implementa algún código en tiempo de ejecución.`run_inline_future(gen)`

Otro ejemplo dando manejo a algunos posibles errores que puedan ocurrir. puede ver el siguiente script [inline2.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/inline2.py)

para que el script de la guía [inline_recursive.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/inline_recursive.py) pudiera correr sin problemas, fue necesario implementar en función `step` lo siguiente:

```python
def step(self, value=None, exc=None):
        try:
            if exc:
                fut = self._gen.throw(exc)
            else:
                fut = self._gen.send(value)
            # para que este script corriera sin problemas fue necesario 
            # introducir wait
            wait([fut])    
            fut.add_done_callback(self._wakeup)
        except StopIteration as exc:
            pass
```

## 4. yield from Quizás sean los "Futuros"

La clave aquí es centrarse en el FUTURO. todos aquellos cálculos que Estarán listos, que llevaran un tiempo de espera para tener un resultado.

Sera posible que esto funcione?: la respuesta es si, lo que se trata de hacer es ejecutar un futuro después de cierto tiempo. en el fichero [inline_puzzle.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/inline_puzzle.py) hay algunas implementaciones de como hacer esto, la que funciono mejor es el ejemplo 5.

```python
def after(delay, gen):
    '''
    Run an inlined future after a time delay
    '''
    yield pool.submit(time.sleep, delay)
    yield gen
Task(after(10, do_func(2, 3))).step()
```

Ahora es posible que esto funcione:

```python
def after(delay, gen):
 yield from pool.submit(time.sleep, delay)
 yield from gen
Task(after(10, do_func(2, 3))).step()
```

lo anterior si puede funcionar pero, con algunos arreglos, ya que si se ejecuta asi tal cual, arroja un error como `TypeError: 'Future' object is not iterable`, esto quiere decir que  el **futuro** debe ser un Objeto iterable, y para esto se debe anexar lo siguiente:

```python
#los logging son solo para depuración, los puede obviar
def patch_future(cls):
    logging.info(f"cls:{cls}")
    def __iter__(self):
        logging.info(f"self:{self}")
        #si el futuro no ha terminado
        if not self.done():
            yield self
        # si ya termino retorne el resultado
        logging.info(f"self.result:{self.result()}")
        return self.result()
    cls.__iter__ = __iter__

patch_future(Future)
```

Lo anterior hace, que todos las instancias de `Future` sean iterables, esto hace que `yield from` funcione. un ejemplo completo esta en [inline_iter.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/inline_iter.py)

### Decorador inline_future

```python
def inlined_future(func):
    # si la func no es un generador hay error y el script no continua
    assert inspect.isgeneratorfunction(func)
    return func
```

lo curioso es que todo los script de esta parte 4, necesitaban obligatoriamente el `wait([fut])` hasta ahora. observar detenidamente que ocurrió. Analizaremos el [inline_future](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/inline_future.py), este script tine varias formas de ejecución:

* la Dinámica de ejecución consiste e Crear tareas(Task) que es un futuro,  y a su vez este futuro crea un generador de futuros, siga los log de ejecución y podrá tener una idea del flujo de ejecución.

* Dinámica 1 de ejecución: Después de un tiempo ejecute el target de la tarea `(after(5, do_func(1,1)))` después de 5 seg ejecute `do_func`.

    ```python
    def despues_delay_ejecutefuturo():
        logging.info(f"main")
        result3 = run_inline_future(after(5, do_func(1,1)))
        result4 = run_inline_future(after(5, do_func(2,2)))
        logging.info('Result')
        print('Result:', result3)
        print('Result:', result4)
    despues_delay_ejecutefuturo()
    ```

    Ademas de la implementación de este script con `yield from`, es importante resaltar la forma como se ejecuta la función `def patch_future(cls)`, es casi imperceptible la forma como se llama a esta función. todo inicia con `patch_future(Future)` el cual se pasa el Futuro a `def patch_future(cls)`, pero como es que al ejecutar `def despues_delay_ejecutefuturo()` se llega a este punto de patch?, la respuesta es desde aquí `yield from pool.submit(time.sleep, delay)` esto es con el fin de que cada futuro creado por yield  sea un iterable. o  por lo menos asi lo entiendo.

    ```python
    def patch_future(cls):
    logging.info(f"cls:{cls}")
        def __iter__(self):
            logging.info(f"patch_future-selfdef __iter__:{self}")
            #si el futuro no ha terminado
            if not self.done():
                yield self
            # si ya termino retorne el resultado
            logging.info(f"patch_future-selfdef self.result:{self.result()}")
            return self.result()
        cls.__iter__ = __iter__

    # esto hace que cada futuro sea un iterable
    patch_future(Future)

    def after(delay, fut):
        logging.info(f"def after(delay, fut): {delay} fut: {fut}")       
        logging.info(f"AFTER yield from pool.submit(time.sleep, delay)")
        yield from pool.submit(time.sleep, delay)
        logging.info(f"Despues de AFTER yield from pool.submit(time.sleep, delay) after:delay:{delay} fut:{fut}")
        result = yield from fut
        logging.info(f"after:result{result}")
        return result

    def despues_delay_ejecutefuturo():
        logging.info(f"main")
        result3 = run_inline_future(after(5, do_func(1,1)))
        result4 = run_inline_future(after(5, do_func(2,2)))
        logging.info('Result')
        print('Result:', result3)
        print('Result:', result4)
    despues_delay_ejecutefuturo()
    ```

* Dinámica 2: Ejecución no concurrente de 2 tareas, uno luego de la otra, esto  a  mi manera es por que se llama a la función `run_inline_future` esta crea tareas a medida que se le llama y hasta que no las termina de ejecutar no crea otra Task. es por esto que no es tan afectiva.

    ```python
    def run_inline_future(fut):
    logging.info(f"run_inline_future. fut:{fut}")
    t  = start_inline_future(fut) # crea tareas
    logging.info(f"run_inline_future. t:{t}, t.result: {t.result} termino run_inline_future ")
    return t.result()

    def no_concurrente():
        logging.info(f"main")
        result = run_inline_future(do_func(1,1))
        result2 = run_inline_future(do_func(2,2))
        logging.info('Result')
        print('Result:', result)
        print('Result:', result2)
    no_concurrente()
    ```

* Dinámica 3: crear tareas y ejecutarlas de forma concurrente, aquí se llama directamente a la función `start_inline_future`, y a diferencia de la anterior las ejecución de las tareas son cooperativas, mientras que una en el trascurso de ejecución de una tarea hay que esperar, la ejecución de la otra tarea (el otro Hilo) toma el control y ejecuta la tarea, por esto, es que esta Dinámica toma menos tiempo de ejecución.

    ```python
    def start_inline_future(fut):
    logging.info(f"start_inline_future fut: {fut}")
    t = Task(fut)
    logging.info(f"start_inline_future t: {t} sigue t.step()")
    t.step()
    logging.info(f"start_inline_future t despues de step: {t} termino start_inline_future ")
    return t

    def concurrente():
        logging.info(f"main")
        t1 = start_inline_future(do_func(1, 1))
        t2 = start_inline_future(do_func(2, 2))
        result1 = t1.result()
        result2 = t2.result()
        logging.info('Result')
        print(result1)
        print(result2)
    concurrente()

### Inicios de  asyncio

Todo lo que vimos anteriormente es para llegar a este punto, que a mi forma de ver es una forma muy optimizada de los ejemplos anteriores. si señores `concurrent.future` es el antecedente de `asyncio` compare las siguientes imágenes:

imagen concurrent.future

![concurrent.future](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/concurrent.future.png)

imagen asyncio

![concurrent.future](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/asyncio.png/generadores3/files/asyncio.png)

solo trataremos muy brevemente asyncio, en otra entrada de esta wiki se tratara de la programación concurrente en python.

AsyncIO es el paquete de python qu e proporciona una basa y una API para ejecutar y administrar corrutinas. las corrutinas (funciones generadores especializadas) son el corazón de la E/S en python.

Importante resaltar qur Asyncio es un diseño de un solo Hilo y un solo proceso y utiliza  multitarea cooperativa NO ES PARALELISMO.

Tenemos un concepto llamado concurrencia y la forma para llegar hacer concurrencia es con AsyncIo. 
Otra forma de dar contexto a este tema es hablar de:

* Rutinas Asincrónicas: pueden pausarse ( ceder el control) mientras esperan un resultado para que otras rutinas se ejecuten.
* Código Asíncrono: a través de la Rutinas Asincrónicas, facilita la ejecución concurrente. `El codig asincrónico da la apariencia de concurrencia`

Algunos términos que escuchara muy comúnmente sera `callbacks, events, transports, protocols,futures, asyncio (paquete), async/await`. ejecute el siguiente script:

```python
import logging
from perfil import profile
import asyncio

async def count():
    logging.info("One")
    # esperar un tiempo de 1 seg, mientrastanto cedo el control
    # para el event loop asigne otra cosa que hacer
    await asyncio.sleep(1)
    logging.info("Two")

async def main():
    await asyncio.gather(count(), count(), count())

if __name__ == "__main__":
    import time
    @profile
    def start():
        asyncio.run(main())
    start()
#SALIDA
One
One
One
Two
Two
Two
#1080 function calls (1064 primitive calls) in 1.007 seconds
```

Hay un personaje Fantasma (por el momento) llamado `event loop` o bucle de eventos, que es quien orquesta las llamadas a la corrutina `count` (todo lo que tenga `async def` ya no será una función, si no una corrutina.). cuando la ejecución llega a `await asyncio.sleep(1)`, la corrutina `count` le grita al bucle de eventos `heyyyy voy a dormir por 1 segundo. Cedo el control y Pon a otra corrutina a trabajar mientras tanto`.

***Nota:Si bien el uso time.sleep()y asyncio.sleep()puede parecer banal, se utilizan como sustitutos de cualquier proceso que requiera mucho tiempo y que implique tiempo de espera. (Lo más mundano que puede esperar es una sleep()llamada que básicamente no hace nada). Es decir, time.sleep()puede representar cualquier llamada de función de bloqueo que consume mucho tiempo, mientras que asyncio.sleep()se usa para sustituir una llamada que no bloquea (pero que también toma algún tiempo). tiempo para completar).***

Si te queda un poco de duda y no lo entiendes, a continuación un script de la Forma sincrónica, sin usar corrutinas. Nota la diferencia.

```python
from perfil import *
def count():
    logging.info("One")
    time.sleep(1)
    logging.info("Two")

def main():
    for _ in range(3):
        count()

if __name__ == "__main__":
    
    @profile
    def start():
        main()
    start() 
MainThread: One
MainThread: Two
MainThread: One
MainThread: Two
MainThread: One
MainThread: Two
#398 function calls in 3.007 seconds
```

Una expresión mas reducida para entender esto seria:

```python
async def g():
    # Haga una pausa aquí y regrese a g() cuando f() esté listo
    r = await f()
    return r
```

### cuándo y cómo puede y no puede usar async/ await

Sin hablar mucho, mejor entenderlo con ejemplo:

```python
async def f(x):
    y = await z(x)  # OK - `await` y `return` permitidos en Corrutinas
    return y

async def g(x):
    yield x  # OK - esto es un generador asíncrono

async def m(x):
    yield from gen(x)  # No - SyntaxError

def m(x):
    y = await z(x)  # Todavía no - SyntaxError (o `async def` aquí)
    return y
```

cuando usa await f(), se requiere que f()sea un objeto awaitable . Bueno, eso no es muy útil, ¿verdad? Por ahora, solo sepa que un objeto `awaitable` es (1) otra corrutina o (2) un objeto que define un .método dunder __await__() que devuelve un iterador.

Antes de python 3.5, se usaba un decorador para  marcar una función como una corrutina `@asyncio.corrutine`, el resultado es una corrutina basada en un generador donde no se puede usar `await`, esta forma a quedado obsoleta, mientras que `async def()` es la forma nativa.

continuando con mas ejemplos de asyncio:

Este programa utiliza una rutina principal makerandom(), y la ejecuta simultáneamente en 3 entradas diferentes. La mayoría de los programas contendrán corrutinas modulares pequeñas y una función contenedora que sirve para encadenar cada una de las corrutinas más pequeñas. main()luego se usa para recopilar tareas (futuros) mediante el mapeo de la corrutina central en algún iterable o grupo.

```python
import asyncio
import random

# ANSI colors
c = (
    "\033[0m",   # End of color
    "\033[36m",  # Cyan
    "\033[91m",  # Red
    "\033[35m",  # Magenta
)

async def makerandom(idx: int, threshold: int = 6) -> int:
    print(c[idx + 1] + f"Initiated makerandom({idx}).")
    i = random.randint(0, 10)
    while i <= threshold:
        print(c[idx + 1] + f"makerandom({idx}) == {i} too low; retrying.")
        await asyncio.sleep(idx + 1)
        i = random.randint(0, 10)
    print(c[idx + 1] + f"---> Finished: makerandom({idx}) == {i}" + c[0])
    return i

async def main():
    #.gather (*(makerandom(i, 10 - i - 1) for i in range(3))):
    # el * indica que gather recibirá varios parámetros en este caso 3, que están dados por
    # el generador comprimido (i, 10 - i - 1) for i in range(3)
    # res se convierte en una tupla de 3 valores FUTUROS, que son los que retornan de makerandom
    res = await asyncio.gather(*(makerandom(i, 10 - i - 1) for i in range(3)))
    return res

if __name__ == "__main__":
    random.seed(444)
    #r1, r2, r3 obtiene los valores respectivos de res (res[0],res[1],res[2])
    r1, r2, r3 = asyncio.run(main())
    print()
    print(f"r1: {r1}, r2: {r2}, r3: {r3}")
```

### Patrones de Diseño de E/S asíncronas

Async IO viene con su propio conjunto de posibles diseños de secuencias de comandos

#### Patron Corrutinas de Encadenamiento (Chaining Coroutines)

Básicamente es dividir los programas en Corrutinas más pequeñas, dentro del script se encuentran comentarios para entender el mismo, para ello veamos un ejemplo: [asyncio_patron_encadenamiento.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/asyncio_patron_encadenamiento.py)

#### Patron de colas (Queue)

El paquete asyncio proporciona clases de cola, qu están diseñadas para hacer algo similar a las colas del modulo queue. En el ejemplo anterior no necesitamos una estructura de colas, ya que se compone de un conjunto de corrutinas que se esperan explícitamente y pasan por UNA SOLA ENTRADA POR CADENA.

Este patron de colas es usado cuando hay varios productores, que no están asociados entre sí, estos agregan elementos a la cola. cada productor puede agregar varios elementos a la cola en momentos ESCALONADOS, ALEATORIOS Y SIN PREVIO AVISO. Un grupo de consumidores saca artículos de la cola a medida que van apareciendo, sin esperar alguna señal. hay que aclarar que no existe encadenamiento de ningún productor con ningún consumidor, el consumidor no sabe cuantos productores hay, ni cuantos elementos hay en la cola. La cola en este caso, actúa como un transmisor para productores y consumidores.

la parte clave de este ejemplo, es que debe  haber una señal para los consumidores,señal de que la producción ha terminado `await q.join` bloquea hasta que los elementos en la cola se hayan recibido y procesado, y luego cancelar las tareas del consumidor, de lo contrario `await q.get` se colgará indefinidamente, porque la cola se habrá procesado por completo, pero los consumidores no tendrán idea de que la producción esta completa.

ejemplo1: primero se produce y después cooperativamente se consumen. [asyncio_patron_colas1.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/asyncio_patron_colas1.py)

ejemplo2: se produce y se consume cooperativamente.[asyncio_patron_colas2.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/asyncio_patron_colas2.py)

#### Aclarando algunas funciones de Asyncio

**await:** marca un punto de interrupción en el que la corrutina se suspende y permite que otras corrutinas funcionen. "Cedo el control (no he terminado mi ejecución), regrese a este punto mas tarde, cuando termine de hacer esta tarea de espera de I/O. `yield from y await` son correspondientes.

**bucle de eventos y asyncio.run():** se puede pensar como un ciclo `while true`   que monitorea corrutinas, recibe notificaciones de las que están inactivas  y busca otras que se pueden ejecutar mientras tanto. es capaz de despertar una corrutina inactiva cuando lo que esa corrutina esté esperando esté disponible.
asyncio.create_task().
`asyncio.run()`, introducido en Python 3.7, es responsable de obtener el ciclo de eventos, ejecutar tareas hasta que se marquen como completas y luego cerrar el ciclo de eventos.una forma alternativa de manejar el bucle de eventos a mas bajo nivel es `get_event_loop`.

```python
loop = asyncio.get_event_loop()
try:
    loop.run_until_complete(main())
finally:
    loop.close()
```

A menos que necesite especificar un ajuste sobre la gestión del bucle de eventos podría usar `get_event_loop` de lo contrario asyncio.run()debería ser suficiente para la mayoría de los programas.Si necesita interactuar con el bucle de eventos dentro de un programa de Python, `get_event_loop` es un buen objeto de Python antiguo que admite la introspección con `loop.is_running()`y `loop.is_closed()`. Puede manipularlo si necesita obtener un control más preciso, como programar una devolución de llamada pasando el bucle como argumento.

***Sabias que es posible ejecutar  bucles de eventos en varios CPU es [esta](https://www.youtube.com/watch?v=0kXaLh8Fz3k&t=630s) charla puedes verlo.***

**ayncio.gather():**Si bien no hace nada tremendamente especial, `gather()` está destinado a colocar ordenadamente una colección de rutinas (futuros) en un solo futuro. Como resultado, devuelve un solo objeto futuro y, si `await asyncio.gather()` especifica varias tareas o corrutinas, está esperando que se completen todas. (Esto es algo paralelo `queue.join()` a nuestro ejemplo anterior por esto es que no funciona bien cuando ponemos `await asyncio.gather(*producers,*consumers) y queue.join() juntos)`. El resultado de `gather()` será una lista de los resultados en las entradas:

```python
#ejemplo1
import asyncio
import time

async def espera(lista)->list:
    """IO time es proportional to the max element"""
    await asyncio.sleep(max(lista))
    return list(reversed(lista))

async def main():
    tarea1= asyncio.create_task(espera([3,2,1]))
    tarea2= asyncio.create_task(espera([10,5,0]))
    print('Start:', time.strftime('%X'))
    # al usar create_task sin "await tarea" el programa termina antes de que 
    # las task terminen.
    all_task = await asyncio.gather(tarea1,tarea2)
    print('End:', time.strftime('%X'))
    print(f'Ambas tareas listas: {all((tarea1.done(), tarea2.done()))}')
    return all_task

t = asyncio.run(main())
print(t)
"""
Start: 04:28:05
End: 04:28:15
Ambas tareas listas: True
[[1, 2, 3], [0, 5, 10]]
"""
```

Probablemente haya notado que `gather()` espera en TODO el conjunto de resultados de los Futuros o corrutinas que se le pasan. Alternativamente, puede recorrer `asyncio.as_completed()` para obtener tareas a medida que se completan, en el orden de finalización. La función devuelve un iterador que produce tareas a medida que finalizan. A continuación, el resultado de `espera([3, 2, 1])` estará disponible antes de `espera([10, 5, 0])` que se complete, lo que no ocurre con `gather()`:

```python
#ejemplo2
import asyncio
import time

async def espera(lista)->list:
    """IO time es proportional to the max element"""
    await asyncio.sleep(max(lista))
    return list(reversed(lista))

async def main():
    tarea1= asyncio.create_task(espera([3,2,1]))
    tarea2= asyncio.create_task(espera([10,5,0]))
    print('Start:', time.strftime('%X'))
    #puede recorrer asyncio.as_completed()para obtener tareas a medida que se completan
    for tareas_terminada in asyncio.as_completed((tarea1,tarea2)):
        tarea = await tareas_terminada
        print(f'res: {tarea} completed at {time.strftime("%X")}')

    print('End:', time.strftime('%X'))
    print(f'Ambas tareas listas: {all((tarea1.done(), tarea2.done()))}')
    

t = asyncio.run(main())

"""
Start: 04:29:17
res: [1, 2, 3] completed at 04:29:20
res: [0, 5, 10] completed at 04:29:27
End: 04:29:27
Ambas tareas listas: True
"""
```

**asyncio.create_task():** se introdujo en python3.7 en reemplazo de `asyncio.ensure_future()`. se utiliza para programar la ejecución de una corrutina, seguido de un `asyncio.run()` observe el ejemplo a continuación:

```python
import asyncio

async def espera(lista)->list:
    """IO time es proportional to the max element"""
    await asyncio.sleep(max(lista))
    return list(reversed(lista))

async def main():
    tarea= asyncio.create_task(espera([3,2,1]))
    # al usar create_task sin "await tarea" el programa termina antes de que 
    # las task terminen.
    await tarea
    print(f"tarea:type {type(tarea)}")
    print(f"tarea:done {tarea.done()}")

t = asyncio.run(main())
print(t)
```

el `asyncio.run(main())` solo se preocupa de que el `main()` se ejecute, NO de que se realicen las tareas que se crean dentro de `main()` (siempre que no hay un await tarea dentro del main). Es decir sin el `await tarea` las demás tareas que se crean dentro de `main()` se cancelarán, posiblemente antes de que se completen.

Terminamos una introducción a AsyncIO y continuamos con david beazly.

## 5.Hilos (GIL)

los hilos son buenos para esperar, las operaciones de I/O son buenas para esperar.
cuando hay tareas vinculadas a la CPU los hilos no funcionan bien para los cálculos (procesos de cpu. cálculos matemáticos) ya que el GIL solo permite 1 CPU.

por esta razón,  debemos trabajar los hilos para lo único que son buenos, para esperar, trabajar cooperativamente entre las esperas, como las siguientes:
`time.sleep(2)`
`data = sock.recv(nbytes)`
`data =f.read(bbytes)`

### CPU-Bound Trabajos vinculado a la CPU

Pero que son los trabajos vinculados a la CPU? un calculo matemático es un trabajo vinculado a la CPU.

`Event-Loops`: es un manejador de eventos, este decide a quien le toca hacer un trabajo (que corrutina trabaja) o a quien le toca ejecutarse.

Cuando al Event-loops asigna una tarea de CPU este se bloquea gasta que dicha tarea termine, esto es por su naturaleza (CPU-Bound) el event-loop no es bueno para estas tareas, entonces que hacer?

la solución mas estándar es:Delegue el trabajo a un grupo de procesos, esto es varios cores del CPU trabajando en paralelo para solucionar el problema (ejercicio matemático- process pool), esto es posible hacerlo con las bibliotecas multiprocessing, concurrent.futures, etc.

#### ProcessPoolExecutor del modulo concurrent.futures 

Un proceso se refiere a un programa de computadora.

Cada programa de Python es un proceso y tiene un hilo llamado hilo principal que se utiliza para ejecutar las instrucciones de su programa. Cada proceso es, de hecho, una instancia del intérprete de Python que ejecuta las instrucciones de Python (código de bytes de Python), que es un nivel ligeramente más bajo que el código que ingresa en su programa de Python.

A veces, es posible que necesitemos crear nuevos procesos para ejecutar tareas adicionales al mismo tiempo.

##### ProcessPool

Un grupo de procesos es un patrón de programación para administrar automáticamente un grupo de procesos de trabajo.

El grupo es responsable de un número fijo de procesos.

Controla cuándo se crean, por ejemplo, cuándo se necesitan.
También controla lo que deben hacer cuando no se están utilizando, como hacerlos esperar sin consumir recursos computacionales.
El grupo puede proporcionar una interfaz genérica para ejecutar tareas ad hoc con una cantidad variable de argumentos, muy similar a la propiedad de destino en el objeto Proceso, pero no requiere que elijamos un proceso para ejecutar la tarea, iniciar el proceso o esperar. la tarea a completar.

Python proporciona un grupo de procesos a través de la clase ProcessPoolExecutor .

##### ProcessPoolExecutor

La clase de Python ProcessPoolExecutor se usa para crear y administrar grupos de procesos y se proporciona en el módulo concurrent.futures, ademas amplía la clase Executor y devolverá objetos Future cuando se le llame.

Los grupos de procesos se pueden organizar en flujos de datos y canalizaciones para una dependencia lineal entre tareas, tal vez con un grupo de procesos por tipo de tarea.

El grupo de procesos no está diseñado para tareas que requieren coordinación; debería considerar usar la clase Process y patrones de coordinación como Barrier y Semaphore .

Los grupos de procesos no están diseñados para tareas que requieren sincronización, debe considerar usar la clase Process y patrones de bloqueo como Lock y RLock a través de Manager .

Executor : clase principal para ProcessPoolExecutor que define las operaciones básicas del ciclo de vida para el grupo.
Future: objeto devuelto al enviar tareas al grupo de procesos que pueden completarse más adelante.

##### Executor

La clase ProcessPoolExecutor amplía la clase Abstract Executor.La clase Executor define tres métodos utilizados para controlar nuestro conjunto de procesos; ellos son: submit() , map() y shutdown().

submit () : envía una función para que se ejecute y devuelve un objeto futuro.
map() : aplica una función a un iterable de elementos. no retorna futuros.
shutdown() : Apaga el ejecutor.
El Ejecutor se inicia cuando se crea la clase y debe cerrarse explícitamente llamando a shutdown() , que liberará todos los recursos retenidos por el Ejecutor

Las funciones de submit() y map() se utilizan para enviar tareas al Ejecutor para la ejecución asíncrona

los futuros son lo mismo que en pool de threads, puede ir a ese apartado y repasar sus métodos.

#### ciclo de vida del ProcessPoolExecutor

Hay cuatro pasos principales en el ciclo de vida del uso de la clase ProcessPoolExecutor ; son: crear, enviar, esperar y apagar.

Paso 1. Crear : cree el grupo de procesos llamando al constructor ProcessPoolExecutor().
Paso 2. Enviar : envíe tareas y obtenga futuros llamando a submit() o map() .
Paso 3. Espere : espere y obtenga resultados a medida que se completan las tareas (opcional).
Paso 4. Apagar : cierra el grupo de procesos llamando a shutdown().

#### Paso 1 Crear el pool de procesos

se debe configurar el numero fijo de procesos del grupo, el grupo se crea con un proceso para cada CPU en el sistema.Por ejemplo, si tiene 4 CPU, cada una con hiperprocesamiento (la mayoría de las CPU modernas tienen esto), Python verá 8 CPU y asignará 6 procesos al grupo de forma predeterminada.

- `executor = ProcessPoolExecutor()`
- `executor = ProcessPoolExecutor(max_workers=4)`

`Recuerde, cada vez que usamos procesos, debemos proteger el punto de entrada del programa.if __name__ == '__main__':`

#### Paso 2 Enviar tareas al Grupo de Procesos

Existen 2 métodos para enviar tareas al EXECUTOR `map() y submit()`

#### Paso 2 Enviar Tareas con map()

map() aplica una función a cada elemento de una lista `map(haga_esto, a cada elemento de esta lista,en este tamaño de fragmento)`,este método divide los iterables en varios fragmentos que luego envía al grupo como tareas separadas. El tamaño (aproximado) de estos fragmentos puede especificarse estableciendo `chunksize` a un entero positivo. El uso de un valor grande para chunksize puede mejorar significativamente el rendimiento en comparación con el tamaño predeterminado de 1. Con ThreadPoolExecutor sin parámetros, el chunksize no tiene ningún efecto.

dentro de Executor se vería así:

```python
#Divide la lista_items en 4 partes, cada proceso creado se encarga de cada parte
# si hay mas items que procesos pude haber complicaciones, # de items o de partes = # procesos
for resultado in executor.map(mi_tarea,lista_items,chunksize=4):
    print(resultado)
```

las tareas se pondrán en colas en el grupo de procesos y los procesos de trabajo del grupo las ejecutarán a medida que estén disponibles

La función `map()` retorna un iterable con el resultado de la función de la tarea en el orden en que se enviaron ( el orden del iterable que se envió)

Adicional mente se puede pasar el argumento `timeout=cantidad_segundos` para imponer un límite sobre cuánto tiempo está dispuesto a esperar para que se complete cada tarea mientras itera, después del tiempo de espera se generará un error.

```python
for resultado in executor.map(mi_tarea,lista_items,timeout=5):
    print(resultado)
```

#### Paso 2.1 Enviar Tareas con submit()

Esta función toma el nombre de la función a llamar y todos los argumentos de la función, y luego devuelve un objeto Futuro.El objeto Future es una promesa de devolver los resultados de la tarea (si los hay) y proporciona una forma de determinar si una tarea específica se ha completado o no.
`futuro=executor.submit(mi_tarea,arg1,arg2)`. los argumentos no son obligatorios, dependerán de la lógica de su algoritmo.

Para acceder al resultado de la función a través de la función `result()` del objeto Futuro. `resultado= futuro.result()`. También es posible configurar un tiempo de espera `timeout()` en segundos  para imponer un límite sobre cuánto tiempo está dispuesto a esperar para que se complete cada tarea mientras itera, después del tiempo de espera se generará un error.`resultado=futuro.result(timeout=5)`

#### Paso 3 Esperar a que se Completen las tareas (opcional)

Aplica para objetos FUTURE, estas funciones con `wait() y as_completed()`

- `wait():` espera en uno o más objetos Future hasta que se completen
- `as_completed():`Retorna un objetos Futuro de una colección a medida que se completa su ejecución.

es opcional ya que map y submit lo traen implícitamente.Puede usar ambas funciones con objetos Future creados por uno o más grupos de procesos; no son específicos de ningún grupo de procesos dado en su aplicación. Esto es útil si desea realizar operaciones de espera en varios grupos de procesos que ejecutan diferentes tipos de tareas.

Ambas funciones son útiles para usar con el modismo de enviar múltiples tareas al grupo de procesos a través del envío en una compresión de lista; por ejemplo:

```python 
futuros: [executor.submit(my_task,my_data) for my_data in my_datalist]
```

Luego podemos pasar los " futuros " a wait() o as_completed() .

No es necesario crear una lista de futuros de esta manera, solo un patrón común al convertir bucles for en tareas enviadas a un grupo de procesos.

#### Paso 3.1 wait()

Puede recibir varios futuros y regresará cuando ocurra una acción especifica, como que todas o una las tareas se completen, o una tarea genere una excepción.La función devolverá un conjunto de objetos futuros que coincidan con la condición establecida a través de " return_when ". El segundo conjunto contendrá todos los futuros de las tareas que no cumplieron la condición. Estos se denominan conjuntos de futuros " hechos " y " no_hechos ".
Es útil para esperar un lote grande de trabajo y dejar de esperar cuando obtenemos el primer resultado.
Esto se puede lograr a través de la constante `FIRST_COMPLETED` pasada al argumento `" return_when "`.

```python
listo,no_listo = wait(futures, return_when=FIRST_COMPLETED)
listo,no_listo = wait(futures, return_when=ALL_COMPLETED)
# O ESPERAR QUE OCURRA LA PRIMERA EXCEPCIÓN
listo,no_listo = wait(futures, return_when=FIRST_EXCEPTION)
```

#### Paso 3.2 as_completed()

La belleza de realizar tareas al mismo tiempo es que podemos obtener resultados a medida que están disponibles, en lugar de esperar a que se completen todas las tareas.
La función as_completed() devolverá objetos futuros para tareas a medida que se completen en el grupo de procesos.
Podemos llamar a la función y proporcionarle una lista de objetos futuros creados llamando a enviar () y devolverá objetos futuros a medida que se completen en cualquier orden.
Es común usar la función as_completed() en un bucle sobre la lista de Futuros creados al llamar a submit() ; por ejemplo:

```python
for futuro in as_completed(futuros):
    resultado = futuro.result()
```

Tener claro qu no es lo mismo que iterar sobre los resultados de map(), ya qu e este retorna un iterador sobre objetos NO sobre FUTUROS, ademas map retorna los resultados en el orden en que se enviaron las tareas, no en el orden en se completaron.

#### Paso 4 Cerrar el Grupo de Procesos

Una vez que se completan todas las tareas, podemos cerrar el grupo de procesos, lo que liberará cada proceso y cualquier recurso que pueda contener.

Por ejemplo, cada proceso ejecuta una instancia del intérprete de Python y al menos un Hilo (el Hilo principal) que tiene su propio espacio de pila.`executor.shutdown()= executor.shutdown(wait=False) forma predeterminada`.La función `shutdown()` esperará a que se completen todas las tareas en el grupo de procesos antes de regresar de forma predeterminada.

lo contrario sería `executor.shutdown(cancel_futures=True)` donde le indicamos al grupo que cancele todas las tareas en cola para evitar su ejecución.

Si olvidamos cerrar el grupo de procesos, el grupo de procesos se cerrará automáticamente cuando salgamos del Hilo principal. Si olvidamos cerrar el grupo y todavía hay tareas en ejecución, el proceso principal no se cerrará hasta que se hayan ejecutado todas las tareas del grupo y todas las tareas en cola.

### Administrador de contexto ProcessPoolExecutor

Es la forma preferida de trabajar, ya que Una vez que se ha completado el bloqueo, el grupo de procesos se cierra automáticamente. Internamente, el administrador de contexto llamará a la función shutdown() con los argumentos predeterminados, esperando que se completen todas las tareas en cola y en ejecución antes de regresar y continuar.

```python
with ProcessPoolExecutor (max_workers=4) as pool:
# enviar tareas y obtener resultados
    #...
    # cerrar automáticamente el grupo de procesos...
# la piscina se cierra en este punto
```

Esta es una expresión muy útil si está convirtiendo un bucle for para que se ejecute de forma asíncrona.

Pero ojo tiene desventajas en algunos casos:Es menos útil si desea que el grupo de procesos funcione en segundo plano mientras realiza otro trabajo en el Hilo principal de su programa, o si desea reutilizar el grupo de procesos varias veces a lo largo de su programa.

Ejemplos:

Aclaración: NO solo los cálculos matemáticos son CPU Bound, Todo aquello que requiera tiempo de CPU (trabajando, dado cacho al cpu) ES CPU Bound, tal como procesar un texto (convertir un testo muy grande de mayúsculas a minúsculas por ejemplo)

#### Ejemplos (tomados de superfastpython.com )

Obtener un has por cada una de las palabras de una lista de 235886 palabras con `map()`. Dividamos este programa en trozos.

1. saber cuantos cores tenemos, ya que de ello depende el numero de procesos y por ende el numero de tareas `cores=os.cpu_count()`
2. Ubicar la ruta del fichero que contiene la lista de 235886 palabras
3. Cargar esta lista de palabras en memoria para ser procesados.

    ```python
    def load_words(path):
        #open the file
        with open(path, encoding='utf8') as file:
            # read all lines
            lines= file.readlines()
            return lines
    ```

4. Creamos una función que le asigna un has a cada palabra, lo haremos con las biblioteca `haslib.ha512` para esto es necesario:

    - importar la biblioteca. `from hashlib import sha512`
    - crear un objeto tipo sha512 `has_object= sha512`
    - Convertimos el string de las palabras en bytes `byte_data=word.encode('utf-8')`
    - Creamos el has de la palabra `hash_object.update(byte_data)`
    - obtenemos el has en hexadecimal de la palabra `h = hash_object.hexdigest()`

    ```python
    def hash_word(word):    
        # create the hash object
        hash_object = sha512()
        # convert the string to bytes
        byte_data = word.encode('utf-8')    
        # hash the word
        hash_object.update(byte_data)
        # get the hex hash of the word
        has=hash_object.hexdigest()   
        return has
    ```

5. Función `main()` que controla el programa, llamando las demás funciones creadas asi:

    - carga las lista de palabras `words = load_words(path)`
    - crea los procesos dependiendo el numero de cores mediante un administrador de contexto.    `with ProcessPoolExecutor(CORES) as executor:`
    - divide el numero de tareas dependiendo el numero de cores, esto luego se pasara como parámetro `map()` mediante atributo `chunksize`.`chunksize = ceil(len(words) / CORES)`
    - lanza la función map para  que cada proceso arme los hashes para cada palabra cargada según su rango de palabras.`known_words = set(executor.map(hash_word, words, chunksize=chunksize))`

    ```python
    def main():
    # load a file of words
    path = 'words.txt'    
    words = load_words(path)
    print(f'Loaded {len(words)} words from {path}')
    # create the process pool
    with ProcessPoolExecutor(CORES) as executor:
        # select a chunk size
        chunksize = ceil(len(words) / CORES)
        logging.info(f"chunksize {chunksize}")
        # create a set of word hashes
        known_words = set(executor.map(hash_word, words, chunksize=chunksize))
    print(f'Done, with {len(known_words)} hashes')
    ```

6. se lanza la función `main()` y Se proteje el punto de entrada ya que usamos procesos

    ```python
    if __name__ == '__main__':
    main()
    ```

En [poolprocess1-map.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/poolprocess1-map.py) encuentras el ejemplo completo.

#### Ejemplo usando Submit

Obtener un hash por cada una de las palabras de una lista de 235886 palabras con `submit()`. Tener muy en cuenta la cantidad de palabras que se desean procesar `235886`, si creamos un proceso para cada palabra, estaríamos creando `235886` procesos esto no es lógico para solo 8 CORES que tiene mi pc, lo mas optimo seria dividir `235886/8=29485.75`, este numero racional nos causa un problema, por lo que debemos redondear de alguna forma, para ello usaremos `ceil(235886 / 8 =29486)`.teniendo esto solucionado, sabemos que debemos que el total de lista palabras están dividida en  `8` listas, cada una con una longitud de `29486`, que serán procesadas por 8 CORES en paralelo. de esta forma no sobrecargamos el procesamiento y el rendimiento es mas optimo.

Dividamos este programa en trozos.

1. saber cuantos cores tenemos, ya que de ello depende el numero de procesos y por ende el numero de tareas `cores=os.cpu_count()`, en mi caso son 8 CORES
2. Ubicar la ruta del fichero que contiene la lista de 235886 palabras
3. Cargar esta lista de palabras en memoria para ser procesados.

    ```python
    def load_words(path):
        #open the file
        with open(path, encoding='utf8') as file:
            # read all lines
            lines= file.readlines()
            return lines
    ```

4. Creamos una función que le asigna un has a cada palabra, lo haremos con las biblioteca `haslib.ha512` para esto es necesario:

    - importar la biblioteca. `from hashlib import sha512`
    - crear un objeto tipo sha512 `has_object= sha512`
    - Convertimos el string de las palabras en bytes `byte_data= [word.encode('utf-8') for word in words]`
    - Creamos el hash de la palabra `hash= [hash_object.update(byte) for byte in byte_data]`
    - obtenemos el has en hexadecimal de la palabra `hash_hex=[hash_object.hexdigest()for hex in hash]`

    ```python
    # a diferencia del ejemplo con map, aquí word es una lista
    def hash_word(words):   
    # create the hash object
    hash_object = sha512()
    # convert the string to bytes
    byte_data= [word.encode('utf-8') for word in words]    
    # hash the word
    hash= [hash_object.update(byte) for byte in byte_data]
    # get the hex hash of the word
    hash_hex=[hash_object.hexdigest()for hex in hash]  
    return hash_hex
    ```

5. Función `main()` que controla el programa, llamando las demás funciones, observar que son creadas asi:

    - carga las lista de palabras `words = load_words(path)`
    - dividir la lista de palabras en partes mas pequeñas según el numero de CORES de nuestro equipo `chunksize = ceil(len(words) / CORES)`. para mi caso es aproximadamente 29486.
        - 1 lista de 235886 palabras se convertirán en 8 listas de 29486 palabras.
    - formatear las lista de division, aclarando las posiciones de `Donde a donde se dividirán las palabras`
        `lista=[words[0:chunksize],words[chunksize:chunksize*2],words[chunksize*2:chunksize*3],words[chunksize*3:chunksize*4],words[chunksize*4:chunksize*5],words[chunksize*5:chunksize*6],words[chunksize*6:chunksize*7],words[chunksize*7:]]`

    - crea los procesos dependiendo el numero de cores mediante un administrador de contexto.`with ProcessPoolExecutor(max_workers=CORES) as executor:`
    - lanza la función submit para  que cada proceso (8) armen los hashes para cada palabra cargada según su rango de palabras de forma paralela.`known_words = set([executor.submit(hash_word, i) for i in lista])`

    ```python
    def main():
    # load a file of words
    path = './generadores3/files/words.txt'    
    words = load_words(path)
    chunksize = ceil(len(words) / CORES)
    # la siguiente linea es una de las claves para dividir el trabajo con submit
    lista=[words[0:chunksize],words[chunksize:chunksize*2],words[chunksize*2:chunksize*3],words[chunksize*3:chunksize*4],words[chunksize*4:chunksize*5],words[chunksize*5:chunksize*6],words[chunksize*6:chunksize*7],words[chunksize*7:]]
    print(f'Loaded {len(words)} words from {path}')
    # create the process pool
    with ProcessPoolExecutor(max_workers=CORES) as executor:
        t=0
        known_words = set([executor.submit(hash_word, i) for i in lista])
        for future in known_words:
            t+=len(future.result())
        print(f'Done, with {t} hashes')
    ```

6. se lanza la función `main()` y Se proteje el punto de entrada ya que usamos procesos

    ```python
    if __name__ == '__main__':
    main()
    ```

En [poolproces2-submit.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/poolproces2-submit.py) encuentras el ejemplo completo.

#### Cuando usar submit() o map()

`Use map () para bucles For asíncronos:`Si tiene un bucle for que aplica una función a cada elemento de una lista, utilice la función map() para enviar las tareas de forma asíncrona.

Por ejemplo, puede tener un bucle for sobre una lista que llame a myfunc() para cada elemento:

```python
for item in mylist:
	result = myfunc(item)

# funcion map integrada
for result in map(myfunc, mylist):
```

Ambos se pueden implementar en el grupo de procesos

`for result in executor.map(myfunc, mylist)`
Probablemente no use la función map() si su función de tarea objetivo tiene efectos secundarios.

No use la función map() si su función de tarea de destino no tiene argumentos o tiene más de un argumento, a menos que todos los argumentos puedan provenir de iterables paralelos (es decir, map() puede tomar múltiples iterables).

No use la función map() si necesita controlar el manejo de excepciones para cada tarea, o si desea obtener los resultados de las tareas en el orden en que se completan.

`Use submit() con as_completed ():`Si desea procesar los resultados en el orden en que se completan las tareas en lugar de en el orden en que se envían las tareas, utilice `submit() y as_completed()` .

La función `submit()` está en el grupo de procesos y se usa para enviar tareas al grupo para su ejecución y regresa inmediatamente con un objeto Futuro para la tarea. La función `as_completed()` es un método de módulo que tomará una iteración de objetos futuros , como una lista, y devolverá objetos futuros a medida que se completen las tareas.

```python
# submit all tasks and get future objects
futures = [executor.submit(myfunc, item) for item in mylist]
# process results from tasks in order of task completion
for future in as_completed(futures):
 # get the result
 #result = future.result()
 # do something...
```

No utilice la combinación de `submit() y as_completed()` si necesita procesar los resultados en el orden en que se enviaron las tareas al grupo de procesos; en su lugar, use `map() o map()` e itere los objetos Future directamente.

No use la combinación de `submit() y as_completed()` si necesita resultados de todas las tareas para continuar; en su lugar, es mejor que utilices la función del módulo wait() .

No utilice la combinación de `submit() y as_completed()` para un bucle for asíncrono simple; en cambio, es mejor que uses map().

### Continuamos con la Guía cpu bound

Para este tema se trata de calcular los números de Fibonacci, mas concretamente hasta el 34, esto para simular una operación CPU bound.

- una sola operación CPU bound: [fib1.py)](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/fib1.py)
- 2 operaciones CPU bound pero ejecutadas de forma secuencial y paralela:[fib2.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/fib2.py), observe que las 2 tareas se ejecutan de forma paralela y el tiempo de ejecución es mucho menor. aqui hay algo que resaltar observe la siguiente imagen

![cap5_procces.png](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/cap5_proces.png)

Los grupos de procesos implican un Hilo de resultado oculto

- hilo de resultado lee los valores devueltos`result.append(val)`
- Establece el resultado en el Futuro asociado`result.append(val)`
- Activa la función de devolución de llamada (si corresponde)`result.append(val)`

mas exactamente la parte del código donde pasa lo visto en la imagen anterior es la siguiente:

```python
def compute_fibs(n):
    result = []
    for i in range(n):
        val = yield from pool.submit(fib, i)#MainThread
        result.append(val)#result_thread
    return result
```

Esto nos debe Encender las alarmas un poco Toda ejecución de Futuros se produce en el HILO de resultados,Eso podría ser un poco extraño (especialmente si se bloquea). Si va a jugar con esto debes entender bien sus implicaciones.

Una de las formas de evitar esto es precisamente es que el futureInline se restringa a un solo Hilo de ejecución para que el flujo de ejecución no cambie entre Hilos.

En [fib3.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/fib3.py) puedes ver esta implementación

## 6.Fingir Hasta que lo Hagas (Modelo de  Actors) con Generadores

Pero Que es esto del Modelo de Actores, pues mis amigos es algo que estudiaremos a continuación

### Actors Model

Hay una sorprendente similitud entre las corrutinas y actores (es decir, el modelo "actor")
Los actores son contenedores de estado que se comunican entre sí a través del paso de mensajes.En función de un mensaje recibido, los actores pueden optar por:

- Recibir mensajes
- Enviar mensajes a otros actores
- Modifica cómo trata los mensajes nuevos que recibe

Ademas de lo dicho anteriormente los actores  pueden:

- Tienen una identidad, es Diferente a la Dirección
- Crear nuevos actores (actores hijos - child actor)
- No tienen estado compartido:
  - se comunican solo por mensajes
  - Tienen un Estado privado
  - no tienen memoria compartida
  - cada actor guarda información en una cola de mensajes (FIFO)
  - cada actor procesa un mensaje a la vez

Ver las siguientes imágenes para contextualizar lo dicha anteriormente:

![actormodel1.png](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/actormodel1.png)

![actormodel2.png](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/actormodel2.png)

- son livianos se pueden crear miles de ellos 
- Pueden correr de forma local o Remota(otra maquinas)
  - es como si las otras maquinas fueran procesos, puedo dividir una tarea que sea ejecutada por varias maquinas conectadas por los actores.

  ![actormodel3.png](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/actormodel3.png)

- Son tolerantes a fallos:dado que los actores tienen la capacidad de generar nuevos actores al recibir un      mensaje en particular, tienen la capacidad de manejar las excepciones de los demás y volver a generar procesos bloqueados. Esto se presta muy bien a la supervisión entre procesos.
 
![actormodel4.png](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/actormodel4.png)

Una de las Herramientas mas populares que encontré que implementa el modelo de actores es **RAY**.
[aqí](https://towardsdatascience.com/modern-parallel-and-distributed-python-a-quick-tutorial-on-ray-99f8d70369b8) una breve introducción de lo que es ray.

Pero en este caso seguiremos con el modelo de actores según la guía, y esto es como se implementan o por lo menos una breve explicación a bajo nivel como se implementan con Generadores.

### (Modelo de  Actors) con Generadores

El generador se usa para llamar una especie de tarea Actor.

```python
@actor
def printer():
    while True:
        msg = yield
        print('printer:' ,msg)

printer() 
n =10
while n >0:
    send('printer',n)
    n-=1
```

En ejemplo simple [actor1.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/actor1.py)

Un ejemplo un poco mas elaborado [actor2.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/actor2.py), pero no funciona `ValueError: generator already executing`

```python
#Restricción: un generador no se puede reanudar mientras está funcionando activamente

def g():
     i = me.next()
     yield i
me = g()
me.next()
Traceback (most recent call last):
 
ValueError: generator already executing

# este otro
def test_gen(call_gen_method):
    def gen():
        call_gen_method(me)
        yield 1
    me = gen()

    try:
        me.__next__()
    except Exception as e:
        print(repr(e))
#test_gen(lambda me: me.__next__())
test_gen(lambda g: g.__next__())
test_gen(lambda g: g.send(1))
test_gen(lambda g: g.throw(OSError))
test_gen(lambda g: g.close())
#ValueError('generator already executing')
#ValueError('generator already executing')
#ValueError('generator already executing')
#ValueError('generator already executing')
```

Una de las soluciones a este problema se muestra en [tactor.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/tactor.py) observe su ejecución paso a paso y lea con atención la salida por consola.

Solución 2 un manejador de mensajes, se muestra en [actor3.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/actor3.py). observe su ejecución paso a paso y lea con atención la salida por consola.

solo es una idea de como funciona el protocolo de actor a bajo nivel, pero no es una implementación completa, la herramienta de RAY puede ser buena, profundizar en ella ya que tiene async y process, ademas de ejecutarse en diferentes maquinas remotas para IA.

## 7. Compilador con generadores

implementemos nuestro propio eval
Tenemos la siguiente expresión matemática `2+3*4-5` este expresión se evalúa de izquierda a derecha asi multiplicación, mas luego menos:
`[NUM,PLUS,NUM,TIMES,NUM,MINUS,NUM]`

![compiler0.png](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/compiler0.png)

Antes de iniciar con el código hay que estudiar expresiones regulares, una guía muy completa [blog.finxter](https://blog.finxter.com/python-regex/) por si lo quieres ver ademas de otros temas, como algunas unciones especiales. A continuación una explicación de los temas que se verán el los ejemplo siguientes

### Algunas expresiones regulares

`\:`caracter de escape, permite que caracteres especiales se omitan, para que estos se comportes como
caracteres normales  \+ seria el caracter + no el operador de expresiones regulares +

`\d:` cualquier dígito decimal (0 a 9)

`+:` Los caracteres o rangos de valores anteriores se pueden hacer coincidir una o más veces

`\d+:` Cualquier numero repetido cualquier numero de veces

`\s:`Coincide con caracteres considerados espacios en blanco en el conjunto de caracteres ASCII; 
esto es equivalente a .[ \t\n\r\f\v]

`(...):`Coincide con cualquier expresión regular que esté dentro de los paréntesis.
Por ejemplo, (abc)coincidirá con la subcadena 'abc'. Por ejemplo, la expresión regular
(cat)crea un solo grupo que contiene las letras 'c', 'a' y 't'.

`(?P<name>...):` La construcción de agrupamiento siguiente captura una subexpresión coincidente
y permite tener acceso a ella por nombre o por número

`(?P<NUM>\d+):` NUM= cualquier dígito del 0 al 9 repetido uno o mas veces 123132 o 5 0 899 etc..
`(?P<PLUS>\+):` PLUS = a el caracter +
`(?P<MINUS>-):` MINUS= a el caracter -
`(?P<TIMES>\*):`TIMES = a el caracter *
`(?P<DIVIDE>/):`DIVIDE= a el caracter /
`(?P<WS>\s+)`:WS = a cualquier caracter considerado espacio en blanco [ \t\n\r\f\v]

`|:` A|B, donde A y B pueden ser RE arbitrarios, crea una expresión regular que coincidirá con A o B.se utiliza para especificar varios patrones. Por ejemplo, P1|P2, donde  P1 y  P2 son dos expresiones regulares.

`match:`Devuelve 1 o más grupos de la coincidencia (match) en un objeto match

`compile():`: Si vamos a necesitar aplicar cierto patrón varias veces contra varias cadenas (o variables) lo mejor es compilar un patrón. Para resumir, compilar el patrón primero y almacenar el patrón compilado en una variable para su uso posterior a menudo no es más que una "optimización prematura", uno de los pecados capitales de los programadores principiantes e intermedios, ya que En la práctica, sin embargo, ese no es el caso. La verdad es que el módulo `re` compila y almacena en caché una expresión regular cuando se usa en una llamada de función. Si la misma expresión regular se usa posteriormente en el mismo código de Python, entonces no se vuelve a compilar. En su lugar, el valor compilado se obtiene de la memoria caché. Así que la ventaja de rendimiento es mínima.
En general, no hay ninguna razón inmensamente convincente para compilar una expresión regular en Python. Como gran parte de Python, es solo una herramienta más en su conjunto de herramientas que puede usar si cree que mejorará la legibilidad o la estructura de su código.

`groups:`Devuelve una tupla que contiene todos los grupos capturados de una coincidencia de expresiones regulares.Dado que las expresiones utilizan paréntesis de agrupación, se capturan(\w+) los tokens coincidentes correspondientes.

```python
 m = re.search('(?P<w1>\w+),(?P<w2>\w+),(?P<w3>\w+)', 'foo,quux,baz')
print(m)
<_sre.SRE_Match object; span=(0, 12), match='foo:quux:baz'>
 m.groups()
('foo', 'quux', 'baz')
```
`finditer:`si uan cadena tiene multiples apariciones de un  grupo, `finditer` sirve para extraer todas las coincidencias de una cadena,muy importante saber que este método retorna un iterador que produce  OBJETOS re.match que coinciden con el patrón RE

```python
import re
from collections import namedtuple
tokens = [
    r'(?P<NUM>\d+)',
    r'(?P<PLUS>\+)',
    r'(?P<MINUS>-)',
    r'(?P<TIMES>\*)',
    r'(?P<DIVIDE>/)',
    r'(?P<WS>\s+)',
    ]


master_re = re.compile('|'.join(tokens))
logging.info(f'master_re: {master_re}')


def tokenize(text):
    logging.info(f"tokenize text: {text}")
    for m in master_re.finditer(text):
        print(f"finditer:{m}")
        

text='2 +3 * 4- 5'
tokenize(text)
"""
finditer:<re.Match object; span=(0, 1), match='2'>
finditer:<re.Match object; span=(1, 2), match=' '>
finditer:<re.Match object; span=(2, 3), match='+'>
finditer:<re.Match object; span=(3, 4), match='3'>
finditer:<re.Match object; span=(4, 5), match=' '>
finditer:<re.Match object; span=(5, 6), match='*'>
finditer:<re.Match object; span=(6, 7), match=' '>
finditer:<re.Match object; span=(7, 8), match='4'>
finditer:<re.Match object; span=(8, 9), match='-'>
finditer:<re.Match object; span=(9, 10), match=' '>
finditer:<re.Match object; span=(10, 11), match='5'>
"""
```

`group(<n>):`Devuelve una cadena que contiene la `<n>th` coincidencia capturada.Con un argumento, .group()devuelve una sola coincidencia capturada. Tenga en cuenta que los argumentos se basan en uno, no en cero. Entonces, m.group(1)se refiere a la primera coincidencia capturada, m.group(2)a la segunda, y así sucesivamente. `group(0)` devuelve la coincidencia completa y m.`group()` hace lo mismo.

```python
import re
from collections import namedtuple
tokens = [
    r'(?P<NUM>\d+)',
    r'(?P<PLUS>\+)',
    r'(?P<MINUS>-)',
    r'(?P<TIMES>\*)',
    r'(?P<DIVIDE>/)',
    r'(?P<WS>\s+)',
    ]


master_re = re.compile('|'.join(tokens))
logging.info(f'master_re: {master_re}')


def tokenize(text):
    logging.info(f"tokenize text: {text}")
    for m in master_re.finditer(text):
        print(f'group: {m.group()}')
        

text='2 +3 * 4- 5'
tokenize(text)
"""
group: 2
group:  
group: +
group: 3
group:  
group: *
group:  
group: 4
group: -
group:  
group: 5
"""
```

`lastgroup:` El NOMBRE del último grupo capturado.si tenemos la siguiente expresión regular `(?P<NUM>\\d+)|(?P<PLUS>\\+)|(?P<MINUS>-)|(?P<TIMES>\\*)|(?P<DIVIDE>/)|(?P<WS>\\s+`), tenga especial atención con los caracteres `|`. la cadena de texto que se desea analizar es `2 + 3 * 4 - 5`.

- `2` esta en el grupo `NUM O PLUS`: si en NUM -> `NUM`
- ` ` esta en el grupo `NUM O PLUS` : `no`  O en `MINUS`: `no` O en `TIMES`: `no` O en `DIVIDE`: `no` O en `WS`: `si` en `WS` si:-> `WS`
- `+` esta en el grupo `NUM` O `PLUS`: siesta en NUM ->`PLUS` y asi sucesivamente

```python
import re
from collections import namedtuple
tokens = [
    r'(?P<NUM>\d+)',
    r'(?P<PLUS>\+)',
    r'(?P<MINUS>-)',
    r'(?P<TIMES>\*)',
    r'(?P<DIVIDE>/)',
    r'(?P<WS>\s+)',
    ]


master_re = re.compile('|'.join(tokens))
logging.info(f'master_re: {master_re}')


def tokenize(text):
    logging.info(f"tokenize text: {text}")
    for m in master_re.finditer(text):
        print(f"lastgroup:{m.lastgroup}")

text='2 +3 * 4- 5'
tokenize(text)
"""
lastgroup:NUM
lastgroup:WS
lastgroup:PLUS
lastgroup:NUM
lastgroup:WS
lastgroup:TIMES
lastgroup:WS
lastgroup:NUM
lastgroup:MINUS
lastgroup:WS
lastgroup:NUM
"""
```

### Algunas funciones extras 

`Join:` formará una cadena de caracteres, con los elementos de una lista. Los elementos se guardarán en la cadena, separados por el caracter que especifiquemos

```python
so = ['windows','linux','mac']
print(",".join(so))
windows,linux,mac
```

Que pasará si aplicamos un `join` a todos lo grupos antes mencionados:`master_re = re.compile('|'.join(tokens))`

después de aplicar el join la RE queda asi:`(?P<NUM>\\d+)|(?P<PLUS>\\+)|(?P<MINUS>-)|(?P<TIMES>\\*)|(?P<DIVIDE>/)|(?P<WS>\\s+)`
al aplicar una búsqueda de esos patrones en la cadena '2 + 3*4 - 5' lo que pasa es lo siguiente:

1. por CADA indice de la cadena incluyendo los espacios en blanco se evalúa la RE, si una u otra en el orden expresado coincide, la guarda y PASA al SIGUIENTE indice de la cadena
2. el largo de la cadena en este caso son 11 caracteres
3. el numero de comparaciones de la RE son 6 `(?P<NUM>\\d+)|(?P<PLUS>\\+)....`
4. el resultado de esta operación son 11 Tuplas, cada una de 6 elementos según las coincidencias encontradas

`setattr`: establece el valor de un atributo de un objeto setattr(objeto, nombre_atributo, valor)
class Student:
    marks = 88
    name = 'Sheeran'

person = Student()

setattr(person, 'name', 'Adam')
print(person.name) #Adam
`getattr(objeto, nombre[, predeterminado])`:

- objeto - objeto cuyo valor de atributo nombrado se va a devolver
- nombre:cadena que contiene el nombre del atributo
- predeterminado (opcional) : valor que se devuelve cuando no se encuentra el atributo nombrado

```python
class Person:
    age = 23
    name = "Arbarr"

person = Person()
print('la edad es:', getattr(person, "age"))
print('la edad es:', person.age)

# salida
#la edad es: 23
#la edad es: 23
```

`namedtuple`:una función de fábrica disponible en collections. Le permite crear subclases tuples con campos con nombre. Puede acceder a los valores en una tupla con nombre dada usando la notación de puntos y los nombres de campo, como en obj.attr.nametuple creó para mejorar la legibilidad del código al proporcionar una forma de acceder a los valores utilizando nombres de campo descriptivos en lugar de índices enteros, que la mayoría de las veces no brindan ningún contexto sobre cuáles son los valores. Esta característica también hace que el código sea más limpio y fácil de mantener. se peden acceder a los valores de sus atributos por indice (object[index]), por notación de punto (object.stributo), o usando `getattr(objeto,'nombre del atributo')`

```python
import collections
 
# Declarando un Namedtuple - ('Nombre objeto', ['atributo1', 'atributo2', 'atributo3'])
Student = collections.namedtuple('Student', ['name', 'age', 'DOB'])
 
# Agregamos valores - tipo de objeto('valor atr1', 'valor atr2', 'valor atr3')
S = Student('Nandini', '19', '2541997')
 
# Access using index
print("The Student age using index is : ", end="")
print(S[1])
 
# Accediendo al atributo por medio de notación de punto
print("The Student name using keyname is : ", end="")
print(S.name)
 
# Accediendo al atributo por medio de  getattr()
print("The Student DOB using getattr() is : ", end="")
print(getattr(S, 'DOB'))
```
Un ejemplo refiriendonos  a nuestro compilador, tenemos las siguientes lineas de codigo:`Token = namedtuple('Token', ['type','value'])`, lo que significa que Token(m.lastgroup, m.group()) seria algo como: `Token(NUM,2) = Token (type=NUM,value=2) y asi para cada coincidencia de la cadena.`



### Tokenizador

Un tokenizador o escáner analiza una cadena para categorizar grupos de caracteres. Este es un primer paso útil para escribir un compilador o intérprete.

En python se implementaría de la siguiente forma según la guía de  David Beazley:

```python
import re
from collections import namedtuple
import logging
logging.basicConfig(level=logging.DEBUG, format='%(processName)s PID %(process)d: %(threadName)s:  %(message)s',)


tokens = [
    r'(?P<NUM>\d+)',
    r'(?P<PLUS>\+)',
    r'(?P<MINUS>-)',
    r'(?P<TIMES>\*)',
    r'(?P<DIVIDE>/)',
    r'(?P<WS>\s+)',
    ]


master_re = re.compile('|'.join(tokens))
logging.info(f'master_re: {master_re}')
Token = namedtuple('Token', ['type','value'])
logging.info(f'Token: {Token}')

def tokenize(text):
    logging.info(f"tokenize text: {text} ")
    return (Token(m.lastgroup, m.group()) for m in master_re.finditer(text) if m.lastgroup != 'WS')

text = '2 + 3 * 4 - 5'
for tok in tokenize(text):
 print(tok)
"""
La salida del script es la siguiente:
MainThread: Token: <class '__main__.Token'>
MainThread: tokenize text: 2 + 3 * 4 - 5 
Token(type='NUM', value='2')
Token(type='PLUS', value='+')
Token(type='NUM', value='3')
Token(type='TIMES', value='*')
Token(type='NUM', value='4')
Token(type='MINUS', value='-')
Token(type='NUM', value='5')
"""
```

### Análisis

Debe hacer coincidir el flujo de tokens con una gramática:

`expr ::= term { +|- term }*`
`term ::= factor { *|/ factor}*`
`factor ::= NUM`

Partimos de un orden de operadores, primero los mas internos, en este cosa los términos `*|/`,para luego continuar con `+|-`.

Una **expresión** es un conjunto de términos con los símbolos `+|-`:`Términos es{cualquiera de estos +|- seguido de un numero}*`. Un ejemplo de un termino es el siguiente:

`2+3*4-4+6*3*3`

![expression.png](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/expression.png)

Un **termino** es uno o mas factores: la expresión `2+3*4-4+6*3*3` dividida en términos quedaría de la siguiente manera:

- 2
- +3*4
- -4
- +6*3*3

![term.png](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/term.png)

Los **Factores** Son Números Solos o Números precedidos por un `+|-`: por ejemplo:

- 2
- -4
- +4

### Recursive Descent Parse - Análisis de descenso recursivo

El siguiente script justifica lo dicho anteriormente de las expresiones, términos y factores

```python
logging.basicConfig(level=logging.DEBUG, format='%(processName)s PID %(process)d: %(threadName)s:  %(message)s',)

import re
from collections import namedtuple
tokens = [
    r'(?P<NUM>\d+)',
    r'(?P<PLUS>\+)',
    r'(?P<MINUS>-)',
    r'(?P<TIMES>\*)',
    r'(?P<DIVIDE>/)',
    r'(?P<WS>\s+)',
    ]


master_re = re.compile('|'.join(tokens))
logging.info(f'master_re: {master_re}')
Token = namedtuple('Token', ['type','value'])
logging.info(f'Token: {Token}')
#-----------------------Tokenizador-------------------------------
def tokenize(text):
    logging.info(f"tokenize text: {text}")
    return (Token(m.lastgroup, m.group()) for m in master_re.finditer(text) if m.lastgroup != 'WS')


#-----------------------Análisis de descenso recursivo-------------------------------
def parse(toks):
    lookahead, current = next(toks, None), None
    def accept(*toktypes):
        nonlocal lookahead, current
        if lookahead and lookahead.type in toktypes:
            current, lookahead = lookahead, next(toks, None)
            print(current)
            return True
    # sa siguiente Func
    def expr():
        term()
        while accept('PLUS','MINUS'):
            term()
        print('Matched expr')

    def term():
        factor()
        while accept('TIMES','DIVIDE'):
            factor()
        print('Matched term')

    def factor():
        if accept('NUM'):
            print('Matched factor  ')
        else:
            raise SyntaxError()
    expr()
text = '2+3*4-4+6*3*3'
toks= tokenize(text)
tree = parse(toks)
#la salida del script es la siguiente:
"""
MainThread: tokenize text: 2+3*4-4+6*3*3
Token(type='NUM', value='2')
Matched factor Numero o 
Matched term
Token(type='PLUS', value='+')
Token(type='NUM', value='3')
Matched factor Numero o 
Token(type='TIMES', value='*')
Token(type='NUM', value='4')
Matched factor Numero o 
Matched term
Token(type='MINUS', value='-')
Token(type='NUM', value='4')
Matched factor Numero o 
Matched term
Token(type='PLUS', value='+')
Token(type='NUM', value='6')
Matched factor Numero o 
Token(type='TIMES', value='*')
Token(type='NUM', value='3')
Matched factor Numero o 
Token(type='TIMES', value='*')
Token(type='NUM', value='3')
Matched factor Numero o 
Matched term
Matched expr
"""
```

### Construcción de un Arbol

El siguiente script es para crear Nodos

```python
#---------------------Construimos un Arbol-------------------------------
class Node:
    _fields = []
    def __init__(self, *args):
        for name, value in zip(self._fields, args):
            setattr(self, name, value)
class BinOp(Node):
    _fields = ['op', 'left', 'right']
class Number(Node):
    _fields = ['value']

n1=Number(3)
n2=Number(4)
n3=BinOp('*',n1,n2)
print(n3.left.value,n3.op,n3.right.value)
#salida:
#3 * 4
```

Construyendo nodos y enlazándolos juntos, lineas de código importantes en el siguiente ejemplo son:

- `left = BinOp(current.value, left)`
- `return Number(int(current.value))`


```python
def parse(toks):
    lookahead, current = next(toks, None), None
    def accept(*toktypes):
        nonlocal lookahead, current
        if lookahead and lookahead.type in toktypes:
            current, lookahead = lookahead, next(toks, None)
            return True

    def expr():
        left = term()
        while accept('PLUS','MINUS'):
            left = BinOp(current.value, left)
            left.right = term()
        return left

    def term():
        left = factor()
        while accept('TIMES','DIVIDE'):
            left = BinOp(current.value, left)
            left.right = factor()
        return left

    def factor():
        if accept('NUM'):
            return Number(int(current.value))
        else:
            raise SyntaxError()
    return expr()
```

Juntando lo que tenemos hasta ahora nos queda: si sigues con atención la linea `print(tree.left.left.value,tree.left.op,tree.left.right.left.value,tree.left.right.op,tree.left.right.right.value,tree.op,tree.right.value)` te darás cuenta como se construye el Árbol.

```python
import re
from collections import namedtuple
tokens = [
    r'(?P<NUM>\d+)',
    r'(?P<PLUS>\+)',
    r'(?P<MINUS>-)',
    r'(?P<TIMES>\*)',
    r'(?P<DIVIDE>/)',
    r'(?P<WS>\s+)',
    ]


master_re = re.compile('|'.join(tokens))
logging.info(f'master_re: {master_re}')
Token = namedtuple('Token', ['type','value'])
logging.info(f'Token: {Token}')
#-----------------------Tokenizador-------------------------------
def tokenize(text):
    logging.info(f"tokenize text: {text}")
    return (Token(m.lastgroup, m.group()) for m in master_re.finditer(text) if m.lastgroup != 'WS')


#-----------------------Análisis de descenso recursivo-------------------------------
def parse(toks):
    lookahead, current = next(toks, None), None
    def accept(*toktypes):
        nonlocal lookahead, current
        if lookahead and lookahead.type in toktypes:
            current, lookahead = lookahead, next(toks, None)
            return True

    def expr():
        left = term()
        while accept('PLUS','MINUS'):
            left = BinOp(current.value, left)
            left.right = term()
        return left

    def term():
        left = factor()
        while accept('TIMES','DIVIDE'):
            left = BinOp(current.value, left)
            left.right = factor()
        return left

    def factor():
        if accept('NUM'):
            return Number(int(current.value))
        else:
            raise SyntaxError()
    return expr()
#---------------------Construimos un Arbol-------------------------------
class Node:
    _fields = []
    def __init__(self, *args):
        for name, value in zip(self._fields, args):
            setattr(self, name, value)
class BinOp(Node):
    _fields = ['op', 'left', 'right']
class Number(Node):
    _fields = ['value']

text = '2 + 3*4 - 5'
toks = tokenize(text)
tree = parse(toks)
print(f"arbol:{tree} atributos: {tree.__dict__}")
print(tree.left.left.value,tree.left.op,tree.left.right.left.value,tree.left.right.op,tree.left.right.right.value,tree.op,tree.right.value)
"""
salida:
MainThread: tokenize text: 2 + 3*4 - 5
árbol:<__main__.BinOp object at 0x1106a8670> atributos: {'op': '-', 'left': <__main__.BinOp object at 0x1106a8970>, 'right': <__main__.Number object at 0x1106a8610>}
2 + 3 * 4 - 5

Abstrayendo el problema de otra forma, podría verse asi:
BinOp('-',
    BinOp('+',
        Number(2),
        BinOp('*',
            Number(3),
            Number(4)
        )
    ),
 Number(5)
)
"""
```

### Evaluación del Arbol

Para la evaluación del Arbol se utiliza un Patron de diseño llamado `patron visitante`, el cual consta de lo siguiente:
un nodo en mi análisis son los terminos de los que hablamos anteriormente

- `return getattr(self, 'visit_' + type(node).__name__)(node)`:se traduce en

  - `getattr(self, visit_Number(node)`
  - `getattr(self, visit_Bigop(node)`

```python
class NodeVisitor:
    def visit(self, node):
        return getattr(self, 'visit_' + type(node).__name__)(node)
```

y se implementa agreganso el sigiente codigo:

```python
class MyVisitor(NodeVisitor):
    def visit_Number(self, node):
        print(node.value)
    def visit_BinOp(self, node):
        self.visit(node.left)
        self.visit(node.right)
        print(node.op)
ext = '2 + 3*4 - 5'
toks = tokenize(text)
tree = parse(toks)
MyVisitor().visit(tree)
"""
salida:
2
3
4
*
+
5
-
"""
```

La implementación completa del scrip con comentarios [compiler1_coment.py](/generadores3/files/compiler1_coment.py), el script mas formal tomado directamente de la guía de estas notas [compiler1.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/compiler1.py)

Muy bonito todo, pero los scripts anteriones tienen un problema, que pasa si queremos una expresion mas grande? `'0+1+2+3+4+...+999'`,

```python
 def explosion():
        'Run me to see a spectacular fail'
        text = '+'.join(str(x) for x in range(1000))   # Make '0+1+2+3+...+999'
        toks = tokenize(text)
        tree = parse(toks)
        val = Evaluator().visit(tree)
        print('Result:', val)
explosion()
#RecursionError: maximum recursion depth exceeded
```

Esto se debe a las lineas 

```python
def visit_BinOp(self, node):
        leftval = self.visit(node.left)
        rightval = self.visit(node.right)
```

![recursion_error.png](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/recursion_error.png)

### Solucion Al error de Recursividad (yield from)

El patrón de visitante es una mala idea.• Mejor: lenguaje funcional con patrón
coincidencia y optimización de llamadas de seguimiento

```python
class NodeVisitor:
    def visit(self, node):
        return getattr(self, 'visit_' + type(node).__name__)(node)

class Evaluator(NodeVisitor):
    def visit_Number(self, node):
        return node.value

    def visit_BinOp(self, node):
        leftval = yield node.left
        rightval = yield node.right
        if node.op == '+':
            return leftval + rightval
        elif node.op == '-':
            return leftval - rightval
        elif node.op == '*':
            return leftval * rightval
        elif node.op == '/':
            return leftval / rightval
```

Pero no solo termina con esos cambios hay que realizar mas cambios

#### Generator Wrapping

1. Envuelva "visiting" con un generador

    ```python
    class NodeVisitor:
    def genvisit(self, node):
        result = getattr(self,'visit_' + type(node).__name__)(node) # retorna un numero u termino
        if isinstance(result, types.GeneratorType):
            result = yield from result
        return result
    ```

    No importa lo que produzca el método visit_(), el resultado será un generador,Si ya es un generador, simplemente deléguelo,
    Pero aun no es suficiente, observe el siguiete script

    ```python
    class Node:
        _fields = []
        def __init__(self, *args):
            for name, value in zip(self._fields, args):
                setattr(self, name, value)

    class BinOp(Node):
        _fields = ['op', 'left', 'right']

    class Number(Node):
        _fields = ['value']

    class NodeVisitor:
        def genvisit(self, node):
            result = getattr(self,'visit_' + type(node).__name__)(node)
            if isinstance(result, types.GeneratorType):
                result = yield from result
            return result
    class Evaluator(NodeVisitor):
        def visit_Number(self, node):
            return node.value

        def visit_BinOp(self, node):
            leftval = yield node.left 
            rightval = yield node.right
            if node.op == '+':
                return leftval + rightval
            elif node.op == '-':
                return leftval - rightval
            elif node.op == '*':
                return leftval * rightval
            elif node.op == '/':
                return leftval * rightval
    v =Evaluator()
    n= Number(2)
    gen =v.genvisit(n)
    gen.send(None)
    #error:StopIteration: 2

    ''' v = Evaluator()
    n= BinOp('*',Number(3),Number(4))
    gen=v.genvisit(n)
    print(gen.send(None))

    print(gen.send(n.left.value)) #<__main__.Number object at 0x...>
    print(gen.send(n.right.value)) # <__main__.Number object at 0x...>
    #error:StopIteration: 12
    '''
    ```

2. Ejecute el recorrido primero en profundidad con una pila. Básicamente, una pila (en realidad es un arreglo) de generadores en funcionamiento

    ```python
    class NodeVisitor:
    def visit(self, node):
        stack = [ self.genvisit(node) ]
        result = None
        while stack:
            try:
                node = stack[-1].send(result)
                stack.append(self.genvisit(node))
                result = None
            except StopIteration as exc:
                stack.pop()
                result = exc.value
        return result
    
    def genvisit(self, node):
        result = getattr(self, 'visit_' + type(node).__name__)(node)
        if isinstance(result, types.GeneratorType):
            result = yield from result
        return result
    ```

Cada rendimiento crea una nueva entrada de pila. Los valores devueltos (a través de StopIteration) se propagan como resultados.

![yield-stack.png](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/yield-stack.png)

```python
class Evaluator(NodeVisitor):
    def visit_BinOp(self, node):
        leftval = yield node.left#nueva entrada a la pila
        rightval = yield node.right#nueva entrada a la pila
        if node.op == '+':
            result = leftval + rightval
         ...
        return result
```

Puede observar todo el script con comentarios sobre depueracion con el modululo loggin en [compiler2_coment.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/compiler2_coment.py) y el script original de la guia donde se muetra una suma de los primeros 1000 numeros naturales en [compiler2.py](https://github.com/arbarr20/python-notes/blob/main/Generadores-3/compiler2.py)

Los Generadores permiten doblar el flujo de control para adaptarlo a cierto tipo de problemas:

- Administradores de contexto
- futuros
- Mensajería
- Recursividad