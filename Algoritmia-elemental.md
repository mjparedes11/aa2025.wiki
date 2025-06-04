# Algoritmia Elemental

La algoritmia elemental comprende los fundamentos teóricos y prácticos que permiten el análisis, diseño y comprensión de algoritmos. A continuación, se desarrollan los preliminares esenciales que servirán de base para abordar temas más avanzados.

## 1.1 Preliminares

Los preliminares en algoritmia nos introducen en conceptos clave del pensamiento lógico y matemático necesarios para formular, demostrar y resolver algoritmos correctamente.

### 1.1.1 Notación

La notación matemática y algorítmica es fundamental para expresar ideas con precisión. Algunas notaciones comunes en algoritmia incluyen:

- **Notación de conjuntos:**  
  - `A = {1, 2, 3}`: conjunto de tres elementos  
  - `ℕ`: conjunto de los números naturales  
- **Notación lógica:**  
  - `∀`: para todo  
  - `∃`: existe  
  - `⇒`: implica  
  - `⇔`: si y solo si  
- **Notación asintótica:**  
  - `O(f(n))`: cota superior del tiempo de ejecución  
  - `Ω(f(n))`: cota inferior  
  - `Θ(f(n))`: cota ajustada

Estas notaciones permiten razonar sobre la eficiencia y la validez de algoritmos y estructuras de datos.

---

### 1.1.2 Contradicción

El **método de contradicción** es una técnica de demostración lógica. Consiste en:

1. Suponer que una afirmación `P` es falsa.
2. Derivar lógicamente una contradicción (una afirmación que es evidentemente falsa).
3. Concluir que la afirmación original `P` debe ser verdadera.

**Ejemplo clásico:**  
Demostrar que `√2` es irracional.  

- Se supone que `√2` es racional: `√2 = a/b` con `a, b ∈ ℤ`, coprimos.  
- Se deduce que tanto `a` como `b` son pares.  
- Contradicción: entonces `a` y `b` no son coprimos.  
- Conclusión: `√2` es irracional.

---

### 1.1.3 Inducción Matemática

La **inducción matemática** es una técnica poderosa para demostrar que una propiedad es válida para todos los números naturales `n ∈ ℕ`. Se compone de dos pasos:

1. **Caso base:** Probar que la propiedad es cierta para el valor inicial (usualmente `n = 0` o `n = 1`).
2. **Paso inductivo:** Suponer que la propiedad es cierta para `n = k`, y demostrar que también lo es para `n = k + 1`.

**Ejemplo:**  
Demostrar que `1 + 2 + 3 + ... + n = n(n+1)/2`

- **Base:** `n = 1 ⇒ 1 = 1(1+1)/2 = 1`  
- **Paso inductivo:** Suponer cierto para `n = k` y probar para `n = k+1`  
- Se demuestra que también vale para `k+1`  
- Conclusión: La fórmula es válida para todo `n ∈ ℕ`

---

### 1.1.4 Problemas

En el estudio de algoritmos, resolver problemas implica:

- **Definir formalmente el problema**: entradas y salidas esperadas.
- **Diseñar una solución algorítmica**: pasos claros y determinísticos.
- **Validar y verificar la solución**: asegurarse de que el algoritmo es correcto y eficiente.

**Ejemplo de problema elemental:**

> **Problema**: Sumar los primeros `n` números naturales.  
> **Entrada**: Un número entero positivo `n`.  
> **Salida**: La suma de `1 + 2 + ... + n`.  
> **Solución (algoritmo):**
>
> ```python
> suma = 0
> for i in range(1, n + 1):
>     suma += i
> return suma
> ```
>
> **Complejidad:** `O(n)`

Se pueden utilizar fórmulas cerradas (como en el ejemplo anterior) para optimizar problemas simples, reduciendo su complejidad a `O(1)`.

---

## 1.2 Eficiencia de los Algoritmos

La eficiencia de un algoritmo describe los recursos que requiere para resolver un problema, usualmente en términos de **tiempo de ejecución** y **uso de memoria**. Es fundamental para comparar distintas soluciones a un mismo problema.

### Tipos de eficiencia:

- **Eficiencia temporal**: Tiempo que tarda en ejecutarse el algoritmo, generalmente en función del tamaño de la entrada `n`.
- **Eficiencia espacial**: Cantidad de memoria adicional que utiliza el algoritmo durante su ejecución.

### Notación asintótica:

Se utiliza para describir el comportamiento del algoritmo cuando `n` crece hacia el infinito:

- **O grande (`O(f(n))`)**: Cota superior. Indica el peor caso.
- **Ω grande (`Ω(f(n))`)**: Cota inferior. Indica el mejor caso.
- **Θ grande (`Θ(f(n))`)**: Cota ajustada. Indica el caso promedio si coincide con el mejor y peor caso.

