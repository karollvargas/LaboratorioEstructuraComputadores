# Informe de Laboratorio: Estructura de Computadores

**Nombre del Estudiante:** [Karol Marcela Vargas Carpio]  
**Fecha:** [02/03/2026]  
**Asignatura:** Estructura de Computadores
 
**Enlace del repositorio en GitHub:** [agregar enlace Aquí]  
 

---

## 1. Análisis del Código Base

### 1.1. Evidencia de Ejecución
Adjunte aquí las capturas de pantalla de la ejecución del `programa_base.asm` utilizando las siguientes herramientas de MARS:
*   **MIPS X-Ray** (Ventana con el Datapath animado).
*   **Instruction Counter** (Contador de instrucciones totales).
*   **Instruction Statistics** (Desglose por tipo de instrucción).

> [![Diagrama MIPS X-Ray](/Users/karolmarelavargarcarpio/Desktop/MipsXRay.png)]
[![Instruction Counter](/Users/karolmarelavargarcarpio/Desktop/ContadorInstrucciones.png)]
[![Instruction Statistics](/Users/karolmarelavargarcarpio/Desktop/InstruccionesStadisticas.png)]

### 1.2. Identificación de Riesgos (Hazards)
Completa la siguiente tabla identificando las instrucciones que causan paradas en el pipeline:

| Instrucción Causante | Instrucción Afectada | Tipo de Riesgo (Load-Use, etc.) | Ciclos de Parada |
|----------------------|----------------------|---------------------------------|------------------|
| `lw $t6, 0($t5)`     | `mul $t7, $t6, $t0`  | Load-Use                        |        1          |
|                      |                      |                                 |                  |

### 1.2. Estadísticas y Análisis Teórico
Dado que MARS es un simulador funcional, el número de instrucciones ejecutadas será igual en ambas versiones. Sin embargo, en un procesador real, el tiempo de ejecución (ciclos) varía. Completa la siguiente tabla de análisis teórico:

| Métrica | Código Base | Código Optimizado |
|---------|-------------|-------------------|
| Instrucciones Totales (según MARS) |    86         |             86      |
| Stalls (Paradas) por iteración |           1  |                0   |
| Total de Stalls (8 iteraciones) |  8           |              0     |
| **Ciclos Totales Estimados** (Inst + Stalls) |     94        |         86          |
| **CPI Estimado** (Ciclos / Inst) |     1.09        |               1.0    |

---

## 2. Optimización Propuesta

### 2.1. Evidencia de Ejecución (Código Optimizado)
Adjunte aquí las capturas de pantalla de la ejecución del `programa_optimizado.asm` utilizando las mismas herramientas que en el punto 1.1:
*   **MIPS X-Ray**.
*   **Instruction Counter**.
*   **Instruction Statistics**.

> [![Diagrama MIPS X-Ray](/Users/karolmarelavargarcarpio/Desktop/MipsXRay2.png)]
> [![Instruction Counter](/Users/karolmarelavargarcarpio/Desktop/ContadorInstrucciones2.png)]
[![Instruction Statistics](/Users/karolmarelavargarcarpio/Desktop/InstruccionesStadisticas2.png)]

### 2.2. Código Optimizado
Pega aquí el fragmento de tu bucle `loop` reordenado:

```asm
# Laboratorio: Estructura de Computadores
# Actividad: Optimizaci�n de Pipeline en Procesadores MIPS
# Objetivo: Calcular Y[i] = A * X[i] + B e identificar riesgos de datos
.data
vector_x: .word 1, 2, 3, 4, 5, 6, 7, 8
vector_y: .space 32          # Espacio para 8 enteros (8 * 4 bytes)
const_a:  .word 3
const_b:  .word 5
tamano:   .word 8

.text
.globl main

main:
    # --- Inicialización ---
    la $s0, vector_x      # Dirección base de X
    la $s1, vector_y      # Dirección base de Y
    lw $t0, const_a       # Cargar constante A
    lw $t1, const_b       # Cargar constante B
    lw $t2, tamano        # Cargar tamaño
    li $t3, 0             # i = 0

loop:
    # --- Condición de salida ---
    beq $t3, $t2, fin

    # --- Cálculo de dirección de memoria ---
    sll $t4, $t3, 2
    addu $t5, $s0, $t4    # t5 = dirección de X[i]

    # --- Preparar dirección de Y[i] mientras se carga X[i] ---
    addu $t9, $s1, $t4    # t9 = dirección de Y[i]

    # --- Carga de dato ---
    lw $t6, 0($t5)        # Leer X[i]

    # --- Operación aritmética ---
    mul $t7, $t6, $t0     # t7 = X[i] * A
    addu $t8, $t7, $t1    # t8 = t7 + B

    # --- Almacenamiento ---
    sw $t8, 0($t9)

    # --- Incremento ---
    addi $t3, $t3, 1
    j loop

fin:
    li $v0, 10
    syscall
```

### 2.2. Justificación Técnica de la Mejora
Explica qué instrucción moviste y por qué colocarla entre el `lw` y el `mul` elimina el riesgo de datos:
En el código original, la instrucción mul depende del valor que carga el lw. Esto hacía que el pipeline tuviera que detenerse un ciclo porque todavía no estaba listo el dato, y eso se llama un stall o parada por Load-Use.

Para mejorar esto, moví instrucciones que no dependen del lw, como calcular la dirección de Y[i] o preparar los punteros, entre el lw y el mul. De esta forma, mientras se esperaba que el lw termine, el pipeline podía ejecutar estas instrucciones útiles.

Gracias a eso, ya no se necesita el ciclo de parada, el pipeline se mantiene ocupado todo el tiempo y el programa corre más rápido.

---

## 3. Comparativa de Resultados

| Métrica | Código Base | Código Optimizado | Mejora (%) |
|---------|-------------|-------------------|------------|
| Ciclos Totales |        94     |      86             |    8.51        |
| Stalls (Paradas) |          8   |               0    |      100      |
| CPI |       1.09      |            1.0    |   8.26        |

---

## 4. Conclusiones
¿Qué impacto tiene la segmentación en el diseño de software de bajo nivel? ¿Es siempre posible eliminar todas las paradas?

La segmentación ayuda a que el procesador haga varias instrucciones al mismo tiempo, haciendo que el programa sea más rápido. Pero cuando programas en ensamblador, hay que tener cuidado con instrucciones que dependen de otras, porque pueden hacer que el pipeline se detenga.

No siempre se pueden eliminar todas las paradas; algunas, como las cargas de memoria y los saltos, son inevitables. Lo que sí se puede hacer es reducirlas al mínimo reorganizando instrucciones o usando técnicas como forwarding.
