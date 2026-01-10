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

# 2026-01-10

He estado estas navidades trabajando bastante en esto, aunque no he puesto nada en este log. He creado la biblioteca stdio.s, que contiene las funciones para salida estándar. La funcion puts() es la que permite imprimir una cadena en la consola. Para imprimir cada carácter se llama a putchar(), que está definida en los modulos io_*. Se ha hecho así porque la impresión de un carácter es lo más básico, y de lo que depende todo. Esta impresión de un carácter se puede hacer de diferentes maneras. Por un lado, en el RARs, se puede usar el servicio PRINT_CHAR. Pero por otro lado, se puede utilizar la E/S a bajo nivel (una uart, también en el RARs)

En el proyecto bien se pone el fichero io_rars_os.s o io_rars_uart.s. Pero el resto de funciones de alto nivel no cambian, ya que sólo están basadas en llamar a putchar()

He creado todas las funciones para imprimir diferentes cosas en una cadena:

* sprint(): Imprimir una cadena
* sprint_char(): Imprimir un carácter
* sprint_unary(): Imprimir numero en unario
* sprint_bin(): Imprimir numero en binario
* sprint_oct(): Imprimir numero en octal
* sprint_hex(): Imprimir numero en hexadecimal
* sprint_uint(): Imprimir un entero sin signo en decimal

Las implementaciones de las funciones para imprmir numeros están basadas en la idea de primero pasar a BCD y luego convirlots a caracteres para su impresión

Para la impresión en decimal se utiliza el algoritmo Doubble Dabble: https://en.wikipedia.org/wiki/Double_dabble
El mecanismos es similar. A partir del numero binario se obtienen su digitos BCD, que luego se convierten a caracter y se imprimen

Lo interesante de este enfoque BCD es que me sirve también para trabjar con los displays de 7 segmentos, y también es una implementación que se puede llevar a hardware

He aprovechado también para hacer pruebas unitarias de todas las funciones. Para ejecutar los tests hay que hacer el siguiente comando:

```bash
java -jar rars1_6.jar  ./test-stdio.s stdio.s unittest.s io_rars_os.s
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/JANEL-RV/Monitor$ java -jar rars1_6.jar  ./test-stdio.s stdio.s unittest.s io_rars_os.s
RARS 1.6  Copyright 2003-2019 Pete Sanderson and Kenneth Vollmar

----- SPRINT()--------
> TEST 1....OK!
> TEST 2....OK!
> TEST 3....OK!
----- SPRINT_CHAR()------
> TEST 4....OK!
> TEST 5....OK!
> TEST 6....OK!
> TEST 7....OK!
----- SPRINT_UNARY()-----
> TEST 8....OK!
> TEST 9....OK!
> TEST 10....OK!
> TEST 11....OK!
> TEST 12....OK!
> TEST 13....OK!
----- SPRINT_BCD_DIGIT()-----
> TEST 14....OK!
> TEST 15....OK!
> TEST 16....OK!
> TEST 17....OK!
> TEST 18....OK!
> TEST 19....OK!
> TEST 20....OK!
> TEST 21....OK!
----- BCD_COPY() ------
> TEST 22....OK!
> TEST 23....OK!
> TEST 24....OK!
> TEST 25....OK!
> TEST 26....OK!
> TEST 27....OK!
> TEST 28....OK!
> TEST 29....OK!
> TEST 30....OK!
----- SPRINT_BIN() ------
> TEST 31....OK!
> TEST 32....OK!
> TEST 33....OK!
> TEST 34....OK!
> TEST 35....OK!
> TEST 36....OK!
> TEST 37....OK!
> TEST 38....OK!
> TEST 39....OK!
> TEST 40....OK!
> TEST 41....OK!
> TEST 42....OK!
> TEST 43....OK!
> TEST 44....OK!
> TEST 45....OK!
> TEST 46....OK!
> TEST 47....OK!
> TEST 48....OK!
> TEST 49....OK!
> TEST 50....OK!
> TEST 51....OK!
> TEST 52....OK!
> TEST 53....OK!
> TEST 54....OK!
> TEST 55....OK!
> TEST 56....OK!
> TEST 57....OK!
> TEST 58....OK!
> TEST 59....OK!
> TEST 60....OK!
> TEST 61....OK!
> TEST 62....OK!
> TEST 63....OK!
----- SPRINT_OCT() ------
> TEST 64....OK!
> TEST 65....OK!
> TEST 66....OK!
> TEST 67....OK!
> TEST 68....OK!
> TEST 69....OK!
----- SPRINT_HEX() ------
> TEST 70....OK!
> TEST 71....OK!
> TEST 72....OK!
> TEST 73....OK!
> TEST 74....OK!
> TEST 75....OK!
> TEST 76....OK!
> TEST 77....OK!
----- SPRINT_UINT() ------
> TEST 78....OK!
> TEST 79....OK!
> TEST 80....OK!
> TEST 81....OK!
> TEST 82....OK!
> TEST 83....OK!
> TEST 84....OK!
> TEST 85....OK!
> TEST 86....OK!
> TEST 87....OK!
> TEST 88....OK!
> TEST 89....OK!
> TEST 90....OK!
> TEST 91....OK!
> TEST 92....OK!
> TEST 93....OK!
> TEST 94....OK!
> TEST 95....OK!
> TEST 96....OK!
> TEST 97....OK!
> TEST 98....OK!
> TEST 99....OK!
> TEST 100....OK!
> TEST 101....OK!
> TEST 102....OK!
> TEST 103....OK!
> TEST 104....OK!
> TEST 105....OK!
> TEST 106....OK!
> TEST 107....OK!
> TEST 108....OK!
> TEST 109....OK!
> TEST 110....OK!
> TEST 111....OK!
> TEST 112....OK!
> TEST 113....OK!
> TEST 114....OK!
> TEST 115....OK!
> TEST 116....OK!
> TEST 117....OK!
> TEST 118....OK!
> TEST 119....OK!

obijuan@JANEL:~/Develop/JANEL-RV/Monitor$ 
```

También se han creado ejemplos del uso de las funciones. Cada ejemplo tiene dos versiones, una directa y otra con macros. Por ejemplo, en el fichero `ex-06-bin-macros.s` se imprimen numeros en binario. Se prueba así:

```bash
java -jar rars1_6.jar  ./ex-06-bin-macros.s stdio.s io_rars_os.s 
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/JANEL-RV/Monitor$ java -jar rars1_6.jar  ./ex-06-bin-macros.s stdio.s io_rars_os.s 
RARS 1.6  Copyright 2003-2019 Pete Sanderson and Kenneth Vollmar

Numeros binarios: 
0
1
Bin: 10000000
Binario: 1000000010000000<-----
00
01
10
11
000
001
010
011
100
101
110
111
0101010101010101
1010101010101010
11001010111111101011101011001010
11111111111111111111111111111111

--------> io_rars_os: EXIT

obijuan@JANEL:~/Develop/JANEL-RV/Monitor$
```

Cosas que quedan por hacer: TODO:

* Crear las funciones para imprimir numeros directamente en la consola. Se hace en dos fases, primero se imprime en una cadena, y luego esta cadena se envía a la consola
* Implementación a bajo nivel de getch() --> en io. Una implementación basada en el sistema operativo y la otra en la uart


