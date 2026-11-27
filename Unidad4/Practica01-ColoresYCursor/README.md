# Práctica 01 · Colores y movimiento del cursor

Manipulación del color de la consola y de la posición del cursor con Irvine32.

## ¿Qué hace?

1. Cambia la consola a **texto amarillo sobre fondo azul** y limpia la pantalla.
2. Escribe `ABCD` en la columna 64, fila 2.
3. Mueve el cursor a la columna 65 (sobre la `B`) y cambia a **negro sobre blanco**.
4. Escribe `XY` encima: el resultado visible es **`AXYD`**.

Entre cada paso espera una tecla (`ReadChar`).

## Conceptos

- Cada **celda** de la consola guarda un carácter y sus atributos (color de texto y de fondo).
- `SetTextColor` recibe en `EAX` el atributo: **`texto + (fondo * 16)`**.
  - `1110b + (0001b * 16)` = `yellow + (blue * 16)`
- `Gotoxy` mueve el cursor: **`DL` = columna**, **`DH` = fila**. No borra nada; las celdas solo cambian cuando se escribe sobre ellas.
