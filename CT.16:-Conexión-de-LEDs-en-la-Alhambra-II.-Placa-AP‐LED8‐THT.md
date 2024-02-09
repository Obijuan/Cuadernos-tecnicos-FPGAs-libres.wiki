![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/Portada/Portada.png)  

# Descripción

Diferentes alternativas para la conexión de LEDs en la placa Alhambra-II, para depurar nuestros circuitos. Descripción de la placa AP-LED8-THT

* **Icestudio**: Todos los ejemplos se han probado con **Icestudio-0.11.1w**. Usa esta versión o superior  
* **Ejemplos**: Todos los **ejemplos** de este cuaderno técnico están accesibles en [su repositorio en github](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/tree/master/wiki/CT16-AP-LED8/Ejemplos) 

# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Lista de materiales](#lista-de-materiales)  
  * [LEDs](#leds)  
  * [Placa de prototipado](#placa-de-prototipado-breadboard)  
  * [Cables puente para prototipado](#cables-puente-para-prototipado)  
  * [Cables dupont](#cables-dupont)   
  * [Conectores hembra](#conectores-hembra)  
  * [Placas de PCB prototipo](#placas-de-pcb-prototipo)  
  * [Cable de wire-wrapping](#cable-de-wire-wrapping)  
  * [Herramienta de Wire-wrapping](#herramienta-de-wire-wrapping)  
  * [Resumen de enlaces](#resumen-de-enlaces)  
* [Conexión de UN LED a la Alhambra-II](#conexi%C3%B3n-de-un-led-a-la-alhambra-ii)  
  * [Ejemplo 1: Encender un LED indefinidamente](#ejemplo-1-encender-un-led-indefinidamente)  
  * [Ejemplo 2: Parpadear un LED](#ejemplo-2-parpadear-un-led)  
  * [Conexión directa](#conexi%C3%B3n-directa)  
  * [Conexión con dos cables hembra-hembra](#conexi%C3%B3n-con-dos-cables-hembra-hembra)  
  * [Conexión en protoboard](#conexi%C3%B3n-en-protoboard)  
  * [Soldando un LED en un conector hembra de 3 vías](#soldando-un-led-en-un-conector-hembra-de-3-v%C3%ADas)  
  * [Soldando un LED en un PCB prototipo](#soldando-un-led-en-pcb-prototipo)  
    * [Placa 1](#placa-1)  
    * [Placa 2](#placa-2)  
* [Conexión de DOS LEDS a la Alhambra-II](#conexi%C3%B3n-de-dos-leds-a-la-alhambra-ii)  
  * [Ejemplo 3: Encender DOS LEDS indefinidamente](#ejemplo-3-encender-dos-leds-indefinidamente)   
  * [Ejemplo 4: Secuencia de prueba en dos LEDs](#ejemplo-4-secuencia-de-prueba-en-dos-leds)  
  * [Conexión en placa de prototipado](#conexi%C3%B3n-en-placa-de-prototipado)  
  * [Conexión en dos conectores hembra de 3 pines](#conexi%C3%B3n-en-dos-conectores-hembra-de-3-pines)  
  * [Conexión de 2 LEDs en PCB prototipo](#conexi%C3%B3n-de-2-leds-en-pcb-prototipo)  
* [Conexión de 8 LEDs la Alhambra-II](#conexi%C3%B3n-de-8-leds-a-la-alhambra-ii)  
  * [Ejemplo 5: Encender 8 LEDs indefinidamente](#ejemplo-5-encender-8-leds-indefinidamente)  
  * [Ejemplo 6: Secuencia: Movimiento de un bit a la derecha](#ejemplo-6-secuencia-movimiento-de-un-bit-a-la-derecha)  
  * [Conexión en placa de prototipado](#conexi%C3%B3n-en-placa-de-prototipado-1)  
  * [Conexión de 8 LEDs en PCB prototipo](#conexi%C3%B3n-de-8-leds-en-pcb-prototipo)  
    * [Construcción de la placa](#construcci%C3%B3n-de-la-placa)  
    * [Probando la placa](#probando-la-placa)  
* [Conexión de más LEDs a la Alhambra-II](#conexi%C3%B3n-de-m%C3%A1s-leds-a-la-alhambra-ii)  
  * [Placa PCB protipo LED6](#placa-pcb-prototipo-led6)  
  * [Conexión de 14 LEDs](#conexi%C3%B3n-de-14-leds)  
    * [Ejemplo 7: Encender 14 LEDs indefinidamente](#ejemplo-7-encender-14-leds-indefinidamente)  
    * [Ejemplo 8: Secuencia de 14 bits: Movimiento de un bit a la derecha](#ejemplo-8-secuencia-de-14-bits-movimiento-de-un-bit-a-la-derecha)  
    * [Pruebas](#pruebas)  
  * [Conexión de 20 LEDs](#conexi%C3%B3n-de-20-leds)  
    * [Ejemplo 9: Encender 20 LEDs indefinidamente](#ejemplo-9-encender-20-leds-indefinidamente)  
    * [Ejemplo 10: Secuencia de 20 bits: movimiento de un bit a la derecha](#ejemplo-10-secuencia-de-20-bits-movimiento-de-un-bit-a-la-derecha)  
    * [Pruebas](#pruebas-1)  
  * [Conexión de 28 LEDs](#conexi%C3%B3n-de-28-leds)  
    * [Ejemplo 11: Encender 28 LEDs indefinidamente](#ejemplo-11-encender-28-leds-indefinidamente)  
    * [Ejemplo 12: Secuencia de 28 bits: Movimiento de un bit a la derecha](#ejemplo-12-secuencia-de-28-bits-movimiento-de-un-bit-a-la-derecha)  
    * [Pruebas](#pruebas-2)  
* [La placa AP-LED8-THT](#la-placa-ap-led8-tht)   
  * [Características](#caracter%C3%ADsticas)  
  * [Esquema de la placa](#esquema-de-la-placa)  
  * [PCB](#pcb)  
  * [Montaje de la placa](#montaje-de-la-placa)  
  * [Probando la placa](#probando-la-placa-1)  
    * [Encendiendo todos los LEDs](#encendiendo-todos-los-leds)  
    * [Secuencia: Moviendo un bit hacia la derecha](#secuencia-movimiento-de-un-bit-hacia-la-derecha)  
    * [Ejemplo 13: Secuencia del coche fantástico](#ejemplo-13-secuencia-del-coche-fant%C3%A1stico)  
* [Conclusiones](#conclusiones)  
* [Autor](#autor)  
* [Licencia](#licencia)  
* [Enlaces](#enlaces)  
  
  
# Introducción

La placa **Alhambra-II** incluye **8 LEDs** para hacer pruebas. Sin embargo, muchas veces **necesitamos más LEDS** para visualizar los números en binario o el estado de nuestros circuito. En este cuaderno técnico describiremos **diferentes alternativas** para añadir LEDs

# Lista de materiales

Estos son los **materiales** utilizados en este cuaderno técnico, con sus enlaces donde se pueden encotrar. Estos enlaces **NO ESTÁN ESPONSORIZADOS**. Es decir, **NO son publicidad**. Son los que he usado yo para consultar/comprar el material, y son de confianza, pero el material se puede encontrar en otros sitios y a otros precios

## LEDs

Aunque los LEDs se pueden comprar sueltos, existen **kits** con muchos leds, de diferentes colores y tamaños, a buen precio

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/material-01-leds.png)  

* **Pack de 300 LEDs de 3mm y 5mm** (5.50€): [BricoGeek](https://tienda.bricogeek.com/diodos-led/1397-pack-de-led-300-unidades-35mm.html)  
* **Pack de 750 LEDs de 3mm** (10.30€): [Amazon](https://www.amazon.es/gp/product/B097BQVPKQ/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1) (Este es el que yo compré)  

## Placa de prototipado (Breadboard)

Las **placas de prototipado** (Breadboard o protoboards) permite construir circuitos sencillos **pinchando** los componentes en ellas y **uniéndolos mediante cables** que también se pinchan en la propia placa, **sin necesidad de soldar**. Las hay de muchos tamaños. La que yo estoy usando en este cuaderno técnico es una versión **mini**, que tiene **170** agujeros distribuitos en dos bloques de **5 filas** y **17 columnas**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/material-02-breadboard.png)  

* **Mini breadboard** (0.9€): [BricoGeek](https://tienda.bricogeek.com/herramientas-de-prototipado/211-mini-breadboard-adhesiva.html)  

## Cables puente para prototipado

Son cables que **ya están cortados** a diferentes longitudes y doblados, listos para conectar nuestros componentes pinchados en la placa de prototipado

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/material-03-cable-puente.png)  

* **Kit de 140 Cables puente** (2.45€): [Bricogeek](https://tienda.bricogeek.com/cables/831-kit-140-cables-puente-para-prototipado.html)  

## Cables Dupont

Son cables que tienen **dos pines** en sus extremos. Cada pin puede ser **macho** o **hembra**. En esta foto se muestran los dos tipos que vamos a usar: **Cable Hembra-hembra** y **cable macho-hembra**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/material-04-cables-dupont.svg)  

En esta foto se ven más detalles

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/material-05-cables-dupont-pines.svg)  

* **Cables dupont Macho-hembra** (1.6€): [BricoGeek](https://tienda.bricogeek.com/cables/1362-cables-dupont-macho-hembra-20-cm-40-unidades.html)
* **Cables dupont Hembra-hembra** (1.6€): [BricoGeek](https://tienda.bricogeek.com/cables/1363-cables-dupont-hembra-hembra-20-cm-40-unidades.html)  

## Conectores hembra

Tiras de conectores hembra, de 1 fila para soldar en placas de PCB. Los utilizaremos para construir placas que se puedan enchufar directamente a los pines machos de la Alhambra-II. Tienen un **paso de 2.54mm** (10 mils)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/material-06-pines-hembra-pcb.png)  

Se pueden comprar por separado, pero existen kits que incluyen además conectores macho rectos y acodados

* **Kit de 60 Conectores de diferentes tipos**: [Amazon](https://www.amazon.es/dp/B01MDRPUFU/?coliid=I3GRIBV4DXCFTZ&colid=3CHKS27T4TZ5O&psc=1&ref_=list_c_wl_lv_ov_lig_dp_it)  

## Placas de PCB prototipo

Son placas a doble cara para soldar componentes y conectores para PCBs. Con ellas se pueden hacer prototipos más duraderos que los que se hacen con las placas de prototipado

Vienen en diferentes tamaño, pero se pueden cortar fácilmente con **sierras de marquetería** para hacerlas del tamaño que queramos

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/material-07-pcbs-prototipado.png)  

Como son de doble cara podemos soldar componentes en cualquier de las dos caras. En las placas periféricas para conectar a la Alhambra-II pondremos los leds en una cara y los conectores en la otra

Hay kits que vienen sólo con los PCBs y otros que traen además los conectores:

* **Kit de 8 placas PCB** (6.95€): [BricoGeek](https://tienda.bricogeek.com/herramientas-de-prototipado/1140-kit-8-placas-pcb-doble-cara-perforadas-para-prototipos.html)
* **Kit de 20 PCB + 75 conectores** (15€): [Amazon](https://www.amazon.es/VooGenzek-Circuito-Conectores-Terminales-Tornillo/dp/B09NDP48TX/ref=pd_rhf_ee_s_pd_sbs_rvi_d_sccl_2_7/260-1535529-3696257?pd_rd_w=yvthJ&content-id=amzn1.sym.62196583-be11-4547-93c5-e3949187f4c7&pf_rd_p=62196583-be11-4547-93c5-e3949187f4c7&pf_rd_r=1FB07225K86E6276PK0E&pd_rd_wg=5hjrD&pd_rd_r=49d006d7-11cd-4f6b-a927-90c0d38ebcfa&pd_rd_i=B09NDP48TX&th=1)  

## Cable de wire-wrapping  
 
Para conectar los elementos que soldamos en los PCBs podemos usar cualquier cable. Sin embargo, resulta muy útil utilizar hilos finos de **0.25mm de diámetro**, que se usan normalmente con las herramientas de **wire-wrapping** (hilo filo que se enrolla en los pines de los componentes)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/material-08-wire-wrapping.png)

Como el hilo es muy fino (diámetro exterior de 0.55mm, interior de 0.25mm), se pueden colocar muchos en nuestro PCB ocupando poco espacio, lo que nos permite **hacer placas más pequeñas** y **más complejas**

*  **Rollo de hilo de wire-wapping** (15.65€): [Amazon](https://www.amazon.es/Wrapping-Red-circuito-Reparaci%C3%B3n-anti-oxidaci%C3%B3n-Wrapping/dp/B092PTLM1N/ref=sr_1_4_sspa?dib=eyJ2IjoiMSJ9.q3at12qD84xzw9ArYUxtekZB5Qj385gWM5nj8HH4-7nz1tzLrWlIhBeiAZr92b38mSwGGwoFkKW--X2MoQPNJkxe9oRVVBeQbsdS1FRmbbj0-q7Oz3TxCkP8FfRT0aszSk0hNRPBKlo9xvO_BKqZC_3kXV3nxijGewtiXzmIEUqiq2BV-NafAEdF26dYTMT5PO1bAkTEO1Ozw4tIU_P9TO0lL1574hpB26gYJkYw_6y5w7gkUWxi4TB0LwKTS7dKrf1daBn8mE05dDSLIVC7BACnDGQImvtGeibN_EmpTgs.3Ryk-O2QDVUVp4I3pvPeilJUGldLZGKu1KK2T93jLCo&dib_tag=se&keywords=wire+wrapping+wire&qid=1705518632&sr=8-4-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)

## Herramienta de wire-wrapping

Esta herramienta **NO ES NECESARIA**. La pongo aquí como referencia. Es muy útil para pelar los cables de wrapping y para enrollarlos en pines largos. Pero para soldar cables a prototipos PCB no es necesaria

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/material-09-wire-wrapping.png)  

* **Herramienta de wire-wrapping** (18€): [Amazon](https://www.amazon.es/dp/B07524GKFX/?coliid=I2EEDQC77T4M77&colid=3CHKS27T4TZ5O&ref_=list_c_wl_lv_ov_lig_dp_it&th=1)  

## Resumen de enlaces

Todos los enlaces anteriores están recopilados en esta tabla:

| Componente | Precio | Enlace |
|------------|--------|--------|
| Pack de 300 LEDs de 3mm y 5mm | 5.50€  | [BricoGeek](https://tienda.bricogeek.com/diodos-led/1397-pack-de-led-300-unidades-35mm.html) | 
| Pack de 750 LEDs de 3mm       | 10.30€ | [Amazon](https://www.amazon.es/gp/product/B097BQVPKQ/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1) |
| Mini breadboard               | 0.9€   | [BricoGeek](https://tienda.bricogeek.com/herramientas-de-prototipado/211-mini-breadboard-adhesiva.html)  |
| Kit de 140 Cables puente      | 2.45€  | [Bricogeek](https://tienda.bricogeek.com/cables/831-kit-140-cables-puente-para-prototipado.html) |
| Cables dupont Macho-hembra    | 1.6€   | [BricoGeek](https://tienda.bricogeek.com/cables/1362-cables-dupont-macho-hembra-20-cm-40-unidades.html) |
| Cables dupont Hembra-hembra   | 1.6€   | [BricoGeek](https://tienda.bricogeek.com/cables/1363-cables-dupont-hembra-hembra-20-cm-40-unidades.html) |
| Kit de 60 Conectores de diferentes tipos | 15.29€ | [Amazon](https://www.amazon.es/dp/B01MDRPUFU/?coliid=I3GRIBV4DXCFTZ&colid=3CHKS27T4TZ5O&psc=1&ref_=list_c_wl_lv_ov_lig_dp_it) |
| Kit de 8 placas PCB           | 6.95€  | [BricoGeek](https://tienda.bricogeek.com/herramientas-de-prototipado/1140-kit-8-placas-pcb-doble-cara-perforadas-para-prototipos.html) |
| Kit de 20 PCB + 75 conectores | 15€ | [Amazon](https://www.amazon.es/VooGenzek-Circuito-Conectores-Terminales-Tornillo/dp/B09NDP48TX/ref=pd_rhf_ee_s_pd_sbs_rvi_d_sccl_2_7/260-1535529-3696257?pd_rd_w=yvthJ&content-id=amzn1.sym.62196583-be11-4547-93c5-e3949187f4c7&pf_rd_p=62196583-be11-4547-93c5-e3949187f4c7&pf_rd_r=1FB07225K86E6276PK0E&pd_rd_wg=5hjrD&pd_rd_r=49d006d7-11cd-4f6b-a927-90c0d38ebcfa&pd_rd_i=B09NDP48TX&th=1) |
| Rollo de hilo de wire-wapping | 15.65€ | [Amazon](https://www.amazon.es/Wrapping-Red-circuito-Reparaci%C3%B3n-anti-oxidaci%C3%B3n-Wrapping/dp/B092PTLM1N/ref=sr_1_4_sspa?dib=eyJ2IjoiMSJ9.q3at12qD84xzw9ArYUxtekZB5Qj385gWM5nj8HH4-7nz1tzLrWlIhBeiAZr92b38mSwGGwoFkKW--X2MoQPNJkxe9oRVVBeQbsdS1FRmbbj0-q7Oz3TxCkP8FfRT0aszSk0hNRPBKlo9xvO_BKqZC_3kXV3nxijGewtiXzmIEUqiq2BV-NafAEdF26dYTMT5PO1bAkTEO1Ozw4tIU_P9TO0lL1574hpB26gYJkYw_6y5w7gkUWxi4TB0LwKTS7dKrf1daBn8mE05dDSLIVC7BACnDGQImvtGeibN_EmpTgs.3Ryk-O2QDVUVp4I3pvPeilJUGldLZGKu1KK2T93jLCo&dib_tag=se&keywords=wire+wrapping+wire&qid=1705518632&sr=8-4-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1) |
| Herramienta de wire-wrapping | 18€ | [Amazon](https://www.amazon.es/dp/B07524GKFX/?coliid=I2EEDQC77T4M77&colid=3CHKS27T4TZ5O&ref_=list_c_wl_lv_ov_lig_dp_it&th=1)  |

# Conexión de un LED a la Alhambra-II

Los pines de la Alhambra-II incorporan una **resistencia en serie de 200 ohm** lo que permite **encender LEDs directamente**, sin tener que añadir ninguna resistencia externa. Por ello podemos tomar cualquier LED, conectar su pata larga (el positivo) a un pin `Dx` de la Alhambra-II y la otra pata a cualquiera de los pines de `GND` (negros) 

El **esquema** es el siguiente:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-01-esquema.svg)  

El **LED** que usaremos es uno de **3mm**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-05-led.svg)  

## Ejemplo 1: Encender un LED indefinidamente

Para **probar el LED** utilizamos un circuito en icestudio como el siguiente:

([01-LED-on.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT16-AP-LED8/Ejemplos/01-LED-on.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-02-ledon.png)

Simplemente enviamos un `1` por el pin `D0`, por lo que el LED permanece encendido indefinidamente, siempre y cuando esté correctamente conectado

## Ejemplo 2: Parpadear un LED

Otra prueba clásica para un LED es hacerlo parpadear:

([02-LED-blink.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT16-AP-LED8/Ejemplos/02-LED-blink.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-18-ejemplo2.png)  

El periodo de parpadeo de este ejemplo es de medio segundo (500ms). Se está utilizando el componente **Heart-ms** de la colección **iceHeart**

## Conexión directa

Una forma muy sencilla de conectar un LED a la Alhambra II es pinchar la pata larga del LED (el positivo) al pin `Dx` de la Alhambra II (Por ejemplo el pin `D0`) y el otro pin se lleva al pin macho de GND. Esta conexión **no es muy estable**, pero sirve para hacer pruebas rápidas (por ejemplo comprobar si un LED está fundido o no)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-03-conn-dir.svg)  

En esta imagen se ven más detalles (el LED está apagado):

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-04-conn-dir.svg)  

## Conexión con dos cables hembra-hembra

Otra opción sencilla y rápida es utilizar dos cables hembra-hembra para conectar el LED

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-06-cables.svg)  

En este esquema se muestra la conexión a la Alhambra-II

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-07-Alhambra-led1-cables-hembra-hembra.svg)  

Este es el **montaje real**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-08-Alhambra-led1-cables-hembra-hembra.svg)  

En esta foto se pueden ver los detalles de conexión de los cables a los pines macho de la Alhambra-II

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-09-Alhambra-led1-cables-hembra-hembra.svg)  

## Conexión en protoboard

Una opción muy fácil también es usar una placa de prototipado (protoboard) donde colocar el LED y usar **cables macho-hembra** para conectar a la Alhambra II

Estos son los **componentes** a usar:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-10-protoboard.svg)  

Aquí el **esquema de conexión**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-11-protoboard_bb.svg)  

Este es el **Montaje real**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-12-protoboard_bb.svg)  

## Soldando un LED en un conector hembra de 3 vías

El LED de 3mm se puede soldar a un conector hembra de 3 vías y conectarlo así muy fácilmente a la Alhambra II. Partimos de una tira de pines hembra y usando unos alicates lo cortamos en **un conector de 3 pines** (1). Al realizar el corte es posible que haya que utilizar una lima para dejar los bordes lisos (ya que normalmente estos cortes no salen limpios)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/material-10-led-conector-hemra-3.svg)  

Luego cortamos con los alicates la pata del centro y por último soldamos el LED. Es importante hacer una marca en el conector para indicar cuál es GND (negativo)

Así es como queda conectado a la placa y con el LED encendido:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/material-11-led-conector-hembra-3-Alhambra.png)  

y aquí se pueden ver más detalles de la conexión:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/material-12-led-conector-hembra-3-Alhambra.png)   

## Soldando un LED en PCB prototipo

En vez de soldar el LED directamente al conector hembra, otra opción es crear un **mini-PCB** prototipo, con el LED soldado, junto a un conector hembra de 3 vías para la conexión a la Alhambra-II

Este PCB se puede crear de **muchas formas** y **tamaños**. En estos dos ejemplos que presento he construido **dos placas mínimas**, con el objetivo de hacerlas lo más pequeñas posibles

### Placa 1

En esta **primera versión** el PCB es alargado verticalmente. El LED verde está en la parte superior

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-13-pcb1-green.svg)  

Así es como queda cuando se conecta al pin `D0`:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-14-pcb1-green.png)  

Detalles de la conexión:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-15-pcb1-green.png)  

Esta placa es muy cómoda y se puede conectar en cualquiera de los pines de la Alhambra-II. El inconveniente es que el PCB es muy estrecho y cuesta cortarlo. Podría ser una opción muy interesante si se hace un PCB industrial

### Placa 2

En esta versión el PCB es más cuadrado, y el LED se sitúa a la derecha del conector (en vez de arriba):

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-16-pcb2-blue.svg)  

Así es como queda cuando se conecta al pin `D0`:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED1-17-pcb2-blue.svg)  

Esta placa es más fácil de cortar porque es más grande, y también es más fácil de soldar el LED y las conexiones al conector hembra

# Conexión de DOS LEDs a la Alhambra-II

Para conectar **2 LEDs** a la Alhambra-II, podemos usar lo mismo que hemos visto en el apartado anterior: conectar los leds directamente con cables, mediante protoboard, soldar a conectores de 3 vías, soldarlos en nuestro PCB prototipo...

En este apartado documentaremos algunos de ellos, para tenerlos como referencia

Este es el esquema genérico, común a todos los montajes:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED2-04-esquema.svg)  

## Ejemplo 3: Encender DOS LEDs indefinidamente  

Este es el circuito de prueba para encender DOS LEDs indefinidamente. Por defecto se usan los pines `D0` y `D1`

([03-two-LEDs-on.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT16-AP-LED8/Ejemplos/03-two-LEDs-on.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED2-01-ledon.png)  

Se utiliza el bloque **Copy** de 2 bits para obtener un bus de 2-bits a `1` que se saca hacia los dos LEDs. Lo interesante de este ejemplo es que escala fácilmente para encender N LEDs. Basta con colocar el bloque **copy** de N bits

## Ejemplo 4: Secuencia de prueba en DOS LEDs

Este circuito desplaza un bit a la derecha por los dos LEDs, lo que provoca el efecto de dos leds parpadeantes desfasados 180 grados. Pero tiene la ventaja de poderse usar para probar N leds. Se utilizan un **registro de desplazamiento a la derecha** (SR), de N bits

([04-two-LEDs-blink.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT16-AP-LED8/Ejemplos/04-two-LEDs-blink.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED2-02-sequence.png)  

## Conexión en placa de prototipado

El material que necesitamos es:

* 1 placa de prototipado (breadboard)
* 3 cables dupont macho-hembra
* 1 cable puente
* 2 LEDs de 3mm

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED2-03-protoboard.svg)  

Este es el esquema del montaje

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED2-05-esquema-protoboard.svg)  

En esta foto se muestra el **montaje real**, con los dos LEDs encendidos

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED2-06-protoboard.png)  

En este **vídeo** se muestra el sistema en funcionamiento, cuando se carga el **ejemplo 4**

[![Click to see the youtube video](http://img.youtube.com/vi/WBwxmuxlzcs/0.jpg)](https://www.youtube.com/watch?v=WBwxmuxlzcs)

## Conexión en dos conectores hembra de 3 pines  

Este proceso ya lo hemos visto en secciones anteriores. Pero ahora lo repetimos con **2 LEDs independientes**. Lo que obtenemos son 2 LEDs discretos que podemos conectar de forma independiente a los pines que queramos. Y la cantidad de LEDs que queramos

Para el caso de 2 LEDs necesitamos los **2 conectores hembra de 3 pines** y los **2 LEDs**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED2-07-conn-hembra-material.svg)  

Los **conectores hembra** los hemos cortado de la tira larga con unos alicates, y hemos limado la parte lateral

Cortamos las patas de los LEDs, cortamos el pin central del conector hembra, realizamos las soldaduras y obtenemos nuestros LEDs **listos para conectarse**. Hacemos unas muescas con el soldador para indicar la conexión a GND

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED2-08-conn-hembra.png)  

Lo conectamos a la **Alhambra-II** para probarlo. En este ejemplo se han utilizado los pines `D0` y `D1` para encender ambos LEDs

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED2-09-conn-hembra-alhambra.svg)  

En este **vídeo** lo vemos en acción. Ambos LEDs están parpadeando (usando el ejemplo 4):

[![Click to see the youtube video](http://img.youtube.com/vi/sKWNgI6ovs4/0.jpg)](https://www.youtube.com/watch?v=sKWNgI6ovs4)

## Conexión de 2 LEDs en PCB prototipo

En esta opción construimos nuestra placa soldando los componentes en un **PCB de prototipado**, que previamente hemos **cortado** con una segueta de marquetería

Soldamos los dos **LEDs de 3mm** en la cara superior y dos **conectores hembra de 2 pines** en la inferior. Utilizamos los **cables de wire-wrapping** para las conexiones

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED2-10-pcb.svg)  

Esta es la placa conectada a los pines `D0` y `D1`, con los dos leds encendidos. En la foto de la derecha se ven los detalles de conexión (los LEDS están apagados)  

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED2-11-pcb.svg)  

En este **vídeo** lo vemos en acción. Ambos LEDs están parpadeando (usando el ejemplo 4):

[![Click to see the youtube video](http://img.youtube.com/vi/A4vqPbVHH2A/0.jpg)](https://www.youtube.com/watch?v=A4vqPbVHH2A)

# Conexión de 8 LEDS a la Alhambra-II

Vamos a ver diferentes opciones para conectar **8 LEDS** a la Alhambra-II. Este número es **MUY IMPORTANTE** porque representa **UN BYTE** de información, que se utiliza muchísimo. Estos 8 LEDs, además, se pueden utilizar para **representar números de 16 y 32 bits**, mostrando en cada momento los bytes de diferentes pesos de estos números más grande

Por eso, para conectar 8 LEDS más fácilmente y **depurar** nuestros circuitos, se ha diseñado y construido la placa [AP-LED8-THT](https://github.com/FPGAwars/AP-LED8-THT), que se presenta en detalle en la última sección

Este es el **esquema genérico**, común a todos los montajes:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED8-01-esquema.svg)  

## Ejemplo 5: Encender 8 LEDs indefinidamente  

Este es el circuito de prueba para encender 8 LEDs indefinidamente, conectados en los pines `D0`-`D7`. Es similar al ejemplo 3, pero ahora el bloque **copy** es de **8 bits**

([05-eight-LEDs-on.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT16-AP-LED8/Ejemplos/05-eight-LEDs-on.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED8-02-ledon.png)  

## Ejemplo 6: Secuencia: Movimiento de un bit a la derecha

Este circuito **desplaza un bit a la derecha** por los **8 LEDs**. Cuando el bit llega al extremo derecho comienza de nuevo por la izquierda. El movimiento se realiza a velocidad constante. Se utiliza un **registro de desplazamiento a la derecha** (SR), de **8 bits**

([06-eight-LEDs-blink.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT16-AP-LED8/Ejemplos/06-eight-LEDs-blink.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED8-03-sequence.png)  

## Conexión en placa de prototipado

El material que necesitamos es:

* 1 placa de prototipado (breadboard)
* 9 cables dupont macho-hembra
* 7 cables puente cortos (separación de 200 mils (5mm))
* 8 LEDs de 3mm

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED8-04-protoboard.svg)  

Este es el esquema del montaje

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED8-05-fritzing.svg)  

En esta foto se muestra el **montaje real**, con los ocho LEDs apagados:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED8-06-montaje.png)  

Lo conectamos y cargamos el **ejemplo 5** para encender los LEDs y probarlos:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED8-07-montaje-on.png)  

En este **vídeo** se muestra el sistema en funcionamiento, cuando se carga el **ejemplo 6**

[![Click to see the youtube video](http://img.youtube.com/vi/1Al9aC-7zE0/0.jpg)](https://www.youtube.com/watch?v=1Al9aC-7zE0)

La opción más sencilla es usar una protoboard, pero tiene el **inconveniente** de que **los cables se sueltan** y es difícil reutilizarlo de un proyecto a otro. Hay que estar comprobando y rechequeando las conexiones con cada cambio. También cuando hay que llevarse el proyecto de un lugar físico a otro

## Conexión de 8 LEDs en PCB prototipo

Esta opción es **laboriosa** porque tienes que **soldar** la placa.  Pero tiene la ventaja de la **comodidad** una vez construida: cada vez que necesites 8 LEDs adicionales sólo tienes que conectarla y listo. El desarrollo de los prototipos es también más robusto. Los cables no se sueltan y se puede transportar más fácilmente

### Construcción de la placa

* **Material necesario**:
  * 1x**Placa de PCB prototipo** de 20x80mm. Tiene 28x6 taladros con paso de 100 mils (2.54mm)
  * 8x**LEDs de 3mm**
  * 2x**Conectores hembra de 8 pines** y paso de 2.54mm (100 mils)
  * **Cable de wrapping**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED8-PCB-01-material.svg)  

La placa de PCB prototipo es más grande de lo necesario. Para construir la placa la recortamos a un tamaño de **15x6 taladros**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED8-PCB-02-material.svg)  

En esta figura se muestra un diagrama de las conexiones. Las de la parte superior están hechas directamente con estaño, uniendo pines adyacentes. Las de la cara inferior están hechas con estaño (GND, negativo de los LEDs) y cables de wrapping (Positivo de los LEDs)  

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED8-PCB-03-top-connections.svg)  

Para montar la placa seguir las siguientes **instrucciones**:

1. **Insertar los LEDs** en la parte superior. Asegurarse de que se han introducido todos con la misma polaridad. La pata larga (+) debe estar mirando hacia arriba, y la corta (negativa) hacia abajo
2. Para cada LED, **soldar primero sólo una pata**. Asegurarse que su base está totalmente apoyada sobre la cara superior del PCB, para que el LED quede recto. Si sólo soldamos una pata es muy fácil recolocar el LED, simplemente calentando la soldadura. Cuando todos los LEDs están rectos y bien alineados, pasamos al punto 3
3. **Soldar la otra pata** de cada LED. Al terminar cortamos las patas para dejarlas a ras de la cara inferior
4. **Soldar el conector hembra** de 8 pines en la cara inferior (GND)
5. **Hacer todas las conexiones de GND**. Muchas se pueden hacer directamente con estaño. También se pueden utilizar las propias patas cortadas de los LEDs para unir todas las GNDs
6. **Tirar cables de wrapping** para unir las patas positivas de los LEDs con los puntos destino en el PCB
7. **Soldar el conector hembra de 8 pines** que falta en la cara inferior. Este conector conviene soldarlo el último para dejar espacio para meter el soldador y soldar los cables. Si se ha soldado primero el conector queda muy poco espacio libre y las soldaduras se complican 

Este es el aspecto de la placa: 

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED8-PCB-04-aspecto.svg)  

### Probando la placa

Aquí está la placa conectada a la Alhambra-II, y con los LEDs encendidos (Circuito del ejemplo 5 cargado). En la derecha se ven detalles de la placa, con los LEDs apagados

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED8-PCB-05-alhabra-ii.svg)  

En este **vídeo** lo vemos en acción (usando el ejemplo 6):

[![Click to see the youtube video](http://img.youtube.com/vi/1PQkYjDqyis/0.jpg)](https://www.youtube.com/watch?v=1PQkYjDqyis)

# Conexión de más LEDS a la Alhambra-II

En algunas aplicaciones necesitaremos tener todavía más LEDs conectados. Por ejemplo para mostrar **números de más de 8 bits** en binario, o representar **barras de progreso** más largas. En total en la Alhambra-II disponemos de **20 pines**, distribuidos en 3 conectores de 8, 6 y 6 bits. Por tanto, en total podemos conectar hasta **20 LEDs**. Que unidos a los 8 LEDS internos, nos da un total de **28 LEDS**

## Placa PCB prototipo LED6

Los LEDs los podemos conectar utilizando cualquiera de las formas indicadas en las secciones anteriores. Pero en este apartado utilizaremos **PCBs prototipos**, que nos permite reutilizar los LEDs más fácilmente. Una manera muy sencilla es construirse un **PCB de 6 LEDs**, que podemos conectar en los pines **D8-D13** y **DD0-DD5**. Si partimos de la placa de 8 LEDs conectada en D0-D7 y añadimos una de 6 LEDs, nos dará un total de 8+6 = **14 LEDs**. Si ahora conectamos otra de 6 LEDs, tendremos **20 LEDs**. Y si utilizamos los LEDs internos tendremos el máximo de **28 LEDs**

La placa **LED6** se construye de forma similar a la **LED8**. Hay que utilizar una placa de **11x6 taladros**. Este es el aspecto que tiene:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED6-PCB-01-aspecto.svg)  

La placa LED6 se puede conectar a los pines **D8-D13** o a los pines **DD0-DD5**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED6-PCB-02-alhambra-ii.svg)  

## Conexión de 14 LEDs

La **configuración** que usamos es conectar las siguientes placas:

* **LED8**: En los pines D0-D7
* **LED6**: En los pines D8-D13

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED14-01-conexion.png)  

### Ejemplo 7: Encender 14 LEDs indefinidamente  

Este es el circuito de prueba para encender **14 LEDs** indefinidamente, conectados en los pines `D0`-`D13`. Se utiliza el bloque **copy** de **14 bits**

([07-14-LEDs-on.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT16-AP-LED8/Ejemplos/07-14-LEDs-on.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED14-02-Ejemplo-7.png)  

### Ejemplo 8: Secuencia de 14 bits: Movimiento de un bit a la derecha

Este circuito **desplaza un bit a la derecha** por los **14 LEDs**. Cuando el bit llega al extremo derecho comienza de nuevo por la izquierda. El movimiento se realiza a velocidad constante. Se utilizan un **registro de desplazamiento a la derecha** (SR), de **14 bits**

([08-14-LEDs-blink.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT16-AP-LED8/Ejemplos/08-14-LEDs-blink.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED14-03-Ejemplo-8.png)  

### Pruebas

Este es el resultado cuando se carga el circuito del **ejemplo 7**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED14-04-Alhambra-leds-on.png)  

En este **vídeo** lo vemos en acción cuando se carga el circuito del **ejemplo 8**

[![Click to see the youtube video](http://img.youtube.com/vi/VXgaB3-0kxc/0.jpg)](https://www.youtube.com/watch?v=VXgaB3-0kxc)

## Conexión de 20 LEDs

La **configuración** que usamos es conectar las siguientes placas:

* **LED8**: En los pines D0-D7
* **LED6**: En los pines D8-D13
* **LED6**: En los pines DD0-DD5

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED20-01-conexion.png)  

### Ejemplo 9: Encender 20 LEDs indefinidamente

Este es el circuito de prueba para encender **20 LEDs** indefinidamente, conectados en los pines `D0`-`D13` y `DD0-DD5`. Se utiliza el bloque **copy** de **20 bits**

([09-20-LEDs-on.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT16-AP-LED8/Ejemplos/09-20-LEDs-on.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED20-02-Ejemplo-9.png)  

### Ejemplo 10: Secuencia de 20 bits: Movimiento de un bit a la derecha

Este circuito **desplaza un bit a la derecha** por los **20 LEDs**. Cuando el bit llega al extremo derecho comienza de nuevo por la izquierda. El movimiento se realiza a velocidad constante. Se utilizan un **registro de desplazamiento a la derecha** (SR), de **20 bits**

([10-20-LEDs-blink.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT16-AP-LED8/Ejemplos/10-20-LEDs-blink.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED20-03-Ejemplo-10.png)  

### Pruebas

Este es el resultado cuando se carga el circuito del **ejemplo 9**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED20-04-Alhambra-leds-on.png)  

En este **vídeo** lo vemos en acción cuando se carga el circuito **ejemplo 10**

[![Click to see the youtube video](http://img.youtube.com/vi/bTeZU9RdHwE/0.jpg)](https://www.youtube.com/watch?v=bTeZU9RdHwE)

## Conexión de 28 LEDs

Si en la configuración de 20 LEDs utilizamos los 8 LEDs integrados en la Alhambra II, tenemos un total de 28 LEDs

### Ejemplo 11: Encender 28 LEDs indefinidamente

Este es el circuito de prueba para encender **28 LEDs** indefinidamente, conectados en los pines `D0`-`D13`, `DD0-DD5` y LEDs integrados LED0-LED7. Se utiliza el bloque **copy** de **28 bits**

([11-28-LEDs-on.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT16-AP-LED8/Ejemplos/11-28-LEDs-on.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED28-01-Ejemplo-11.png)  

### Ejemplo 12: Secuencia de 28 bits: Movimiento de un bit a la derecha

Este circuito **desplaza un bit a la derecha** por los **28 LEDs**. Cuando el bit llega al extremo derecho comienza de nuevo por la izquierda. El movimiento se realiza a velocidad constante. Se utilizan un **registro de desplazamiento a la derecha** (SR), de **28 bits**

([12-28-LEDs-blink.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT16-AP-LED8/Ejemplos/12-28-LEDs-blink.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED28-02-Ejemplo-12.png)  

### Pruebas

Este es el resultado cuando se carga el circuito del **ejemplo 11**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/LED28-03-Alhambra-leds-on.png)  

En este **vídeo** lo vemos en acción cuando se carga el circuito **ejemplo 12**

[![Click to see the youtube video](http://img.youtube.com/vi/4EjmdYcSQL0/0.jpg)](https://www.youtube.com/watch?v=4EjmdYcSQL0)

# La placa AP-LED8-THT

La placa [AP-LED8-THT](https://github.com/FPGAwars/AP-LED8-THT) es un periférico para la Alhambra-II que incluye **8 LEDs** pasantes. Se conecta a los pines D0-D7

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/AP-LED8-01.png)  

La ventaja de utilizar un PCB industrial es que su uso es muy **cómodo** y **fiable**, además de tener documentación en la serigrafía

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/AP-LED8-02.svg)  

## Características

* **Dimensiones**: 37mm de largo por 16mm de ancho
* **Número de capas**: 2
* **Tipo de componentes**: pasantes (through hole (THT))
* **Programa de diseño**: [Kicad](https://www.kicad.org/) 7  
* **Número de LEDs**: 8
* **Pines**: D0-D7
* **Fabricación del primer lote**:
  * **Fabricante**: [PCBWAY](https://www.pcbway.com/) 
  * **Fecha**: 25-Enero-2024
  * **Cantidad**: 20 placas 
* **Repositorio**: https://github.com/FPGAwars/AP-LED8-THT
* **Licencia**: Placa certificada como **Hardware Libre**, por la [OSHWA](https://www.oshwa.org/)  
* **Identificador de certificación**: [ES000043](https://certification.oshwa.org/es000043.html)  

![](https://github.com/FPGAwars/AP-LED8-THT/blob/main/DOC/OSHWA-certification/certification-mark-ES000043-stacked.svg)  

## Esquema de la placa

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/AP-LED8-03-esquema.svg)  

## PCB

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/AP-LED8-04-pcb.svg)  

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/AP-LED8-05-pcb.png)  

El PCB es muy sencillo. Se ha diseñado así para que resulte muy fácil de replicar por estudiantes que estén aprendiendo a hacer PCBs. Se han utilizado componentes pasantes para que resulte más fácil de montar y soldar, para que los estudiantes lo aprendan y practiquen

En total se han fabricado 20 PCBs en esta primera tirada

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/AP-LED8-06-pcb.png)  

## Montaje de la placa

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/AP-LED8-07-montaje.svg)  

Para **montar la placa** necesitamos estos componentes:

* **8 LEDs de 3mm**
* **2 conectores hembra de 8 pines** (Paso de 2.54mm)

Para montarla hay que seguir estos pasos:

1. **Insertar los LEDs**, con la polaridad correcta. La pata más larga (+) hay que ponerla hacia arriba. La pata corta (-) entra por el pad cuadrado (inferior). Las patas hay que separarlas para que los LEDs no se caigan

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/AP-LED8-08-montaje.png)  

2. **Soldar una de las dos patas** de cada LED. Soldar una pata nos permite recolocar el LED fácilmente para que quede totalmente apoyado en el PCB, y sobre todo, que queden todos los LEDs alineados

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/AP-LED8-09-montaje.png)  

3. **Soldar la otra pata** de cada LED. Ahora ya se pueden cortar las dos patas

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/AP-LED8-10-montaje.png)  

4. **Soldar los conectores hembra**. Insertar los conectores hembra por la cara inferior, y soldarlos por la cara superior. Es importante soldar primero sólo un pin de un conector, y asegurarse de que el conector queda recto y totalmente apoyado en el PCB. Luego ya se pueden soldar el resto de pines. Se repite para el segundo conector. ¡Ya tenemos la placa lista!

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/AP-LED8-11-montaje.png)  

## Probando la placa

La placa la probamos usando los **ejemplos 5** y **6**: encender todos los LEDs y mostrar una secuencia de un LED desplazándose

### Encendiendo todos los LEDs

Si la placa se ha soldado correctamente, al cargar el **ejemplo 5** se deben encender todos los LEDs:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/AP-LED8-12-prueba-leds-on.png)  

### Secuencia: Movimiento de un bit hacia la derecha

Este es el resultado al cargar el circuito del **ejemplo 6**: un bit se desplaza hacia la derecha encendiendo el LED correspondiente. Al llegar a la derecha comienza de nuevo por la izquierda

[![Click to see the youtube video](http://img.youtube.com/vi/OHqdEKLn7Iw/0.jpg)](https://www.youtube.com/watch?v=OHqdEKLn7Iw)

### Ejemplo 13: Secuencia del coche fantástico  

Una secuencia "clásica" es la del **coche fantástico** (Knight rider) o la del **ojo de Cylon** de la serie **Galáctica**  
Este circuito está implementado mediante una **máquina de estados**. Hay dos estados: derecha e izquierda. Cuando se activan los extremos del registro de desplazamiento derecha-izquierda (endR, endL) se cambia al estado correspondiente para cambiar la dirección

Este es el circuito:

([13-LED8-cylon.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT16-AP-LED8/Ejemplos/13-LED8-cylon.ice))  
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/CT16-AP-LED8/AP-LED8-13-prueba-ejemplo-cylon.png)  

Y este es el **video** donde se muestra su funcionamiento:

[![Click to see the youtube video](http://img.youtube.com/vi/udTLXzjnCnY/0.jpg)](https://www.youtube.com/watch?v=udTLXzjnCnY)

# Conclusiones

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


