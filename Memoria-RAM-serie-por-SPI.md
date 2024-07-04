# Introducción

Para el [cuaderno técnico 17: Periféricos PMODs](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT17:-Perif%C3%A9ricos-PMOD) quiero poner en marcha, parcialmente, el PMOD QQSPI PSRAM de 32MB. El objetivo inicial es leer el identificador del chip. Este es el ejemplo que se incluirá en el cuaderno técnico 17. En el futuro se desarrollará un controlador completo para leer y escribir bytes/half words y words en la memoria (y poder usarlo con diferentes CPUs). Esto nos da.... RAM prácticamente ilimitada!! De hecho, con este módulo se puede correr Linux!!!

Esta es la hoja de datos de referencia que vamos a utilizar para obtener todas las temporizaciones y datos necesarios:
* **Datasheet del bloque de memoria de 8MB**: [APM_PSRAM_QSPI-APS6404L-3SQR-v2.3-PKG.pdf](https://www.apmemory.com/wp-content/uploads/APM_PSRAM_QSPI-APS6404L-3SQR-v2.3-PKG.pdf)   

# 2024-07-04: Jueves, 4 de Julio de 2024

La idea es reutilizar los componentes ya creado en el [CT.15: Memoria flash SPI](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.15:-Memoria-flash-SPI). Parece que las temporizaciones son similares... y en principio se podría intentar utilizar directamente los controladores ahí creados, pero prefiero ser cauto y empezar a desarrollar desde cero...

El Objetivo es leer el identificador de la memoria. Pero hay que hacerlo desde la placa Icebreaker. Y por tanto tengo que verificar que todos los componentes de depuración funcionan... Esto me servirá también para sistematizar, documentar y estructurar mejor todos los módulos

## Ejemplo 1: Inicializar el escenario de trabajo

Utilizamos como placa base la **icebreaker** a la que le conectamos la memoria RAM en el PMOD1A y los 8 leds en el PMOD1B. Usaremos los botones y leds del PMOD2 integrado para hacer pruebas

Lo primero es apagar todos los LEDs, conectar las placas y dejarlo todo listo y funcionando para comenzar el desarrollo

Este es el circuito que cargamos en la icebreaker:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/QQSPI_PSRAM_Pmod/Images/2024-07-04-Pant-01-Ejemplo-1.png)  

Y este es el escenario de trabajo:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/QQSPI_PSRAM_Pmod/Images/2024-07-04-Pant-02-Escenario-trabajo.png)  

¡¡Todo Listo para empezar!!


