# Descripción

# Contenido

# Introducción

# Interfaz PMOD

La **especifición oficial del PMOD** está disponible en este documento PDF: [pmod-interface-specification-1_3_1.pdf](https://digilent.com/reference/_media/reference/pmod/pmod-interface-specification-1_3_1.pdf). En él se definen todos los tipos de conector a usar, las dimensiones, la disposición de los pines (pinout), etc.

En este cuaderno técnico lo resumiremos y presentaremos **las ideas más imporantes** 

## Terminología

Partimos de una **placa principal** con una FPGA, a la que llamaremos **placa base**. Queremos conectarle diferentes **periféricos**, que denominaremos **PMODS**

La idea que hay detrás de todo esto es que los **PMODS** se puedan utilizar desde diferentes placas bases. Así por ejemplo, un PMOD de 8 leds lo podemos usar con la placa Icestick, o bien con la NandLand Go-board.  El mismo PMOD lo **reutilizamos** entre dos placas diferentes:

(Foto)  







# Placas FPGA con conexión directa de PMOD

# Algunos PMODs

## 8 LEDs

## 7 segmentos

## 8 Switches

## 3 pulsadores y 5 LEDs

## Sonido

Información para procesar de los PMODS:

https://en.wikipedia.org/wiki/Pmod_Interface



# LOG

## Sábado, 10-Feb-2024

Comenzamos este CT... lo primero es recopilar todas las placas y pmods que tengo. Luego las iremos documentando y probando una a una...  

* Placas FPGA con PMODs que tengo:
  * Icestick
  * ULX3S Radiona
  * iceBreker
  * NandLand Go-board
  * iceSugar
  * MyStrom blackIce

* Módulos pmod
  * 8 LEDs
  * 5 LEDs + 3 pulsadores (icebreker)
  * 8 switches (icebreaker)
  * 8 switches icesugar
  * 2x7 segmentos
  * Sonido
  * Dinamic RAM SPI


