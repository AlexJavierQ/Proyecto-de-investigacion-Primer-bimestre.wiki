# Modelos de Programación Concurrente en Go
## Introducción
La programación concurrente es esencial en el desarrollo de sistemas modernos, permitiendo que múltiples tareas se ejecuten simultáneamente para mejorar el rendimiento y la capacidad de respuesta de las aplicaciones. 
Go, también conocido como Golang, es un lenguaje de programación desarrollado por Google que se destaca por su soporte nativo para la programación concurrente. En Go, el modelo de concurrencia se basa en goroutines y canales.
# Modelo de Concurrencia en Go
### _Goroutines_
En Go, las goroutines son una forma ligera de ejecutar funciones concurrentemente. Son más ligeras que los hilos en Java, lo que permite lanzar miles o incluso millones de goroutines en un solo programa sin un consumo significativo de memoria. Las goroutines son gestionadas por el runtime de Go, lo que permite una gestión eficiente y escalable de la concurrencia.

Para crear una goroutine, simplemente se antepone la palabra clave go a una llamada de función:

```go
go miFuncion()
```
### _Canales_
Los canales en Go se utilizan para la comunicación segura entre goroutines. Proveen una forma de enviar y recibir valores entre goroutines, lo que facilita la sincronización y evita el uso compartido inseguro de datos. Se pueden crear canales y enviar/recibir datos de la siguiente manera:
```go
ch := make(chan int)
ch <- 42
valor := <-ch
```
# _Sync.Mutex_
El paquete sync en Go proporciona primitivas de sincronización para gestionar la concurrencia.
Un Mutex (mutual exclusion) es una herramienta para proteger el acceso a secciones críticas del código, asegurando que solo una goroutine pueda ejecutar esa sección a la vez.

Métodos:
Lock(): Adquiere el bloqueo del mutex. Si el mutex ya está bloqueado, la goroutine se bloquea hasta que el mutex esté disponible.
Unlock(): Libera el bloqueo del mutex, permitiendo que otras goroutines puedan adquirirlo.

```go
import (
	"sync"
)

m := new(sync.Mutex)
```

El paquete sync en Go proporciona primitivas de sincronización para gestionar la concurrencia.
## Similitudes y Diferencias con el Modelo Basado en Hilos de Java
### _Similitudes_
1. **Concurrencia**: Ambos lenguajes permiten la ejecución concurrente de tareas.
2. **Sincronización**: Tanto Java como Go proporcionan mecanismos para sincronizar tareas concurrentes y evitar problemas de concurrencia.
### _Diferencias_
1. **Peso Ligero:** Las goroutines son mucho más ligeras en comparación con los hilos de Java, lo que permite una mayor cantidad de tareas concurrentes.
2. **Comunicación:** Go utiliza canales para la comunicación entre goroutines, mientras que en Java se suelen usar mecanismos como synchronized, wait(), notify(), notifyAll(), y otras clases de la biblioteca java.util.concurrent.
3. **Gestión de Concurrencia:** El runtime de Go gestiona la ejecución de goroutines, mientras que en Java, el desarrollador tiene más control sobre la creación y gestión de hilos.
# Intercambio de Datos y Trabajo Colaborativo en Otros Lenguajes
## Kotlin
Kotlin utiliza coroutines para manejar la concurrencia de una manera más eficiente y sencilla. Las coroutines de Kotlin son similares a las goroutines en Go, permitiendo la ejecución de código de manera asíncrona sin bloquear hilos.

* ***Coroutines:*** Kotlin proporciona un soporte robusto para coroutines a través de la biblioteca ***"kotlinx.coroutines"***. Las coroutines permiten la suspensión y reanudación del código sin bloquear los hilos subyacentes, facilitando la programación asíncrona y concurrente.
```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking {
    launch {
        println("Hola desde una coroutine")
    }
}
```
Kotlin también proporciona canales para la comunicación segura entre coroutines, similar a los canales en Go.
```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.channels.Channel

fun main() = runBlocking {
    val channel = Channel<Int>()
    launch {
        for (x in 1..5) channel.send(x * x)
        channel.close()
    }
    for (y in channel) println(y)
}

```
## Scala
Scala utiliza el modelo de actores (inspirado en Erlang) a través del framework Akka, y también soporta futuros y promesas para manejar tareas asíncronas.

* ***Akka Actors:*** Los actores se comunican mediante el envío de mensajes, similar a las goroutines y canales en Go.
* ***Futures and Promises:*** Para manejar tareas asíncronas y sus resultados.

 ***Ejemplo con Akka Actors***
```scala
import akka.actor.{Actor, ActorSystem, Props}

class MiActor extends Actor {
  def receive = {
    case "hola" => println("Hola desde un actor")
  }
}

object Main extends App {
  val system = ActorSystem("MiSistema")
  val actor = system.actorOf(Props[MiActor], name = "miActor")
  actor ! "hola"
}
```
 ***Ejemplo con Futures***
