# Introducción

La tarjeta Alhambra-II incluye el chip de memoria flash N25Q032A de 4MBytes (32Mbits), accesible a través del SPI. Esta memoria ya se utilizón en [Cuaderno ténico CT6: SPI Maestro](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.6:-SPI-maestro#memoria-flash-spi) 

El objeto ahora es realizar un **controlador específico** para esta memoria **desde 0**. Para ello partiremos de la información disponible en su [Hoja de datos](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/Serial-flash-mem/N25Q032A13ESE40F.PDF?raw=true)

# LOG

## 2023-08-30

Comenzamos leyendo la hoja de datos para obtener información general sobre la memoria. Esta información luego la resumiremos en el apartado **Memoria Flash N25Q032A**

* Frecuencia máxima de funcionamiento 108Mhz. Esto significa que se puede utilizar directamente con el reloj de 12Mhz de la Alhambra, sin ningún tipo de preescalado (spi de 12Mhz)

Las señales se muestran en la página 10 del Datasheet:

* **Señal de reloj** (C):  Los datos de entrada (direcciones, comandos, datos...) se capturan en el **Flanco de subida**. Los datos de salida están disponibles en el Flanco de bajada
* **Chip Select** (S#): Activa a nivel bajo. Mientras esté a 1, la salida de la memoria (MISO) está en alta impedancia
* **MISO**: Datos de entrada en la FPGA (de la memoria a la FPGA)  
* **MOSI**: Datos de salida de la FPGA (De la FPGA a la memoria)  