### Ejemplos comunes:

| Algoritmo                    | Complejidad Temporal |
|-----------------------------|----------------------|
| Búsqueda lineal             | `O(n)`               |
| Búsqueda binaria            | `O(log n)`           |
| Ordenamiento por burbuja    | `O(n²)`              |
| Mergesort                   | `O(n log n)`         |
| Algoritmo de Euclides       | `O(log n)`           |

### Importancia:

Un algoritmo ineficiente puede funcionar bien con entradas pequeñas pero volverse inusable con entradas grandes. Por ello, el análisis de eficiencia es crucial para aplicaciones del mundo real.

---

## 1.3 Caso Medio

El **caso medio** (o caso promedio) es una medida de eficiencia que evalúa el rendimiento esperado de un algoritmo considerando todas las entradas posibles y su probabilidad.

### Comparación de casos:

- **Peor caso (worst case)**: La entrada que hace que el algoritmo tarde más.
- **Mejor caso (best case)**: La entrada más favorable.
- **Caso medio (average case)**: El comportamiento esperado en entradas aleatorias.

### ¿Por qué es importante?

Aunque el peor caso da una garantía, en muchos casos prácticos lo más relevante es cómo se comporta el algoritmo "en general".

### Ejemplo: Búsqueda lineal

Supongamos que se desea buscar un elemento en una lista de tamaño `n`:

- **Mejor caso**: el elemento está en la primera posición → `O(1)`
- **Peor caso**: el elemento está en la última posición o no está → `O(n)`
- **Caso medio**: el elemento está en una posición aleatoria → se espera recorrer `n/2` elementos → `O(n)`

> Nota: Para calcular formalmente el caso medio, a menudo se requiere:
> - Conocer la distribución de las entradas.
> - Sumar el tiempo de cada posible entrada multiplicado por su probabilidad.

---
# 2. Conoce las características, partes y notación de un algoritmo

Un **algoritmo** es una secuencia finita de pasos lógicos y definidos que permite resolver un problema o realizar una tarea específica. Estudiar sus características, partes y notación es clave para diseñar soluciones eficientes y correctas.

## 2.1 Fundamentos

### ¿Qué es un algoritmo?

- **Definición**: Conjunto ordenado de instrucciones o pasos definidos, no ambiguos y finitos que transforman una entrada en una salida.
- **Propiedades básicas**:
  - **Finitud**: debe terminar en un número finito de pasos.
  - **Definición**: cada paso debe estar claramente especificado.
  - **Entrada**: debe tener cero o más entradas.
  - **Salida**: debe producir al menos una salida.
  - **Efectividad**: cada paso debe ser lo suficientemente básico para ser realizado.

### Partes de un algoritmo

1. **Entrada**: datos iniciales que recibe el algoritmo.
2. **Procesamiento**: conjunto de pasos o instrucciones aplicadas a las entradas.
3. **Salida**: resultados obtenidos tras el procesamiento.

### Notación de algoritmos

- **Pseudocódigo**: forma común de representar algoritmos con una sintaxis parecida a lenguajes de programación.
- **Diagramas de flujo**: representación gráfica del algoritmo con bloques y flechas.
- **Lenguaje natural estructurado**: descripción verbal clara, ordenada y precisa.

---

## 2.1.4 Caso Peor

El **caso peor** (`worst case`) de un algoritmo es el escenario donde la entrada provoca el mayor número de operaciones posibles, es decir, el tiempo de ejecución más largo.

### Características:

- Proporciona una **cota superior** del tiempo de ejecución.
- Es útil para garantizar un rendimiento mínimo en todas las condiciones.
- Se expresa en notación `O(f(n))`.

### Ejemplo:

**Búsqueda lineal** en una lista de `n` elementos:
- **Caso peor**: el elemento no está en la lista → el algoritmo debe revisar los `n` elementos → `O(n)`

**Ordenamiento por burbuja**:
- En el peor caso (lista completamente invertida), se hacen `n(n-1)/2` comparaciones → `O(n²)`

---

## 2.1.5 Operación Elemental

Una **operación elemental** es una acción básica del algoritmo cuyo costo se considera constante e indivisible. Se utiliza para contar y comparar la eficiencia de algoritmos.

### Tipos comunes:

- Comparaciones (e.g., `a > b`)
- Asignaciones (e.g., `x = 5`)
- Accesos a memoria (e.g., `arr[i]`)
- Aritmética básica (e.g., `a + b`, `a * b`)

### Importancia:

- Sirve como unidad de medida para analizar la **complejidad algorítmica**.
- Al contar cuántas operaciones elementales realiza un algoritmo, se puede estimar su **tiempo de ejecución relativo**.

> En el análisis de eficiencia, no se mide el tiempo exacto, sino el número de operaciones elementales en función del tamaño de la entrada.

---


