(TODO: Portada)

# Descripción

Experimentos y puesta en marcha de la **Memoria flash serie** por SPI de la placa Alhambra II. Creación del controlador de bajo nivel desde cero

# Icestudio

Todos los ejemplos se han probado con **Icestudio 0.11**. Usa esta versión o superior

# Colecciones

* **iceFlash**: Colección para este cuaderno técnico, con todos los bloques controladores de la flash y sus sub-bloques. Descargar e instalar. Usa esta versión o superior  
TODO

# Ejemplos 

Todos los **ejemplos** de este cuaderno técnico están accesibles en su *repositorio en github* (TODO: poner enlace) 

# Contenido

* [Introducción](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.15:-Memoria-flash-SPI#introducci%C3%B3n)

# Introducción

Las **memorias Flash** nos permiten **almacenar** tanto **datos** como **programas** para usarlas en nuestros circuitos. Si estamos diseñando nuestro propio procesador, en la flash guardamos el **código máquina** del programa a ejecutar, así como **datos de sólo lectura**, como por ejemplo **sprites** para mostrar en una pantalla gráfica, **mensajes de texto** a imprimir en la consola de salida, valores de configuración, etc. 

Se usan como **MEMORIAS ROM** en nuestros circuitos, con la ventaja de que podemos **cargarlas con nuevos datos** fácilmente, antes de que arranque el circuito

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT15-Memoria-flash-SPI/intro-01-rom-cpu.svg)  

El principal inconveniente es que **tienen muchos pines**. Así por ejemplo, una **memoria flash de 4MB** como la mostrada en la figura anterior, necesita **al menos 31 pines**: 22 para las **direcciones**, **8** para los **datos** y **1** para activar la lectura 

Por esta razón se utilizan las **memorias flash serie**, que se comunican en **serie** (en vez de en paralelo) lo que requiere muchos menos pines. Una de estas memorias es la **flash N25Q032A** que utiliza el **bus SPI** (comunicación serie síncrona). **¡¡¡Pasamos de 31 a 4 pines!!!**. Sólo necesitamos **4 pines** disponibles en la FPGA para acceder a esta memoria

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT15-Memoria-flash-SPI/intro-02-flash-spi.svg)  

TODO  

La Alhambra II incorpora la memoria flash N25Q032A ([Hoja de datos](https://github.com/Obijuan/mynotes/raw/master/wiki/2018-12-09-Flash-memory-SPI/datasheet/S25FL064L_64-Mbit_8-Mbyte_3.0_V_FL-L_SPI_Flash_Memory.pdf)), de 4MB. Su función es almacenar el bitstream con el circuito a cargar. Pero queda mucho espacio libre para usarlo como almacenamiento de datos de propósito general

En cuadernos técnicos futuros crearemos un controlador SPI específico para este memoria, pero de momento vamos a hacer pruebas con el que ya conocemos, y usaremos el conversor serie-SPI para probar algunos comandos de esta memoria desde el PC

TODO: Estudiar los niveles del ejemplo 56

* Nivel 0: Acceso al medio físico. Transmisor SPI de un byte (sys-spi-tx)
  * sys-spi-tx-bus: Igual, pero con entrada de bus, y salida spi en bus hacia los pines (por comodidad)
* Nivel 1: Controlador de escritura de 1 byte. Temporización inicial y configuración de la flash
* Nivel 2: Controladores de comandos de la flash: readid, read8, read16, read32. Flash_spi_controller
* Nivel 3: Controlador final de acceso a la flash: flash_read, flash_read16, flash_read32
SUCIO  

Los **Displays de Cristal líquido** (LCDs) consumen muy poco y se han utilizado durante muchas décadas para mostrar información en los dispositivos electrónicos. Aunque actualmente han sido reemplazados por las pantallas OLED, que permiten mostrar gráficos en color, los LCDs todavía se usan bastante, por su sencillez, bajo consumo y bajo precio

En este cuaderno técnicos **crearemos un controlador básico desde cero**, partiendo de la **hoja de datos**. La mayoría de los LCDs vienen con el **chip HD4478OU** o compatible. Nuestro primer paso será bajarnos esta hoja de datos

* **Hoja de datos del LCD HD4478OU**: [HD44780U.pdf](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT12-LCD_16x2/Doc/HD44780U.pdf)

El problema lo descomponemos en **3 Niveles**. En cada uno se resuelve un problema y se implementan una serie de bloques de Icestudio:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT12-LCD_16x2/intro-01.png)

* **Nivel 0**: Acceso al medio. Primero hay que estudiar la **temporización** y la **conexión física** entre el LCD y la FPGA
* **Nivel 1**: Controlador de escritura. Hacer un bloque capaz de enviar un comando/dato al LCD (suponiendo que el LCD ya está inicializado)  
* **Nivel 2**: Controlador de escritura con inicialización. Es el controlador final. Primero se inicializa el LCD y luego queda listo para en envío de datos/comandos
  

# Enlaces

* [Apartado Memoria Flash SPI](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.6:-SPI-maestro#memoria-flash-spi) dentro del Cuaderno técnico CT6: SPI Maestro
