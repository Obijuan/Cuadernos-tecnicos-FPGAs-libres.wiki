Welcome to the Cuadernos-tecnicos-FPGAs-libres wiki!

# LOG

## PWM para LEDs

* La frecuencia del PWM tiene que ser mayor de 20Hz para no apreciar parpadeo. Tomamos una frecuencia mucho más alta: 100Hz
* Implementamos 256 niveles de luminosoidad. Según las pruebas igual usamos menos

### Roadmap
- [x] Calcular el divisor necesario para obtener señal de 100Hz
- [x] Calcular el número bits necesarios
- [x] Implementar un contador del sistema de ese tamaño y medir señal obtenido
- [ ] Implementar un prescaler tal que al multiplicarlo por 256 (niveles) nos de un pulso de anchura el periodo de 100Hz (ciclo de trabajo del 100%)
- [ ] primera prueba con w mediante constante. Observar los niveles de brillo... ¿Funciona?
- [ ] Implementar la interfaz (write, registro temp...)

### Ejecución

* Obtenemos el divisor necesario para tener una frec de 100Hz:  12MHZ / 100Hz = 120000
* Obtenemos el número de bits: log en base 2 de 120000 = 16.87 --> 17 bits
* La operación en python es:

```python
import math

MHZ = 1_000_000
math.ceil(math.log2(12*MHZ / 100))
```

Esto nos devuelve el número de bits necesarios para esa frecuencia. No es estrictamente necesario usar exactamente esa frecuencia en esta aplicación, por lo que para simplificar el circuito y consumir menos recursos utilizaremos todo el rango del contador de 17 bits. La salida más significativa de este contador nos dará una señal del 50% de una frecuencia cercana a 100Hz. Esto lo calculamos así:

```python
12*MHZ / (2 ** 17)
```

Lo que nos da una frecuencia de **91.55Hz**

Implementamos el contador de 17 bits, y medimos una señal de 91.53Hz.... y un periodo de 10.925ms ¡Bien!. En los LEDs, por supuesto, no se aprecia ningún tipo de parpadeo

Este periodo hay que dividirlo en 256 niveles. Nos quedamos con los 8 bits más significativos, y nos restan: 17 - 8 = 9 bits. Este contador es el que nos da los tics de incremento. Contando 256 de estos tics obtenemos el periodo completo. Hacemos una implementación con contadores: uno del sistema de 9 bits, y su señal de ov la usaamos para incrementar un contador de 8 bits, que me indica el nivel en el que estoy

¡Perfecto! Todo medido y va ok!





