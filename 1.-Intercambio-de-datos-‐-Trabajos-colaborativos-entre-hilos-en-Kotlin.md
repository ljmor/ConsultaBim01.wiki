En Kotlin, existen varias técnicas y formas para que los hilos intercambien datos y realicen trabajos colaborativos. Aquí hay dos ejemplos de como se puede compartir información entre hilos:

## Variables compartidas
Se puede compartir una misma variable entre dos o más hilos para trabajar conjuntamente con esa información, sin embargo el código en donde se comparte la variable debe anidarse dentro de un método con `synchronized` para evitar problemas de **data race**:

   ```kotlin
   class PruebaVarCompartida {
    private var count = 0

    @Synchronized
    fun incrementCount() {
        count++
    }

    fun getCount(): Int {
        return count
    }
}
   ```

**Main:**
```kotlin
fun main() {

    val compartida = PruebaVarCompartida()

    for (i in 1 until  11) {
        Thread {
            compartida.incrementCount()
            println("Hilo ${Thread.currentThread().name} - Count: ${compartida.getCount()}")
        }.start()
    }
}
```

**Salida:**
```
Hilo Thread-1 - Count: 1
Hilo Thread-0 - Count: 2
Hilo Thread-2 - Count: 3
Hilo Thread-3 - Count: 4
Hilo Thread-4 - Count: 5
Hilo Thread-5 - Count: 6
Hilo Thread-6 - Count: 7
Hilo Thread-7 - Count: 8
Hilo Thread-8 - Count: 9
Hilo Thread-9 - Count: 10
```

## Colas concurrentes
Se pueden utilizar colas concurrentes (`ArrayBlockingQueue`) para que los hilos compartan datos de forma segura. Un hilo agrega elementos a la cola y otros hilos los consumen.

   ```kotlin
fun main() {

    // Cola concurrente
    val cola = ArrayBlockingQueue<Int>(10)

    // Hilos productores
    for (i in 1..10) {
        Thread {
            cola.put(i)
            println("Producido: $i")
        }.start()
    }

    // Hilos consumidores
    for (i in 1..10) {
        Thread {
            val valor = cola.take()
            println("Consumido: $valor")
        }.start()
    }
   ```
**Salida:**
```
Producido: 1
Producido: 8
Producido: 4
Producido: 6
Producido: 2
Consumido: 4
Producido: 9
Producido: 10
Consumido: 6
Consumido: 1
Consumido: 2
Consumido: 8
Consumido: 9
Consumido: 10
Producido: 3
Consumido: 3
Producido: 7
Producido: 5
Consumido: 7
Consumido: 5
```

## Uso de join
Los hilos en Kotlin poseen un método llamado `join()` que permite que un hilo espere hasta que el resto de hilos completen su ejecución para proseguir con la ejecución del programa:
```kotlin
fun main() {

    val hilo1 = Thread {
        println("Hilo 1 iniciado")
        Thread.sleep(3000) // Simulando una tarea larga
        println("Hilo 1 finalizado")
    }

    val hilo2 = Thread {
        println("Hilo 2 iniciado")
        Thread.sleep(2000) // Simulando una tarea larga
        println("Hilo 2 finalizado")
    }

    hilo1.start()
    hilo2.start()

    // Esperar a que los hilos finalicen
    hilo1.join()
    hilo2.join()

    println("Hilos finalizados, continuando con el programa principal")
}
```

**Salida con join:**
```
Hilo 1 iniciado
Hilo 2 iniciado
Hilo 2 finalizado
Hilo 1 finalizado
Hilos finalizados, continuando con el programa principal
``` 

**Salida sin join:**
```
Hilo 1 iniciado
Hilos finalizados, continuando con el programa principal
Hilo 2 iniciado
Hilo 2 finalizado
Hilo 1 finalizado
``` 