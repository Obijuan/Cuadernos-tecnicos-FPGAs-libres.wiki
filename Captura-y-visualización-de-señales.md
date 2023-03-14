# Introducción

Para desarrollar los circuitos necesitamos ver las señales implicadas. Una manera es utilizando un analizador lógico. Pero también es posible crear nuestra propia herramienta dentro del circuito. Un ejemplo es el LEDOscopio, que muestra la información en los LEDs

En vez de visualizar en los LEDs, o además de, también podemos conectar un transmisor serie para enviar las muestras al ordenador, y luego visualizarlas con algún programa

En este documento haremos experimentos, y mostrando los resultados obtenidos

# LOG

## 2023-03-14

Una herramienta muy buena para visualizar es el PulseView, que permite importar un archivo con las muestras. El que vamos a utilizar es el formato `.raw`. Este formato contiene las muestras (de 1 byte). Cada bit se corresponde con un canal (tenemos 8 canales en total).

Para probarlo vamos a generar nuestro propio fichero binario, de 2 muestras: `test-2.raw`

Le he preguntado Chat-GPT cómo crear un fichero binario que contenga los bytes 0,1 y 3:


> Como pueo crear un fichero binario con los bytes 0, 1 y 3 desde la consola (bash) 

Y esta es su respuesta:


> Para crear un archivo binario con los bytes 0, 1 y 3 desde la consola de Bash, puedes utilizar el comando echo junto con la opción -ne para que los caracteres sean interpretados como bytes y no como caracteres ASCII.
>
> El siguiente comando te permitirá crear un archivo llamado "archivo.bin" que contenga los bytes 0x00, 0x01 y 0x03 en secuencia:

```bash
echo -ne "\x00\x01\x03" > archivo.bin
```

>Este comando utiliza la secuencia de escape \x para representar los bytes en hexadecimal.
>
>Luego, el operador > redirige la salida del comando echo al archivo "archivo.bin". Si el archivo ya existe, el comando sobrescribirá su contenido; de lo contrario, lo creará.
>
>Puedes verificar el contenido del archivo recién creado utilizando el comando hexdump de la siguiente manera:

```bash
hexdump -C archivo.bin
``` 

> Este comando muestra el contenido del archivo en formato hexadecimal. La salida debería ser similar a la siguiente:

```
00000000  00 01 03                                          |...|
00000003
```

Vamos a probarlo. Este es el comando que ejecuto:

```bash
obijuan@Hoth:~
$ echo -ne "\x00\x01" > test-2.raw
```

Comprobamos que efectivamente el fichero `test-2.raw` contiene lo que hemos indicado:

```bash
$ hd test-2.raw 
00000000  00 01                                             |..|
00000002
```

También lo podmeos ver con la extensión `hex editor` del Visual Code:

(Imagen)