```scala
import scala.concurrent.ExecutionContext.Implicits.global
import scala.concurrent.Future

val miFuturo = Future {
  // Simular una tarea larga
  Thread.sleep(1000)
  42
}

miFuturo.onComplete {
  case Success(resultado) => println(s"Resultado: $resultado")
  case Failure(e) => println(s"Fallo: $e")
}

```

## Evitar Problemas Comunes en Programación Concurrente
## Go (Golang)
### _1. Data Race Condition:_
* Uso de canales para pasar datos entre goroutines en lugar de compartir memoria.
* Uso de la herramienta de detección de carreras de datos (go run -race).
### _2. Deadlock:_
* Diseñar cuidadosamente el uso de canales y evitar ciclos de espera circular.
* Usar select para manejar múltiples canales y evitar bloqueos.
### _3. Livelock:_
* Similar al deadlock, pero con goroutines que cambian de estado sin progresar.
* Implementar timeouts y condiciones de espera limitadas en los selectores de canales.
### _4. Resource Starvation:_
* Utilizar patrones de diseño que aseguren un uso justo de los recursos.
* Implementar límites y mecanismos de retroceso para gestionar la carga de trabajo.
### _5. Priority Inversion:_
* No es un problema común en Go debido a la naturaleza cooperativa de la planificación de goroutines.
* Diseñar sistemas donde las goroutines de alta prioridad no se vean obstaculizadas por las de baja prioridad.

## **Scala**
### _1. Data Race Condition:_
* Uso de synchronized y ReentrantLock para proteger secciones críticas.
* Uso de actores en Akka para encapsular estado mutable y evitar accesos concurrentes no controlados.
### _2. Deadlock:_
* Evitar bloqueos anidados y diseñar flujos de trabajo para minimizar la dependencia circular.
* Uso de tryLock con tiempos de espera para evitar bloqueos permanentes.
### _3. Livelock:_
* Implementar políticas de backoff y retry para evitar ciclos de reintentos continuos.
* Diseñar sistemas donde las operaciones de reintento tengan una lógica de espera exponencial o limitada.
### _4. Resource Starvation:_
* Uso de ExecutionContext y ThreadPoolExecutor para gestionar hilos de manera justa.
* Monitorear y ajustar las políticas de planificación de hilos para asegurar una distribución equitativa de los recursos.
### _5. Priority Inversion:_
* Uso de técnicas como la herencia de prioridad (Priority Inheritance) en sistemas con planificación de prioridad.
* Diseñar sistemas donde los actores de alta prioridad no se vean bloqueados por actores de baja prioridad.
## **Kotlin**
### _1. Data Race Condition:_
* Uso de @Synchronized y ReentrantLock para proteger secciones críticas.
* Uso de coroutines y Mutex para evitar accesos concurrentes no controlados.
### _2. Deadlock:_
* Evitar bloqueos anidados y diseñar flujos de trabajo para minimizar la dependencia circular.
* Uso de withTimeout en coroutines para evitar bloqueos permanentes.
### _3. Livelock:_
* Implementar políticas de backoff y retry para evitar ciclos de reintentos continuos.
* Diseñar sistemas donde las operaciones de reintento tengan una lógica de espera exponencial o limitada.
### _4. Resource Starvation:_
* Uso de Dispatchers para gestionar la distribución de coroutines de manera justa.
* Monitorear y ajustar las políticas de planificación de coroutines para asegurar una distribución equitativa de los recursos.
### _5. Priority Inversion:_
* Uso de técnicas como la herencia de prioridad (Priority Inheritance) en sistemas con planificación de prioridad.
* Diseñar sistemas donde las coroutines de alta prioridad no se vean bloqueadas por coroutines de baja prioridad.

## Bibliogrfias:
* https://github.com/renzodamgo/Concurrency-in-Go/blob/main/parcial.02/2.a.go
* Go Documentation - https://golang.org/doc/
* Go Documentation - Concurrency: https://golang.org/doc/effective_go.html#concurrency
* Go by Example - Goroutines: https://gobyexample.com/goroutines
* Go by Example - Channels: https://gobyexample.com/channels
* Futures and Promises in Scala Documentation: https://docs.scala-lang.org/overviews/core/futures.html
* Akka Documentation: https://doc.akka.io/docs/akka/current/
* Kotlin Documentation - Coroutines: https://kotlinlang.org/docs/coroutines-overview.html
* Kotlin Coroutines Guide: https://kotlinlang.org/docs/coroutines-guide.html
* Kotlin Programming - Concurrency Basics: https://play.kotlinlang.org/byExample/Advanced/01_Coroutines