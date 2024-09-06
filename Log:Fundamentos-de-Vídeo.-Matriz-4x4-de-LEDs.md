# Ideas previas para CT20: Fundamentos de vídeo. Matrices de 4x4 LEDs

* Fundamentos de video: Raster, refresco, memoria de video
* Utilizar el sistema unario para la implementación del raster
* Circuito aplicación último: Pintar leds con pulsadores: pintar/borrar pixeles manualmente
* Si matriz de 5x3, se pueden pintar números... tal vez se pueda mostrar... Concepto de memoria ROM de caracteres
* No tengo claro si hacer además los controladores optimizados (en binario en vez de unario...)

## Primera pasada
* Raster horizontal en display 1x4 LEDs
* Justificar por qué rasterización bit a bit: transmisión de información. Ahorro de consumo
* Añadir bit de habilitación de fila
* Pasar a matrix de 2x2 leds
* Dato a escribir: en forma lineal 4 bits. Pero se renderiza como 2x2
* Pasar a matriz de 3x3
* Idea de cursor
* Pasar a matrix de 4x4
* Optimizar??

## Pruebas

* Herramienta  para dibujo caracteres 4x4 piexeles: https://es.pixilart.com/draw/add-your-4x4-pattern-62dddd42fd1a485
* https://coldrice.itch.io/ultra-tiny-top-down-pixel-art-sprites-4x4  (letras 4x4)

# Display 1x4

* Directo
* Rasterizado: Señal de vídeo

# Matrix 2x2
* Lineal
* 2 filas y 2 columnas (A partir de más leds hay ahorro usando filas y columnas)  
* Envío serie de información, desde registro de 4 bits
* Envío serie de información desde 2 registros de 2 bits (uno por fila): Más fácil introducir los datos
* Raster propio de escritura? Pensar
* Concpto de cursor
* hacer animaciones....

# Matrix 3x3
* Dibujo directo por hacer, usando la posición del raster

# Matriz 4x4
* Aplicación de dibujo
* Optimización?




