Aquí tienes el contenido estructurado para tu archivo README.md con todos los requisitos exigidos por la rúbrica de la actividad, además de la guía paso a paso para realizar los commits en el repositorio.

1. Contenido del archivo README.md
Puedes copiar y pegar este bloque directamente en tu archivo README.md. Solo recuerda actualizar los valores exactos de los tamaños de caché y los resultados (ns/byte) con los que te arroje tu propia máquina virtual.

Markdown
# Unidad 10 - Post-Contenido 1: Memorias del Computador

**Estudiante:** William Camilo Igor Cely Urbina
**Programa:** Ingeniería de Sistemas
**Materia:** Arquitectura de Computadores

## Objetivo de la Actividad
Implementar y ejecutar un benchmark en lenguaje C para medir la latencia de acceso a la memoria principal utilizando arrays de distintos tamaños. El propósito es observar de manera empírica cómo afecta la jerarquía de memoria (caché L1, L2, L3 y RAM) al rendimiento del programa, interpretando los resultados bajo los conceptos teóricos de localidad espacial, líneas de caché y *cache miss*.

## Entorno de Ejecución y Topología de Caché
El experimento se ejecuta en una máquina virtual con **Ubuntu 20.04 LTS**, compilando el código con **GCC (con optimización -O0)**.

Tras ejecutar el script de detección de caché (`/sys/devices/system/cpu/cpu0/cache/`), se registró la siguiente topología para el CPU virtualizado:
*   **L1d (Datos):** 32K  *(Sustituye si tu valor es distinto)*
*   **L1i (Instrucciones):** 32K
*   **L2:** 256K
*   **L3:** 8192K

## Instrucciones de Compilación y Ejecución
Para evitar que el compilador elimine los bucles de acceso a memoria, es fundamental compilar con la bandera de optimización `-O0` (deshabilitada).

```bash
# Compilar el código
gcc -O0 -o cache_bench cache_bench.c

# Ejecutar el benchmark
./cache_bench
