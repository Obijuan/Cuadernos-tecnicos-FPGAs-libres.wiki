![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Portada/CT8-portada.png)

# Descripción

Aprenderemos a utilizar **elementos virtuales**: Interruptores, pulsadores y LEDs para **comunicarnos** con nuestros **circuitos reales** desde el ordenador, y poder así hacer pruebas más fácilmente. Usaremos los elementos que se encuentran disponibles en la **colección LOVE-FPGA**

# Historial

* **2019-Julio-20**: Version inicial del cuaderno técnico
* **2024-Abril-11**: Ejemplos adaptados a la nueva toolchain: apio-0.9.3. Eliminado el error en la verificación. Probados con icestudio 0.11.3wip (futura versión 0.12). Los pantallazos de los ejemplos no se han actualizado todavía


# Vídeo

* **Fecha**: 23 de Mayo del 2020

Haz click en la imagen para ver el **vídeo en Youtube**

[![Click to see the youtube video](http://img.youtube.com/vi/u5eY0O72oyo/0.jpg)](https://www.youtube.com/watch?v=u5eY0O72oyo&list=PLmnz0JqIMEzVo7w2pv6Q04QgRaBTkqR30&index=38)

# Icestudio

Todos los ejemplos se han probado con **Icestudio 0.12**. Usa esta versión o superior

# Colección

* [LOVE-FPGA-Collection-0.2.0.zip](https://github.com/FPGAwars/LOVE-FPGA-Collection/archive/v0.2.0.zip): Colección para este cuaderno técnico. Descargar e instalar [esta versión o superior](https://github.com/FPGAwars/LOVE-FPGA-Collection/releases)

# Ejemplos 

Todos los **ejemplos** de este cuaderno técnico están accesibles desde el menú **Archivo/Ejemplos/CT8-Examples** de Icestudio, una vez instalada y selecciona la [colección LOVE-FPGA](https://github.com/FPGAwars/LOVE-FPGA-Collection)

También los podrás encontrar en el [repositorio de este cuaderno ténico](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/tree/master/wiki/CT8-componentes-virtuales/Examples)

# Contenido

* [Introducción](#introducci%C3%B3n)
* [Componentes virtuales](#componentes-virtuales)  
  * [Variables booleanas](#variables-booleanas)
  * [Panel web de Prueba](#panel-web-de-prueba)
  * [Accediendo al panel la primera vez](#accediendo-al-panel-la-primera-vez)  
  * [Conexión del panel Web a la palca](#conexi%C3%B3n-del-panel-web-a-la-placa)  
* [LEDs virtuales](#leds-virtuales)
  * [Ejemplo 1: encendiendo un LED físico y otro virtual](#ejemplo-1-encendiendo-un-led-f%C3%ADsico-y-otro-virtual)  
    * [LED Virtual en la consola serie](#led-virtual-en-la-consola-serie)  
    * [LED Virtual en el panel Web de Test](#led-virtual-en-el-panel-web-de-test)  
  * [Ejemplo 2: Cambiando la variable booleana](#ejemplo-2-cambiando-la-variable-booleana)  
  * [Ejemplo 3: LED parpadeante](#ejemplo-3-led-parpadeante)  
  * [Ejemplo 4: Encendiendo el LED con pulsador real](#ejemplo-4-encendiendo-el-led-con-pulsador-real)  
  * [Ejemplo 5: Dos LEDs alternantes](#ejemplo-5-dos-leds-alternantes)  
  * [Ejemplo 6: Dos LEDs y dos pulsadores reales](#ejemplo-6-dos-leds-y-dos-pulsadores-reales)  
  * [Ejemplo 7: Contador de 4 bits en los LEDs](#ejemplo-7-contador-de-4bits-en-los-leds)  
  * [Bus de salida: Encadenando LEDs](#bus-de-salida-encadenando-leds)  
  * [Ejemplo 8: Conexión de 3 LEDs virtuales](#ejemplo-8-conexi%C3%B3n-de-3-leds-virtuales)  
    * [Configuración 1: Dos bloques LEDx1-bus y uno LEDx1-tx](#configuraci%C3%B3n-1-dos-bloques-ledx1-bus-y-uno-ledx1-tx)  
    * [Configuración 2: Un bloque LEDx2-bus y otro LEDx1-tx](#configuraci%C3%B3n-2-un-bloque-ledx2-bus-y-otro-ledx1-tx)  
    * [Configuración 3: Un bloque LEDx1-bus y otro LEDx2-tx](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.8:-Entrada-y-Salida-de-bits-con-componentes-virtuales#configuraci%C3%B3n-3-un-bloque-ledx1-bus-y-otro-ledx2-tx)  
  * [Ejemplo 9: Conexión de 8 LEDs virtuales](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.8:-Entrada-y-Salida-de-bits-con-componentes-virtuales#ejemplo-9-conexi%C3%B3n-de-8-leds-virtuales)
    * [Configuración 1: Bloque LEDx8](#configuraci%C3%B3n-1-bloque-ledx8)  
    * [Configuración 2: Bloques LEDx4-bus y LEDx4-tx](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.8:-Entrada-y-Salida-de-bits-con-componentes-virtuales#configuraci%C3%B3n-2-bloques-ledx4-bus-y-ledx4-tx)
* [Interruptores virtuales](#interruptores-virtuales)  
  * [Ejemplo 10: Un switch virtual conectado a un LED virtual y otro real](#ejemplo-10-un-switch-conectado-a-un-led-virtual-y-real)
    * [Switch virtual en la consola serie](#switch-virtual-en-la-consola-serie)  
    * [Switch virtual en el panel serie](#switch-virtual-en-el-panel-serie)  
  * [Ejemplo 11: Cambiando las variables booleanas](#ejemplo-11-cambiando-las-variables-booleanas)  
  * [Ejemplo 12: Probando una puerta NOT](#ejemplo-12-probando-una-puerta-not)  
  * [Ejemplo 13: Desplazando bits a diferentes velocidades](#ejemplo-13-desplazando-bits-a-diferentes-velocidades)  
  * [Ejemplo 14: Dos interruptores conectados a dos LEDs](#ejemplo-14-dos-interruptores-conectados-a-dos-leds)
  * [Ejemplo 15: Probando la puerta AND](#ejemplo-15-probando-la-puerta-and)  
  * [Ejemplo 16: Cuatro Interruptores conectados a LEDs](#ejemplo-16-cuatro-switches-conectados-a-leds)  
  * [Ejemplo 17: Suma de dos números de 2 bits](#ejemplo-17-suma-de-dos-n%C3%BAmeros-de-2-bits)  
  * [Ejemplo 18: Encadenando interruptores](#ejemplo-18-encadenando-interruptores)  
* [Pulsadores Virtuales](#pulsadores-virtuales)  
  * [Ejemplo 19: Pulsador virtual conectado a un LED](#ejemplo-19-pulsador-virtual-conectado-a-un-led)  
  * [Ejemplo 20: Pulsador virtual con memoria](#ejemplo-20-pulsador-virtual-con-memoria)  
  * [Ejemplo 21: Contador de pulsaciones de 4 bits](#ejemplo-21-contador-de-pulsaciones-de-4-bits)  
  * [Ejemplo 22: Arranque de una secuencia en los LEDs](#ejemplo-22-arranque-de-una-secuencia-en-los-leds)  
  * [Ejemplo 23: Dos pulsadores: Contador con incremento y reset](#ejemplo-23-dos-pulsadores-contador-con-incremento-y-reset)  
  * [Ejemplo 24: Moviendo LEDs hacia la izquierda y la derecha](#ejemplo-24-moviendo-leds-hacia-la-izquierda-y-derecha)  
  * [Ejemplo 25: Cuatro pulsadores en cuatro LEDs](#ejemplo-25-cuatro-pulsadores-en-4-leds)
  * [Ejemplo 26: Encadenamiento de pulsadores](#ejemplo-26-encadenamiento-de-pulsadores)  
* [Combinando pulsadores, interruptores y LEDs virtuales](#combinando-pulsadores-interruptores-y-leds-virtuales) 
  * [Ejemplo 27: Capturando un dato en un registro](#ejemplo-27-capturando-un-dato-en-un-registro) 
  * [Ejemplo 28: Captura y manipulación de un dato de 8 bits](#ejemplo-28-captura-y-manipulaci%C3%B3n-de-un-dato-de-8-bits)  
  * [Ejemplo 29: Calculadora para suma de dos números de 4 bits](#ejemplo-29-calculadora-para-suma-de-dos-n%C3%BAmeros-de-4-bits)  
  * [Ejemplo 30: Cuatro interruptores y cuatro pulsadores virtuales en los 8 LEDs](#ejemplo-30-cuatro-interruptores-y-cuatro-pulsadores-virtuales-en-los-8-leds)  
* [Botones de Control del panel Web de Test](#botones-de-control-del-panel-web-de-test)  
  * [Botón de Sync](#bot%C3%B3n-de-sync)
  * [Botón de Reset](#bot%C3%B3n-de-reset)  
* [Usando el panel Web en Local, sin conexión a internet](#usando-el-panel-web-en-local-sin-conexi%C3%B3n-a-internet)  
* [Conclusiones](#conclusiones)
* [Autor](#autor)
* [Licencia](#licencia)
* [Créditos y agradecimientos](#cr%C3%A9ditos-y-agradecimientos)
* [Enlaces](#enlaces)

## Introducción

Para **probar nuestros** circuitos utilizamos **pulsadores**, **interruptores** y **LEDs**. Mediante los interruptores y pulsadores **inyectamos** bits desde el **exterior**. El circuito procesa la información y a través de los LEDs **visualizamos** los resultados de salida

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Intro-01.png)

La mayoría de las **placas** incorporan **LEDs** y **pulsadores** precisamente para hacer estas pruebas. En la placa **Alhambra II**, por ejemplo, tenemos **8 LEDs de salida** y **dos pulsadores de entrada**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Intro-02.png)

 Además podemos **conectar** Leds, pulsadores o interruptores **externos** en los pines, según lo que necesitemos. Todo esto lo vimos con **mucho detalle** en los **tutoriales 8**, **9** y **10** del [Curso de electrónica digital para makers con FPGAs Libres](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki). En este **escenario** se han conectado un **LED** y **pulsador externos** a la FPGA, a través de los pines **D13** y **D0** respectivamente. Los componentes están situados sobre una **placa de prototipado** (protoboard)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Intro-03.png)
 
Los **circuitos** los diseñamos en el **ordenador**. Esto nos permite utilizar el propio ordenador para **enviar bits** y **mostrar** los resultados devueltos en la **pantalla**, en vez de utilizar los **elementos físicos**. Así logramos disponer de **todos los bits** de entrada y salida que queramos, aunque en la placa **no tengamos** pines de sobra. O en caso de **NO** tener suficientes LEDs, switches o pulsadores para conectar externamente

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Intro-04.png)

Las entradas llegan a nuestros circuitos a través del **pin rx** del **puerto serie** donde un **componente hardware de interfaz** obtiene los bits como si hubiesen sido producidos por interruptores o pulsadores físicos. Los **bits de salida** se envía de vuelta al pc también por el puerto serie, a través del **pin tx**, mediante otro **bloque hardware de interfaz**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Intro-05.png)

Puedes encontrar más información sobre el **manejo del puerto serie** en el [tutorial 30 del curso de Electrónica digital con FPGAs libres](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-30:-Puerto-serie)


## Componentes virtuales

Los elementos que **reemplazan** a los **interruptores**, **pulsadores** y **LEDs** los denominamos **componentes virtuales**. En este cuaderno técnico usaremos los **tres componentes virtuales disponibles** en la [colección LOVE-FPGA](https://github.com/FPGAwars/LOVE-FPGA-Collection) versión **0.1.0**: **pulsadores**, **interruptores** y **LEDs**. Todos ellos son elementos que manejan **1 bit**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/comp-virt-01.png)

Cada **componente virtual** tienes **dos partes**, una **software** que se aloja en el **PC** y otra **hardware** que está dentro de la **FPGA**. En este **dibujo** está representada esta idea para un **interruptor**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/comp-virt-02.png)

Para su **parte software** típicamente usaremos una **representacion gráfica** que es **interactiva**. Usando el teclado o el ratón accionamos el componente. También podemos hacer que esta representación sea simplemente **texto** ASCII, visible desde un **terminal serie** de comunicaciones. O de forma general, podemos usar un programa hecho por nosotros (en python, c , Javascript...) para definir su comportamiento

La **parte hardware** son **bloques de Icestudio** que incluimos en nuestros circuitos. En las siguientes secciones los veremos con más detalles. En esta figura se muestra una **panorámica** general de los **componentes virtuales** y sus dos **partes**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Intro-06.png)

### Variables booleanas

Los **componentes virtuales** que usaremos en este cuaderno técnicos son de **1 bit**: sólo pueden estar en **dos estados**: encendido (1) y apagado (0). Cada componente virtual está **asociado** a una **variable booleana** que denotaremos mediante **una única letra**. Típicamente usaremos **a**, **b**, **c**, etc.

Estos nombres de las varaibles son muy importante ya que son el **mecanismo** para establecer **la relación** entre **la parte software** y la **parte hardware** del componente virtual

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Intro-07.png)

Las entradas y las salidas **son independientes**. Por ello, si tenemos un interruptor asociado a la **variable booleana de entrada a**, es posible tener un **LED asociado a la variable booleana de salida a**. No hay interferencia, ya que son **canales independientes**

### Panel web de prueba

La **parte software** de los **elementos virtuales** se puede implementar con **cualquier programa**. En este cuaderno técnico usaremos un **panel Web**, que se ejecuta en el navegador. Los elementos se han implementado en el **lenguaje javascript**

Al **panel** nos conectamos a través de este enlace: [PANEL WEB DE TEST](https://fpgawars.github.io/LOVE-FPGA/Releases/v0.1.0/Web-panels/panel.html). Tiene esta pinta:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-11.png) 

Incorpora **4 interruptores** (switches) asociados a las variables booleanas de entrada **a**, **b**, **c** y **d**, **4 pulsadores** asociados a **e**, **f**, **g** y **h**, y **8 LEDs** asociados a las variables booleanas de salida desde la **a** hasta la **h**

### Accediendo al panel la primera vez

Para acceder al **Panel de pruebas** pinchamos en este enlace: [Panel de pruebas de 8 entradas y 8 salidas](https://fpgawars.github.io/LOVE-FPGA/Releases/v0.1.0/Web-panels/panel.html). Es importante que usemos un **navegador que soporte WebSerial**, que es una nueva interfaz que permite a los **programas javascript** que se ejecuta en el **navegador** acceder al puerto serie para **comunicarse** con el hardware

Puedes encontrar **más información** en el [Capítulo 37: WebSerial y FPGAs](https://github.com/Obijuan/videoblog/wiki/Cap%C3%ADtulo-37:-Webserial-y-FPGAs) del Videoblog

Al día de hoy, el **WebSerial** es todavía experimental y está soportado por los navegadores [Chromium](https://www.chromium.org/Home), [Chrome](https://www.google.com/intl/es_es/chrome/) y Edge. En este cuaderno técnicos usaremos Chromium, que es **software libre**. La versión que estoy usando es la 81.0.4044.122 

Como Webserial es experimental, **NO** está habilitado por defecto todavía, por lo que al conectarnos al panel nos aparecerá un **mensaje rojo** indicando que nuestro navegador **no soporta Webserial**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-12.png)

Activarlo es muy sencillo, sólo hay que poner en la **barra de navegación** esta URL:

```
chrome://flags/#enable-experimental-web-platform-features
```

Nos fijamos en la primera opción: **Experimental Web Platform Features**, que por defecto estará desabilitada (Disabled)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-13.png)

La **activamos** (Enabled). En la parte inferior nos aparecerá una nueva opción indicando que **relancemos** el navegador para que se active la nueva opción 

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-14.png)

Se nos abrirá de nuevo el navegador, en la misma página de configuración. Ahora nos volvemos a conectar a la [URL del PANEL](https://fpgawars.github.io/LOVE-FPGA/Releases/v0.1.0/Web-panels/panel.html). Y nos aparecerá el panel completo, sin el mensaje en rojo anterior, auque estará **deshabilitado**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-15.png)

Este **proceso de configuración**, que **sólo hay que hacerlo la primera vez**, se muestra en este **vídeo**:

[![Click to see the youtube video](http://img.youtube.com/vi/2EeAGieWyEI/0.jpg)](https://www.youtube.com/watch?v=2EeAGieWyEI)

### Conexión del panel web a la placa

Para acceder al **puerto serie**, primero tenemos que **abrirlo** pinchando en **Connect**. Esto es obligatorio siempre, porque **por motivos de seguridad**, el navegador no deja acceder al puerto serie a los programas en javascript, sin nuestro consentimiento

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-16.png)

Se nos abre una ventana con los **nombres de los dispositivos serie** que podemos abrir. Estos nombres cambiarán de un sistema operativo a otro. En **Linux**, si lo que tienes es conectada una placa **Alhambra II**, debemos abrir el dispositivo **TTYUSB1**. Lo seleccionamos y pinchamos en **Connect**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-17.png)

Si todo ha ido bien se **habilitarán** los elementos del panel y ya podremos empezar a usarlos

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-11.png) 

## LEDs virtuales

Los **LEDs virtuales** son componentes de **salida**: sacan la información de la FPGA hacia el PC. Están asociados a **variables booleanas de salida**

El **bloque básico** para trabajar con un **único LED** se encuentra en la colección LOVE-FPGA en el menú **Outputs/LEDx1/LEDx1**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-01.png)

Por su entrada **bit** se introduce el **estado del LED**: un 1 para **encender** y un 0 para **apagarlo**, igual que un led real. Tiene una única salida que se conecta al **pin TX** del **puerto serie**, para que la información la reciba el PC. Como **parámetro** se especifica el nombre de la **variable booleana de salida** a la que está asociado ese **LED**

### Ejemplo 1: Encendiendo un LED físico y otro virtual

Vamos a encender nuestro primer **LED virtual**. Lo hacemos de forma muy parecido a cómo encendimos nuestro primer LED real en el [Tutorial 4](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-4:-Mi-primer-circuito.-Encendiendo-un-led): Conectar un bit constante **1** a su entrada

En este ejemplo encedemos el **LED0** (real) y el **LED virtual** asociado a la variable booleana **a**

([01-LED-real-virt.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/01-LED-real-virt.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej01-1.png)

La **constante 1** la conectamos directamente a la **entrada bi**t del bloque **LEDx1**, y su **salida tx** al pin TX de la FPGA. Establecemos el **nombre de la varaible booleana** poniendo **"a"** (entre comillas) en la caja de entrada de parámetros. Es importante hacer notas que este nombre **sólo** puede contener un **único carácter**

**Sintetizamos** y **cargamos** el ejemplo en la placa. Veremos cómo el **LED real** (LED0) se **enciende**, como era de esperar 

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej01-2.jpg)

Para **comprobar** el **LED virtual** utilizaremos **diferentes partes software**, que iremos analizando en los siguientes apartados

#### LED virtual en la consola serie 

El componente **LEDx1** lo que hace es **enviar** el **estado del LED** por el **puerto serie**, a la velocidad de **115200 baudios**. El **formato** del paquete enviado está formado por **3 caracteres**: El **nombre** de la variable booleana (una letra), el **valor** de esa variable (0/1) y el carácter de **fin de línea** (/n)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-02.png)

En el caso del **ejemplo 1**, el nombre de la variable que hemos usado es **a** y su valor **1** (encender el LED). Al arrancar el circuito se enviará la cadena "a1/n", donde /n es el carácter ASCII 10

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-03.png)

Por tanto, para **comprobar** su funcionamiento, basta con **abrir** un **terminal de comunicaciones serie**, configurarlo a 115200 baudios, y apretar el **botón de reset** del circuito. Nos aparecerá la cadena "a1"

A partir de la **versión 5.1-200403** de **Icestudio** (nithtly build) tenemos acceso a un **terminal serie** integrado. Vamos a usarlo para comprobar el ejemplo 1. Pinchamos en el **icono del menú** situado en la parte **inferior izquierda**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-04.png)

Se despliega el menú. **Pinchamos** en la opción que pone **Serial Term**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-05.png)

Aparece una ventana nueva para configurar los parámetros de la conexión. Ya están configurados con los valores correctos por defecto. Pinchamos en el botón de **Reload Serial Devices**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-06.png)

En la siguiente ventana elejimos el **dispositivo serie** asociado a **nuestra placa**. En nuestro caso elegimos la Alhambra-II, que en mi máquina línux está asociada a puerto serie **/dev/ttyUSB1**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-07.png)

Pinchamos en **Connect**. Nos aparece una ventana con el **terminal serie**, en negro, sin ningún carácter en su interior, sólo el **cursor blanco**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-08.png)

Al apretar el **pulsador de reset**, para que arranque el circuito de nuevo, el mensaje **a1** aparece en el terminal, y el cursor salta a la siguiente línea. El LED0 permanecerá encendido

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-09.png)

Si apretamos otra vez el pulsador de reset, el **mensaje** se volverá a enviar

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-10.png)

Cuando usamos el **terminal serie**, el **LED virtual** es la propia **variable booleana** y su valor. Si se recibe el mensaje **a1**, significa que el LED está **encendido**. Si se recibiese **a0**, que está **apagado**

En este **vídeo** se muestra el funcionamiento:

[![Click to see the youtube video](http://img.youtube.com/vi/ccmbjqrl9cg/0.jpg)](https://www.youtube.com/watch?v=ccmbjqrl9cg)

#### LED virtual en el panel web de Test

Ver los componentes virtuales en la consola es muy útil para depurar su funcionamiento, sin embargo para usarlos con nuestros circuitos es mucho más interesante verlos de **forma visual**, representados **gráficamente** en la **pantalla**. Utilizaremos el [Panel web](https://fpgawars.github.io/LOVE-FPGA/Releases/v0.1.0/Web-panels/panel.html) que vimos anteriormente, que incorpora 4 interruptores (switches), 4 pulsadores y **8 LEDs**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-11.png) 

En este ejemplo nos fijamos en los **LEDs** de la parte inferior (donde pone OUTPUTS). Vemos que tienen todos una **letra** en la parte superior: es el **nombre de la variable booleana** a la que están asociados. El LED que se activará será el **a**

Desde el panel nos conectamos al hardware como ya vimos en los apartados anteriores. Si pulsamos el **botón de reset** en la placa (y tenemos cargado el ejemplo 1), veremos cómo el **LED virtual a** se enciende. **¡Nuestro primer LED virtual!**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/leds-18.png)

En este **vídeo** se muestra el proceso

[![Click to see the youtube video](http://img.youtube.com/vi/y1xlV4H5uBs/0.jpg)](https://www.youtube.com/watch?v=y1xlV4H5uBs)

### Ejemplo 2: Cambiando la variable booleana

En este **circuito** repetimos el ejemplo 1, pero **cambiando** el nombre de la **variable booleana** asociada al LED. En vez de **a** la llamaremos **b**. Sólo tenemos que cambiarlo en la caja superior de entrada del parámetro

([02-LED-real-virt-b.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/02-LED-real-virt-b.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej02-1.png)

Al probarlo desde el **terminal serie** de icestudio, al hacer un reset aparece el mensaje **b1**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej02-2.png)

Al **probarlo** desde el **panel web** veremos cómo ahora el LED que se enciende es efectivamente el **b**, y no el "a" como antes. Antes de probarlo es importante partir del **estado inicial**, en el que todos los LEDs están apagados. Bien pulsado el **botón superior de Reset del panel**, o bien recargando la página y abriendo nuevamente el puerto serie

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej02-3.png)

También es **importante** asegurarse de que **antes de abrir el puerto serie desde el panel**, se encuentre cerrado el puerto desde el terminal de icestudio (o desde cualquier otro terminal que estuviésemos usando), de lo contrario no funcionará correctamente. Puede ocurrir que se abra el terminal de icestudio, que olvidemos cerrarlo y que abramos en paralelo el puerto serie desde el panel. **No funcionará** porque hay **dos aplicaciones** accediendo al mismo puerto serie. **¡Cuidado!**

### Ejemplo 3: LED parpadeante

Este es el **clásico ejemplo** del **LED parpadeante**, que hemos hecho muchísimas veces en los tutoriales para aprender el concepto de bombeo de bits. Pero ahora los bits los enviaremos tanto a un **LED físico** como a uno **virtual**

([03-LED-parpadeante.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/03-LED-parpadeante.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej03-2.png)

El **circuito** es igual que el ejemplo 1, pero cambiando el bit 1 constante por un **corazón de 1Hz**. El LED virtual está asociado a la variable booleana **a**. Desde el terminal serie lo que veremos es cómo se **alternan** los mensajes **a0** y **a1**, cada uno en una línea:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej03-3.png)

Los mensajes aparecen **periódicamente**, cada medio segundo. Pinchando en el botón de **Clean** se borra lo que había previament en el terminal

**Cerramos** el terminal serie pinchando en **Disconnect** y abrimos el **panel**. Tras conectarnos el **LED virtual a** empezará a parpadear

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej03-4.gif)

En este **vídeo** vemos las pruebas del funcionamiento

[![Click to see the youtube video](http://img.youtube.com/vi/1bUIUztQZwU/0.jpg)](https://www.youtube.com/watch?v=1bUIUztQZwU)

### Ejemplo 4: Encendiendo el LED con pulsador real

Como último ejemplo de manejo de un **único LED virtual** vamos a utilizar **un pulsador real** para encender y apagar tanto el LED virtual como el LED real

([04-LED-virtual-pulsador-real.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/04-LED-virtual-pulsador-real.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej04-1.png)

Al verlo en el **terminal**, inicialmente aparece el mensaje **a0** tras hacer un reset. Si apretamos sale **a1** y al soltar el pulsador aparece otra vez a0. En el **panel web** directametne vemos cómo se enciende el LED virtual al apretar el pulsador y cómo se apaga al soltarlo. En este **vídeo** demos la **demostración**

[![Click to see the youtube video](http://img.youtube.com/vi/ldtY2pA4crM/0.jpg)](https://www.youtube.com/watch?v=ldtY2pA4crM)

### Ejemplo 5: Dos LEDs alternantes

Empezamos los experimentos con **dos LEDs virtuales**. Los haremos **parpadear alternativamente**, en paralelo con **dos LEDs reales**. Los LEDs están asociados a las **variables booleanas** de salida **a** y **b**

Para conectar dos LEDs virtuales fácilmente usamos el **componente LEDx2**, que se encuentra en **Output/LEDx2/LEDx2**. Mediante un corazón bombeamos un bit y su **negado** a la frecuencia de **1Hz**. El bit y su negado se insertan en un **bus de 2-bits**, que se lleva al componente LEDx2 y a los LEDs reales

([05-LED-virtualx2-alternantes.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/05-LED-virtualx2-alternantes.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej05-1.png)

Si abrimos el **terminal serie** vemos cómo los valores de las variables booleanas a y b **cambian** cada medio segundo. En este pantallazo se ha partido de la **situación de reset**: se envían los mensajes **a0** y **b1**. Al cabo de medio segundo invierten sus valores y se envían los mensajes **a1** y **a0**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej05-2.png)

Las **variables booleanas** sólo se envían al PC cuando se detecta que ha habido un **cambio** entre el valor actual y el previamente enviado al PC. Si no han cambiado no se hacen transmisiones

Cuando activamos el **panel web**, vemos cómo los **LEDs virtuales** a y b parpadean **alternativamente**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej05-3.gif)

En este **vídeo** vemos el funcionamiento tanto en la **consola serie** como en los **LEDs virtuales** del **panel Web**

[![Click to see the youtube video](http://img.youtube.com/vi/UAF2uWbbVR4/0.jpg)](https://www.youtube.com/watch?v=UAF2uWbbVR4)

### Ejemplo 6: Dos LEDs y dos pulsadores reales

Para entender bien cómo se **envían** las **variables booleanas** al PC usaremos este ejemplo en el que **dos pulsadores reales** establecen el estado de los LEDs reales y virtuales. Con **SW1** cambiamos un LED y con **SW2** el otro. Este es el **circuito**:

([06-LED-virtualx2-pulsadores-realesx2.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/06-LED-virtualx2-pulsadores-realesx2.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej06-1.png)

Lo **probamos** primero en el **terminal serie**. Al hacer un **reset** se envían los mensajes **a0** y **b0**, ya que ningún pulsador está apretado. Si ahora pulsamos **SW1**, se envía **a1**, y al soltarlo **a0**. Pero como b NO ha cambiado, no se envía ningún mensaje sobre b. Si ahora pulsamos **SW2**, se envía **b1**, y al soltarlo **b0**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej06-2.png)

En este **vídeo** lo vemos en funcionamiento tanto en el **terminal serie** como en el **panel web**:

[![Click to see the youtube video](http://img.youtube.com/vi/m2N0zCmzYhU/0.jpg)](https://www.youtube.com/watch?v=m2N0zCmzYhU)

### Ejemplo 7: Contador de 4bits en los LEDs

Si queremos utilizar **4 LEDs virtuales** incluimos el **bloque LEDx4**, disponible en **Output/LEDx4/LEDx4**. Como **ejemplo** implementaremos un **contador de 4 bits**, cuyas salidas se sacan tanto en 4 LEDs reales como en 4 virtuales. Este contador se incrementa cada segundo

([07-Contador-4bits-LEDs-virtuales.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/07-Contador-4bits-LEDs-virtuales.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej07-1.png)

Los LEDs están asociados a las **variables booleanas** de salida **a**, **b**, **c** y **d**. Primero lo probamos en el **terminal serie**. Al hacer un **reset** se envían las cuatro variables con su valor a 0: **a0**,**b0**, **c0** y **d0**. Luego **solo** se envían las que **cambian**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej07-2.png)

Este es el resultado en el **panel web**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej07-3.gif)

Y en este **vídeo** se muestra en funcionamiento tanto en la **consola** como en el **panel**:

[![Click to see the youtube video](http://img.youtube.com/vi/0cFNXTSBff4/0.jpg)](https://www.youtube.com/watch?v=0cFNXTSBff4)

### BUS de salida: Encadenando LEDs

Para mostrar información en **varios LEDs**, usamos los bloques LEDx1, LEDx2, LEDx4... que tienen **un número de bits ya prefijado**. Son muy cómodos porque basta con añadir el módulo que queramos y conectarlo al **pin de TX**

Sin embargo, nos puede interesar conectar **más LEDs**, o **agruparlos** en **nuevos bloques** que no están disponibles por defecto en la colección LOVE-FPGA

Cualquier **LED virtua**l que queramos añadir, tenemos que **conectarlo** al **bus de salida** que denominamos **VOB** (Virtual Output Bus). Todos los elementos se conectan en cadena, acoplando uno al anterior. El **primer elemento**, el situado más a la derecha, es **diferente** del resto: Se encarga de realizar la **transmisión al PC** y por ello lleva el **sufijo TX**

Este es el bloque **LEDx1-tx**. Es similar al bloque **LEDx1** que ya hemos usado, pero tiene una entrada y una salida para conectarse al **bus VOB**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/bus-01.png)

Como este es el **último bloque** de la cadena, por su **bus VOB** de salida están las **señales de estado del puerto serie** que indican si está **libre** o no para que otro componente posterior lo use. Estas señales se deben **inyectar** en el bus VOB de entrada del resto de componentes (lo veremos en los siguientes ejemplos)

El **resto de bloques** se conectan directamente al bus VOB, encadenando uno tras otro. Se usa el **sufijo -bus** para indicar que son **componentes intermedios** que se conectan al bus. Este es el ejemplo de un componente intermedio de 1-bit, para insertar un **LED vitual**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/bus-02.png)

Por la **entrada** de bus de la **izquierda** se conecta el **elemento anterior**, y por el bus de salida de la **derecha** al **elemento siguiente**. El primer elemento, el de la izquierda del todo, debe estar conectado a la salida del elemento de más a la derecha (realimentación de bus)

### Ejemplo 8: Conexión de 3 LEDs virtuales  

Como **ejemplo** vamos a conectar un **contador de 3 bits** a 3 LEDs virtuales (y también a los 3 reales). Se puede hacer de muchas formas, combinando bloques de 1 y 2 LEDs. El único requisito es que el **último componente** debe ser de **tipo TX**, conectado al **pin TX** del **puerto serie**. Vamos a hacer **3 configuraciones** diferentes para practicar

#### Configuración 1: Dos Bloques LEDx1-BUS y uno LEDx1-TX

En esta configuración tenemos un **bus de 3 bloques**. El de más a la derecha es **LEDx1-TX**. Su salida de bus se lleva a la entrada del **primer bloque** de la izquierda, mediante una **etiqueta**, para que las señales de estado del **puerto serie** lleguen al resto de componentes

([08-LEDsx3-conf1.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/08-LEDsx3-conf1.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej08-1.png)

Al probarlo en el **panel web** veremos el **contador** de tres bits en los **LEDs virtuales** **a**,**b** y **c**. En esta **animación** vemos su funcionamiento:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej08-4.gif)

#### Configuración 2: Un bloque LEDx2-bus y otro LEDx1-tx

Se encadenan dos bloques, uno de **dos LEDs** seguido de otro de **un LED**. El bloque de la derecha es **LEDx1-tx** y el de la izquierda **LEDx2-bus**

([08-LEDsx3-conf2.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/08-LEDsx3-conf2.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej08-2.png)

El **funcionamiento** es exactamente igual que el de la configuración 1

#### Configuración 3: Un bloque LEDx1-bus y otro LEDx2-tx

Es el inverso de la configuración 2. Sólo hay dos bloques. El primero es **LEDx1-bus**, de sólo un LED y el segundo **LEDx2-tx**, de dos LEDs

([08-LEDsx3-conf3.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/08-LEDsx3-conf3.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej08-3.png)

El **funcionamiento** es exactamente igual que el de las configuraciones 1 y 2

### Ejemplo 9: Conexión de 8 LEDs virtuales

Como último ejemplo de manejo de los LEDs, usaremos los **8 LEDs virtuales** disponibles en el **panel web** de prueba. Existen **muchísimas configuraciones** para hacerlo, mediante la **encadenación** de los bloques de LEDs virtuales. Algunas configuraciones posibles son: 7 bloques LEDx1-bus y uno LEDx1-tx, 3 bloques LEDx2-bus y uno LEDx2-tx, 1 bloque LEDx4-bus y otro LEDx4-tx, etc.

Veremos dos configuraciones, como ejemplo, una con el **bloque LEDx8** y otra con los bloques **LEDx4-bus** + **LEDx4-tx**. Para ambos ejemplos utilizaremos un **registro de desplazamiento** hacia la **izquierda** de **8 bits** inicializado con el **valor 1**. Este bit se mueve hacia la izquierda y cuando llega al final comienza otra vez desde el principio

#### Configuración 1: Bloque LEDx8

La forma más rápida y sencilla de acceder a los **8 LEDs** es mediante el **bloque LEDx8**. El **registro de desplazamiento** se incializa con el valor **1** y se va rotando hacia la izquierda a la velocidad de **4Hz**. Este valor se saca por los **8 LEDs reales** y los **8 Virtuales**

([09-LEDsx8-conf1.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/09-LEDsx8-conf1.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej09-1.png)

Esto es lo que nos aparece si lo probamos en la **consola**. Tras el reset inicial, se envían las **8 variables** booleanas con sus valores iniciales. Todas a 0 menos la de menor peso (h) que está a 1. A continuación g se pone a 1, y h a 0. Luego f a 1 y g a 0... y así sucesivamente. Por cada desplazamiento del bit se producen **dos cambios** en las variables booleanas

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej09-2.png)

En esta **animación** se ve el efecto en el **panel web**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej09-3.gif)

En este **vídeo** muestran las pruebas, tanto en el **terminal serie** como en el **panel web**

[![Click to see the youtube video](http://img.youtube.com/vi/X4QWkSggp3w/0.jpg)](https://www.youtube.com/watch?v=X4QWkSggp3w)

#### Configuración 2: Bloques LEDx4-bus y LEDx4-tx

Otra manera de disponer de 8 LEDs es por ejemplo mediante el encadenamiento del dos bloques de 4 LEDs, el primero de tipo LEDx4-bus y el segundo LEDx4-TX:

([09-LEDsx8-conf2.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/09-LEDsx8-conf2.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/ej09-4.png)
 
El funcionamiento es **exactamente igual** que en la anterior configuración

## Interruptores virtuales

Los **Interruptores virtuales** son componentes de **entrada**: reciben información del exterior y la introducen en nuestro circuito. Están asociados a **variables booleanas de entrada**

El **bloque básico** para trabajar con un **único interruptor** se encuentra en la colección LOVE-FPGA en el menú **Inputs/Switchx1/Switchx1**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-01.png)

Por el **pin RX** recibe el **mensaje desde el PC**, indicando el **nombre de la variable booleana** y el valor del interruptor. Si este nombre coincide con el que tenemos asignado a este interruptor, su valor (0,1) sale por la pata **bit**. Además, cada vez que haya un **cambio** en el valor, se emitirá un tic por **ch** (change). Estos cambios pueden ser bien de 0 a 1 o bien de 1 a 0. Adicionalmente, los cambios de 0 a 1 se indican por su salida **on**, y los cambios de 1 a 0 por **off**

### Ejemplo 10: Un switch conectado a un LED Virtual y real

Comenzamos con **un único switch virtual**, asociado a la variable booleana de entrada **a**. Su salida la conectamos al **LED real 7** y al **LED virtual a**. De esta forma, cada vez que activemos el interruptor virtual, se encenderán ambos LEDs. Este es el **circuito**:

([10-Switch-LED.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/10-Switch-LED.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-02.png)

Los **nombres de las variables booleanas** de entrada y de salida son **independientes**. Aunque tengan el mismo nombre, como en este ejemplo, son dos variables distintas.  Tenemos una **a** para referirnos al estado del interruptor y otra variable **a** diferente para el estado del **LED virtual**

El **switch virtual** lo conmutaremos desde diferentes **partes softare**, igual que el LED. Veremos de ejemplo de aceso desde el **terminal serie** y el **panel web** de test

#### Switch virtual en la consola serie

El componente **Switchx1** está esperando a recibir por el puerto serie un mensaje, a la velocidad de **115200 baudios**. El **formato** de este mensaje es **el mismo** que el ya conocemos de los LEDs. Está formado por **3 caracteres**: El **nombre** de la variable booleana (una letra), el **valor** de esa variable (0/1) y el carácter de **fin de línea** (/n)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-03.png)

La única diferencia es que ahora **este mensaje es de entrada**: llega desde el PC, mientras que en el caso de los LEDs es de salida, hacia el PC

En el caso del **ejemplo 10**, el nombre de la variable de entrada que hemos usado es **a**. Así, si se recibe el mensaje **a1** (terminado en /n)  significa que el interruptor se ha activo, y cuando se recibe **a0** que se ha apagado (0)

Por tanto, para **probar** el interruptor virtual no hay más que abrir el **terminal serie** y enviar alguno de estos mensajes: a1/n ó a0/n. Si se escribe cualquier otra cosa, el componente Switchx1 lo ignorará. Sólo cuando se reciban los 3 caracteres esperados, entonces actuará

Usaremos el **terminal serie** de icestudio para las pruebas (pero valdría cualquier otro). Por defecto, en los terminales serie lo que se escribe por el teclado se envía directamente al dipositivo pero **NO se muestra** en la pantalla. Pero para que sea más fácil usarlo, pinchamos en la opción que pone **Echo local**. Así, lo que tecleemos se mostrará en la pantalla, además de enviarlo a la FPGA

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-04.png)

Inicialmente el LED real LED7 estará apagado. En el terminal escribimos el mensaje **a1** (y pulsamos ENTER). El **LED se encenderá** y en el terminal nos aparecerá otro mensaje **a1**. El primero ha sido el que hemos introducido nosotros, para activar el interruptor asociado a la variable booleana **a**. Pero el segundo es el que nos envía el **componente LEDx1** para encender el **LED virtual a**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-05.png)

Si ahora escribimos **a0** y pulsamos ENTER, el **LED7 se apagará**, y nos aparecerá el otro mensaje **a0** en la consola indicando que el **LED virtual** a está también **apagado**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-06.png)

#### Switch virtual en el panel serie

El [Panel web de test](https://fpgawars.github.io/LOVE-FPGA/Releases/v0.1.0/Web-panels/panel.html) incorpora cuatro interruptores virtuales asociados a las variables booleanas de entrada **a**, **b**, **c** y **d**

Inicialmente el LED7 estará apagado. Al conectarlo al panel todos los **switches están apagados** también:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-07.png)

Haciendo **click** con el ratón sobre el interruptor **a** pasará a la **posición on**, enviará el mensaje correspondiente a la FPGA y se encenderá el **LED real**. El circuito de la FPGA reenvía el bit del pulsador al **LED virtual**, por lo se envía un mensaje de vuelta al PC y el **LED virtual a** se **enciende** también:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-08.png)

Si volvemos a hacer click sobre el interruptor a, pasará a su **posición off** y los dos LEDs, el real y el virtual también se apagarán

Además de **usar el ratón** para conmutar los interruptores, podemos **pulsar** en el teclado **la tecla** con el nobre de su variable booleana asociada. En este ejemplo, pulsando **a** realizamos la conmutación del interruptor

En este **vídeo** lo vemos en funcionamiento, tanto desde la **consola serie** como desde el **panel web**

[![Click to see the youtube video](http://img.youtube.com/vi/rfQnBTO-aho/0.jpg)](https://www.youtube.com/watch?v=rfQnBTO-aho)

### Ejemplo 11: Cambiando las variables booleanas

Este es el mismo ejemplo 10: un interruptor virtual conectado a un LED virtual y a uno real, pero usando **otras variables booleanas**. El **pulsador** está asociado a la **variable booleana de entrada b**, y el LED a la **variable booleana de salida c**

([11-Switch-LED-2.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/11-Switch-LED-2.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-09.png)

Ahora, al probarlo en el **terminal serie** tenemos que enviar el **mensaje "b1"** (+ENTER) para activar el interruptor, que hará que se encienda el LED7. En la consola recibiremos el **mensaje "c1"** indicando que el LED virtual c está encendido. Para apagarlo escribimos **"b0"** y recibimos en la consola **"c0"**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-10.png)

Desconectamos el terminal serie y abrimos el **panel web**. Ahora tenemos que actuar sobre el **interruptor b**, y vemos cómo se enciende el **LED c**. La **conmutación** del interruptor b la hacemos bien mediante el **ratón** o bien apretando la **tecla b**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-11.png)

En este **vídeo** lo puedes ver en funcionamiento

[![Click to see the youtube video](http://img.youtube.com/vi/hNwPf6diUoY/0.jpg)](https://www.youtube.com/watch?v=hNwPf6diUoY)

### Ejemplo 12: Probando una puerta NOT

Los **interruptores** son muy útiles para probar el **funcionamiento de puertas lógicas**. Con ellos establecemos el **valor de sus entradas** y comprobamos su salida. Es especialmente útil para enseñar empíricamente cómo funcionan, y determinar su **tabla de verdad**

La puerta más sencilla es la **NOT**. En este ejemplo conectamos el **interruptor "a"** a una **puerta NOT**, y su salida la mostramos en el **LED real 7** y en el **LED virtual b**

([12-Switch-NOT-LED.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/12-Switch-NOT-LED.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-12.png)

Lo probamos primero en el **terminal serie**. Lo abrimos, activamos el **Eco local** y pulsamos el **botón de Reset**. Inicialmente todos los pulsadores virtuales están siempre a 0, por lo que la **variable booleana a** de entrada estará a **0**, y lo que se recibe por la puerta NOT es un 1, así que la **variable booleana b** (LED) estará a **1**, y el **LED7 encendido**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-13.png)

Ahora **activamos** el interruptor virtual escribiendo **a1**. El **LED se apaga** y en la consola aparece el mensaje **b0**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-14.png)

Ahora **desactivamos** el interruptor virtual escribiendo **a0**. El LED se enciende y aparece el mensaje **b1**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-15.png)

Comprobamos que la variable **booleana b** (el LED) siempre está en el estado contrario a la **variable a** (Interruptor)

Lo comprobamos usando el **panel web**. Lo arrancamos, nos conectamos y pulsamos **RESET** en la placa. El LED virtual b estará encendido

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-16.png)

Ahora **activamos** el **pulsador a**. El LED b se **apaga**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-17.png)

En esta **animación** se muestra el funcionamiento del panel:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-18.gif)

En **este vídeo** se muestra un ejemplo de funcionamiento en la **consola serie** y en el **panel web**

[![Click to see the youtube video](http://img.youtube.com/vi/gg0AuDbBgVM/0.jpg)](https://www.youtube.com/watch?v=gg0AuDbBgVM)

### Ejemplo 13: Desplazando bits a diferentes velocidades

Utilizaremos **8 LEDs de salida** para mostrar el **desplazamiento de un bit** de izquierda a derecha, a **dos velocidades**: lenta y rápida. Esta velocidad se determina mediante un **interruptor virtual**. Cuando está a **cero** la velocidad será de **1Hz**, y cuando está a uno, será de **4Hz**

([13-Switch-shift-LEDsx8.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/13-Switch-shift-LEDsx8.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-19.png)

Observa que NO hemos establecido los nombres de las variables de los 8 LEDs. En ese caso se usan los **nombres por defecto**, que son los mismos que hay en el panel: Desde la "a" hasta la "h"

En esta **animación** se muestra en funcionamiento en el **panel web**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-19.gif)

En este **vídeo** vemos también el funcionamiento en los LEDs reales, y tanto con el **panel web** como con el **terminal serie**

[![Click to see the youtube video](http://img.youtube.com/vi/hQBs9739bqg/0.jpg)](https://www.youtube.com/watch?v=hQBs9739bqg)

### Ejemplo 14: Dos interruptores conectados a dos LEDs

Para utilizar **dos interruptores** como entrada usamos el **bloque Switchx2**, disponible en el menú **Input/Switchx2/Switchx2**. Se usa exactamente igual que en el caso de 1 interruptor, pero las salidas son **buses de dos bits** (un bit por interruptor)

En este ejemplo usamos los **interruptores a** y **b** para controlar los **LEDs viruales** **g** y **h** y los **LEDs reales 1** y **0**

([14-Switchx2-LEDsx2.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/14-Switchx2-LEDsx2.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx2-01.png)

El estado del **interruptor a** está disponible en el **bit de mayor de peso** de su salida *bit*, y el **interruptor b** en el de menor peso. Este bus se conecta directamente a los **LEDs virtuales** y a los **reales**

Al probarlo con un terminal y pulsar Reset, aparecen los mensajes **g0** y **h0** indicando que ambos LEDs virtuales están apagados. Si escribimos *a1* se enciende el LED1 y se recibe **g1**. Si escribimos **b1** se enciende el LED0 y se recibe **h1**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx2-02.png)

Para apagar los LEDs escribimos **a0** y **b0**

En este **pantallazo** vemos los **dos LEDs encendidos** cuando activamos los **interruptores a** y **b**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx2-03.png)

En **animación** lo vemos en **funcionamiento**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx2-04.gif)

Y en este **vídeo** se prueba tanto en la **consola serie** como en el **panel web**:

[![Click to see the youtube video](http://img.youtube.com/vi/o8LcL0mVjXA/0.jpg)](https://www.youtube.com/watch?v=o8LcL0mVjXA)

### Ejemplo 15: Probando la puerta AND

Con los **interruptores a** y **b** comprobaremos el **funcionamiento** de una **puerta AND**. La salida la sacamos por el **LED virtual h** y por uno real (LED0). Sólo cuando **ambos** interruptores, a y b, estén **activados**, se **encenderá el LED**. Estará apagado en el resto de casos

([15-Switchx2-Puerta-AND.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/15-Switchx2-Puerta-AND.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx2-05.png)

Lo probamos en la **consola serie**. Al hacer **reset**, la salida de la puerta es 0, por lo que aparece el mensaje **h0**. Accionamos el **interruptor a** escribiendo el mensaje **a1**. El LED no se enciende. Ahora accionamos el **interruptor b** y el **LED se enciende**. Se recibe el mensaje **h1**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx2-06.png)

Repetimos la prueba usando el **panel web**. El **LED virtual h** sólo se enciende cuando los dos interruptores **a** y **b** están **activados**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx2-07.png)

En esta **animación** se comprueban los **4 casos** posibles: la **tabla de verdad** de la AND

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx2-08.gif)

Y en este **vídeo** lo probamos tanto en la **consola serie** como en el **panel web**

[![Click to see the youtube video](http://img.youtube.com/vi/Cl-iesA5X4o/0.jpg)](https://www.youtube.com/watch?v=Cl-iesA5X4o)

### Ejemplo 16: Cuatro Switches conectados a LEDs

Para utilizar **cuatro interruptores** colocamos el **bloque Switchesx4**, que se encuentra en el menú **Inputs/Switchx4/Switch4**. El funcionamiento es exactamente igual que el bloque Switchx2, pero ahora los **buses son de 4 bits**, en vez de dos. En este ejemplo conectamos los **interruptores a**,**b**,**c** y **d** a los **LEDs virutales e**,**f**,**g** y **h**, así como a los **LEDs reales** 3,2,1 y 0

([16-Switchx4-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/16-Switchx4-LEDs.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx4-01.png)

Arrancamos la consola serie y pulsamos reset. Nos aparecen los mensajes de que los 4 LEDs virtuales está apagados: **e0**, **f0**,**g0** y **h0**. Empezamos a activar los interruptores. Activamos el interruptor a con el mensaje **a1**. Se enciende el LED real 3 y el virtual e, por lo que recibimos el mensaje **e1**. Activamos el interruptor b con **b1** y recibimos **f1**. Así hasta activar el interruptor d con **d1**, y recibiendo el mensaje **h1**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx4-02.png)

Se han indicado con **flechas rojas** las variables booleanas de entrada que hemos establecido nosotros escribiendo el mensaje **manualmente**

Ahora lo probamos en el **panel web**. Activamos todos los interruptores y vemos cómo se **encienden** sus correspondientes **4 LEDs virtuales** y **4 LEDs reales**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx4-03.png)

En esta **animación** se activan consecutivamente los interruptores a,b,c y d, y luego se desactivan en el mismo orden

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx4-04.gif)

En este **vídeo** lo vemos en funcionamiento tanto en la **consola serie** como en el **panel web**

[![Click to see the youtube video](http://img.youtube.com/vi/n7moikqeWt4/0.jpg)](https://www.youtube.com/watch?v=n7moikqeWt4)

### Ejemplo 17: Suma de dos números de 2 bits

Los **interruptores** nos permiten introducir **números en binario** en nuetros circuitos. En este ejemplo utilizamos los **interruptores virtuales** para introducir **dos números** de **dos bits**. Uno se introduce por **a** y **b** (siendo a el de mayor peso) y el otro por **c** y **d** (donde c es el de mayor peso). El circuito **calcula** su **suma** y muestra el resultado en los **tres LEDs virtuales** **f**, **g** y **h**

([17-Switchx4-suma-numeros-2bits.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/17-Switchx4-suma-numeros-2bits.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx4-05.png)

Lo **probamos** directamente desde el **panel web** con la suma 2 + 3 = 5, que en binario sería **10** + **11** = **101** 

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx4-06.png)

En esta **animación** se muestran en funcionamiento, sumando varios números. El circuito de sumar es **combinacional** por lo que en cuanto cambia un interruptor se realiza la suma

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx4-07.gif)

En este **vídeo** se muestra en funcionamiento el **panel web** y se pueden ver también los **LEDs reales**

[![Click to see the youtube video](http://img.youtube.com/vi/yIDaZTlw3g8/0.jpg)](https://www.youtube.com/watch?v=yIDaZTlw3g8)

### Ejemplo 18: Encadenando interruptores

Podemos colocar tantos interruptores como queramos, **encadenando** uno detrás de otro usando los **bloques** que terminan con el sufijo **-rx** y **-bus**. Como ejemplo usaremos los **bloques Switchx1-rx** y **Switchx2-bus** para **encadenar tres pulsadores**, asociados a las variables booleanas **a**, **b** y **c**


![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-bus-02.png)

Este bloque recibe los **comandos** que envía el PC por el **puerto serie**, a través de su entrada **rx**. Si el mensaje coincide con el nombre de su variable booleana saca su valor por la salida bit (y envía los tics correspondientes por las otras salidas). Pero si el mensaje no es para ese bloque, entonces lo **reenvía** por el **bus VIB** al siguiente componente (VIB: Virtual Input Bus)

De esta forma, usamos **primero** el componente **Switchx1-rx** y luego **encadenamos** todos los **Switchx1-bus** que queramos

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switch-bus-01.png)

En este **circuito de ejemplo** conectamos **3 interruptores virtuales** a **3 LEDs virtuales**. Igual que ocurría con la conexión de los LEDs encadenados, hay **muchas configuraciones** posibles. Aquí hemos elegido la de colocar **1 bloque Switchx1-rx** y **dos Switchx2-bus**:

([18-Switchx3-bus-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/18-Switchx3-bus-LEDs.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx3-01.png)

En esta **animación** se muestra en funcionamiento:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/switchesx3-02.gif)

## Pulsadores virtuales

Los **Pulsadores virtuales** son componentes de **entrada**: reciben información del exterior y la introducen en nuestro circuito. Están asociados a **variables booleanas de entrada**

El **funcionamiento** es muy parecido al de los interruptores, con la diferencia de que **los pulsadores vuelven a su estado inicial** cuando se dejan de apretar. Así, la pulsación de un **botón** genera **dos transiciones**, una para su **activación** y otra para su **desactivación**. Los interruptores permanecen siempre de manera estable en la posición en la que se hayan colocado

El **bloque básico** para trabajar con un **único pulsador** se encuentra en la colección LOVE-FPGA en el menú **Inputs/Pushbuttonx1/Pushbuttonx1**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx1-02.png)

El bloque funciona **igual** que switchx1. Por el **pin RX** recibe el **mensaje desde el PC**, indicando el **nombre de la variable booleana** y el valor del pulsador. Si este nombre coincide con el que tenemos asignado a este pulsador, el valor (0,1) sale por la pata **bit**. Además, cada vez que haya un **cambio** en el valor, se emitirá un tic por **ch** (change). Estos cambios pueden ser bien de 0 a 1 o bien de 1 a 0. Adicionalmente, los cambios de 0 a 1 se indican por su salida **on**, y los cambios de 1 a 0 por **off**

### Ejemplo 19: Pulsador virtual conectado a un LED

Para **probar** su funcionamiento conectamos un **único pulsador virtual**, asociado a la **variable booleana e**, al **LED virtual a** y al **LED real 0**

([19-Button-LED.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/19-Button-LED.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx1-01.png)

Primero lo probamos en la **consola serie**. Su funcionamiento es **EXACTAMENTE igual** que el del **interruptor**. Al hacer **reset**, se envía el estado del LED virtual a mediante el mensaje **a0**. Simulamos el **pulsador apretado** escribiendo el mensaje **e1**. Se enciende el **LED real** y nos devuelve el mensaje **a1** indicando que el **LED virtual a** está encendido

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx1-03.png)

**Dejar de apretar el pulsador** (vuelta a reposo) lo simulamos escribiendo el mensaje **e0**, por lo que el **LED real** se **apaga** y también el **virtual**, recibiéndose el mensaje **a0**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx1-04.png)

En esta **animación** vemos el funcionamiento desde el **panel web**. El pulsador estará apretado tanto tiempo como mantengamos pulsado el botón del ratón. Así podemos hacer **pulsaciones rápidas** o **lentas**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx1-05.gif)

En este **vídeo** lo vemos en funcionamiento tanto en la **consola serie** como en el **panel web**. El pulsador virtual también se puede activar **pulsando la tecla** correspondiente a su nombre. En este ejemplo si apretamos la **tecla e** se activa el pulsador, y vuelve al reposo cuando la soltamos

[![Click to see the youtube video](http://img.youtube.com/vi/HaTu20p8atg/0.jpg)](https://www.youtube.com/watch?v=HaTu20p8atg)

### Ejemplo 20: Pulsador virtual con memoria

Los **pulsadores** no tienen memoria: una vez que se dejan de pulsar, vuelven a su posición de reposo (0). Para que recuerden el estado se añade un **biestable T**. De esta forma, al apretar una vez se activan, y permanecen a on. Al volver a apretarlos se desactivan. En este **ejemplo** convertimos un **pulsador virtual** en uno con memoria, que **cambia de estado** cada vez que se pulsa

([20-Button-memory-LED.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/20-Button-memory-LED.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx1-06.png)

Lo probamos primero en la **consola serie**. Tras el **reset** el **LED virtual a** está apagado (**a0**). Al apretar el pulsador (**e1**) se enciende el LED: **a1**. Ahora al "soltarlo" (**e0**) el LED virtual no cambia, sigue en su estado de encendido

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx1-07.png)

Para **apagarlo** hay que enviar otra vez el mensaje **e1**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx1-08.png)

Se entiende mucho más fácilmente probándolo desde el **panel web**. En esta **animación** se muestra el **funcionamiento**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx1-09.gif)

Y en este **vídeo** se pueden ver todas las pruebas, tanto en consola como en el **panel web**

[![Click to see the youtube video](http://img.youtube.com/vi/2u4YuVBIZj4/0.jpg)](https://www.youtube.com/watch?v=2u4YuVBIZj4)

### Ejemplo 21: Contador de pulsaciones de 4 bits

En este ejemplo usaremos el **pulsador virtual e** para **incrementar** un **contador de 4 bits**. De esta forma contaremos las veces que se pulsa el botón, hasta llegar a 16, donde el contador da la vuelta y comienza a contar desde cero. La señal que nos interesa es la **salida on**, que **emite un tic** cuando el **pulsador se aprieta** (pero permanece a 0 cuando se suelta)

([21-Button-Counter-4-bits-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/21-Button-Counter-4-bits-LEDs.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx1-10.png)

En esta **animación** se muestra en **funcionamiento**. Las primeras 8 pulsaciones se hacen lentamente, y las 8 siguientes más rápido

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx1-11.gif)

En este **vídeo** se pueden ver los **LEDs reales** además de los **virtuales**. El contador se **incrementa** haciendo click con el **ratón** en el **pulsador virtual e**, así como pulsando la **tecla e**

[![Click to see the youtube video](http://img.youtube.com/vi/exIgnTqONBM/0.jpg)](https://www.youtube.com/watch?v=exIgnTqONBM)

### Ejemplo 22: Arranque de una secuencia en los LEDs

En este **ejemplo** usamos el **pulsador virtual e** como **botón de arranque** de una secuencia de 16 estados que se muestra por los **8 LEDs virtuales** y **reales**. Hasta que no termine no se puede arrancar una nueva, pulsando el botón

([22-Button-sequence-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/22-Button-sequence-LEDs.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx1-12.png)

El circuito utiliza una **máquina de contar de 4 bits** que direcciona una tabla de 16 posiciones. El **pulsador virtual e** emite el **tic de arranque.** La secuencia por defecto hace que el LED se mueve de derecha a izquierda y luego de izquierda a derecha

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx1-13.gif)

En este **vídeo** se muestra en funcionamiento y se puede ver la secuencia en los **LEDs virtuales** y **reales**. Se activa tanto usando el ratón como la **tecla e**

[![Click to see the youtube video](http://img.youtube.com/vi/ZAsMXCRsqOw/0.jpg)](https://www.youtube.com/watch?v=ZAsMXCRsqOw)

### Ejemplo 23: Dos pulsadores: Contador con incremento y reset

Para utilizar **dos pulsadores** usamos el **bloque Pushbuttonx2**, disponible en el **menú Inputs/Pushbuttonsx2/Pushbuttonx2** de la colección LOVE-FPGA. En este ejemplo utilizamos el **pulsador virtual e** para incrementar en una unidad un **contador de 4 bits**, y el **pulsador virtual f** para **inicializarlo** a 0

([23-Buttonx2-counter-reset-LED.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/23-Buttonx2-counter-reset-LED.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx1-14.png)

Para **incrementar** el contador se usa el **bit más significativo** de la **salida on**, del **pulsador e**, ya que queremos que sea efectivo sólo al apretar (y no al soltar). Para el **reset** se usa el **bit menos significativo** de la **salida bit**, que se corresponde con el **pulsador f**. Mientras este pulsador esté apretado, el contador estará en reset 

En esta **animación** se muestra el funcionamiento en el **panel web**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx2-01.gif)

Y en **vídeo** se puede ver también el efecto en los **LEDs reales** y en los **LEDs virtuales**. Además de con el ratón, los pulsadores se activan con las **teclas e** y **f**

[![Click to see the youtube video](http://img.youtube.com/vi/OWzmFYt24JM/0.jpg)](https://www.youtube.com/watch?v=OWzmFYt24JM)

### Ejemplo 24: Moviendo LEDs hacia la izquierda y derecha

En este ejemplo usamos los **pulsadores virtuales e** y **f** para **desplazar un bit** hacia la **izquierda** o la **derecha**. Se usan los 8 LEDs virtuales y los 8 LEDs reales

([24-Buttonx2-left-right-LED.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/24-Buttonx2-left-right-LED.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx2-02.png)

Los **pulsadores** actúan sobre las entradas de **incremento** y **decremento** de un **contador de 3 bits**, con tope. Una vez que ha alcanzado unos de los límites (superior o inferior) no se permite que lo rebase. Esta salida se lleva a los **8 LEDS** a través de un **decodificador de 3 a 8**

En esta **animación** se ve su funcionamiento dede el **panel web**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx2-03.gif)

Y en este **vídeo** lo vemos en funcionamiento en los **LEDs reales** y **Virtuales**

[![Click to see the youtube video](http://img.youtube.com/vi/1EHbK_31Y3s/0.jpg)](https://www.youtube.com/watch?v=1EHbK_31Y3s)

### Ejemplo 25: Cuatro pulsadores en 4 LEDs

Podemos utilizar **4 pulsadores** mediante el bloque Pushbuttonx4 disponible en el menú **Inputs/Pushbutonsx4/Pushbuttonx4**. Como **ejemplo** de funcionamiento los conectamos a **4 LEDs virtuales** y **4 reales**:

([25-Buttonx4-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/25-Buttonx4-LEDs.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx4-01.png)

En esta **animación** vemos su funcionamiento

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/buttonx4-02.gif)

### Ejemplo 26: Encadenamiento de pulsadores

Los **pulsadores** también se pueden **encadenar** para utilizar todos los que se necesiten. Esto lo hacemos mediante los módulos que tienen los **sufijos -rx** y **-bus**. El primero es el que **recibe los datos desde el PC**, y el segundo es el que **recibe los mensajes desde otro bloque** a través del **bus VIB**: Virtual Input Bus.  

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/pushbutton-bus-01.png)

A través del bus VIB **encadenamos** todos los módulos con el **sufijo -bus** que queramos

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/pushbutton-bus-02.png)

Como ejemplo vamos a encadenador **3 pulsadores virtuales** usando **un bloque pushbuttonx1-rx** y **dos pushbuttonx1-bus**. Este es el **circuito de prueba** que conecta **3 pulsadores virutales** a **tres LEDs virtuales** y a **tres LEDs reales**

([26-Buttonx3-LEDs-bus.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/26-Buttonx3-LEDs-bus.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/pushbutton-bus-03.png)

## Combinando Pulsadores, interruptores y LEDs virtuales

Los **tres componentes virtuales binarios** que hemos usado en este cuaderno técnico: pulsadores, interruptores y LEDs los podemos utilizar simultáneamente para **probar nuestros circuitos**. Mostraremos algunos ejemplos sencillos

### Ejemplo 27: Capturando un dato en un registro

Utilizaremos los **4 interruptores** para introducir un **número binario** en un **registro de 4 bits**. El **pulsador virtual e** controla la señal de **carga** (load) de este registro, y es el que hay que apretar para que almacene el número. Además usaremos el **pulsador virtual f** para hacer un **reset** del registro. La salida del registro se muestra por **4 LEDs virtuales** e,f,g y h,  y los **4 LEDs reales** 3, 2 , 1 y 0

([27-Captura-dato-4bits.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/27-Captura-dato-4bits.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/MIX-01.png)

En esta **animación** se muestra en funcionamiento. Se introducen **varios valores** consecutivamente en el registro, y se hace un **reset** al final

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/MIX-02.gif)

Este **video** es similar, pero además se ven los **LEDs reales**

[![Click to see the youtube video](http://img.youtube.com/vi/e-Xk6_BRmgY/0.jpg)](https://www.youtube.com/watch?v=e-Xk6_BRmgY)

### Ejemplo 28: Captura y manipulación de un dato de 8 bits

Utilizaremos el **panel web** para capturar un **dato de 8 bits** y realizar **desplazamientos** hacia la izquierda, lo que equivale a **multiplicar por dos**. Como en el panel sólo tenemos **4 interruptores**, la carga del dato se hará mediante **cargas parciales** de los 4 bits de mayor peso y/o los 4 de menor. Con el **pulsador virtual e** se cargan los 4 bits de los interruptores en los **4 bits de mayor peso** de un **registro de 8 bits**. Con el **pulsador virtual f** se llevan a los **4 bits de menor peso** de este registro

Con el **pulsador virtual g** se hace el **desplazamiento a la izquierda** del **dato de 8 bits** almacenado en el registro y con el **pulsador virtual h** se hace un **reset**. El resultado se muestra tanto en los **8 LEDs virtuales** como en los **8 reales**

Este es el **circuito**:

([28-Captura-dato-8bits.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/28-Captura-dato-8bits.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/MIX-03.png)

El **registro de 8 bits** que almacena el dato está compuesto en realidad por **dos registros de 4 bits**, cada uno se carga a partir del dato situado en los interruptones al apretar los **pulsadores virtuales e** ó **f**. El bit de mayor peso del registro inferior se introduce por el bit de menor peso del registro superior, para realizar un **desplazamiento de los 8 bits**

En esta **animación** se muestra un **ejemplo** en el que se **carga el número 0xA5** y se desplaza hacia la **izquierda**. Primero se carga su **valor alto** (0xA) y luego el **bajo** (0x5). Al final se hace un **reset**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/MIX-04.gif)

Y en este **vídeo** se puede ver el ejemplo anterior y la carga de otro valor: 0xC2, pero viendo el resultado también en los **LEDs reales**

[![Click to see the youtube video](http://img.youtube.com/vi/snLOSAAw1rQ/0.jpg)](https://www.youtube.com/watch?v=snLOSAAw1rQ)

### Ejemplo 29: Calculadora para Suma de dos números de 4 bits

En este **ejemplo** usamos los **elementos virtuales** para probar una **calculadora** que **suma dos números de 4 bits**. El **funcionamiento** es el siguiente: Se introduce primero el **primer operando** en binario, en los **4 interruptores virtuales** (a,b,c y d). Luego se aprieta el **pulsador virtual e** para **capturar** ese operando (hace de Enter). A continuación se vuelven a usar los switches para introducir el **segundo operando** y se vuelve a apretar el **pulsador virtual de ENTER**. El **resultado** de la suma del **operando 1** y el **2** se muestra tanto en los **LEDs virtuales** (d,e,f,g y h) como en los **reales**

Los **LEDs a** y **b** nos indican el **operando** que se está **esperando**: Cuando el **LED a** está encendido, se espera la **entrada del primer operando**. Cuando el **LED b** está encendido, la del **segundo**. Con el pulsador de **RESET** se **aborta** la operación actual y se vuelve al inicio

En esta **animación** se muestra el funcionamiento. Se realizan las siguiente sumas: 1 + 2 y 0xF + 0x1

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/MIX-5.gif)

El circuito es más complejo que los ejemplos que hemos visto hasta ahora. Los **operandos 1** y **2** se almacenan en **dos registros de 4 bits**, que se cargan con las señales **load1** y **load2** respectivamente. Las salidas de estos registros se introducen en un **sumador de 4 bits** que tiene como salida la suma en 4 bits y el **acarreo**, por lo que el **resutlado final** es de **5 bits**

([29-Calc-suma-4-bits.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/29-Calc-suma-4-bits.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/MIX-06.png)

Se utiliza una **máquina de contar de 3 estados** para la generación de las señales de control. Al **arrancar** el circuito la máquina también arranca en el **estado 0**, que no hace nada. Se pasa al siguiente estado (1) cuando se ha activado el **pulsador virtual e**. En ese momento se genera la señal **load1** que carga el número en el **registro** del **operando 1** y pone a 0 el operando 2 (para que en los LEDs se vea el operando introducido)

Cuando se recibe el **siguiente ENTER**, se pasa al **estado 2**, que genera la señal **load2** que **carga** el **operando 2** en su registro y hace que la **máquina termine**. El resultado de la suma aparece en los LEDs y la máquina entra de nuevo en el **estado 0** (porque su señal de terminación done está conectada con la de start) 

En cualquier momento si se aprieta el **RESET** la máquina vuelve a su **estado inicial** y los registros de los operandos se ponen a **cero**. En este **vídeo** se muestra el funcionamiento con las mismas sumas anteriores pero viendo los resultados también en los LEDs reales. También se muestra el funcionamiento del reset al final

[![Click to see the youtube video](http://img.youtube.com/vi/E5onh39Xjk0/0.jpg)](https://www.youtube.com/watch?v=E5onh39Xjk0)

### Ejemplo 30: Cuatro interruptores y cuatro pulsadores virtuales en los 8 LEDs

Como último ejemplo haremos que los **8 elementos virtuales de entrada** estén conectados a los **8 LEDs virtuales de salida** (y a los reales), para hacer una prueba con los **16 elementos virtuales** del **panel web**

([30-inputsx8-LEDs.ice](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/Examples/30-inputsx8-LEDs.ice))
![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/MIX-07.png)

En esta **animación** se muestra el funcionamiento. Se activan todas las entradas para verlas en los LEDs de salida

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/MIX-08.gif)

En este **vídeo** se ve también el resultado en los **LEDs reales**

[![Click to see the youtube video](http://img.youtube.com/vi/p2z5GrAwrrc/0.jpg)](https://www.youtube.com/watch?v=p2z5GrAwrrc)

## Botones de Control del panel web de Test

El **panel web** de test que hemos usado en todos los ejemplos incluye en la **parte superior** una zona donde se encuentran los **botones de control**: Conectar/Desconectar, Reset y Sync

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/reset-sync-01.png)

### Botón de Sync

El **panel web** sólo envía el estado de cada elemento de entrada **cuando hay un cambio**, y no constantemente. Por ello, al activar un interruptor se envía el mensaje correspondiente para que su **parte harware se ponga a 1**. Su parte software está a 1 y su parte hardware también a 1. Si en ese estado se hace un **reset del hardware**, por ejemplo aprentado el botón de reset o cargando un nuevo circuito desde icestudio, ocurrirá que su parte software estará a 1 (vemos el switch a 1 en el ordenador) pero su parte hardware estará a cero

Al apretar el **botón de Sync**, se envía el estado de **TODOS los elementos de entrada**, de manera que se garantiza que la **parte software** está en el **mismo estado** que la **parte hardware**

Usaremos el **ejemplo 30** para hacer pruebas con el panel web. En este ejemplo los **8 elementos de entrada** están conectados directamente a los **8 LEDs virtuales** y los 8 LEDs reales

Partimos del estado inicial, en el que **todos los interruptores** están **apagados** y por tanto todos los LEDs también. Ahora activamos los LEDs **a**, **c** y **d**, por ejemplo. Se **encienden** los LEDs correspondiente

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/reset-sync-02.png)

Si ahora **cargamos de nuevo** el circuito del ejemplo 30, o **hacemos un reset del hardware**, el panel web no cambiará, pero la **parte software** de los interruptores estará a 0, y los LEDs estarán apagados:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/reset-sync-03.png)

Simplemente tenemos que **apretar el botón de Sync**, y todo volverá a estar como al principio, y podemos seguir haciendo pruebas

[![Click to see the youtube video](http://img.youtube.com/vi/sYjs7RrWskg/0.jpg)](https://www.youtube.com/watch?v=sYjs7RrWskg)

El **botón de sync** es muy útil cuando tenemos un **panel con muchos interruptores** en diferentes posiciones para probar nuestro circuito. Por ejemplo hemos introducido una dirección de 12 bits para ver el contenido de una memoria. Si cargamos una versión nueva del circuito, su parte hardware se pondrá a cero. Bien, basta con **apretar Sync** y se envía el estado de nuestros interruptores. No hemos tenido que desactivarlos y volverlos a colocar con los valores deseados

### Botón de Reset

El **botón de reset** pone a **cero** la **parte software** de TODOs los elementos virtuales: los **interruptores los mueve a 0** y **apaga** TODOS los **LEDs**.  Lo utilizamos cuando queremos **volver al estado inicial**. Para que tanto la parte software como la hardware estén el mismo estado hay que hacer reset en ambas

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/reset-sync-04.gif)

En este **vídeo** pueden ver también los **LEDs reales** y el efecto del reset

[![Click to see the youtube video](http://img.youtube.com/vi/xCsoEljlVdQ/0.jpg)](https://www.youtube.com/watch?v=xCsoEljlVdQ)

## Usando el panel Web en local, sin conexión a Internet

En todos los ejemplos hemos usado el **panel Web** que está disponible en este link: [Accesso al panel Web de test](https://fpgawars.github.io/LOVE-FPGA/Releases/v0.1.0/Web-panels/panel.html), cuyas fuentes están disponibles en el [Proyecto LOVE-FPGA](https://github.com/FPGAwars/LOVE-FPGA)

Pero podemos usar también este panel web **sin necesidad de conexión a Internet**. Sólo necesitamos tener guardado el contenido de la carpeta **LOVE-FPGA/Releases/v0.1.0/Web-panels** del proyecto LOVE-FPGA, en algún lugar de nuestro ordenador, por ejemplo en la **carpeta Test-Panel**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/panel-no-inet-01.png)

Dentro de esa carpeta **arrastramos** el fichero **panel.html** hacia el **navegador**, para abrirlo. ¡Y ya lo tenemos listo!

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/panel-no-inet-02.png)

En esta **animación** vemos un ejemplo de **aranque en local**, sin internet

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT8-componentes-virtuales/panel-no-inet-03.gif)

## Conclusiones

Los **elementos virtuales**, y en particular **los paneles**, nos permite hacer **pruebas en circuitos reales** muy rápidamente. Son también muy útiles para **enseñar de forma práctica** el comportamiento de circuitos sencillos, como las puertas, los registros, las memorias, etc

Este cuaderno es una introducción a la **primera versión** de estos componentes, que de momento sólo son **binarios**, pero que se ampliará a más elmentos como displays de 7 segmentos, teclados, deslizadores... que nos permitirán hacer pruebas más avanzadas

No dejaré de recalcar algo muy importante: estamos usando componentes virtuales pero **trabajando sobre hardware real**. Si tenemos un circuito que nos funciona, y lo queremos hacer autónomo del PC mediante la construcción de un panel físico, el paso es inmediato. Sólo hay que **sustituir** los bloques hardware de los componentes virtuales por los que dan acceso a los pines reales. Y ya está

Esto es algo que no es nada trivial cuando se trabaja con simuladores. Se hace un circuito en el simulador, y nos funciona. Ahora lo queremos tener en real. El paso No es nada trivial. Y esa es la razón por la que casi todo el mundo se queda en simulación, y muy pocos construyen circuitos reales

Con los **paneles web** de elementos virtuales **trabajamos con hardware real** desde el primer momento

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT6-spi-maestro/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos y agradecimientos

* [Carlos Venegas](https://github.com/cavearr). Muchísimas gracias por toda tu ayuda y tus aportaciones :smile: 

# Enlaces

* [LOVE-FPGA: Paneles y componentes virtuales](https://github.com/FPGAwars/LOVE-FPGA/wiki)
* [Colección LOVE-FPGA](https://github.com/FPGAwars/LOVE-FPGA-Collection)
* [VideoBlogl Capítulo 37: WebSerial y FPGAs](https://github.com/Obijuan/videoblog/wiki/Cap%C3%ADtulo-37:-Webserial-y-FPGAs)
* [Icestudio, Nigthly builds](https://icestudio.io/)
* [Jedi Collection](https://github.com/FPGAwars/Collection-Jedi)
* [STDIO Collection](https://github.com/FPGAwars/Collection-stdio)
* [Tutorial de Electrónica digital para makers con FPGAs libres](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki)
* [VideoBlog: Píldoras de conocimiento](https://github.com/Obijuan/videoblog/wiki)
* [Tutorial 4: Mi primer circuito. Encendiendo un LED](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-4:-Mi-primer-circuito.-Encendiendo-un-led)
* [Tutorial 6: Bombeando bits](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-6:-Bombeando-bits)
* [Tutorial 8: Pines y LEDs externos](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/Video-8:-Pines-y-LEDs-externos)
* [Tutorial 9: Pulsadores y entradas](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/Video-9:-Pulsadores-y-entradas)
* [Tutorial 10: Interruptores y pulsadores externos](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/Video-12:-Interruptores-y-pulsadores-externos)
* [Tutorial 30: Puerto Serie](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-30:-Puerto-serie)
* [Simulador web del ordenador ALTAIR](https://s2js.com/altair/)

