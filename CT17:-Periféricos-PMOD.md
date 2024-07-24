![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Portada/Portada.png)  

# Descripción

Descripción de periféricos PMOD, documentación y ejemplos de uso en diferentes placas. Adaptador PMOD para la Alhambra-II

* **Icestudio**: Todos los ejemplos se han probado con **Icestudio-0.12**. Usa esta versión o superior  
* **Ejemplos**: Todos los **ejemplos** de este cuaderno técnico están accesibles en [su repositorio en github](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/tree/master/wiki/CT17-PMODs/Ejemplos) 


# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Interfaz PMOD](#interfaz-pmod)  
  * [Terminología](#terminolog%C3%ADa)  
  * [Tipos de conectores](#tipos-de-conectores-para-pmods)  
    * [Interfaz de 6 pines](#interfaz-de-6-pines)  
    * [Interfaz de 12 pines](#interfaz-de-12-pines)  
* [Algunos PMODs](#algunos-pmods)  
  * [Digilent PMOD 8LD: 8 Leds](#digilent-pmod-8ld-8-leds)  
    * [Ejemplo 1: Patrón 0xAA en los LEDs](#ejemplo-1-patr%C3%B3n-0xaa-en-leds)  
  * [Icebreaker Dip Switch: 8 switches](#icebreaker-dip-switch-8-switches)  
    * [Ejemplo 2: Mostrar los switches en los LEDs](#ejemplo-2-mostrar-los-switches-en-los-leds)   
  * [Icebreaker: PMOD de Test](#icebreaker-pmod-de-test)  
    * [Ejemplo 3: Botones en LEDs](#ejemplo-3-botones-en-leds)  
  * [Icebreaker: Dos displays de 7 segmentos](#icebreaker-dos-displays-de-7-segmentos)   
    * [Ejemplo 4: Encender todos los segmentos de un display](#ejemplo-4-encender-todos-los-segmentos-de-un-display)  
    * [Ejemplo 5: Mostrando un número en cada display (Modo manual)](#ejemplo-5-mostrando-un-n%C3%BAmero-en-cada-display-modo-manual)  
    * [Ejemplo 6: Mostrando un número de dos dígitos (Modo automático)](#ejemplo-6-mostrando-un-n%C3%BAmero-de-dos-d%C3%ADgitos-modo-autom%C3%A1tico)  
  * [PMOD-Audio](#pmod-audio)  
    * [Ejemplo 7: Pitido de 100Hz con pulsador](#ejemplo-7-pitido-de-100hz-con-pulsador)  
  * [QQSPI PSRAM Pmod (32MB)](#qqspi-psram-pmod-32mb)  
    * [Ejemplo 8: Lectura del identificador de la memoria](#ejemplo-8-lectura-del-identificador-de-la-memoria)  
* [Placas FPGA con conexión directa de PMOD](#placas-fpga-con-conexi%C3%B3n-directa-de-pmod)  
  * [Icestick](#icestick)  
    * [Ejemplo 9: Animación en los LEDs](#ejemplo-9-animaci%C3%B3n-en-los-leds)  
    * [Ejemplo 10: Switches en LEDs](#ejemplo-10-switches-en-leds)  
    * [Ejemplo 11: Botones en LEDs](#ejemplo-11-botones-en-leds)  
    * [Ejemplo 12: Displays de 7 segmentos](#ejemplo-12-displays-de-7-segmentos)  
    * [Ejemplo 13: Sirena](#ejemplo-13-sirena)  
    * [Ejemplo 14: QQSPI RAM](#ejemplo-14-qqspi-ram)  
  * [Icebreaker](#icebreaker)  
  * [Nandland Go-Board](#nandland-go-board)  
    * [Ejemplo 15: Animación en los LEDs](#ejemplo-15-animaci%C3%B3n-en-los-leds)  
    * [Ejemplo 16: Switches en LEDs](#ejemplo-16-switches-en-leds)  
    * [Ejemplo 17: Botones en LEDs](#ejemplo-17-botones-en-leds)  
    * [Ejemplo 18: Displays de 7 segmentos](#ejemplo-18-displays-de-7-segmentos)  
    * [Ejemplo 19: Sirena](#ejemplo-19-sirena)  
    * [Ejemplo 20: QQSPI-RAM](#ejemplo-20-qqspi-ram)  
  * [Icesugar](#icesugar)  
    * [Ejemplo 21: Animación en los LEDs](#ejemplo-21-animaci%C3%B3n-en-los-leds)  
    * [Ejemplo 22: Switches y botones en LEDs](#ejemplo-22-switches-y-botones-en-leds)  
    * [Ejemplo 23: QQSPI-RAM y Display de 7 segmentos](#ejemplo-23-qqspi-ram-y-display-de-7-segmentos)  
    * [Ejemplo 24: Sirena](#ejemplo-24-sirena)  
  * [Radiona ULX3S-12F](#radiona-ulx3s-12f)  
    * [Pinout PMOD1 y PMOD2](#pinout-pmod1-y-pmod2)  
    * [Pinout PMOD3 y PMOD4](#pinout-pmod3-y-pmod4)  
    * [Ejemplo 25: Animación en los LEDs](#ejemplo-25-animaci%C3%B3n-en-los-leds)  
    * [Ejemplo 26: Switches y botones en LEDs](#ejemplo-26-switches-y-botones-en-leds)  
    * [Ejemplo 27: Display de 7 segmentos y Audio](#ejemplo-27-display-de-7-segmentos-y-audio)  
  * [MyStorm BlackIce](#mystorm-blackice)  
    * [Pinout: PMOD12, PMOD34 y PMOD56](#pinout-pmod12-pmod34-y-pmod56)  
    * [Pinout: PMOD78, PMOD910 y PMOD1112](#pinout-pmod78-pmod910-y-pmod1112)  
    * [Pinout: PMOD13 y PMOD14](#pinout-pmod13-y-pmod14)  
    * [Tabla resumen](#tabla-resumen)  
    * [Ejemplo 28: Animación en los LEDs](#ejemplo-28-animaci%C3%B3n-en-los-leds)  
    * [Ejemplo 29: Switches y boones en LEDs](#ejemplo-29-switches-y-botones-en-leds)    
    * [Ejemplo 30: Display de 7 segmentos y audio](#ejemplo-30-display-de-7-segmentos-y-audio)  
    * [Ejemplo 31: QQSPI-RAM](#ejemplo-31-qqspi-ram)  
* [Conexión de placas PMOD a la Alhambra-II](#conexi%C3%B3n-de-placas-pmod-en-la-alhambra-ii)  
  * [Adaptador PMOD para Alhambra-II: AP-PMOD](#adaptador-pmod-para-alhambra-ii-ap-pmod)  
  * [Pinout](#pinout)  
  * [Construcción del prototipo 1](#construcci%C3%B3n-del-prototipo-1)  
  * [Ejemplo 32: Animación en los LEDs](#ejemplo-32-animaci%C3%B3n-en-los-leds)  
  * [Ejemplo 33: Switches en LEDs](#ejemplo-33-switches-en-leds)  
  * [Ejemplo 34: Botones en LEDs](#ejemplo-34-botones-en-leds)  
  * [Ejemplo 35: Displays de 7 segmentos](#ejemplo-35-displays-de-7-segmentos)  
  * [Ejemplo 36: Sirena](#ejemplo-36-sirena)  
* [Conclusiones](#conclusiones)  
* [Autor](#autor)  
* [Licencia](#licencia)  
* [Enlaces](#enlaces) 


# Introducción

Para **conectar placas periféricas sencillas** a nuestra FPGA podemos utilizar **cables dupont** (los vimos en el [cuaderno técnico 16](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.16:-Conexi%C3%B3n-de-LEDs-en-la-Alhambra-II.-Placa-AP%E2%80%90LED8%E2%80%90THT)), para unir los pines de ambas placas, o para conectar directamente componentes discretos pinchados en una **breadboard**. Esto nos permite conectar fácilmente LEDs, pantallas LCDs, displays de 7 segmentos, etc.

En este ejemplo vemos cómo está conectada una placa con **4 pulsadores** a los pines `D0-D3` de la Alhambra-II, utilizando **5 cables dupont hembra-hembra** (4 para los pulsadores y 1 para GND)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Intro-01.svg)  

Sin embargo, aunque esta conexión es muy sencilla, **nos podemos confundir** al conectar los cables. O puede ocurrir que **algún cable se suelte** o que haga mal contacto. O que queramos **probarlo en otra placa**, por lo que hay que desconectar todo y conectarlo en la nueva placa.

En estos casos nos interesa que la placa periférica **se conecte directamente** a nuestra FPGA, sin necesidad de clables. Un ejemplo es la [placa AP-LED8-THT](https://github.com/FPGAwars/AP-LED8-THT) que está diseñada para **conectarse directamente** a la **Alhambra-II**, y facilitar muchísimo las pruebas

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Intro-02.svg)  

Sin embargo, esto presenta **otro problema**. Cada fabricante define su propio conector y sólo se puede usar con sus propias placas. Lo ideal sería tener una **INTERFAZ UNIVERSAL** que permita, dentro de lo posible, utilizar una **misma placa periférica** para diferenes FPGAs

Ese es el objeto de la **INTERFAZ PMOD**: **P**eripheral **MOD**ules. Es un **estándar abierto** para construir placas periféricas, con pocos pines de datos y baja velocidad, que se pueda conectar a diferentes placas de FPGAs

# Interfaz PMOD

La **especifición oficial del PMOD** está disponible en este documento PDF: [pmod-interface-specification-1_3_1.pdf](https://digilent.com/reference/_media/reference/pmod/pmod-interface-specification-1_3_1.pdf). En él se definen todos los tipos de conector a usar, las dimensiones, la disposición de los pines (pinout), etc.

En este cuaderno técnico lo resumiremos y presentaremos **las ideas más imporantes** 

## Terminología

Partimos de una **placa principal** con una FPGA, a la que llamaremos **placa base**. Queremos conectarle diferentes **periféricos**, que denominaremos **PMODs**

La conexión se realiza a través de **2 conectores**, uno en la placa base y otro en el PDMO. El conector de la placa base es **HEMBRA** mientras que el conector del PMOD es **MACHO**

En esta foto se tiene la placa base Nandland **go-board** que tiene un **conector hembra** en su derecha, y una **placa periférica de 8 LEDs**, que tiene un **conector macho**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMOD-01.svg)  

En esta otra figura está la placa periférica **conectada** a la go-board

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMOD-02.svg)  

La idea que hay detrás de todo esto es que los **PMODS** se puedan utilizar desde diferentes placas bases. Así por ejemplo, un PMOD de 8 leds lo podemos usar con la placa Icestick, o bien con la NandLand Go-board.  El mismo PMOD lo **reutilizamos** entre dos placas diferentes:

En esta foto vemos el PMOD anterior conectado a una **placa icestick**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMOD-03.svg)  

Y en esta otra foto está conectado a una **placa icebreaker**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMOD-04.svg)  

Esta es la clave: el mismo periférico puede conectarse a diferentes placas, gracias a que la interfaz es abierta

## Tipos de conectores para PMODs

En el estándar de PMOD se definen **dos interfaces**: una formada por conectores de **6 pines** y la otra de **12 pines**. El conector de la placa base SIEMPRE es una **HEMBRA**, mientras que el conector del periférico (PMOD) siempre es **MACHO**

### Interfaz de 6 pines

Esta es la **interfaz mínima**. Consta sólo de **6 pines**, de los cuales uno es **GND**, otro **VCC** y los 4 pines restantes para datos. Se numeran desde el 1 hasta el 6. El **pin 5** SIEMPRE es **GND**, y el **6** SIEMPRE es **VCC**

| Pin | Descripcion |
|-----|-------------|
|  1  |  Dato       |
|  2  |  Dato       |
|  3  |  Dato       |
|  4  |  Dato       |
|  **5**  |  **GND**        |
|  **6**  |  **VCC**        | 

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMOD-05-Int-06-1.svg)  

La numeración de los conectores de la placa base y el periférico tienen **SIMETRIA DE ESPEJO**. Esto es así para que al conectarse queden unidos los pines con el mismo número

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMOD-06-Int-06-2.svg)  

En esta figura se resume el pinout de los conectores PMOD de 6 vías

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMOD-07-Int-06-3.svg)  

### Interfaz de 12 pines

Esta es la interfaz **más común**. Consta de **12 pines** divididos en **dos filas de 6 pines** (2x6), una encima de la otra. La fila superior es similar a la interfaz de 6, con la misma numeración: **Pines 1-4 de datos**, **Pin 5** es **GND** y **Pin 6** es **VCC**

En la segunda fila los **pines 7-10** son de **datos**, el **Pin 11** es **GND** y el **Pin 12** de **VCC**

| Pin | Descripcion | Pin | Descripcion |
|-----|-------------|-----|-------------|
|  1  |  Dato       |  7  | Dato        |
|  2  |  Dato       |  8  | Dato        |
|  3  |  Dato       |  9  | Dato        |
|  4  |  Dato       | 10  | Dato        |
|  **5**  |  **GND** | **11** | **GND**     |
|  **6**  |  **VCC** | **12** | **VCC**     |

En esta interfaz en total hay **8 pines de datos**, dos de GND y dos de VCC. La idea es que ambas filas pueden ser independientes, y son compatibles con interfaces de 6 vías. Es decir, que el interfaz de 12 pines se puede ver en realidad como **2 interfaces de 6 pines apilados** (y se podrían usar de manera independiente)

Los pines **5** y **11** SIEMPRE son de **GND**. Los pines **6** y **12** SIEMPRE son de **VCC**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMOD-08-Int-12-1.svg)  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMOD-09-Int-12-2.svg)  

La numeración de los conectores de la placa base y el periférico tienen **SIMETRIA DE ESPEJO**. Esto es así para que al conectarse queden unidos los pines con el mismo número

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMOD-10-Int-12-3.svg)  

En esta figura se resume el pinout de los conectores PMOD de 12 vías

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMOD-11-Int-12-4.svg)  

# Algunos PMODs

En esta sección se muestran algunos módulos PMODs, mostrando sus detalles y haciendo circuitos de ejemplo de conexión a la placa **IceBreaker**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-00-placas.png)  

## Digilent PMOD 8LD: 8 LEDs

La placa [PMOD 8LD](https://digilent.com/reference/pmod/pmod8ld/start) de Digilent tiene 8 LEDs verdes. Utiliza una interfaz de 12 pines (2x06)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-01-8LDs.png)  

Este es su pinout:

| PMOD pin | Señal       | PMOD pin |  Señal |
|----------|-------------|----------|--------|
| 1        | LD0: LED 0  | 7        | LD4: LED 4 |
| 2        | LD1: LED 1  | 8        | LD5: LED 5 |
| 3        | LD2: LED 2  | 9        | LD6: LED 6 |
| 4        | LD3: LED 3  | 10       | LD7: LED 7 |
| 5        | GND         | 11       | GND  |
| 6        | VCC         | 12       | VCC  |

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-02-8LDs.svg)  

En esta foto se muestra el **PMOD 8LD** conectado a la **placa Icebreaker** (al conector PMOD1A)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-03-8LDs.svg)  

### Ejemplo 1: Patrón 0xAA en LEDs

Este es el circuito para probar la placa PMOD 8LD en la icebreaker: se muestra el patrón 0xAA (10101010) en los LEDs  
Los LEDs se activan mediante **Lógica positiva** por lo que basta con enviar el valor 0xAA directamente:

([Ej-01-8LD-icebreaker.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-01-8LD-icebreaker.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-04-8LDs-Ej1.png)  

Y esto es lo que se muestra en los LEDs:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-05-8LDs-Ej-01.svg)  

## Icebreaker DIP Switch: 8 switches

La placa [PMOD DIP-Switch](https://docs.icebreaker-fpga.org/hardware/pmod/dip-switch/) de 1BitSqueare tiene **8 micro Switches**. Utiliza una interfaz de 12 pines (2x06)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-06-8Dip-sw.png)  

Este es su pinout:

| PMOD pin | Señal | PMOD pin | Señal |
|----------|-------|----------|-------|
| 1        | SW1   | 7        | SW5   |
| 2        | SW2   | 8        | SW6   |
| 3        | SW3   | 9        | SW7   |
| 4        | SW4   | 10       | SW8   |
| 5        | GND   | 11       | GND   |
| 6        | VCC   | 12       | VCC   |

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-06-8Dip-sw.svg)  

En esta foto se muestra el **PMOD Switch-Dip** conectado a la **placa Icebreaker** (al conector PMOD1B)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-07-8Dip-sw.svg) 

### Ejemplo 2: Mostrar los switches en los LEDs

Circuito de prueba del PMOD DIP-SWITCHES. Está conectado al **PMOD1B** de la Icebreaker. El estado de los switches se muestra directamente en los 8 leds del PMOD 8LDs, que se encuentra conectado al conector PMOD1A

([Ej-02-DIP-Switch-icebreaker.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-02-DIP-Switch-icebreaker.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-08-8Dip-sw.png)  

Este es el resultado. En los switches se ha metido el valor `11100011`, que es justo lo que se muestra en los LEDs:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-09-8Dip-sw-leds.svg)  

## Icebreaker: PMOD de Test

La placa **icebreaker** viene por defecto con un **PMOD de test**, integrado en la propia placa, en la parte de la derecha. Dispone de **3 pulsadores** (B1, B2, B3) y **5 LEDs** (L1, L2, L3, L4, L5)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-10-icebreaker-test.svg)  

Opcionalmente este PMOD se puede **separar del PCB principal** (partiendo la icebreaker como si fuese una galleta), obteniendo la **placa base icebreaker** por un lado y el **PMOD de test** por otro. Hay que **soldar** el **conector hembra** a la icebreaker y el **macho** a al **PMOD de test**. Este es el resultado:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-11-icebreaker-test.svg)  

Este es el aspecto del **PMOD de test**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-12-icebreaker-test.svg)  

El **LED 1** (L1) es **rojo**, y el resto de LEDs **verdes** (L2, L3, L4 y L5)

La ventaja de tener el PMOD de Test separado es que se puede usar como cualquier otro PMOD, y conectarlo a cualquier otra placa que tenga interfaces PMOD

Este es su **pinout**:

| PMOD pin | Señal | PMOD pin | Señal |
|----------|-------|----------|-------|
| 1        | L2    | 7        | L1    |
| 2        | L3    | 8        | L4    |
| 3        | L5    | 9        | B1    |
| 4        | B2    | 10       | B3    |
| 5        | GND   | 11       | GND   |
| 6        | VCC   | 12       | VCC   |

### Ejemplo 3: Botones en LEDs

En este ejemplo se encienden los LEDs **L1** (rojo) y **L5** (verde). Los botones **B1**, **B2** y **B3** controlan los LEDs **L2**, **L3** y **L4** respectivamente

([Ej-03-Test-Button-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-03-Test-Button-LEDs.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-13-icebreaker-test.png)  

Este es el escenario, una vez cargado el circuito y sin ningún botón apretado:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-14-icebreaker-test.png)  

El LED L1 (rojo) y el L5 (verde) están encenidos. El resto están apagados porque no hay ningún botón pulsado

En este **vídeo** de youtube se muestra el funcionamiento cuando se aprietan los botones:

[![Click to see the youtube video](http://img.youtube.com/vi/KBdv5xJ-sAg/0.jpg)](https://www.youtube.com/watch?v=KBdv5xJ-sAg)


## Icebreaker: Dos Displays de 7 segmentos

La placa [7segment](https://1bitsquared.com/products/pmod-7-segment-display)  de 1bitsqueared dispone de 2 displays de 7 segmentos. Utiliza una interfaz de 12 pines (2x06)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-15-icebreaker-7seg.png)  
  
Los displays de 7 segmentos son de **cátodo común**, por lo que trabaja en **lógica negativa** (1=Segmento apagado. 0: Segmento encendido). La señal **CAT** es la que selecciona qué display usar:
  * CAT = 1: Display derecho
  * CAT = 0: Display izquiedo

Este es su **pinout**:

| PMOD pin | Señal           | PMOD pin |  Señal |
|----------|-----------------|----------|--------|
| 1        | Segmento A (AA) | 7        | Segmento E (AE) |
| 2        | Segmento B (AB) | 8        | Segmento F (AF) |
| 3        | Segmento C (AC) | 9        | Segmento G (AG) |
| 4        | Segmento D (AD) | 10       | Selección de display (CAT) |
| 5        | GND             | 11       | GND  |
| 6        | VCC             | 12       | VCC  |

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-16-icebreaker-7seg.svg)  

Esta es la **denominación** de los segmentos:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-17-icebreaker-7seg.svg)  

### Ejemplo 4: Encender todos los segmentos de un display

En este ejemplo se comprueban todos los segmentos de uno de los displays. Se encienden **todos los segmentos** del display seleccionado. La selección se hace con el **botón 1** (Del PMOD2, el que está integrado en la Icebreaker)

([Ej-04-7Seg-lamp-test.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-04-7Seg-lamp-test.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-18-icebreaker-7seg.png)  

Este es el resultado, cuando no está apretado el botón 1. **Todos los segmentos del display izquierdo** están encendidos

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-19-icebreaker-7seg.png)  

En este **vídeo** de youtube se muestra su funcionamiento:  

[![Click to see the youtube video](http://img.youtube.com/vi/FfZqSsHNp28/0.jpg)](https://www.youtube.com/watch?v=FfZqSsHNp28)


### Ejemplo 5: Mostrando un número en cada display (modo manual)  

En este ejemplo se muestran **dos dígitos**, uno en cada display. En el **display izquierdo** se muestra el **dígito 0**, y en el **derecho** el **dígito 1**. Con el pulsador B1 se muestra **manualmente** qué display activar

([Ej-05-7Seg-digits-manual.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-05-7Seg-digits-manual.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-20-icebreaker-7seg.png)  

Este es el resultado al cargar el circuito:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-21-icebreaker-7seg.svg)  

En este **vídeo** de youtube se muestra su funcionamiento:  

[![Click to see the youtube video](http://img.youtube.com/vi/khmnv0ihpEc/0.jpg)](https://www.youtube.com/watch?v=khmnv0ihpEc)

### Ejemplo 6: Mostrando un número de dos dígitos (modo automático)  

Este circuito muestra el número `01` en los dos displays. Para lograr que se vea correctamente hay que **activar alternativamente** el display izquierdo y el derecho, a una frecuencia elevada para que no lo perciba el ojo humano

En cada instante de tiempo sólo hay un display activo, pero como se activan a la suficiente velocidad, el ojo humano NO lo percibe, y lo ve todo como si estuviesen los dos displays activados a la vez

Esto permite mostrar dos dígitos utilizando menos bits que si tenemos dos displays en paralelo (8 bits frente a 14)

Este es el circuito:

([Ej-06-7Seg-digits-auto.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-06-7Seg-digits-auto.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-22-icebreaker-7seg.png)  

Y esto es lo que se muestra en los displays de 7 segmentos:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-23-icebreaker-7seg.png)  

## PMOD-Audio

La placa [PMOD-Audio](https://www.tindie.com/products/johnnywu/pmod-audio-expansion-board/) de MuseLab dispone de **2 canales de audio** (izquierdo y derecho) con volumen ajustable, que se sacan por un **altavoz** o **salida de cascos**. Utiliza una interfaz de 12 pines (2x06) aunque sólo usa 2 pines

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-24-Audio.png)  

Este es su **pinout**:

| PMOD pin | Señal           | PMOD pin |  Señal   |
|----------|-----------------|----------|----------|
| 1        | No usado        | 7        | Canal izquierdo (Altavoz) |
| 2        | No usado        | 8        | Canal derecho |
| 3        | No usado        | 9        | No usado |
| 4        | No usado        | 10       | No usado |
| 5        | GND             | 11       | GND  |
| 6        | VCC             | 12       | VCC  |

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-22-Audio.svg)  

### Ejemplo 7: Pitido de 100Hz con pulsador

Este circuito emite un pitido de 100Hz por ambos canales. Se oye tanto por el altavoz como por los cascos (por ambos canales)

([Ej-07-Audio.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-07-Audio.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-26-Audio.png)  

Este es el escenario. El periférico de Audio está conectado al **PMOD1A** de la placa Icebreaker:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-27-Audio.svg)  

En este **vídeo** de youtube se muestra su funcionamiento:  

[![Click to see the youtube video](http://img.youtube.com/vi/Bii4eO9Qm6I/0.jpg)](https://www.youtube.com/watch?v=Bii4eO9Qm6I)
 

## QQSPI PSRAM Pmod (32MB)

La placa [QQSPI PSRAM](https://github.com/machdyne/qqspi) de Machdyne es un PMOD con **memoria RAM de 32MBytes** accesible por **SPI**.  Utiliza una interfaz de 12 pines (2x06)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-28-QQSPI-PSRAM.png)  

Este es su pinout:

| PMOD pin | Señal       | PMOD pin | Señal |
|----------|-------------|----------|-------|
| 1        | SS          | 7        | SIO2  |
| 2        | MOSI (SIO0) | 8        | SIO3  |
| 3        | MISO (SIO1  | 9        | CS0   |
| 4        | SCLK        | 10       | CS1   |
| 5        | GND         | 11       | GND   |
| 6        | VCC         | 12       | VCC   |

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-29-QQSPI-PSRAM.svg)  

El periférico está formado por 4 bloques de 8MB (32MB en total). La selección de cada bloque se hace con las señales **CS0** y **CS1** según la siguiente tabla:

| CS0 | CS1 | Bloque         |
|-----|-----|----------------|
|  0  | 0   | Bloque 0 (8MB) |
|  0  | 1   | Bloque 1 (8MB) |
|  1  | 0   | Bloque 2 (8MB) |
|  1  | 1   | Bloque 3 (8MB) |

Para la **transferencia de datos** entre la memoria y la FPGA se pueden utilizar **dos modos**:

* **Modo SPI**: Transmisión sería síncrona, típica del SPI. Se usan las señales MOSI y MISO. Se transfiere un bit por cada señal de reloj. Es el modo por defecto
* **Modo QPI**:  La transferencia se hace en grupos de 4 bits, por los pines SIO0, SIO1, SIO2 y SIO3

En estas **hojas de datos** se puede encontrar más información:

* **Datasheet del PMOD**: [ld-qqspi-psram32.pdf](https://machdyne.com/wp-content/uploads/2022/03/ld-qqspi-psram32.pdf)  
* **Datasheet del bloque de memoria de 8MB**: [APM_PSRAM_QSPI-APS6404L-3SQR-v2.3-PKG.pdf](https://www.apmemory.com/wp-content/uploads/APM_PSRAM_QSPI-APS6404L-3SQR-v2.3-PKG.pdf)  

Para la utilización de este módulo se requiere de un **controlador específico**, que diseñaremos en un cuaderno técnico futuro. Como ejemplo se utilizará un circuito tomado del [cuaderno técnico 15: Memoria Flash](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.15:-Memoria-flash-SPI) para leer el identificador de la memoria

### Ejemplo 8: Lectura del identificador de la memoria

Este circuito comprueba el funcionamiento del PMOD, leyendo el identificador de la RAM. Al apretar el pulsador B1 se leen 4 bytes del identificador de la RAM y se muestran en los LEDs. Primero se muestra el byte 0, que es `0x0D`. Con el botón B2 se muestran los 3 bytes restantes, cuyos valores son `0x5D`,`0x52`, `0xF6`

([Ej-08-QQSPI-PSRAM-ReadId.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-08-QQSPI-PSRAM-ReadId.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/QQSPI_PSRAM_Pmod/Images/2024-07-08-Pant-04-Ej-14-leds.png)  

El módulo de la RAM está conectado al PMOD1A, y los LEDs en el PMOD1B. Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/PMODS-30-QQSPI-PSRAM.svg)  

En este vídeo de Youtube se muestra su funcionamiento. Al apretar el botón B2 se muestran en los LEDs los bytes consecutivos del identificador

[![Click to see the youtube video](http://img.youtube.com/vi/W6Bf29xlG-0/0.jpg)](https://www.youtube.com/watch?v=W6Bf29xlG-0)


# Placas FPGA con conexión directa de PMOD

Muchas de las placas con FPGAs libres disponen de uno o varios conectores PMOD, de 12 vías, para enchufar diferentes periféricos. Y esto es algo muy cómodo: Poder usar el mismo periférico en diferentes placas, de distintos fabricantes y con FPGAs diferentes

En este apartado vamos a mostrar ejemplo de prueba de conexión de PMODs en diferentes placas base

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Placas-FPGA.jpg)  

## Icestick

La placa Icestick tiene un único conector para PMODs de 12 vías. Este es su pinout:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-01-pinout.svg)  

### Ejemplo 9: Animación en los LEDs

Ejemplo de uso del **PMOD de 8 LEDs** en la Icestick. Movimiento de un LED desplazándose de izquierda a derecha

([Ej-09-Icestick-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-09-Icestick-LEDs.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-02-Ej-9-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-03-Ej-9-escenario.png)  

En este vídeo de Youtube se muestra en acción:

[![Click to see the youtube video](http://img.youtube.com/vi/rudju29mPuI/0.jpg)](https://www.youtube.com/watch?v=rudju29mPuI)

### Ejemplo 10: Switches en LEDs

En este ejemplo se conecta el PMOD de 8 switches a la Icestick. El estado de los switches de 1 a 5 se muestran en los 5 LEDs integrados en la icestick

([Ej-10-Icestick-switches.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Ejemplos/Ej-10-Icestick-switches.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-04-Ej-10-cto.png)  

Este es el escenario. Para hacer las pruebas se han activado los switches 1,2 y 5:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-05-Ej-10-escenario.png)  

Aquí se muestra en otro ángulo. Los LEDs 1,2 y 5 están encendidos. Los otros dos apagados

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-06-Ej-10-escenario.png)  

### Ejemplo 11: Botones en LEDs

En este ejemplo se prueba el PMOD de Test de 3 pulsadores y 5 LEDs en la Icestick. Los LEDs L1 y L5 están encendidos. Los botones B1, B2 y B3 se conectan a los LEDs L2, L3 y L4

([Ej-11-Icestick-test.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Ejemplos/Ej-11-Icestick-test.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-07-Ej-11-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-08-Ej-11-escenario.png)  

En este vídeo de Youtube se muestra su funcionamiento:

[![Click to see the youtube video](http://img.youtube.com/vi/2fMMjmc1KU8/0.jpg)](https://www.youtube.com/watch?v=2fMMjmc1KU8)


### Ejemplo 12: Displays de 7 segmentos

Ejemplo de uso del PMOD con 2 displays de 7 segmentos en la Icestick. Se muestran el número `01` en los displays

([Ej-12-7seg.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Ejemplos/Ej-12-7seg.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-09-Ej-12-cto.png)   

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-10-Ej-12-escenario.png)  

### Ejemplo 13: Sirena

Ejemplo de uso del PMOD de Audio. Se emite una sirena compuesta por dos tonos alternantes de 100 y 200 Hz. Se alternan a la frecuencia de 2 Hz

([Ej-13-Audio.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Ejemplos/Ej-13-Audio.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-11-Ej-13-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-12-Ej-13-escenario.png)  

En este vídeo de youtube se muestra el funcionamiento:

[![Click to see the youtube video](http://img.youtube.com/vi/oCJXrF1Dlq0/0.jpg)](https://www.youtube.com/watch?v=oCJXrF1Dlq0)

### Ejemplo 14: QQSPI RAM

Ejemplo del uso del PMOD de RAM serie en la Icestick. Se leen 5 bits del identificador del chip de RAM y se muestran en los LEDs de la Icestick. El primer byte leido dege ser `0x0D` por lo que si el acceso es correcto se deben encender los LEDs D4, D3 Y D1

([Ej-14-QQSPI-RAM.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-14-QQSPI-RAM.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-13-Ej-14-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-14-Ej-14-escenario.png)  

Si la lectura del identificador es correcta, se deben ver los 3 LEDs rojos encendidos: D1, D3 y D4:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icestick-15-Ej-14-escenario.png)  

## Icebreaker

La placa **icebreaker** dispone de 3 conectores de PMODs: **PMOD1A**, **PMOD1B** y **PMOD2**. Es la placa que hemos usado para mostrar el funcionamient de los PMODs, por lo que todos los ejemplos se pueden encontrar en la sección [Algunos PMODs](#algunos-pmods) 

## Nandland Go-Board

La placa Go-Board tiene un único conector para PMODs de 12 vías. Este es su pinout:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Go-board-01-pinout.svg)  

### Ejemplo 15: Animación en los LEDs

Ejemplo de uso del **PMOD de 8 LEDs** en la Go-board. Movimiento de un LED desplazándose de izquierda a derecha

([Ej-15-Go-board-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Ejemplos/Ej-15-Go-board-LEDs.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Go-board-02-Ej-15-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Go-board-03-Ej-15-escenario.png)  

En este vídeo de Youtube se muestra en acción:

[![Click to see the youtube video](http://img.youtube.com/vi/SsH4MNoY4r8/0.jpg)](https://www.youtube.com/watch?v=SsH4MNoY4r8)

### Ejemplo 16: Switches en LEDs

En este ejemplo se conecta el PMOD de 8 switches a la Go-Board. El estado de los switches de 1 a 4 se muestran en los 4 LEDs integrados en la Go-board

([Ej-16-Go-board-switches.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-16-Go-board-switches.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Go-board-04-Ej-16-cto.png)  

Este es el escenario. Para hacer las pruebas se han activado los switches 1,2 y 4, y por tanto se encienden los LEDs D1,D2 y D4:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Go-board-05-Ej-16-escenario.png)  

### Ejemplo 17: Botones en LEDs

En este ejemplo se prueba el PMOD de Test de 3 pulsadores y 5 LEDs en la Go-board. Los LEDs L1 y L5 están encendidos. Los botones B1, B2 y B3 se conectan a los LEDs L2, L3 y L4

([Ej-17-Go-board-test.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Ejemplos/Ej-17-Go-board-test.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Go-board-06-Ej-17-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Go-board-07-Ej-17-escenario.png)  

En este vídeo de Youtube se muestra su funcionamiento:

[![Click to see the youtube video](http://img.youtube.com/vi/-4Q9lxPDYnM/0.jpg)](https://www.youtube.com/watch?v=-4Q9lxPDYnM)

### Ejemplo 18: Displays de 7 segmentos

Ejemplo de uso del PMOD con 2 displays de 7 segmentos en la Go-Board. Se muestra el número `01` en los displays

([Ej-18-Go-board-7seg.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Ejemplos/Ej-18-Go-board-7seg.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Go-board-08-Ej-18-cto.png)   

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Go-board-09-Ej-18-escenario.png)  

### Ejemplo 19: Sirena

Ejemplo de uso del PMOD de Audio. Se emite una sirena compuesta por dos tonos alternantes de 100 y 200 Hz. Se alternan a la frecuencia de 2 Hz

([Ej-19-Go-board-Audio.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-19-Go-board-Audio.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Go-board-10-Ej-19-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Go-board-11-Ej-19-escenario.png)  

En este vídeo de youtube se muestra el funcionamiento:

[![Click to see the youtube video](http://img.youtube.com/vi/9LT_Bka0FIQ/0.jpg)](https://www.youtube.com/watch?v=9LT_Bka0FIQ)


### Ejemplo 20: QQSPI RAM

Ejemplo del uso del PMOD de RAM serie en la Go-Board. Se leen 5 bits del identificador del chip de RAM y se muestran en los LEDs de la Go-board. El primer byte leido dege ser `0x0D` por lo que si el acceso es correcto se deben encender los LEDs D1, D2 y D4

([Ej-20-Go-board-QQSPI-RAM.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-20-Go-board-QQSPI-RAM.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Go-board-12-Ej-20-cto.png)  

Este es el escenario. Si la lectura del identificador es correcta, se deben ver los 3 LEDs encendidos: D1, D2 y D4

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Go-board-13-Ej-20-escenario.png)  

## Icesugar

La placa Icesugar tiene **tres conectores** para PMODs de 12 vías, denominados **PMOD1**, **PMOD2** y **PMOD3**.

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icesugar-01-pinout.svg)  

El **PMOD1** es especial, y tiene pines compartidos con otros recursos de la icesugar: El puerto serie (TX, RX) y dos pines del usb superior. Para que el puerto serie no interfiera hay que quitar los jumpers **J5**

En el lateral derecho de la placa hay un único conector hembra. La parte superior es el **PMOD2** y la parte inferior el **PMOD3**. En la parte central hay 7 pines disponibles de propósito general (J7)

Este es el pinout del **PMOD1**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icesugar-02-pinout.svg)  

La notación `Px` se refiere al número de pin de la FPGA, y está marcado en la parte inferior de las serigrafías de la placa

> [!Note]
> En Icestudio se utiliza esta misma notación, PERO es mejor cambiarlo en versiones futuras. La notación correcta sería Px_y, donde `x` se refiere al número de PMOD (1,2,3) e `y` el pin del pmod (1,2,3,4,7,8,9,10)

Este es el pinout del **PMOD2** y **PMOD3**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icesugar-03-pinout.svg)  

En esta tabla se resumen los pines de los PMODs de la Icesugar:

| Pin PMOD | PMOD1 | PMOD2 | PMOD3 |
|----------|-------|-------|-------| 
| 1        | P10   | P46   | P34   |
| 2        | P6    | P44   | P31   |
| 3        | P3    | P42   | P27   |
| 4        | P48   | P37   | P25   |
| 5        | **GND**   | **GND**   | **GND**   |
| 6        | **VCC**   | **VCC**   | **VCC**   |
| 7        | P9    | P45   | P32   |
| 8        | P4    | P43   | P28   |
| 9        | P2    | P38   | P26   |
| 10       | P47   | P36   | P23   |
| 11       | **GND**   | **GND**   | **GND**   |
| 12       | **VCC**   | **VCC**   | **VCC**   |


### Ejemplo 21: Animación en los LEDs

Ejemplo de uso del **PMOD de 8 LEDs** en la icesugar. Movimiento de un LED desplazándose de izquierda a derecha. La misma secuencia del LED se saca por **TODOS** los PMODS: **PMOD1**, **PMOD2** y **PMOD3**

([Ej-21-Icesugar-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-21-Icesugar-LEDs.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icesugar-04-Ej-21-cto.png)  

En este escenario está la icesugar a la que se le han conectado 2 placas de 8 leds, en el **PMOD1** y **PMOD2**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icesugar-05-Ej-21-escenario.png)  

Y en este otro escenario las mismas placas de LEDs están conectadas en el **PMOD2** y **PMOD3**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icesugar-06-Ej-21-escenario.png)  

En este vídeo de Youtube se muestra en acción:

[![Click to see the youtube video](http://img.youtube.com/vi/3TDJIrz3-C8/0.jpg)](https://www.youtube.com/watch?v=3TDJIrz3-C8)  

### Ejemplo 22: Switches y botones en LEDs  

Ejemplo de uso del **PMOD de 8 switches** y del **PMOD de Test** en la Icesugar. Los Switches se muestran en los LEDs conectados al PMOD2.  
En el PMOD de test, los LEDs L1 y L5 se encienden. Los botones B1,B2 y B3 se conectan a los LEDs L2, L3 y L4 respectivamente

([Ej-22-Icesugar-switch-butt-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-22-Icesugar-switch-butt-LEDs.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icesugar-07-Ej-22-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icesugar-08-Ej-22-escenario.png)  

En este vídeo de Youtube se muestra su funcionamiento:

[![Click to see the youtube video](http://img.youtube.com/vi/MdPKSQXj-Lo/0.jpg)](https://www.youtube.com/watch?v=MdPKSQXj-Lo)

### Ejemplo 23: QQSPI-RAM y Display de 7 segmentos  

Ejemplo de uso del **PMOD QQSPI-RAM** y del **PMOD Display de 7 segmentos** en la Icesugar. En el display de 7 segmentos se muestra el número `01`. El identificador de la RAM se lee y se muestra en los LEDs. Si la lectura es correcta se muestra el valor `0x0D` en binario  

([Ej-23-Icesugar-QQSPI-RAM-7seg.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-23-Icesugar-QQSPI-RAM-7seg.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icesugar-09-Ej-23-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icesugar-10-Ej-23-escenario.png)  

Comprobamos que efectivamente en los LEDs se muestra el valor `0x0D`

### Ejemplo 24: Sirena

Ejemplo de uso del PMOD de Audio en la icesugar. Se emite una sirena compuesta por dos tonos alternantes de 100 y 200 Hz. Se alternan a la frecuencia de 2 Hz

([Ej-24-Icesugar-Audio.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-24-Icesugar-Audio.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icesugar-11-Ej-24-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Icesugar-12-Ej-25-escenario.png)  

En este vídeo de youtube se muestra el funcionamiento:

[![Click to see the youtube video](http://img.youtube.com/vi/yFsJkvg04r4/0.jpg)](https://www.youtube.com/watch?v=yFsJkvg04r4)

## Radiona ULX3S-12F

La placa ULX3S permite conectar **cuatro PMODS** de 12 vías. Dispone de **dos conectores de 40 pines hembra** en ambos lados. En posiciones específicas de estos conectores es donde se conectan los PMODS. El fabricante NO ha numerado estos PMODS. Nosotros usaremos la notación **PMOD1**, **PMOD2**, **PMOD3** y **PMOD4**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/ULX3S-01-pinout.svg)  

En esta foto se han conectado 4 PMODs, para apreciar sus posiciones. El **PMOD2** está alineado con la parte inferior, y el **PMOD3** lo está con la parte superior. El **PMOD1** y el **PMOD4** están en el interior. La conexión de los PMODs NO es simétrica

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/ULX3S-02-pinout.svg)  

### Pinout: PMOD1 y PMOD2

Aquí se muestran más detalles del PMOD1 y PMOD2, donde se han conectado las dos placas de LEDs

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/ULX3S-03-pinout1-2.svg)  

Este es el pinout:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/ULX3S-04-pinout1-2.svg)  

### Pinout: PMOD3 y PMOD4

Aquí se muestran más detalles del PMOD3 y PMOD4, donde se han conectado las dos placas de LEDs

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/ULX3S-05-pinout3-4.svg)  

Este es el pinout:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/ULX3S-06-pinout3-4.svg)  


En esta tabla se resumen los pines de TODOS los PMODs de la ULX3S:

| Pin PMOD | PMOD1  | PMOD2  | PMOD3  | PMOD4 |
|----------|--------|--------|--------|-------| 
| 1        | gn24   | gn17   | gn3    | gn10  |
| 2        | gn23   | gn16   | gn2    | gn9   |
| 3        | gn22   | gn15   | gn1    | gn8   |
| 4        | gn21   | gn14   | gn0    | gn7   |
| 5        | **GND**| **GND**| **GND**|**GND**|
| 6        | **VCC**| **VCC**| **VCC**|**VCC**|
| 7        | gp24   | gp17   | gp3    | gp10  |
| 8        | gp23   | gp16   | gp2    | gp9   |
| 9        | gp22   | gp15   | gp1    | gp8   |
| 10       | gp21   | gp14   | gp0    | gp7   |
| 11       | **GND**| **GND**| **GND**|**GND**|
| 12       | **VCC**| **VCC**| **VCC**|**VCC**|


### Ejemplo 25: Animación en los LEDs

Ejemplo de uso del **PMOD de 8 LEDs** en la ULX3S. Movimiento de un LED desplazándose de izquierda a derecha. La misma secuencia del LED se saca por **TODOS** los PMODS: **PMOD1**, **PMOD2**, **PMOD3** y **PMOD4**

([Ej-25-ULX3S-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-25-ULX3S-LEDs.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/ULX3S-07-Ej-25-cto.png)  

En este escenario se muestra la ULX3S a la que se le han conectado 2 placas de 8 leds, en el **PMOD1** y **PMOD2**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/ULX3S-08-Ej-25-escenario.png)  

Y en este otro escenario las mismas placas de LEDs están conectadas en el **PMOD3** y **PMOD4**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/ULX3S-09-Ej-25-escenario.png)  

En este vídeo de Youtube se muestra en acción:

[![Click to see the youtube video](http://img.youtube.com/vi/ZmBAZ0HoT-o/0.jpg)](https://www.youtube.com/watch?v=ZmBAZ0HoT-o)  

### Ejemplo 26: Switches y botones en LEDs  

Ejemplo de uso del **PMOD de 8 switches** y del **PMOD de Test** en la ULX3S. Los Switches se muestran en los LEDs conectados al PMOD1.  
En el PMOD de test, los LEDs L1 y L5 se encienden. Los botones B1,B2 y B3 se conectan a los LEDs L2, L3 y L4 respectivamente

([Ej-26-ULX3S-Switch-butt-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-26-ULX3S-Switch-butt-LEDs.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/ULX3S-10-Ej-26-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/ULX3S-11-Ej-26-escenario.png)  

En este vídeo de Youtube se muestra su funcionamiento:

[![Click to see the youtube video](http://img.youtube.com/vi/jACkDsRH0mw/0.jpg)](https://www.youtube.com/watch?v=jACkDsRH0mw)


### Ejemplo 27: Display de 7 segmentos y Audio  


Ejemplo de uso del PMOD Display de 7 segmentos y el PMOD de audio en la ULX3S. En el display de 7 segmentos se muestra el número `01`  
En el audio se reproduce una sirena compuesta por 2 tonos alternantes, de 100 y 200 Hz

([Ej-27-ULX3S-7seg-Audio.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-27-ULX3S-7seg-Audio.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/ULX3S-12-Ej-27-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/ULX3S-13-Ej-27-escenario.png)  

En este vídeo de Youtube se muestra en acción:

[![Click to see the youtube video](http://img.youtube.com/vi/YksuHbShi9o/0.jpg)](https://www.youtube.com/watch?v=YksuHbShi9o)  

## MyStorm BlackIce

La placa Mystorm BlackIce permite conectar **seis PMODS** de 12 vías y 2 de 6 vías. Sin embargo la numeración de cada PMOD la toma como si fuesen **14 PMODs simples** (de 6 vías). Así, tenemos los sigueintes PMODS:  **PMOD1/2**, **PMOD3/4**, **PMOD5/6**, **PMOD7/8**, **PMOD9/10**, **PMOD11/12**, que son **dobles** y **PMOD13** y **PMOD14** que son **simples**. El PMOD14 Comparte sus pines con los LEDS: **LED1**, **LED2**, **LED3** y **LED4** 

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/BlackIce-01-pinout.svg)  

### Pinout: PMOD1/2, PMOD3/4 y PMOD5/6

Este es el pinout del PMOD1/2, PMOD3/4 y PMOD5/6

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/BlackIce-02-pinout-12-34-56.svg)  

### Pinout: PMOD7/8, PMOD9/10 y PMOD11/12

Este es el pinout del PMOD7/8, PMOD9/10 y PMOD11/12:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/BlackIce-03-pinout-78-910-1112.svg)  

### Pinout: PMOD13 y PMOD14

Este es el pinout de los PMOD13 y PMOD14, que son de 6 vías (simples):

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/BlackIce-04-pinout-13-14.svg)  

### Tabla resumen

En esta tabla se resumen los pines de TODOS los PMODs de la BlackIce:

| Pin | PMOD1/2 | PMOD3/4 | PMOD5/6 | PMOD7/8| PMOD9/10 | PMOD11/12 | PMOD13 | PMOD14  |
|-----|---------|---------|---------|--------|----------|-----------|--------|---------| 
| 1   | P10     | P30     | P50     | P70    | P90      | P110      | P130   | P140    |
| 2   | P11     | P31     | P51     | P71    | P91      | P111      | P131   | P141    |
| 3   | P12     | P32     | P52     | P72    | P92      | P112      | P132   | P142    |
| 4   | P13     | P33     | P53     | P73    | P93      | P113      | P133   | P143    |
| 5   | **GND** | **GND** | **GND** |**GND** | **GND**  | **GND**   | **GND** |**GND** |
| 6   | **VCC** | **VCC** | **VCC** |**VCC** | **VCC**  | **VCC**   | **VCC** |**VCC** |
| 7   | P20     | P40     | P60     | P80    | P100     | P120      | ---     | ---    |
| 8   | P21     | P41     | P61     | P81    | P101     | P121      | ---     | ---    |
| 9   | P22     | P42     | P62     | P82    | P102     | P122      | ---     | ---    |
| 10  | P23     | P43     | P63     | P83    | P103     | P123      | ---     | ---    |
| 11  | **GND** | **GND** | **GND** |**GND** | **GND**  | **GND**   | ---     | ---    |
| 12  | **VCC** | **VCC** | **VCC** |**VCC** | **VCC**  | **VCC**   | ---     | ---    |

### Ejemplo 28: Animación en los LEDs

Ejemplo de uso del **PMOD de 8 LEDs** en la BlackIce. Movimiento de un LED desplazándose de izquierda a derecha. La misma secuencia del LED se saca por **TODOS** los PMODS: **PMOD1/2**, **PMOD3/4**, **PMOD5/6**, **PMOD7/8**, **PMOD9/10**, **PMOD11/12**, **PMOD13** y **PMOD14** 

([Ej-28-BlackIce-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-28-BlackIce-LEDs.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/BlackIce-05-Ej-28-cto.png)  

En este escenario se muestra la BlackIce a la que se le han conectado 2 placas de 8 leds, en el **PMOD1/2** y **PMOD7/8**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/BlackIce-06-Ej-28-escenario.png)  

En este vídeo de Youtube se muestra en acción:

[![Click to see the youtube video](http://img.youtube.com/vi/8WMEaAM4fZk/0.jpg)](https://www.youtube.com/watch?v=8WMEaAM4fZk)  

### Ejemplo 29: Switches y botones en LEDs  

Ejemplo de uso del **PMOD de 8 switches** y del **PMOD de Test** en la BlackIce. Los Switches se muestran en los LEDs conectados al PMOD5/6.  
En el PMOD de test, los LEDs L1 y L5 se encienden. Los botones B1,B2 y B3 se conectan a los LEDs L2, L3 y L4 respectivamente

([Ej-29-BlackIce-Switch-butt-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-29-BlackIce-Switch-butt-LEDs.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/BlackIce-07-Ej-29-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/BlackIce-08-Ej-29-escenario.png)  

En este vídeo de Youtube se muestra su funcionamiento:

[![Click to see the youtube video](http://img.youtube.com/vi/EkoT3KE6fkY/0.jpg)](https://www.youtube.com/watch?v=EkoT3KE6fkY)

### Ejemplo 30: Display de 7 segmentos y Audio  

Ejemplo de uso del PMOD Display de 7 segmentos y el PMOD de audio en la Blackice. En el display de 7 segmentos se muestra el número los`01`  
En el audio se reproduce una sirena compuesta por 2 tonos alternantes, de 100 y 200 Hz

([Ej-30-BlackIce-7seg-Audio.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-30-BlackIce-7seg-Audio.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/BlackIce-09-Ej-30-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/BlackIce-10-Ej-30-escenario.png)  

En este vídeo de Youtube se muestra en acción:

[![Click to see the youtube video](http://img.youtube.com/vi/-n_ANRcpAjU/0.jpg)](https://www.youtube.com/watch?v=-n_ANRcpAjU)  

### Ejemplo 31: QQSPI-RAM

Ejemplo de uso del **PMOD QQSPI-RAM** en la BlackIce. El identificador de la RAM se lee y se muestra en los LEDs. Si la lectura es correcta se muestra el valor `0x0D` en binario

([Ej-31-BlackIce-QQSPI-RAM.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-31-BlackIce-QQSPI-RAM.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/BlackIce-11-Ej-31-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/BlackIce-12-Ej-31-escenario.png)  

Comprobamos que efectivamente en los LEDs se muestra el valor `0x0D`

# Conexión de placas PMOD en la Alhambra II

La placa **Alhambra-II** NO dispone de conectores para enchufar directamente placas PMOD. Por ello necesitamos utilizar una **placa adaptadora**, como la **AP-PMOD**

## Adaptador PMOD para Alhambra-II: AP-PMOD

Para hacer las pruebas con este cuaderno técnico he construido **dos prototipos** de adaptadores PMOD, ambos para PMODs de 12 pines. Uno es el cĺasico, con un conector 2x6 hembra **acodado**. El otro es un conector 2x6 hembra **recto** 

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/AP-PMOD-01.svg)  

En estas fotos se muestran los prototipos conectados a la Alhambra-II

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/AP-PMOD-02.svg)  

En esta foto se ha conectao el **Prototipo 1** (Con conector acodado) a la Alhambra-II y a su izquierda se ha conectado una placa de 6 LEDs. Es importante notar que la placa NO se puede extender por la izquierda (sí por la derecha) porque si no colisionaría con otras placas conectadas. En la foto se ve claramente que NO hay colisión entre ambos periféricos. Esto es algo que hay que tener en cuenta al construir los prototipos

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/AP-PMOD-04.svg)  

## Pinout

Este es el Pinout del **Prototipo 1**, con el conector acodado:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/AP-PMOD-05.svg)  

Y este es el Pinout del **Prototipo 2**, con el conector recto:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/AP-PMOD-03.svg)    

## Construcción del prototipo 1

En el [Cuaderno técnico 16: Conexión de LEDs en la Alhambra II. Placa AP‐LED8‐THT](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.16:-Conexi%C3%B3n-de-LEDs-en-la-Alhambra-II.-Placa-AP%E2%80%90LED8%E2%80%90THT) se muestran los materiales y enlaces para la construcción de placas prototipos en PCB

###  Material necesario:

* **1xPlaca de PCB prototipo** de 30x70mm. Tiene 24x10 taladros con paso de 100 mils (2.54mm)  
* **1xConector hembra acodado** de 2x6 pines y paso de 2.54mm (100 mils)
* **3xConectores hembra** de 8 pines y paso de 2.54mm (100 mils)  
* **Cable de Wrapping**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/AP-PMOD-PCB-01-material.svg)  

La placa de PCB prototipo es más grande de lo necesario. Para construir la placa la recortamos a un tamaño de **10x11 taladros**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/AP-PMOD-PCB-02-material.svg)  

**Opcionalmente** se puede recortar la parte izquiera de la placa, para que los taladros queden tangentes al lado izquierdo. Esto será útil para dejar espacio por si queremos conectar otros periféricos en los pines D8-D13 de la Alhambra-II

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/AP-PMOD-PCB-03-material.svg)  

En esta figura se muestra un diagrama de las conexiones. Las de la parte superior están hechas directamente con estaño, uniendo pines adyacentes (Azul). Las de la cara inferior (Rojas) están hechas con estaño y cables de wrapping 

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/AP-PMOD-PCB-04-material.svg)  

Este es el aspecto de la placa

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/AP-PMOD-PCB-05-material.svg)  

## Ejemplo 32: Animación en los LEDs

Ejemplo de uso del **PMOD de 8 LEDs** en la Alhambra-II. Movimiento de un LED desplazándose de izquierda a derecha


([Ej-32-Alhambra-II-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-32-Alhambra-II-LEDs.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Alhambra-II-01-Ej-32-cto.png)  

Este es el escenario, usando el **Prototipo 1** (acodado):

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Alhambra-II-02-Ej-32-escenario.png)  

Este es el mismo escenario, usando el **Prototipo 2** (recto):  

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Alhambra-II-03-Ej-32-escenario.png)  

En este vídeo de Youtube se muestra en acción:

[![Click to see the youtube video](http://img.youtube.com/vi/pwxiPgmBBY8/0.jpg)](https://www.youtube.com/watch?v=pwxiPgmBBY8)


## Ejemplo 33: Switches en LEDs


En este ejemplo se conecta el PMOD de 8 switches a la Alhambra-II. El estado de los switches de 1 a 8 se muestran en los 8 LEDs integrados de la Alhambra-II

([Ej-33-Alhambra-II-Switches.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-33-Alhambra-II-Switches.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Alhambra-II-04-Ej-33-cto.png)  

Este es el escenario. Para hacer las pruebas se han activado los switches 1,2,6,7 y 8, y por tanto se encienden los LEDs 0,1,5,6 y 7:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Alhambra-II-05-Ej-33-escenario.png)  

## Ejemplo 34: Botones en LEDs

En este ejemplo se prueba el PMOD de Test de 3 pulsadores y 5 LEDs en la Alhambra-II. Los LEDs L1 y L5 están encendidos. Los botones B1, B2 y B3 se conectan a los LEDs L2, L3 y L4

([Ej-34-Alhambra-II-Test.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-34-Alhambra-II-Test.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Alhambra-II-06-Ej-34-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Alhambra-II-07-Ej-34-escenario.png)  

En este vídeo de Youtube se muestra su funcionamiento:

[![Click to see the youtube video](http://img.youtube.com/vi/7VxociFxqV0/0.jpg)](https://www.youtube.com/watch?v=7VxociFxqV0)


## Ejemplo 35: Displays de 7 segmentos

Ejemplo de uso del PMOD con 2 displays de 7 segmentos en la Alhambra-II. Se muestra el número `01` en los displays

([Ej-35-Alhambra-II-7Seg.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-35-Alhambra-II-7Seg.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Alhambra-II-08-Ej-35-cto.png)   

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Alhambra-II-09-Ej-35-escenario.png)  

## Ejemplo 36: Sirena 

Ejemplo de uso del PMOD de Audio. Se emite una sirena compuesta por dos tonos alternantes de 100 y 200 Hz. Se alternan a la frecuencia de 2 Hz

([Ej-36-Alhambra-II-Audio.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT17-PMODs/Ejemplos/Ej-36-Alhambra-II-Audio.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Alhambra-II-10-Ej-36-cto.png)  

Este es el escenario:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT17-PMODs/Alhambra-II-11-Ej-36-escenario.png)  

>[!Note]  
> El PMOD de audio funciona a 3.3V. La alimentación de la Alhambra-II es de 5v. Sin embargo el PMOD de audio funciona correctamente. Parece seguro utilizarlo con la Alhambra-II

En este vídeo de youtube se muestra el funcionamiento:

[![Click to see the youtube video](http://img.youtube.com/vi/5-ylsV4lAGk/0.jpg)](https://www.youtube.com/watch?v=5-ylsV4lAGk)

# Conclusiones

TODO

Conectar muchos LEDs nos permite mostrar números binarios de hasta 28 bits. Esto es algo que necesitaremos para depurar nuestros circuitos en los cuadernos técnicos venideros

De todas las opciones, la de tener los **LEDs soldados** en placas de PCB es la **más fiable** y **cómoda**, tanto si son PCBs prototipos como PCBs industriales, y es la que utilizaremos a partir de ahora

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/CC_BY-SA_icon.png)](https://creativecommons.org/licenses/by-sa/4.0/deed.en)  

# Enlaces

* [Tarjeta Alhambra-II](https://github.com/FPGAwars/Alhambra-II-FPGA/wiki)  
* [Tarjeta AP-LED8-THT](https://github.com/FPGAwars/AP-LED8-THT)  
* [FPGAwars](https://fpgawars.github.io/)  


## TODO

Información para procesar de los PMODS:

https://en.wikipedia.org/wiki/Pmod_Interface
