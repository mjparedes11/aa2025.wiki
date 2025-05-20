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
