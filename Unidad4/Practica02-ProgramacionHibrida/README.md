# Práctica 02 · Programación híbrida (C + MASM)

Un programa en C llama a un procedimiento escrito en ensamblador para sumar dos enteros.

## Archivos

| Archivo | Responsabilidad |
|---|---|
| `main.c` | Define los valores, llama a `Sumar` e imprime el resultado |
| `Sumar.asm` | Procedimiento `Sumar` que regresa la suma en `EAX` |

**Salida esperada:** `Resultado: 33`

## ¿Cómo se comunican?

Se usa la convención **STDCALL** en x86 de 32 bits:

- C mete los argumentos en la **pila** (de derecha a izquierda) y ejecuta `call`.
- Dentro del procedimiento: `[ebp+8]` = primer argumento, `[ebp+12]` = segundo.
- El resultado entero de 32 bits se regresa en **`EAX`**.
- El procedimiento **limpia la pila** al regresar (`ret 8`).

En C el prototipo debe coincidir: `int __stdcall Sumar(int primero, int segundo);`
En MASM, `OPTION casemap:none` conserva mayúsculas/minúsculas para que el nombre coincida con el de C.

## Compilación

```
main.c    --(compilador de C)-->  main.obj  \
                                              >-- Enlazador --> Programa.exe
Sumar.asm --(ensamblador MASM)--> Sumar.obj /
```
