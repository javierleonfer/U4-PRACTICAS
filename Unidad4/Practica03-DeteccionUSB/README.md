# Práctica 03 · Detección de USB

Muestra las unidades lógicas disponibles (`A:\` … `Z:\`) y permite actualizar la lista al conectar o retirar una memoria USB.

## ¿Qué hace?

1. Llama a la API de Windows **`GetLogicalDrives`**, que regresa en `EAX` una **máscara de bits**:
   bit 0 = `A:`, bit 1 = `B:`, bit 2 = `C:`, …
2. Recorre los 26 bits:
   - `test mascara, 1` revisa si el bit 0 está encendido → si sí, imprime la letra.
   - `shr mascara, 1` recorre la máscara para revisar el siguiente bit.
   - `inc unidad` avanza a la siguiente letra.
3. Al presionar una tecla vuelve a consultar las unidades; con **ESC** termina.

Al conectar una USB y presionar una tecla, aparece una nueva letra en la lista.
