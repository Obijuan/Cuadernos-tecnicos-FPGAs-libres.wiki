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
