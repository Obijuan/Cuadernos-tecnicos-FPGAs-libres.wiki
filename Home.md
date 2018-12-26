Welcome to the Cuadernos-tecnicos-FPGAs-libres wiki!

# LOG

## PWM para LEDs

* La frecuencia del PWM tiene que ser mayor de 20Hz para no apreciar parpadeo. Tomamos una frecuencia mucho más alta: 100Hz
* Implementamos 256 niveles de luminosoidad. Según las pruebas igual usamos menos

### Roadmap
- [x] Calcular el divisor necesario para obtener señal de 100Hz
- [ ] Calcular el número bits necesarios
- [ ] Implementar un contador del sistema de ese tamaño y medir señal obtenido
- [ ] Implementar un prescaler tal que al multiplicarlo por 256 (niveles) nos de un pulso de anchura el periodo de 100Hz (ciclo de trabajo del 100%)
- [ ] primera prueba con w mediante constante. Observar los niveles de brillo... ¿Funciona?
- [ ] Implementar la interfaz (write, registro temp...)

### Ejecución

* Obtenemos el divisor necesario para tener una frec de 100Hz:  12MHZ / 100Hz = 120000

