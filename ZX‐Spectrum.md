# Introducción

Gracias a los trabajos de [Jesús Arias](https://www.ele.uva.es/~jesus/), y a la nueva placa que ha creado, es posible construir ordenadores retro con la tarjeta Alhambra-II. En el grupo de FPGA está la información

Una de las cosas que ha realizado es la creación de un ZX-Spectrum capaz de ejecutar el juego Knight-Lore

El objetivo de esta documentación es crear un log con las pruebas para ponerlo en marcha en mi Alhambra-II

# LOG

## 2026-01-14

En este post de FPGAWARs Jesús empezó a enviar "juegos" en ordenadores retro:

https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/WhI3DWmgQOk

Para ponerlo en marcha necesito:

* ✅Alhambra-II con la placa multimedia

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/blob/master/wiki/ZX-Spectrum/2026-01-14-Alhambra2-Multimedia-shield.jpg)  

En este hilo de FPGAwars es donde Jesús comentó el diseño de la Multimedia Shield para la Alhambra-II: https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/RlrsWJvY4Zk/m/j6bV3Q12AwAJ

En este repo de Github está la información de la placa: https://github.com/jesari-git/Alhambra2media

Estoy siguiendo las instrucciones del primer mensaje del hilo **Videojuego en Alhambra II** de FPGAwars, que comienza con el **DEFENDER**. He colcado el jumper que está junto al PS2 en la posición PS2 (Venía en la posición USB)

* ✅Teclado PS2

Yo en su momento estuvo trabajando con el ps2, y tenía un teclado PS2 (que no se donde está). Voy a localizar primero esa documentación...

Este es el hilo de FPGAwars donde lo comenté: https://groups.google.com/g/fpga-wars-explorando-el-lado-libre/c/ysO-TZn8sEo/m/jZxRR-KRBgAJ

La documentación está aquí:  https://github.com/Obijuan/PS2-KeyBoard-FPGA/wiki

Tengo que localizar ese teclado ps2...Listo! Lo tenía en el trastero

* ✅Ninguna tarjeta SD insertada

* ✅Monitor VGA

* Ampli de audio conectado al jack "AOUT":

No tengo amplificador, pero voy a usar unos cascos con jack. Me imagino que servirán

Este es el escenario que tengo montado:






