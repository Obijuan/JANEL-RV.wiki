# 2025-10-18

Comienzo el proyecto. Empiezo con la implementación de un desensamblador en python

# 2025-10-30

La primera versión del desensamblador está lista. Todavía no hay documentación ni instrucciones

# 2025-11-12

Dentro de este proyecto voy a meter también un programa monitor para RISC-V, que tenga distintas cosas: volcado de memoria, lectura de comandos, desensamblado... Lo voy a meter en la carpeta Monitor

Voy a comenzar con un desensamblador en ensamblador del riscv. Comienzo con el RARs 1.6. La idea es crear todas las funciones básicas necesarias, para luego llevarlo a otras plataformas: FPGA, raspberry pi pico2, esp32...

Pensando en el tren, he visto que hay que comenzar por implementar funciones sencillas de manejo de cadenas. Voy a comenzar por **sprint**, para imprimir en una cadena. En realidad es una función para copiar de una cadena fuente a una destino

* sprint(dst, src) --> Copiar de la cadena fuente a la destino. La destino se deja en a0, como primer argumento para poder enlazarlas. La función devuelve por a0 el final de la cadena destino. Esto permitiría hacer algo como:

```asm
sprint(a0, "Hola")
sprint(a0, "k ase")
```
y así las puedo ir enlazando... y no sólo impresión de cadenas sino números.... ansi.... etc... Voy a investigar por ese lado a ver a donde llego

ok... Ya tengo una primera versión de la funcion sprint(). Funciona muy bien

