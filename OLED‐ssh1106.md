# Introducción

Me he comprado esta pantalla OLED en BricoGeek

https://tienda.bricogeek.com/pantallas-oled/905-pantalla-oled-13-ssh1106-128x64.html

Es una OLED de 128x64, que tiene el chip SSH1106. La comunicación es por SPI de 4 hilos

La hoja de datos del chip que lo controla es esta:

https://cdn.velleman.eu/downloads/29/infosheets/sh1106_datasheet.pdf

Hay muchas conexiones. La que creo que lleva el de bricogeek es un SPI de 4 cables: SCL (reloj), CS, MOSI y A0 (DC) que se usa para indicar si lo que se envía es un dato o un comando (Igual que el LCD 2x16)

En la página 41 se pueden ver los tiempos asociados al SPI. La frecuencia máxima del reloj es de 2Mhz (500ns de periodo)  

Así que tengo que hacer un SPI de 2Mhz. El que tengo hecho de la flash es de 12Mhz (la velocidad del sistema)

Aquí hay información sobre la conexión a un arduino:

https://www.14core.com/wiring-the-128x64-1-3-inch-oled-display-on-4-wire-3-wire-i2c-interface/

Demócrito tiene informacion buenísima aquí:

https://github.com/Democrito/repositorios/tree/master/OLED/Lines

He probado el ejemplo de dibujar la línea.. ha funcionado a la primera y muy bien!!!

Esto está pidiendo a gritos hacer un pcb protipo para que las conexiones sean más sencillas...

La idea es hacer un controlador básico desde 0, documentando todo y aprendiendo todos los detalles internos. Como hay muchos tipos de pantalla OLED, me voy a centrar exclusivamente en esta de BricoGeek, que va por el SPI de 4 hilos con el chip SSH1106

# LOG

## 2024-01-27

Esta es la pantalla OLED conectada en una breadboard mini:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/OLED-ssh1106/Log/2024-01-27-oled-breadboard.png)  

Las señales son:

| Pin | Descripcion |
|-----|-------------|
| GND | Masa        |
| VCC | Alimentación |
| CLK | Reloj del SPI |
| MOS | Datos de entrada (FPGA->OLED) |
| RES | Reset de la OLED |
| DC  | Data (1) / Command (0). Indica si el byte enviado por el spi es un dato para dibujar en la pantalla o un comando |
| CS  | Es el SS del SPI |

Este protocolo se denomina SPI a 4 hilos. Es un SPI normal (SCK, MOSI, SS) al que se le añade la señal DC para indicar el tipo de comando

Podemos encontrar más información en el Datasheet del chip SSH1106:

https://cdn.velleman.eu/downloads/29/infosheets/sh1106_datasheet.pdf

En la página 4 hay más información sobre los pines. La señal `RES` es activa a nivel bajo. Normalmente debe estar a `1`. Cuando se pone a `0` el display se reinicializa a sus valores por defecto

### Experimento 1: Puesta en marcha

Partimos de los ejemplos básicos de Demócrito, para poner uno en marcha y comprobar que el conexionado y todo está ok

Este será el ejemplo 1, que hay que poner en marcha:

https://github.com/Democrito/repositorios/tree/master/OLED/Lines/Simple_examples

La señal `RES` la cableamos a `1` (vcc) directamente, por lo que en el ejemplo sólo se usan los 4 cables de este SPI special (CLK, MOSI, DC, CS)

ESte es el montaje:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/OLED-ssh1106/Log/2024-01-27-alhambra-ii-01.png)  

Y quí se ven más detalles de las conexiones con los pines:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/OLED-ssh1106/Log/2024-01-27-alhambra-ii-02.png)  

Este es el circuito de prueba de Demócrito:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/OLED-ssh1106/Log/2024-01-27-Ex01-test1.png)  

Lo cargamos en la Alhambra y lo probamos. Nada más conectarlo aparece "Ruido" en la pantalla. Esto es lo esperado, como indica Demócrito

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/OLED-ssh1106/Log/2024-01-27-Ex01-test2.png) 

Al apretar el pulsador `SW2` se transfiere la imagen a la pantalla OLED, y aparecen 4 puntos en las 4 esquinas de la OLED, tal cual indica demócrito en su documentación

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/OLED-ssh1106/Log/2024-01-27-Ex01-test3.png)  

Ahora pulsador `SW1` para que se dibuje la línea en la memoria externa, y nuevamente `SW2` para transferir esa memoria al OLED. Este es el resultado: la línea se ha dibujado!

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/OLED-ssh1106/Log/2024-01-27-Ex01-test4.png)  

Este ejemplo de Demócrito ha funciona perfectamente, y será mi base de estudio para construir un controlador de la OLED desde 0, usando la conexión SPI

### Experimento 2: Cambiando el cableado

Ahora que está funcionando, voy a cambiar el cableado para que sea más fácil el montaje. Voy a hacer que se pueda conectar con un fajo de 7 conectores macho-hembra. La conexión la voy a hacer a partir del pin D8 (D8-D12), para dejar libreos los pnes D0-D7 para poder conectar en ellos la AP-LED8 o cualquier otro periférico PMOD

|                | 6   | 5 | 4 | 3 | 2 | 1 | 0 |
|----------------|-----|---|---|---|---|---|---|
| Señales OLED   | GND |VCC|CLK|MOS|RES|DC |CS |
| Pines Alhambra | GND |VCC|D12|D11|D10|D9 |D8 |

El pin D13 todavía queda libre para conectar otro periférico (un led?)

El nuevo circuito de Icestudio es este: 

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/OLED-ssh1106/Log/2024-01-27-Ex02-test1.png)  

Se han cambiado los pines a los nuevos. Se ha añaido el pin `RES` que siempre se pone a 1 y se han añadido etiquetas para que el diseño sea más legible. También se han eliminado los pines `NC` que había

Este nuevo circuito funciona perfectamente. Este es el recableado y el resultado de las pruebas:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/OLED-ssh1106/Log/2024-01-27-Ex02-test2.png)  

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/OLED-ssh1106/Log/2024-01-27-Ex02-test3.png)  

Cambiamos el cableado a los nuevos cables (comprados en BricoGeek también):

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/OLED-ssh1106/Log/2024-01-27-Ex02-test4.png)  

También he conectado la AP-LED8 para mostrar que queda espacio libre

### PCB Prototipo

Para que el conexionado sea más rápido, y no tener que estar con la protoboard, conectando y desconectando cables, he creado este PCB prototipo para conectar la pantalla OLED

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/OLED-ssh1106/Log/2024-01-27-Ex02-test5.png)   

Está probado y funciona bien!! Ha funcionado perfectamente el ejemplo de Demócrito

### Experimento 3: Probando el reset

TODO

* Eliminar la parte de la línea
* Conectar el pulsador Reset  





