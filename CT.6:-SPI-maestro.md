![]()

(En construcción...)

# Descripción

(En construcción...)

# Colección

* Colection-Jedi-v1.7.0.zip: Colección para este cuaderno técnico. Descargar e instalar 

# Contenido

* [Introducción](#introducci%C3%B3n)
* TODO
* [Conclusiones](#conclusiones)
* [Descargas](#descargas)
* [Autor](#autor)
* [Licencia](#licencia)
* [Créditos y agradecimientos](#cr%C3%A9ditos-y-agradecimientos)
* [Enlaces](#enlaces)

## Introducción

En el [cuaderno técnico 5](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.5:-SPI-esclavo) aprendimos a realizar **comunicaciones por el bus spi**, usando como **maestro** un **Arduino uno** y como esclavos nuestro propios **periféricos en la FPGA**. Ahora usaremos como maestro la propia FPGA, para intercambiar datos con otros periféricos con bus SPI

(Dibujo)

Para acceder desde la **FPGA** a los datos proporcionados por un **periférico con bus SPI**, necesitamos implementar un circuito que haga de **maestro**: deberá generar la **señal de reloj** para que se realicen las transacciones entre ambos circuitos

(Dibujo)

El maestro controla las líneas sclk (reloj), mosi (envío de datos del maestro al esclavo) y ss (selección del esclavo). El esclavo devuelve sus datos en miso. En el cuaderno técnico 5 usamos como maestro un Arduino uno. Ahora usaremos una FPGA


TODOde 
* Maestro fijado a modo 0, frec. 2Mhz. SOLO NIVEL FISICO
* Maestro genérico. Para acceder  un periférico concreto será necesario estudiar sus comandos y sus registros. Cada periféricos es un mundo
* ¿Cómo hacer pruebas? Con nuestros propios perifericos esclavos: Bloques spi-test-id, spi-test-eco, spi-test-regs

## Bloques esclavos de Pruebas: spi-test

TODO


## Roadmap

* Implementar un bloque SPI esclavo para pruebas: escritura en leds y eco (SPI eco, SPI debug...)
* Comprobar que el SPI debug funciona bien desde Arduino
* Hacer un maestro que se comunique con ese esclavo
* Implementar bloque SPI esclavo de pruebas: comando SAP, WR, RD. Que permita escribir en LEDs y leer un ID
* Comprobar que funciona con Arduino
* Hacer ejemplo de conexión del maestro FPGA a ese bloque
* Programa ejemplo Arduino para leer ID del circuito de los pulsadores capacitivos
* Hacer ejemplo para leerlo desde el SPI Máster de la FPGA
* Programa ejemplo Arduino para configurar circuito pulsadores, escribir en los LEDs y leer pulsador capacitivo
* Ejemplo para hacerlo con el Máster FPGA
* Pruebas con el máster para acceder a la Flash de la Alhambra (CUIDADO: recordar que el MOSI está cambiado! o al menos comprobarlo!)
* Pruebas con READ_ID del chip flash


## Conclusiones

TODO

## Descargas

Todos los ejemplos se pueden descargar de este repositorio

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos y agradecimientos

* Dibujo bloques del SPI: en:User:Cburnett - Trabajo propio. Este gráfico vectorial, sin especificar según el W3C, fue creado con Inkscape., CC BY-SA 3.0, https://commons.wikimedia.org/w/index.php?curid=1476502

* Dibujo Maestro SPI con varios esclavos: en:User:Cburnett - Own workThis W3C-unspecified vector image was created with Inkscape., CC BY-SA 3.0, https://commons.wikimedia.org/w/index.php?curid=1476503

# Enlaces

* [Icestudio, Nigthly builds](https://icestudio.io/)
* [Tutorial de Electrónica digital para makers con FPGAs libres](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki)
* [VideoBlog: Píldoras de conocimiento](https://github.com/Obijuan/videoblog/wiki)
* [Jedi Collection](https://github.com/FPGAwars/Collection-Jedi)
* [SPI Transfer Modes](http://dlnware.com/theory/SPI-Transfer-Modes)
* [Arduino SPI Library](https://www.arduino.cc/en/Reference/SPI)

