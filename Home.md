# WIKI del curso 2021/2022 Sensores y actuadores.

## Practica 3
En esta práctica vimos el uso de las **interrupciones**. Estas se pueden hacer de dos formas:
```python
GPIO.wait_for_edge()
GPIO.add_event_detect()
```
Pero los códigos que las utilizan se pueden mejorar con el uso de los hilos, los threads, los cuales veremos en la práctica 4.

## Práctica 4
En esta práctica, implemetaremos los tres programas realizados en la práctica 3, sinInterrupciones.py, InterrupcionesEdge.py e InterrupcionesEvent.py, pero esta vez utilizando hilos.

El constructor para los hilos es el siguiente:
```python
hilo1 = threading.Thread(target=tarea, args=(pulsadorrojoGPIO, callbackBotonPulsado))
hilo1.start()
```
De está forma puedes crear el número de hilos que quieras, pero a la hora de realizarlos, te topas con problemas para el wait_for_edge, debido a que solamente hay un testigo, por lo que al realizar dos hilos que llaman al wait_for_edge da un error. La siguiente solución que se intentó fue creando dos objetos distintos, cada uno con su clase, su run y su tarea, pero aunque en otros lenguajes de programación si funciona, debido a que de esta forma deberias tener dos testigos, uno para cada objeto, en python sigue dando el mismo error (a dia de hoy no sabemos el por que de este error en este caso).

Debido a estos errores, solo queda una solución, utilizar dos programas distintos, uno para cada pulsador, con sus hilos correspondientes y ejecutarlos desde dos terminales distintos, de esta forma nos aseguramos de que corren por separado, por lo que cada uno tendrá su propio testigo.

Para los otros dos tipos de programas, no surgen problemas.

## Práctica 5

El objetivo de esta práctica es obtener la velocidad angular (en rpm) del encoder incremental que construiremos mediante un optointerruptor y un disco con muescas que fabricaremos de forma casera.

Es de vital importancia realizar un divisor de voltaje, debido a que los GPIO input funcionan a 3,3 voltios, y sin este divisor, les llegaría 5 voltios, y se quemaría la placa. Para realizar este divisor, hemos utilizado las 3 resistencias de 10K, conectadas en serie.

El programa es muy sencillo, consiste en medir las veces que el sensor detecta una muesca en el disco casero durante 10 segundos, y sabiendo el número de muescas que tiene en una vuelta, multiplicar el número detectado por seis (10*6 = 60 segundos = 1 minuto), y dividir entre el número de muescas de una vuelta completa, en mi caso 17.

Se utiliza el método sin interrupciones, decisión explicada detenidamente en el readme de la práctica.

[Vídeo funcionamiento](https://urjc-my.sharepoint.com/:v:/g/personal/r_montes_2020_alumnos_urjc_es/EWoSdlLW2PRApaEJGG1jNvoBnfVnvz07UTc6DPZE9XXnuw?e=CZxtoa)

