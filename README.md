summary: Laboratorio 03 - Instrucciones de Salto y Comparación en Ensamblador x86
id: laboratorio-03-arquitectura
categories: Ensamblador
status: Published
authors: Oscar Menjivar

# Laboratorio 3: Instrucciones de Salto y Comparación en Ensamblador x86

Autor: Oscar Menjivar  
Categorías: Ensamblador · Arquitectura x86 · Control de Flujo

## Objetivos

En este laboratorio vamos a explorar cómo el procesador toma decisiones y altera el flujo de ejecución a bajo nivel. Al terminarlo, habremos logrado:

* Comprender cómo la instrucción `CMP` afecta los `flags` del procesador sin producir un resultado visible.
* Aplicar instrucciones de salto condicional sin signo (`JA`, `JAE`, `JB`, `JBE`, `JE`, `JNE`) para comparar números positivos.
* Aplicar instrucciones de salto condicional con signo (`JG`, `JGE`, `JL`, `JLE`) para comparar números que pueden ser negativos.
* Usar saltos por bandera (`JZ`, `JNZ`, `JC`, `JNC`) para reaccionar directamente al estado del procesador.
* Controlar el flujo de forma incondicional mediante `JMP`, y estructurar el código con subrutinas usando el par `CALL` / `RET`.

---

## Conexión con el laboratorio anterior

En el laboratorio anterior aprendimos que las operaciones aritméticas (`ADD`, `SUB`, `MUL`, `DIV`) actualizan automáticamente el registro de `flags` del procesador. Allí vimos que el `Zero Flag` se activa cuando el resultado es cero, el `Carry Flag` cuando hay desbordamiento, y así sucesivamente.

Las instrucciones de salto y comparación son exactamente la otra mitad de esa historia: son las instrucciones que leen esos `flags` y deciden qué hacer con ellos. Sin saltos, nuestros programas serían una lista lineal de instrucciones sin ninguna capacidad de tomar decisiones. Con ellos, podemos implementar estructuras equivalentes a `if`, `while` y llamadas a función que conocemos de los lenguajes de alto nivel.

---

## La instrucción de comparación — CMP

Antes de saltar, necesitamos comparar. La instrucción `CMP` es el puente entre la aritmética y el control de flujo.

```nasm
CMP destino, fuente   ; actualiza flags según (destino - fuente), sin guardar el resultado
```

Internamente, `CMP` realiza exactamente la misma resta que `SUB`, con una diferencia fundamental: el resultado nunca se escribe en ningún registro. Lo único que cambia son los `flags`.

| Flag | Cuándo se activa tras `CMP destino, fuente` |
| ---- | -------------------------------------------- |
| `ZF` | `destino` y `fuente` son iguales |
| `CF` | `destino` es menor que `fuente` en sin signo |
| `SF` | El resultado de la resta tiene su bit más significativo en 1 |
| `OF` | La resta produjo un desbordamiento aritmético con signo |

Veamos un ejemplo sencillo. Si queremos saber si `AX` y `BX` contienen el mismo valor:

```nasm
MOV AX, 42
MOV BX, 42
CMP AX, BX    ; AX - BX = 0  →  ZF = 1
```

Ahora `ZF` vale 1, y cualquier instrucción de salto que consulte ese flag lo encontrará activo. El contenido de `AX` no cambió.

Pensar en `CMP` como un `SUB` que trabaja en silencio nos ayuda a entender qué flag quedará activado para cada relación entre los operandos.

---

## Instrucciones de salto condicional sin signo

Estas instrucciones se usan cuando los valores que comparamos son números sin signo (siempre positivos o cero). Sus nombres usan las palabras Above (mayor) y Below (menor) para distinguirlos de los saltos con signo.

Tras ejecutar `CMP destino, fuente`, las instrucciones de esta familia preguntan:

| Instrucción | Significado | Condición de salto |
| ----------- | ----------- | ------------------ |
| `JA` | Jump if Above | `destino > fuente` |
| `JAE` | Jump if Above or Equal | `destino ≥ fuente` |
| `JB` | Jump if Below | `destino < fuente` |
| `JBE` | Jump if Below or Equal | `destino ≤ fuente` |
| `JE` | Jump if Equal | `destino = fuente` |
| `JNE` | Jump if Not Equal | `destino ≠ fuente` |

### Ejemplo — clasificar un número

Queremos saber si el valor en `AL` es menor que 100. Si lo es, guardamos la letra `'L'` en la dirección de memoria `[200H]`:

```nasm
MOV AL, 75d

CMP AL, 100d
JAE fin            ; Si AL ≥ 100, saltamos al final
MOV byte[200H], 'L' ; Si es menor, se ejecuta esta línea

fin:
    INT 20H
```

Como `AL` = 75, la comparación produce `CF` = 1 (75 necesitó préstamo para restarle 100), por lo que la condición de `JAE` no se cumple y la ejecución continúa con la siguiente instrucción, guardando `'L'` en la memoria.

