# Modelos de Programación Concurrente en Go
## Introducción
En esta sección, exploraremos los modelos de programación concurrente utilizados en Go y compararemos sus similitudes y diferencias con el modelo basado en hilos utilizado en Java. También analizaremos cómo Go maneja problemas comunes en programación concurrente.
# Modelo de Concurrencia en Go
### Goroutines
En Go, las goroutines son una forma ligera de ejecutar funciones concurrentemente. Son más ligeras que los hilos en Java, lo que permite lanzar miles o incluso millones de goroutines en un solo programa sin un consumo significativo de memoria. Las goroutines son gestionadas por el runtime de Go, lo que permite una gestión eficiente y escalable de la concurrencia.

Para crear una goroutine, simplemente se antepone la palabra clave go a una llamada de función:

```go
go miFuncion()
```
### Canales
Los canales en Go se utilizan para la comunicación segura entre goroutines. Proveen una forma de enviar y recibir valores entre goroutines, lo que facilita la sincronización y evita el uso compartido inseguro de datos. Se pueden crear canales y enviar/recibir datos de la siguiente manera:

```go
ch := make(chan int)
ch <- 42
valor := <-ch
```
## Similitudes y Diferencias con el Modelo Basado en Hilos de Java
### Similitudes
1. **Concurrencia**: Ambos lenguajes permiten la ejecución concurrente de tareas.
2. **Sincronización**: Tanto Java como Go proporcionan mecanismos para sincronizar tareas concurrentes y evitar problemas de concurrencia.
### Diferencias
1. **Peso Ligero:** Las goroutines son mucho más ligeras en comparación con los hilos de Java, lo que permite una mayor cantidad de tareas concurrentes.
2. **Comunicación:** Go utiliza canales para la comunicación entre goroutines, mientras que en Java se suelen usar mecanismos como synchronized, wait(), notify(), notifyAll(), y otras clases de la biblioteca java.util.concurrent.
3. **Gestión de Concurrencia:** El runtime de Go gestiona la ejecución de goroutines, mientras que en Java, el desarrollador tiene más control sobre la creación y gestión de hilos.
# Intercambio de Datos y Trabajo Colaborativo en Otros Lenguajes
### Kotlin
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
### Scala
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
### 1. Data Race Condition:
* Uso de canales para pasar datos entre goroutines en lugar de compartir memoria.
* Uso de la herramienta de detección de carreras de datos (go run -race).
### 2. Deadlock:
* Diseñar cuidadosamente el uso de canales y evitar ciclos de espera circular.
* Usar select para manejar múltiples canales y evitar bloqueos.
### 3. Livelock:
* Similar al deadlock, pero con goroutines que cambian de estado sin progresar.
* Implementar timeouts y condiciones de espera limitadas en los selectores de canales.
### 4. Resource Starvation:
* Utilizar patrones de diseño que aseguren un uso justo de los recursos.
* Implementar límites y mecanismos de retroceso para gestionar la carga de trabajo.
### 5. Priority Inversion:
* No es un problema común en Go debido a la naturaleza cooperativa de la planificación de goroutines.
* Diseñar sistemas donde las goroutines de alta prioridad no se vean obstaculizadas por las de baja prioridad.

