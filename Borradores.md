
## SPI Maestro
* Roadmap de SPI Máster (en otro CT)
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