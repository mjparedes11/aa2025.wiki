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


# 2. Notación Asintótica

La **notación asintótica** permite describir el comportamiento de un algoritmo cuando el tamaño de la entrada crece indefinidamente. No mide tiempos concretos, sino cómo se comporta la eficiencia en función del tamaño `n`.

Es una herramienta fundamental para comparar algoritmos independientemente del lenguaje, hardware o implementación específica.

## 2.1 Notación para el "orden de"

La notación **"orden de"** se refiere a la **notación O grande**, que describe la **cota superior** del número de operaciones elementales que realiza un algoritmo.

### Notación O (O grande)

- Se escribe como: `O(f(n))`
- Significa: “el algoritmo realiza, como máximo, una cantidad de operaciones proporcional a `f(n)`”.
- Se utiliza para representar el **peor caso**.

### Ejemplos comunes:

| Expresión | Interpretación                    |
|----------|-----------------------------------|
| `O(1)`   | Tiempo constante                  |
| `O(log n)` | Tiempo logarítmico              |
| `O(n)`   | Tiempo lineal                     |
| `O(n log n)` | Tiempo lineal-logarítmico     |
| `O(n²)`  | Tiempo cuadrático                 |
| `O(2ⁿ)`  | Tiempo exponencial                |

### Comparación gráfica (crecimiento asintótico)

A medida que `n` crece, algunos algoritmos escalan mucho mejor que otros. Por ejemplo, un algoritmo `O(log n)` será mucho más rápido en entradas grandes que uno `O(n²)`.

```plaintext
Crecimiento relativo (de menor a mayor):
O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!)

---

# 2. Caracterización de los tiempos de ejecución

Para evaluar la eficiencia de un algoritmo, no basta con analizar solo el peor caso. La **caracterización del tiempo de ejecución** implica observar cómo se comporta el algoritmo en distintos escenarios mediante notaciones asintóticas.

## 2.2 Notación Omega (Ω)

La **notación Omega** describe una **cota inferior** del tiempo de ejecución de un algoritmo, es decir, el mínimo de operaciones que realizará para ciertas entradas.

### Definición:

- Se escribe como: `Ω(f(n))`
- Significa: *el algoritmo ejecuta al menos una cantidad proporcional a `f(n)` de operaciones para entradas suficientemente grandes*.

### Uso:

- Representa el **mejor caso**.
- Útil para establecer una base de eficiencia mínima.

### Ejemplo:

Para un algoritmo de búsqueda lineal:

- El mejor caso es encontrar el elemento en la primera posición.
- Complejidad: `Ω(1)`

---

## 2.3 Notación Theta (Θ)

La **notación Theta** describe una **cota ajustada** del tiempo de ejecución: cuando tanto la cota inferior como la superior coinciden.

### Definición:

- Se escribe como: `Θ(f(n))`
- Significa: *el algoritmo realiza operaciones proporcionalmente iguales a `f(n)` en todos los casos relevantes*.

### Uso:

- Representa el **caso promedio o comportamiento exacto** cuando es conocido.
- Implica que `O(f(n))` y `Ω(f(n))` son válidas al mismo tiempo.

### Ejemplo:

Para el algoritmo **Mergesort**, en todos los casos:

- Complejidad: `Θ(n log n)`

---

## 2.4 Notación Asintótica Condicional

La **notación asintótica condicional** se utiliza para describir el comportamiento de un algoritmo bajo ciertas condiciones específicas sobre la entrada o estructura del problema.

### Características:

- No describe el tiempo de ejecución general, sino bajo **hipótesis particulares**.
- Útil cuando los datos de entrada cumplen con ciertas restricciones.
- Se usa para análisis **más realistas o contextuales** que el análisis clásico.

### Ejemplo:

En algoritmos probabilísticos o heurísticos:

- “El algoritmo tiene complejidad `O(n)` si los datos están casi ordenados”.
- “Tiene `O(n log n)` en el caso general, pero `Θ(n)` en el caso mejor, si los elementos están previamente ordenados”.

---

## Resumen de notaciones:

| Notación | Tipo de cota  | Describe              |
|----------|----------------|------------------------|
| `O(f(n))` | Cota superior | Peor caso              |
| `Ω(f(n))` | Cota inferior | Mejor caso             |
| `Θ(f(n))` | Cota ajustada | Caso promedio/exacto   |

---

# 3. Análisis de Algoritmos

El **análisis de algoritmos** consiste en estudiar su comportamiento para determinar su eficiencia, expresada en función del tiempo y del uso de memoria. Este análisis se realiza con base en la estructura del algoritmo, sin necesidad de ejecutarlo.

## 3.1 Estructuras de Control

Las **estructuras de control** determinan el flujo de ejecución de un algoritmo. Son fundamentales para el análisis porque afectan directamente la cantidad de operaciones y, por lo tanto, la eficiencia.

### Tipos principales:

#### 1. Secuencia

- Instrucciones ejecutadas una tras otra en orden.
- Tiempo de ejecución: suma de tiempos individuales → `O(1)` por instrucción.

```pseudocode
x ← a + b
y ← x * 2

si (x > 0) entonces
   ejecutar A  // O(f(n))
sino
   ejecutar B  // O(g(n))

para i desde 1 hasta n hacer
   ejecutar algo  // O(1)

para i desde 1 hasta n hacer
   para j desde 1 hasta n hacer
       ejecutar algo  // O(1)

mientras x < n hacer
   x ← x * 2

---
# 3. Análisis de Algoritmos

El análisis de algoritmos permite evaluar su eficiencia, usualmente en términos de tiempo y espacio, considerando diferentes escenarios. Además del peor caso, existen otros enfoques útiles para entender su comportamiento real.

---

## 3.2 Análisis del Caso Medio

El **análisis del caso medio** estima el tiempo de ejecución promedio considerando todas las posibles entradas, asumiendo una distribución de probabilidades.

### Características:

- Más realista que el peor caso, aunque depende de conocer la **distribución de las entradas**.
- Suele ser más complejo de calcular.

### Ejemplo:

**Búsqueda lineal** en una lista de `n` elementos:

- Caso mejor: `O(1)` (el primer elemento es el buscado).
- Caso peor: `O(n)` (el elemento está al final o no está).
- **Caso medio**: `O(n/2)`, que es `O(n)` asintóticamente.

---

## 3.3 Análisis Amortizado

El **análisis amortizado** calcula el costo promedio de una operación en el peor de los casos, pero considerando una secuencia de operaciones, no una sola.

### Características:

- Utilizado cuando operaciones caras son compensadas por muchas operaciones baratas.
- Muy útil en estructuras de datos dinámicas (como pilas, colas o arreglos redimensionables).

### Métodos comunes:

1. **Promedio agregado**: divide el costo total entre el número de operaciones.
2. **Contabilidad**: asigna "créditos" a operaciones baratas que se usan para pagar operaciones costosas futuras.
3. **Método del potencial**: define una función potencial que mide el trabajo acumulado.

### Ejemplo:

**Vector dinámico (array redimensionable)** que se duplica al llenarse:

- Insertar `n` elementos puede parecer `O(n²)`.
- Pero el costo amortizado por inserción es `O(1)`.

---

## 3.4 Recurrencias

Las **recurrencias** se usan para expresar el tiempo de ejecución de algoritmos recursivos mediante fórmulas que se definen a sí mismas.

### Forma general:

```plaintext
T(n) = a·T(n/b) + f(n)
