# Introducción

Vamos a estudiar las bases de la comunicación serie, de forma práctica, empezando por el **transmisor serie más simple** que se pueda. 

Las comunicaciones serie asíncronas ya las vimos a nivel práctico en el [capítulo 30: Puerto serie](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-30:-Puerto-serie) de los tutoriales de Electrónica digital para makers con FPGAs libres

La estructura de la trama a enviar por la línea serie es como la mostrada en esta figura:

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/Tutorial-30/transmisor-02.png)

En las FPGAs se cumple que los circuitos usan **menos recursos** cuanto más cercanas sean las señales de temporización al reloj del sistema. Es decir, que cuanto **más rápido** se hagan las operaciones, **menos recursos** se necesitarán. Por ello, el **transmisor más sencillo** será el que **funcione a la velocidad del reloj del sistema**. Para el caso de la tarjeta Alhambra II, será una velocidad de **12MHz** (Es decir, un transmisor que envía 12 millones de bits por segundo)

Cuanta más información se envíe, más recursos necesitaremos. Por ello, el **transmisor serie más sencillo** será aquel que envíe **un único bit a la velocidad de 12Mhz**

# Transmisor de 0 bits: Reposo

En las transmisiones serie asíncronas (puerto serie), la línea de transmisión está a '1' cuando se encuentra en reposo (es decir, cuando no se transmite nada). Por tanto, el circuito transmisor serie más sencillo es aquel que **no hace nada**: Deja la línea siempre en reposo. Es un transmisor de 0 bits

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/Serial-TX/tx-01.png)

* **Recursos gastados**

| Elemento | Cantidad |
|----------|----------|
| Celdas lógicas |  1 |
| Celdas IO      |  1 |

# TODO




