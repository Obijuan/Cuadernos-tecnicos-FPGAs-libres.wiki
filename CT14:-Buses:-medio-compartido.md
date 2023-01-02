# Descripción

TODO

# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Compartiendo recursos](#compartiendo-recursos)  

# Introducción

En general, los circuitos están formados por **unidades funcionales** (bloques) interconectados entre sí mediante **grupos de cables** llamados **buses**

Un ejemplo es un **computador básico**, formado por los siguientes tres elementos: la **unidad central de proceso** (CPU), la **memoria principal** y el **controlador de entrada/salida**. En este diagrama se muestra su **modelo estructural**:

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT14-Buses-medio-compartido/Intro-01.png)

-----
**NOTA**: Este dibujo está tomado de la lección 1 (Símplez) del libro "Conceptos básicos de arquitectura y sistemas operativos" por Gregorio Fernández. En él se describe el modelo estructural de un computador simplificado, denominado *Símplez*. Este libro me marcó mucho cuando estudié por primera vez la asinagura de *Fundamentos de los computadores* en la Universidad.  Y además, tube el enorme privilegio de tener como profesor a su autor 🙂️

-----

En este esquema simplificado aparecen 3 unidades funcionales: la CPU, la memoria principal y el controlador de E/S. Están unidos mediante **3 buses**, llamados **Bus A**, **Bus C** y **Bus D**. El Bus A transporta las direcciones, el Bus D los datos y el Bus C las señales de control (microórdenes)

En general, cada unidad de los circuitos genera una **información de salida** y recibe una **información de entrada**. A las unidades que generan datos las llamaremos **productoras** y a las que reciben datos **consumidoras**. Una unidad puede ser productora, consumidora o ambas

En un circuito siempre habrá uno o varios consumidores (es indifierentes). Sin embargo, el número de productores nos permite establecer la siguiente **clasificación**:

* Circuitos con **un único productor**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT14-Buses-medio-compartido/Intro-02.png)

* Circuitos con **múltiples productores**

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT14-Buses-medio-compartido/Intro-03.png)

# Compartiendo recursos

TODO

# TODO
* Clasificación de los buses
  * Bus unidireccional
  * Bus unidireccional con Feedback
  * Bus unidireccional con control: Señal especial para capturar el bus
  * Bus bidireccional
    * Con y sin control




