# Introducción

Experimentos y puesta en marcha de un display de cristal líquido (LCD) de dos filas de 16 caracteres

* Hoja de datos del LCD HD4478OU: [HD44780U.pdf](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/LCD_16x2/Doc/HD44780U.pdf)

# Log

## 2022-Jul-26

Parto del ejemplo 01_lcd_basic_8bits de la colección iceCrystal. Lo he guardado en el repo de cuadernos ténicos, cambiando el patillaje para que funcione con mi setup. Los datos los mando por D0-D7. E-->D8, RW->d9, RS->D10

Ejemplo funciona correctamente, y salen las cadenas FPGAwars en las dos líneas (junto a otros dibujos)

La parte de la inicialización, que funciona muy bien, es esta:

```
38
38
38
01
0C
06
02
7E
46
```

Hay que enviar esos comandos...