---

## Instrucciones de salto condicional con signo

Cuando los valores comparados pueden ser negativos, debemos usar las instrucciones con signo. Sus nombres usan Greater (mayor) y Less (menor) en lugar de Above y Below.

La diferencia técnica es que estas instrucciones consultan la combinación de `SF` y `OF` en lugar de `CF`:

| Instrucción | Significado | Condición de salto |
| ----------- | ----------- | ------------------ |
| `JG` | Jump if Greater | `destino > fuente` |
| `JGE` | Jump if Greater or Equal | `destino ≥ fuente` |
| `JL` | Jump if Less | `destino < fuente` |
| `JLE` | Jump if Less or Equal | `destino ≤ fuente` |

### ¿Por qué importa la distinción?

Consideremos el valor `11111110b` en un registro de 8 bits. Sin signo vale 254; con signo (complemento a dos) vale -2. Un `JA` lo trataría como 254 y concluiría que es mayor que 10. Un `JG` lo trataría como -2 y concluiría que es menor que 10. Usar la instrucción equivocada produce resultados silenciosamente incorrectos.

### Ejemplo — valor con signo

Queremos verificar si el contenido de `AL` (tratado como número con signo) es negativo. Si lo es, guardamos `'N'` en la dirección de memoria `[200H]`:

```nasm
MOV AL, -5d     ; En 8 bits con signo: FBh

CMP AL, 0
JGE fin         ; Si AL ≥ 0 con signo, saltamos al final
MOV byte[200H], 'N'

fin:
    INT 20H
```

Como `AL` contiene un número negativo, la comparación activa flags que causan que `JGE` (mayor o igual) no tome el salto. Por lo tanto, se ejecuta la línea que escribe `'N'` en memoria.

---

## Instrucciones de salto por bandera

Estas instrucciones verifican directamente el estado de un flag específico, sin necesidad de pasar por `CMP`. Son especialmente útiles después de operaciones aritméticas que ya actualizaron los flags como efecto secundario.

| Instrucción | Flag evaluado | Salta cuando... |
| ----------- | ------------- | --------------- |
| `JZ` | `ZF` | El resultado fue cero |
| `JNZ` | `ZF` | El resultado no fue cero |
| `JC` | `CF` | Hubo acarreo o préstamo |
| `JNC` | `CF` | No hubo acarreo ni préstamo |
| `JO` | `OF` | Hubo desbordamiento con signo |
| `JNO` | `OF` | No hubo desbordamiento |
| `JS` | `SF` | El resultado es negativo |
| `JNS` | `SF` | El resultado es positivo o cero |

### Ejemplo — detectar acarreo tras una suma

Queremos registrar si ocurre un acarreo (desbordamiento sin signo) tras realizar una suma. Si hubo acarreo, guardamos `'O'` en la dirección `[200H]`:

```nasm
MOV AL, 200d
MOV BL, 100d
ADD AL, BL          ; 200 + 100 = 300 (excede 8 bits, CF = 1)

JNC fin             ; Si no hubo acarreo (CF=0), saltamos al final
MOV byte[200H], 'O' ; Si hubo acarreo, guardamos 'O'

fin:
    INT 20H
```

### Ejemplo — bucle con JNZ

Un patrón muy común en ensamblador es usar `DEC` seguido de `JNZ` para crear bucles de conteo. `DEC` actualiza `ZF` automáticamente cuando llega a cero:

```nasm
MOV CX, 5       ; contador

bucle:
    ; cuerpo del bucle (aquí iría el trabajo real)
    DEC CX
    JNZ bucle   ; si CX ≠ 0, repetir
    INT 20H
```

El bucle se ejecuta exactamente 5 veces. Cuando `CX` llega a 0, `DEC` activa `ZF` y `JNZ` ya no salta.

`JZ` y `JE` verifican exactamente el mismo flag (`ZF`), y son instrucciones intercambiables a nivel de hardware. La convención es usar `JE` cuando venimos de un `CMP` (semánticamente comparamos igualdad) y `JZ` cuando venimos de una operación aritmética (semánticamente preguntamos si llegó a cero).

---

## Instrucciones de salto incondicional

Ya cubrimos los saltos condicionales, pero también necesitamos instrucciones que salten siempre, sin importar el estado de los flags. Esto nos permite unir bloques de código y crear funciones.

### Salto directo — JMP

`JMP` transfiere el control a la etiqueta indicada de forma inmediata e incondicional. No guarda ninguna dirección de retorno; simplemente mueve el puntero de instrucción.

```nasm
JMP nombre_etiqueta   ; salta siempre a nombre_etiqueta
```

Lo utilizamos para crear bucles infinitos controlados, saltar bloques de código que no aplican en cierta condición, o conectar secciones del programa.

