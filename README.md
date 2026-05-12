# Distribuciones-muestrales-e-intervalos-de-decisionn
# 📊 Probabilidad y Estadística Inferencial

![Estadística](https://img.shields.io/badge/Estadística-Inferencial-blue)
![GitHub](https://img.shields.io/badge/Markdown-Avanzado-green)

---

# 📚 Contenido

- Teorema Central del Límite
- Prueba de hipótesis
- Intervalo de confianza
- Tablas Z y t-student
- Visualizaciones

---

# 1️⃣ Teorema Central del Límite

## 📌 Explicación

El Teorema Central del Límite establece que:

> Cuando el tamaño de muestra aumenta, la distribución de las medias muestrales tiende a ser normal.

---

# 📈 Visualización

```mermaid
graph TD
A[Población original] --> B[Muestra pequeña]
A --> C[Muestra grande]
C --> D[Distribución aproximadamente normal]
```

---

# 2️⃣ Prueba de Hipótesis

## 📋 Datos

| Parámetro | Valor |
|---|---|
| μ₀ | 850 |
| n | 18 |
| x̄ | 812 |
| s | 74 |
| α | 0.05 |

---

# 🧮 Fórmula

$t = \frac{\bar{x}-\mu_0}{s/\sqrt{n}}$

---

# 📉 Resultado

$t \approx -2.18$

---

# 📊 Comparación visual

```mermaid
xychart-beta
title "Comparación t calculado vs t crítico"
x-axis ["t crítico", "t calculado"]
y-axis -3 --> 0
bar [-1.740, -2.18]
```

---

# ✅ Decisión

Como:

\[
-2.18 < -1.740
\]

Se rechaza H₀.

---

# 3️⃣ Intervalo de Confianza

## 📋 Datos

| Concepto | Valor |
|---|---|
| n | 400 |
| x | 312 |
| p̂ | 0.78 |
| Z | 1.96 |

---

# 📈 Intervalo

\[
0.7408 < p < 0.8192
\]

---

# 📊 Gráfico del intervalo

```mermaid
xychart-beta
title "Intervalo de confianza 95%"
x-axis ["Inferior","Media","Superior"]
y-axis 0 --> 1
bar [0.7408,0.78,0.8192]
```

---

# 📋 Tabla Z

| Z | 0.00 | 0.01 | 0.02 |
|---|---|---|---|
| 1.5 | 0.9332 | 0.9345 | 0.9357 |
| 1.6 | 0.9452 | 0.9463 | 0.9474 |
| 1.7 | 0.9554 | 0.9564 | 0.9573 |

---

# 📋 Tabla t-student

| v | α=0.10 | α=0.05 |
|---|---|---|
| 15 | 1.341 | 1.753 |
| 16 | 1.337 | 1.746 |
| 17 | 1.333 | 1.740 |

---

# 🚀 Tecnologías usadas

- Markdown
- Mermaid.js
- LaTeX
- GitHub README

---

# 👨‍💻 Autor
Catalina Venegas
