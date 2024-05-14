La programación concurrente en Kotlin se realiza a través de los **Threads** y existen 3 formas de hacer uso de los mismos:
## Mediante el constructor de la clase Thread
Se puede ejecutar código directamente dentro del constructor de la clase Thread mediante una expresión lambda de Kotlin para posteriormente iniciar la ejecución del hilo.

```kotlin
for (i in 1 until  5) {
        Thread {
            println("Hilo: " + Thread.currentThread().name)
        }.start()
    }
```

**Salida:**
<br>
```
Hilo: Thread-0
Hilo: Thread-4
Hilo: Thread-1
Hilo: Thread-2
Hilo: Thread-3
```

## Mediante una clase que hereda de Thread
Se pueden usar hilos en clases que hereden de la clase _Thread()_ sobreescribiendo el método _run_ de la clase:
```kotlin
class PruebaHilo: Thread() {

    override fun run() {
        println("Ejecutando hilo: " + Thread.currentThread().name)
    }
}
```

**Main:**
```kotlin
fun main() {
    for (i in 1 until 5) {
        val h = PruebaHilo()
        h.start()
    }
}
```

**Salida:**
```
Ejecutando hilo: Thread-0
Ejecutando hilo: Thread-1
Ejecutando hilo: Thread-2
Ejecutando hilo: Thread-3
```

## Mediante la interfaz Runnable
Funciona de manera muy similar a heredar la clase _Thread()_, la diferencia es que al implementar una interfaz la clase puede ser hija de otra clase y a su vez almacenar el método _run_ para ejecutar código para un hilo:

```kotlin
class PruebaHilo: Runnable {

    override fun run() {
        println("Ejecutando hilo: " + Thread.currentThread().name)
    }
}
```

**Main:**
<br>
La clase que hereda _Runnable_ debe ser enviada como parámetro a un objeto del tipo _Thread()_ que contiene el método `.start()` para iniciar el hilo.
```kotlin
fun main() {
    for (i in 1 until 5) {
        val clase = PruebaHilo()
        val hilo = Thread(clase)
        hilo.start()
    }
}
```

**Salida:**
```
Ejecutando hilo: Thread-0
Ejecutando hilo: Thread-1
Ejecutando hilo: Thread-2
Ejecutando hilo: Thread-3
```