```nasm
    MOV AX, 0
inicio:
    INC AX
    CMP AX, 10
    JE  fin          ; si AX = 10, salir
    JMP inicio       ; si no, repetir
fin:
    INT 20H
```

En este fragmento, `JMP inicio` garantiza que el bucle se repita hasta que la condición `JE fin` lo interrumpa.

---

## Práctica Guiada

### El Traductor de Calificaciones

Descripción: Desarrollaremos un programa que tome una calificación numérica (un número sin signo entre 0 y 100) y la clasifique en una escala de letras: A (nota mayor o igual a 90), B (nota mayor o igual a 80), C (nota mayor o igual a 70) o F (nota menor a 70). Registraremos la letra correspondiente en la dirección de memoria `[200H]`.

La explicación paso a paso de este ejercicio y la construcción de su código de solución se detallan en el video de explicación disponible en la plataforma Moodle.

**Valores de prueba y resultados esperados para validar tu programa:**

| Nota inicial (`AL`) | Letra esperada en `[200H]` |
| ------------------- | -------------------------- |
| `95d` | `'A'` |
| `82d` | `'B'` |
| `74d` | `'C'` |
| `50d` | `'F'` |

---

## Tabla de referencia rápida

### Comparación

| Instrucción | Operación | Resultado |
| ----------- | --------- | --------- |
| `CMP destino, fuente` | `destino - fuente` | Actualiza `ZF`, `CF`, `SF`, `OF` |

### Saltos sin signo

| Instrucción | Salta si... |
| ----------- | ----------- |
| `JA` | destino > fuente |
| `JAE` | destino ≥ fuente |
| `JB` | destino < fuente |
| `JBE` | destino ≤ fuente |
| `JE` | destino = fuente |
| `JNE` | destino ≠ fuente |

### Saltos con signo

| Instrucción | Salta si... |
| ----------- | ----------- |
| `JG` | destino > fuente |
| `JGE` | destino ≥ fuente |
| `JL` | destino < fuente |
| `JLE` | destino ≤ fuente |

### Saltos por bandera y saltos incondicionales

| Instrucción | Descripción |
| ----------- | ----------- |
| `JZ` | Salta si `ZF`=1 |
| `JNZ` | Salta si `ZF`=0 |
| `JC` | Salta si `CF`=1 |
| `JNC` | Salta si `CF`=0 |
| `JS` | Salta si `SF`=1 |
| `JNS` | Salta si `SF`=0 |
| `JO` | Salta si `OF`=1 |
| `JNO` | Salta si `OF`=0 |
| `JMP etiqueta` | Salta siempre, sin condición |
| `CALL etiqueta` | Salta a subrutina guardando dirección de retorno |
| `RET` | Regresa al punto del `CALL` correspondiente |

---

## Ejercicios e Indicaciones de entrega

### Ejercicio 1 — Termómetro

Diseña un programa que clasifique una temperatura (que puede ser bajo cero) en tres rangos: Frío (menor a 0), Templado (de 0 a 25 inclusive) y Caliente (mayor a 25). 

Estructura el código usando una subrutina `clasificar` que haga el trabajo y devuelva en un registro el carácter correspondiente:
* `'F'` para Frío.
* `'T'` para Templado.
* `'C'` para Caliente.

El programa principal debe definir la temperatura de prueba, llamar a la subrutina y guardar la letra final en `[200H]`.

**Valores de prueba y resultados esperados:**

| Temperatura inicial | Carácter esperado en `[200H]` |
| ------------------- | ----------------------------- |
| `-5d` | `'F'` |
| `15d` | `'T'` |
| `30d` | `'C'` |

### Ejercicio 2 — Acumulador con Freno

Implementa un acumulador que comience en 0 y sume de 7 en 7 en cada vuelta. El ciclo tiene que romperse de forma automática en cuanto la suma acumulada sea mayor a 40.

Usa subrutinas para ordenar tu código, incluyendo al menos:
* `clean`: para poner en cero los registros necesarios antes de empezar.
* `acumular`: para correr el bucle y la suma.

Al terminar, el programa debe dejar el acumulado final en `[200H]` y el número de vueltas dadas en `[202H]`.

**Resultados esperados al finalizar la ejecución:**

| Dirección de memoria | Valor final esperado |
| -------------------- | -------------------- |
| `[200H]` (Acumulado) | `42d` (o `2Ah`) |
| `[202H]` (Vueltas) | `6d` (o `06h`) |

---

### Entrega

Sube tus archivos a Moodle en la sección "Labo 3 (Sección x)".

Requisitos obligatorios:
1. Sube los archivos de código fuente con los nombres correspondientes:
    * Ejercicio 1: `uno[NombreApellido].asm` (Ejemplo: `unoOscarMenjivar.asm`)
    * Ejercicio 2: `dos[NombreApellido].asm` (Ejemplo: `dosOscarMenjivar.asm`)