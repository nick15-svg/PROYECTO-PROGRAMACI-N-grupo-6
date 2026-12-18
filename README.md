# PROYECTO-PROGRAMACI-N-grupo-6
Acá estará subido el proyecto de programación del grupo 6 conformado por Introducción  Este programa simula el crecimiento de una población de bacterias en un biorreactor, cuya capacidad máxima depende del nutriente disponible.  Integrantes: Natalia Lucia Medina Rincón , Sara Sofía y Nicolas Alejandro Portillo Ascanio
# Proyecto de Programación - Simulador de Biorreactor

Este es el proyecto del grupo 6 para la clase de Programación de Computadores en la Universidad Nacional de Colombia. El código lo hicimos en Python dentro de Google Colab.

La idea del programa es simular de forma básica cómo funciona un biorreactor, juntando el crecimiento de las bacterias con el control de temperatura y de nutrientes.

## Datos del grupo

- Integrantes: Natalia Lucia Medina Rincón, Sara Sofía y Nicolas Alejandro Portillo Ascanio
- Curso: Programación de Computadores, Universidad Nacional de Colombia
- Fecha: 16 de diciembre de 2026

## Qué tiene el programa

El notebook está dividido en dos partes:

### 1. Parte mecánica, química y crecimiento bacteriano

Tiene un menú (`menu_principal()`) con cuatro opciones: calcular el tiempo de alimentación, calcular la capacidad máxima K, simular el crecimiento bacteriano y salir.

Las funciones principales de esta parte son:
- `pedir_positivo`: pide un número y si es menor o igual a cero lo vuelve a pedir.
- `tiempo_alimentacion`: calcula el tiempo de llenado en horas haciendo `volumen / caudal`.
- `capacidad_maxima`: saca `K = rendimiento * nutriente`.
- `poblacion_logistica`: calcula la biomasa (g/L) en un tiempo `t` usando el modelo logístico.
- `tiempo_al_porcentaje`: calcula cuánto se demora en llegar a un porcentaje de K (en el menú lo usamos para el 90%).
- `simular_crecimiento`: arma las listas de tiempos y biomasa (por defecto con 21 puntos) y `graficar` hace la gráfica con matplotlib poniendo una línea roja con K.

### 2. Parte eléctrica

En esta parte simulamos un termostato para mantener la temperatura de la incubadora y una bomba eléctrica que agrega nutrientes cuando el nivel baja demasiado.

Todo se maneja desde la función `menu()`, que ya viene con unos valores por defecto para probar rápido y permite cambiar parámetros, correr la simulación, guardar hasta 2 escenarios (si se guarda un tercero reemplaza el más viejo), compararlos y correr las pruebas.

Las funciones de esta parte son:
- `pedir_numero`: valida que el dato sea un número dentro del rango permitido (sirve con punto o coma decimal).
- `calcular_termostato`: decide si prende o apaga el calefactor según la temperatura objetivo y el margen, y calcula la nueva temperatura.
- `controlar_bomba`: revisa si el nutriente está por debajo del nivel mínimo; si sí, prende la bomba y suma la dosis sin pasarse de la capacidad máxima.
- `ajustar_tasa`: baja la tasa de crecimiento cuando la temperatura se aleja de la temperatura óptima.
- `ver_alerta`: avisa si la temperatura está más de 2 °C arriba o abajo de la objetivo, o si la bomba ha prendido más veces de lo permitido.
- `simular_sistema`: corre todo paso por paso, imprime la tabla de resultados y frena antes si la temperatura llega a 45 °C.
- `probar`: revisa 5 casos de prueba fijos e imprime OK o ERROR.

## Qué se necesita para correrlo

- Python 3
- `math` (ya viene instalado con Python)
- `matplotlib` (se usa para la gráfica en la parte 1)

Si se abre en Google Colab ya funciona de una vez. Si se corre en el computador, toca instalar matplotlib con:

```
pip install matplotlib
```

## Cómo ejecutarlo

1. Abrir `PROYECTO_PROGRAMACIÓN_grupo_6.ipynb` en Google Colab o Jupyter Notebook.
2. Correr las celdas en orden de arriba hacia abajo.
3. Las pruebas de la parte 1 y la parte 2 se ejecutan solas en sus celdas.
4. Al final del notebook se ejecuta `menu()` automáticamente para usar la parte eléctrica. Si se quiere abrir el menú de la parte 1, solo hay que escribir `menu_principal()` en una celda nueva y correrla.

## Resultados de prueba incluidos

En la celda de pruebas de la parte 1 salen los valores esperados (`5.0`, `None`, `100.0`, `None`, `1.0`, `100.0`, `[0.0, 2.0, 4.0, 6.0, 8.0, 10.0]`, `13.58`, `None`).

En la parte eléctrica, `probar()` muestra `OK` en los 5 casos. También quedó guardado un ejemplo comparando dos escenarios desde el menú:

```
--- COMPARACION DE ESCENARIOS ---
Nombre: Caso 1 vs Caso 2
Temp maxima: 32.18 C vs 38.65 C
Temp minima: 24.8 C vs 29.61 C
Paso parada: 40 vs 50
Temp final: 25.99 C vs 31.62 C
Encendidos calefactor: 3 vs 7
Encendidos bomba: 4 vs 5
```
```text
                  SIMULADOR DE BIORREACTOR
                  (Python / Google Colab)
                             |
        +--------------------+--------------------+
        |                                         |
        PARTE 1: menu_principal()                 PARTE 2: menu()
        (Mecánica, química y crecimiento)         (Sistema eléctrico)
        |                                         |
        |-- 1. Parte mecánica                     |-- 1. Cambiar parámetros
        |      tiempo_alimentacion()              |      pedir_numero()
        |                                         |
        |-- 2. Parte química                      |-- 2. Correr simulación
        |      capacidad_maxima() = K             |      simular_sistema():
        |                                         |      - calcular_termostato()
        |-- 3. Simular crecimiento                |      - controlar_bomba()
        |      simular_crecimiento()              |      - ajustar_tasa()
        |      poblacion_logistica()              |      - ver_alerta()
        |      tiempo_al_porcentaje() (90%)       |      - para si T >= 45 °C
        |      graficar() con matplotlib          |
        |                                         |-- 3. Guardar escenario
        |-- 4. Salir                              |      (máximo 2)
                                                  |
                                                  |-- 4. Comparar 2 escenarios
                                                  |
                                                  |-- 5. Ejecutar pruebas
                                                  |      probar() (5 casos)
                                                  |
                                                  |-- 6. Salir
```
