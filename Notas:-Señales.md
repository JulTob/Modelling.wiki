

La idea central es que los datos son simplemente muestras de señales.

Un conjunto de datos 
($𝑥_𝑖, 𝑦_𝑖$)
es equivalente a dos señales discretas:

$$
𝑥[𝑛] , 𝑦[𝑛]
$$

donde 𝑛 es el índice de muestra. 

# ¿Qué es una señal?

> Una señal es una función que transporta información.

Reinterpretamos:

- Cada variable es una **señal aleatoria**.
- El conjunto de variables forma un **vector de señales** (Matriz).

# Asociación entre variables

Cuando preguntas:

> ¿Existe relación entre X e Y?

En lenguaje de señales preguntas:

> ¿Se parecen estas dos señales?

- La _Covarianza_ es un **producto interno energético**.

Formalmente:

$$
⟨a, b⟩ = 𝙴[ab]
$$

La varianza es la energía de la señal:

$$
│a│² = 𝙴[a²]
$$

La correlación es el coseno del ángulo entre señales:

$$
ρ_{a,b} =
   \frac{⟨ a,b⟩}
{│a││b│}
$$

- Geometría de Hilbert.

---

# 2. Correlación Múltiple = Proyección sobre un Subespacio

Supongamos:

$$
x = (x_1, \dots , x_k)
$$

Estas señales generan un **subespacio lineal**:

$$
𝕊 = \text{span} ｛x_1, \dots ,x_k ｝
$$

El problema fundamental es:

> ¿Qué fracción de la energía de $y$ está contenida en el subespacio generado por las señales $x_i$?

La mejor aproximación lineal de $y$ usando $x$ es su **proyección ortogonal**:

$$
\hat y = \text{Proj}_𝕊(y)
$$

La energía explicada es:

$$
\|\hat y\|^2
$$

La energía total es:

$$
\|y\|^2
$$

Por tanto:

$$
R^2 =
\frac{\|\hat y\|^2}{\|y\|^2}
$$

Este es exactamente el **coeficiente de correlación múltiple al cuadrado**.

---

# 3. Formulación Matricial (Ecuaciones Normales)

Sea la matriz de covarianzas:

$$
S =
\begin{pmatrix}
S_{11} & S_{12} \\
S_{21} & S_{22}
\end{pmatrix}
$$

La proyección óptima cumple:

$$
\beta = S_{22}^{-1} S_{21}
$$

y la energía proyectada es:

$$
S_{12} S_{22}^{-1} S_{21}
$$

Por tanto:

$$
R^2 =
\frac{S_{12} S_{22}^{-1} S_{21}}{S_{11}}
$$

Interpretación de señales:

| Elemento | Significado en señales |
|----------|------------------------|
$S_{11}$ | Energía de $y$             |
$S_{22}$ | Gram matrix del subespacio |
$S_{12}$ | Correlaciones cruzadas        |
$R^2$    | Fracción de energía explicada |

---

# 4. Interpretación Física (Oppenheim)

La descomposición fundamental:

$$
y = \hat y + e
$$

donde:

- $\hat y$ → componente explicable (proyección)
- $e$ → error ortogonal (ruido no explicable)

Propiedad clave:

$$
\langle e, \hat y \rangle = 0
$$

y:

$$
\|y\|^2 = \|\hat y\|^2 + \|e\|^2
$$

Esto es el **teorema de Pitágoras en espacio de señales**.

---

# 5. Correlación Múltiple como Coseno de Ángulo

Otra interpretación:

$$
R =
\cos(\theta)
$$

donde $\theta$ es el ángulo entre:

- señal original $y$
- subespacio generado por $x$

Esto conecta con la noción de **coherencia** en teoría de señales.

---

# 6. Correlación Parcial = Eliminación de Componentes

La correlación parcial responde a:

> ¿Cuál es la correlación entre dos señales después de eliminar la influencia de otras?

Procedimiento geométrico:

1. Proyectar $y$ sobre el subespacio de variables de control.
2. Proyectar $x_k$ sobre ese mismo subespacio.
3. Tomar los residuos:

$$
y^\perp,\quad x_k^\perp
$$

4. Calcular la correlación:

$$
r_{y,k|(-k)} =
\frac{\langle y^\perp, x_k^\perp\rangle}
{\|y^\perp\| \|x_k^\perp\|}
$$

Interpretación:

> Correlación entre las **componentes ortogonales**.

Esto es exactamente el mismo principio que:

- cancelación de interferencia
- filtrado adaptativo
- eliminación de ruido correlacionado

---

# 7. Forma Matricial con Covarianzas

La matriz residual se obtiene mediante el **complemento de Schur**:

$$
S_{11.2} =
S_{11} - S_{12} S_{22}^{-1} S_{21}
$$

La correlación parcial:

$$
r_{y,k|(-k)} =
\frac{[S_{11.2}]_{yl}}
{\sqrt{[S_{11.2}]_{yy}[S_{11.2}]_{ll}}}
$$

Esto es equivalente a trabajar con:

- señales filtradas
- residuos de proyección

---

# 8. Interpretación en Sistemas Lineales

Podemos verlo como un sistema:

```

x₁ ─┐
x₂ ─┼──► Sistema lineal óptimo ───► ŷ
... ─┤
x_k ─┘

```

donde el sistema implementa el **estimador lineal de mínima energía de error (LMMSE)**.

La correlación múltiple mide:

> Qué tan bien el sistema reproduce la señal objetivo.

---

# 9. Relación con Wiener Filtering

El problema es idéntico al filtro de Wiener:

$$
\min_\beta \mathbb{E}[(y - x'\beta)^2]
$$

La solución:

$$
\beta = S_{xx}^{-1} S_{xy}
$$

Por tanto:

- Correlación múltiple = calidad del filtro óptimo
- Error residual = potencia de ruido no estimable

---

# 10. Caso Especial Importante

Si una variable de control es independiente:

$$
r_{y,k|(-k)} = r_{y,k}
$$

Interpretación:

> Si no hay interferencia, la correlación parcial coincide con la simple.

---

# 11. Resumen Conceptual (Modo Oppenheim)

| Concepto Estadístico | Interpretación Señales |
|----------------------|------------------------|
Variable | Señal |
Varianza | Energía |
Covarianza | Producto interno |
Regresión | Proyección ortogonal |
$R^2$ | Fracción de energía explicada |
Correlación parcial | Correlación tras cancelación de subespacio |
Error | Componente ortogonal |
Test estadístico | Evaluación de potencia relativa |

---

# 12. Idea Intuitiva Final

La correlación múltiple responde a:

> ¿Cuánta energía de la señal objetivo vive en el subespacio generado por otras señales?

La correlación parcial responde a:

> ¿Qué relación queda entre dos señales después de eliminar la interferencia de las demás?

